# autoresearch Deep Dive — karpathy/autoresearch

*Researched 2026-03-31 from local clone at c:\code\autoresearch*

---

## Overview

A single-GPU, overnight autonomous LLM research loop. An AI agent iteratively modifies `train.py` (a GPT training script), runs 5-minute training experiments, evaluates against a fixed metric, and commits improvements or rolls back failures. The human programs the *research org* via `program.md`, not the Python files.

---

## File Inventory

| File | Role | Mutable? |
|------|------|----------|
| `train.py` | GPT model, optimizer, training loop | **Agent-editable** |
| `prepare.py` | Constants, data prep, tokenizer, dataloader, evaluation | Read-only |
| `program.md` | Agent instructions ("the skill") | Human-editable |
| `pyproject.toml` | Dependencies | Fixed |

---

## Loop Mechanism (propose → evaluate → commit/rollback)

Defined verbatim in `program.md` under "The experiment loop":

```
LOOP FOREVER:
1. Look at the git state: current branch/commit
2. Tune train.py with an experimental idea
3. git commit
4. Run: uv run train.py > run.log 2>&1
5. Read results: grep "^val_bpb:\|^peak_vram_mb:" run.log
6. If grep empty → crashed; tail -n 50 run.log, attempt fix
7. Record in results.tsv
8. If val_bpb improved (lower) → keep (advance branch)
9. If val_bpb equal or worse → git reset back to start
```

Key design decisions:
- **Commit before running**: the mutation is always committed first, then evaluated. Rollback is `git reset` (not revert), so it leaves no trace in history.
- **Fixed 5-minute wall-clock budget** (300 seconds, set in `prepare.py:TIME_BUDGET`). Startup/compilation time is excluded from the budget.
- **Timeout**: if a run exceeds 10 minutes, kill it and treat as failure.
- **NEVER STOP**: the agent is explicitly instructed not to pause or ask the human. It loops until manually interrupted.

---

## What `prepare.py` Measures

### Score type: **single float** (`val_bpb`)

The evaluation function is `evaluate_bpb` (`prepare.py:344–365`):

```python
@torch.no_grad()
def evaluate_bpb(model, tokenizer, batch_size):
    """
    Bits per byte (BPB): vocab size-independent evaluation metric.
    """
    token_bytes = get_token_bytes(device="cuda")
    val_loader = make_dataloader(tokenizer, batch_size, MAX_SEQ_LEN, "val")
    steps = EVAL_TOKENS // (batch_size * MAX_SEQ_LEN)
    total_nats = 0.0
    total_bytes = 0
    for _ in range(steps):
        x, y, _ = next(val_loader)
        loss_flat = model(x, y, reduction='none').view(-1)
        y_flat = y.view(-1)
        nbytes = token_bytes[y_flat]
        mask = nbytes > 0          # exclude special tokens
        total_nats += (loss_flat * mask).sum().item()
        total_bytes += nbytes.sum().item()
    return total_nats / (math.log(2) * total_bytes)
```

- **Input**: model, tokenizer, batch_size
- **Output**: a single `float` — bits per byte (lower is better)
- **Formula**: `sum(cross_entropy_nats * mask) / (log(2) * sum(token_bytes))`
- **Why BPB over perplexity**: vocab-size-independent, so architectural changes (e.g. changing vocab size) are fairly compared
- **Validation set**: always `shard_06542.parquet` (pinned, never used for training)
- **Eval budget**: `EVAL_TOKENS = 40 * 524288 ≈ 20M tokens`

The `train.py` script calls `evaluate_bpb` at the end of training and prints:
```
val_bpb:          0.997900
training_seconds: 300.1
total_seconds:    325.9
peak_vram_mb:     45060.2
mfu_percent:      39.80
total_tokens_M:   499.6
num_steps:        953
num_params_M:     50.3
depth:            8
```

---

## `program.md` Structure

The file is a Markdown document serving as a "skill" / system prompt for the agent. Sections:

1. **Setup** — pre-flight checklist:
   - Agree on a run tag → create branch `autoresearch/<tag>`
   - Read `README.md`, `prepare.py`, `train.py` for full context
   - Verify `~/.cache/autoresearch/` has data shards + tokenizer
   - Initialize `results.tsv` with header row
   - Confirm with human, then go

2. **Experimentation** — rules:
   - CAN modify `train.py` (architecture, optimizer, hyperparams, batch size — everything)
   - CANNOT modify `prepare.py`, install packages, or change the eval harness
   - Goal: lowest `val_bpb`
   - VRAM is a soft constraint (some increase OK)
   - **Simplicity criterion**: explicitly stated — a small improvement with ugly complexity is not worth it; removing code and getting equal/better results is a win

3. **Output format** — expected stdout format, grep command to extract metric

4. **Logging results** — `results.tsv` schema (tab-separated to avoid issues with commas in descriptions):
   ```
   commit  val_bpb  memory_gb  status  description
   ```
   - `status` is one of: `keep`, `discard`, `crash`
   - `results.tsv` is intentionally left untracked by git

5. **The experiment loop** — verbatim LOOP FOREVER procedure (see above)

---

## Git Workflow

| Action | Command | When |
|--------|---------|------|
| Start run | `git checkout -b autoresearch/<tag>` | Once at setup |
| Commit mutation | `git commit` | Before every eval run |
| Keep improvement | (do nothing — branch advances) | val_bpb improved |
| Rollback failure | `git reset` (back to start of that experiment) | val_bpb equal or worse |
| Emergency rewind | `git reset` further back | Very sparingly |

The branch is `autoresearch/<tag>` (e.g. `autoresearch/mar5`). Multi-GPU runs can use `autoresearch/mar5-gpu0`, `autoresearch/mar5-gpu1` etc. The `results.tsv` file is explicitly kept untracked so rollbacks don't erase the log.

---

## User-Controllable Config

### In `prepare.py` (constants, marked "do not modify" for agents but humans can fork):
- `MAX_SEQ_LEN = 2048` — context length
- `TIME_BUDGET = 300` — training time in seconds
- `EVAL_TOKENS = 40 * 524288` — validation token count
- `VOCAB_SIZE = 8192` — BPE vocab size

### In `program.md` (what humans actually edit):
- The entire instructions file — add more agents, change research focus, add domain knowledge
- Run tag naming convention
- What files to read for context

### In `train.py` (what the agent edits):
- `DEPTH` — primary model complexity knob (default 8, controls width/heads as functions of depth)
- `TOTAL_BATCH_SIZE`, `DEVICE_BATCH_SIZE`
- `WINDOW_PATTERN` — attention pattern (e.g. "SSSL" for banded/local attention)
- Everything else: LR, optimizer params, architecture choices

### CLI args to `prepare.py`:
- `--num-shards N` — number of training shards to download (default 10, -1 = all 6542)
- `--download-workers N` — parallel download workers (default 8)

---

## Secondary Details

- **Dataset**: `karpathy/climbmix-400b-shuffle` on HuggingFace, stored as Parquet shards
- **Tokenizer**: BPE trained with `rustbpe`, saved as tiktoken pickle; 8192 vocab
- **Dataloader**: BOS-aligned, best-fit packing, 100% utilization (no padding), pinned memory + async GPU copy
- **One GPU, one file**: explicitly single-GPU, no distributed training; the scope limitation is by design to keep diffs reviewable
- **~12 experiments/hour**, ~100 overnight (5-minute time budget + overhead)
