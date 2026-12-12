# recoverable-move

A Rust library and interactive command-line tool for moving a GPT partition to a different starting LBA while keeping its data. The move records its progress on disk, so an interrupted operation, such as one caused by a power loss, can resume from the last saved step.

See [SPEC.md](SPEC.md) for the behavior, algorithm, and recovery state machines.

**Warning:** This software writes directly to disk sectors and GPT metadata. Incorrect use, hardware failure, or an unexpected interruption can cause data loss. Back up important data before using it.

## Features

- Moves GPT partitions in either direction.
- Supports overlapping source and destination extents.
- Copies data in configurable chunks and subchunks.
- Uses checkpoint sentinels to detect partially completed writes.
- Stores two copies of the recovery record on disk.
- Supports an optional file-based metadata mirror.
- Recovers interrupted operations from persisted progress.
- Uses CRC-32 checksums to validate recovery records.

## Requirements

- Rust 1.98 or later.
- A GPT-formatted disk image or block device.
- Read and write permission for the target.

## Building

```bash
git clone https://github.com/mahdoosh1/recoverable-move.git
cd recoverable-move
cargo build --release
```

Run the tests:

```bash
cargo test
```

## Command-line tool

Run the tool on a block device or a disk image:

```bash
sudo ./target/release/recoverable-move /dev/sdX
./target/release/recoverable-move disk.img
```

If no path is given, the tool asks for one.

| Command | Description |
|---|---|
| `help` | Show the available commands |
| `list` | List GPT partitions |
| `move` | Move a partition |
| `recover` | Recover an interrupted move |
| `exit`, `quit` | Exit the tool |

Partition indices are one-based in the command-line tool.

### Listing partitions

```text
> list
```

The table has one row per partition with these columns: `Idx`, `GUID` (the partition type GUID), `Start`, `End`, `Size` (in sectors), and `Label`. `End` is the first LBA after the partition, so the partition covers `Start` up to but not including `End`. Empty table entries are not shown.

### Moving a partition

```text
> move
```

The tool asks for, in order:

1. The partition index.
2. The new starting LBA.
3. The chunk size in sectors. Leave it blank for the default.
4. The subchunk size in sectors.
5. An optional metadata mirror path. Leave it blank for none.
6. Confirmation. Type `y` to start.

The default chunk size is the absolute displacement between the old and new starting LBAs. The sizes must satisfy:

```text
1 <= chunk_size <= abs(displacement)
1 <= subchunk_size <= chunk_size
```

The number of chunks is `ceil(partition_length / chunk_size)`. The tool shows the source and destination extents and asks for confirmation before it writes to the disk.

If you don't provide a metadata mirror, the tool warns you. Recovery then depends entirely on the record stored on the disk.

### Recovering an interrupted move

```text
> recover
```

The tool asks for, in order:

1. A metadata mirror path, or blank to read the recovery record from the disk.
2. Confirmation to read the disk. Type `y`.
3. A metadata mirror path to use for future recovery, or blank. If you didn't use a mirror, the tool warns you first.
4. Confirmation to write to the disk. Type `y` to resume.

The tool locates and validates the recovery record, determines the partition index, and resumes from the recorded phase.

## How a move works

The mover is a state machine. Each phase is saved to the recovery record before the next phase starts, so an interrupted move can always resume from its last saved phase.

| Phase | Purpose |
|---|---|
| `Widen` | Widen the partition to cover the source and destination, and write the recovery record |
| `Zero` | Zero the destination checkpoint sectors |
| `Copy` | Copy chunk data, writing checkpoint sentinels |
| `Finalize` | Replace the destination sentinels with the original source data |
| `NextChunk` | Mark the current chunk complete |
| `Resize` | Restore the final partition extent and clear the recovery records |

### Recovery record

The recovery record contains:

- Magic identifier: `MOVEPART`.
- Format version: `1`.
- Sector-size information.
- Move parameters and progress.
- A CRC-32/ISO-HDLC checksum.

Two copies are written to adjacent sectors. Their location is chosen from free space near the expanded partition.

### Checkpoint sentinels

While copying, checkpoint sectors in the destination are written with a known sentinel pattern. Each checkpoint is the last sector of a subchunk.

When a chunk is resumed, the mover reads the checkpoints in order and skips past each one that still holds the sentinel. Copying then continues from the first checkpoint that does not. This lets it resume without assuming that an interrupted write completed.

### Widening

Before any data moves, the partition is widened to cover both the source and the destination extents, and its type GUID is replaced with a marker GUID. This makes the operation discoverable during recovery.

If power fails during `Widen` before the partition table is updated, the original partition and its data are intact. In that case the operation may need to be started again rather than recovered.

### Finalization

After all chunks are copied, the partition is set to its final extent and its original type GUID. The two recovery-record sectors are then cleared.

## Library API

The library exposes these modules:

```rust
pub mod consts;
pub mod errors;
pub mod gptman_interface;
pub mod mover;
pub mod record;
pub mod traits;
```

### Disk and Partition

The `Disk` trait covers sector-level I/O and partition-table access. A custom backend can implement it.

```rust
pub trait Disk {
    fn sector_size(&self) -> usize;
    fn read_sector(&mut self, lba: u64, buf: &mut [u8]) -> Result<(), Error>;
    fn write_sector(&mut self, lba: u64, buf: &[u8]) -> Result<(), Error>;
    fn sync(&mut self) -> Result<(), Error>;
    fn list_partitions(&mut self) -> Result<Vec<Option<Partition>>, Error>;
    fn update_partition(&mut self, index: usize, partition: Partition) -> Result<(), Error>;
    fn is_range_free(&mut self, start_lba: u64, end_lba: u64) -> Result<bool, Error>;
}
```

`list_partitions` returns one entry per GPT slot, in order. Empty slots are `None`. Indices are zero-based.

A `Partition` has a type GUID, a starting LBA, a length in sectors, and a 72-byte UTF-16LE label:

```rust
use recoverable_move::traits::Partition;

let partition = Partition::new(
    2048,           // start LBA
    4096,           // length in sectors
    &[0; 16],       // type GUID
    &[0; 72],       // label (UTF-16LE)
);
assert_eq!(partition.end(), 6144); // exclusive: start + len
```

`label_string()` decodes the label to a `String`.

### GptDisk

`GptDisk` implements `Disk` using the `gptman` crate.

```rust
use recoverable_move::gptman_interface::GptDisk;
use recoverable_move::traits::Disk;

let mut disk = GptDisk::open("disk.img")?;
let partitions = disk.list_partitions()?;
```

`GptDisk::open` fails if the file has no valid GPT.

### Record

A `Record` holds the parameters and progress of a move.

```rust
use recoverable_move::record::Record;

let record = Record::new(
    sector_size,    // u32, at least 256
    partition,      // the Partition being moved
    displacement,   // i64, sectors to move by
    chunk_size,     // u64
    subchunk_size,  // u64
)?;
```

`Record::new` checks the values and returns an error if they are inconsistent.

Other methods:

- `encode()` serializes the record into a sector-sized buffer.
- `Record::decode(&buffer)` validates and reconstructs a record.
- `verify()` checks that the fields agree with each other.
- `chunks_total()` returns the number of chunks.
- `partition_after()` returns the partition's extent once the move completes.

The getters `partition()`, `displacement()`, `chunk_size()`, `subchunk_size()`, `records_lba()`, and `sector_size()` return the stored values.

### Moving and recovering

The main operations are in `mover`:

```rust
use recoverable_move::mover::{continue_, recover_record};
```

Start a move:

```rust
continue_(
    &mut disk,
    partition_index,   // zero-based
    record,
    optional_file_writer,
)?;
```

Recover an interrupted move, then continue it:

```rust
let (partition_index, record) = recover_record(
    &mut disk,
    optional_mirror_record,   // Option<Record>
)?;

continue_(
    &mut disk,
    partition_index,
    record,
    optional_file_writer,
)?;
```

`continue_` runs until the partition is resized, and saves the record after each step. If you pass a `FileWriter`, each saved record is also written to that file.

The helpers `which_chunk`, `chunk_to_lba`, `checkpoints`, and `write_record` are also public. They are internal steps and may change between versions.

### FileWriter

`FileWriter` stores encoded recovery records in a file. The file is created if it does not exist and is not truncated when opened.

```rust
use recoverable_move::traits::FileWriter;

let mut file = FileWriter::new("metadata.bin")?;
let mut buffer = vec![0u8; disk.sector_size()];
file.read(&mut buffer)?;
```

`FileWriter::read` fills the buffer from the start of the file. Writing is done by the mover through the file you pass to `continue_`.

## Testing

Run the full test suite, including the documentation examples:

```bash
cargo test
```

The crash-recovery tests are in `tests/crash.rs`. They run against an in-memory mock disk that simulates interrupted and torn writes:

```bash
cargo test --test crash
```

They check that:

- Clean moves preserve data in both directions.
- Every operation can be recovered after an interruption, moving forward and backward.
- A backward move uses the other record placement when the preferred side is blocked.
- Any sector write can be torn without losing the ability to recover.
- A disk without a recovery record has nothing to recover.
- A marker partition without a valid record is rejected.
- Records with out-of-range chunk sizes or displacement are rejected.

## Dependencies

- [gptman](https://crates.io/crates/gptman): GPT partition-table handling.
- [crc](https://crates.io/crates/crc): CRC checksums.
- [uuid](https://crates.io/crates/uuid): UUID handling.

## License

GNU General Public License v2.0 or, at your option, any later version.

See [LICENSE](LICENSE) for details.

Copyright (C) 2026 mahdoosh1
