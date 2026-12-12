# Recoverable Move: Behavioral Specification

## Purpose and scope

Recoverable Move relocates one GPT partition to a different starting sector while preserving the partition's contents. The source and destination ranges may overlap. The move can be resumed after an interruption when valid progress information remains available.

This specification defines the move's inputs, safety conditions, algorithm, and state machines. It does not define a command-line interface, a programming interface, or the on-disk encoding of progress information.

## Model and preconditions

Sectors are numbered from zero. Ranges are half-open: `[a, b)` includes `a` and excludes `b`.

Let:

- `s` be the original starting sector,
- `n` be the partition length in sectors,
- `d` be the signed displacement,
- `S = [s, s+n)` be the source range, and
- `D = [s+d, s+d+n)` be the destination range.

A move is valid only when:

- `n` is positive, `d` is nonzero, and `|d| < n`;
- the destination start and end are within the addressable disk range;
- the part of `D` outside `S` is not occupied by another partition;
- space is available to temporarily cover the union of `S` and `D` and to retain progress information; and
- the selected chunk size is positive and no larger than `|d|`, and the selected subchunk size is positive and smaller than the chunk size.

If these conditions cannot be met, the move must not begin modifying the partition or its data.

The partition's length and identity (type and label) do not change as a result of a successful move. Only its starting sector changes. All sectors in the destination range after completion must contain the same ordered data that was in the source range before the move.

## Safety invariants

1. **Preserve source data until copied.** A source sector must not be overwritten before its contents have been safely copied to the corresponding destination sector.
2. **Make progress recoverable.** Before advancing to a new phase, persist enough validated progress to distinguish that phase from the preceding one.
3. **Mark only completed subchunks.** A destination checkpoint may indicate completion only after all preceding data in that subchunk is durable.
4. **Preserve the original partition description.** Temporary partition metadata must retain enough information to restore the original identity and final extent.
5. **Do not guess during recovery.** If progress information is missing, invalid, or inconsistent with the partition being recovered, recovery must fail rather than infer a continuation point.

These guarantees assume that sector reads, writes, and synchronization report failures and that completed synchronization makes prior writes durable. They do not cover arbitrary media failure or unrelated writes to the disk during a move.

## Move algorithm

### 1. Prepare

Validate the requested move and find a place for temporary progress information next to the expanded source/destination range. If no valid placement or destination space exists, stop before changing the partition.

### 2. Widen and arm recovery

Persist the original partition description and move progress. Then temporarily widen the partition to cover both `S` and `D`, together with the reserved progress-information area, and mark it as being moved. Synchronize the changes before processing data.

If interruption occurs before the temporary partition description is installed, the original partition and its data remain intact. Progress information may exist outside the partition's normal recovery scan area; in that case, the operation may need to be started again rather than resumed.

### 3. Select chunks

Divide the partition's data into consecutive chunks. The final chunk may be shorter than the others. To protect data when the ranges overlap:

- when `d > 0` (moving toward higher sectors), process chunks from the end of the partition toward the beginning;
- when `d < 0` (moving toward lower sectors), process chunks from the beginning toward the end.

Within each chunk, divide the data into consecutive subchunks. The last sector of each subchunk is a checkpoint; the final sector of a chunk is always a checkpoint, even if the last subchunk is shorter.

### 4. Initialize a chunk

Set each destination checkpoint to a known value that does not represent completion. Synchronize these writes, then persist the state that says this chunk is ready to copy.

### 5. Copy a chunk

Inspect destination checkpoints in increasing sector order. A checkpoint that contains the completion marker proves that the data through that checkpoint was copied before interruption; resume after it. At the first checkpoint without the marker, resume copying from there.

Copy source sectors to their corresponding destination sectors in order. Before writing a completion marker at a checkpoint, make all preceding copied data durable. Then write the marker. After the chunk's data has been copied, persist the state that says checkpoint finalization is required.

### 6. Finalize checkpoints

For each checkpoint in the chunk, copy its original source sector to the destination, replacing the temporary marker. Synchronize each replacement before proceeding. Once all checkpoint sectors have been restored, persist the state that says the chunk is complete.

### 7. Advance

Record the chunk as complete. If chunks remain, return to **Initialize a chunk** for the next chunk in the direction required by `d`. Otherwise, proceed to finalization.

### 8. Restore the final partition

Restore the partition to exactly `D` with its original identity, and synchronize the partition-table update. Then clear the temporary progress information and synchronize again.

The move is complete once the final partition description is durable. An interruption during later cleanup can leave stale progress information, but does not make the completed move incomplete.

## Move state machine

The current state and completed-chunk count are durable recovery progress. Transitions proceed as follows:

```text
Prepare
  └─ valid ─> Widen and arm recovery
                 └─ durable ─> Initialize chunk
                                  └─ checkpoints initialized ─> Copy chunk
                                                                   └─ copied ─> Finalize checkpoints
                                                                                  └─ restored ─> Advance
                                                                                                  ├─ chunks remain ─> Initialize chunk
                                                                                                  └─ none remain ─> Restore final partition
                                                                                                                       └─ durable ─> Complete
```

An interruption resumes from the last valid durable state. Retrying a state may repeat its work; each state must therefore be safe to repeat. Completion of a chunk is recorded only after its checkpoint sectors have been restored.

## Recovery state machine

Recovery is a separate decision process:

```text
Locate candidate in-progress partition
  ├─ no candidate ─> No recoverable move
  └─ candidate found ─> Read available progress information
                           ├─ absent or invalid ─> Refuse recovery
                           └─ valid and consistent ─> Resume move state machine
                                                        └─ final partition durable ─> Complete
```

The temporary partition description makes an in-progress move distinguishable from an ordinary partition. Recovery searches for progress information associated with that partition and accepts it only if it is valid and internally consistent. Redundant on-disk progress information is used; an optional external mirror can also supply progress for the same move.

Recovery resumes the recorded state rather than restarting at the beginning. In particular:

- In the chunk-initialization state, checkpoints are reset before copying begins.
- In the copy state, completed checkpoint markers determine where copying resumes.
- In the checkpoint-finalization state, any remaining markers are replaced from their original source sectors.
- In the advance state, the completed-chunk count selects the next chunk or finalization.
- In the final-partition state, the destination extent and original partition identity are restored.

If recovery information cannot be validated or associated with the candidate partition, the tool must not continue the move. If the final partition description is already durable, the move is complete even if cleanup has not finished.
