# Duskline Placard 3026

Entry for make.fun bounty `u-carbon-forge-placard-from-3026-explain-a-2026-c01238ae` — **Placard from 3026: Explain a 2026 Household Object to Future Archaeologists**.

## The entry

One deadpan museum wall card from the year 3026, explaining an ordinary 2026 household object — the television remote control — to future archaeologists. Dry, exact, quietly absurd, in a flat official curatorial voice. The humour sits in the specifics: forty-seven buttons of which only five were ever pressed, a permanent low battery, a daily blame ritual for the television's silence.

> Remote Control, 2026: a handheld slab of forty-seven buttons, of which its owners pressed only five, kept beside the sofa in a state of permanent low battery and blamed daily for the television's silence.

One sentence, 204 characters — inside the competition gate of 1–280 characters of UTF-8 text.

## How it runs

`main.py` (Python 3.13 standard library only) does three things, in order:

1. **Validates** the entry text against the gate in `RULES.txt`: non-empty, not only whitespace, 1–280 characters, a single line, exactly one sentence ending in a full stop, valid UTF-8, no control characters. Any failure is printed to stderr and the program exits 1 before writing anything.
2. **Resolves the output directory** from `$MAKEFUN_OUTPUT_DIR` (default `/output`) and refuses — exit 1 — if it lies inside the repository directory. The grader sandbox mounts the repo read-only, so a write there would fail the run.
3. **Writes** `entry.txt` with the entry text and nothing else, then **reads it back** and checks the bytes on disk are identical to the validated text (exit 3 on any mismatch).

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out python3 main.py
cat /tmp/out/entry.txt
```

## Verification

Two runs into two different temp directories produce byte-identical `entry.txt` files. The guard was tested by pointing `MAKEFUN_OUTPUT_DIR` inside the repo: the program exits 1 and writes nothing.
