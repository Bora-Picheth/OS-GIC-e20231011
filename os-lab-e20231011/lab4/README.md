# Lab 4 — Redirection and Pipelines: individual report

Follow the [instruction](lab4-instruction.md). Copy this template into your own `lab4/README.md`. No script is required. Prediction/debrief/checkpoint answers stay in `oslab` records.

- Name / student ID: Bora Picheth / e20231011
- Linux account: gic-bora-picheth
- Personal status and other word: `status = ok`, `other = paid`

## Commands I Used

All actual pipeline and test commands used are recorded one per line in `evidence/commands.txt` as a plain-text log (not executed as a script).

| Stage | My command | Input received | Output produced |
|---|---|---|---|
| Select exact first field | `grep '^ok,' data/events.csv \| tee evidence/selected.txt` | All lines from `data/events.csv` | The 3 full CSV rows starting with `ok,` printed to stdout and saved to `evidence/selected.txt` |
| Extract field 2 | `grep '^ok,' data/events.csv \| cut -d, -f2 \| tee evidence/fields.txt` | The 3 matching `ok,` rows from `grep` | Only the second comma-delimited field (quantities) from each of the 3 matching rows, saved to `evidence/fields.txt` |
| Count selected records | `grep '^ok,' data/events.csv \| wc -l > evidence/normal.txt` | The 3 matching `ok,` rows from `grep` | Single integer `3` (total matching lines) saved to `evidence/normal.txt` |
| Save stdout and stderr separately | `cat data/missing.csv > evidence/stdout.txt 2> evidence/stderr.txt` | Attempted read of nonexistent `data/missing.csv` | Empty `evidence/stdout.txt`; error message `cat: data/missing.csv: No such file or directory` saved to `evidence/stderr.txt` |
| Save exit status immediately | `echo $? > evidence/status.txt` | Exit status of the immediately preceding `cat` command | Nonzero exit status (`1`) saved to `evidence/status.txt` |

## What My Tests Show

| Test | Expected | Observed | Mistake it would catch |
|---|---|---|---|
| Original records | 3 exact matches | `3` in `evidence/normal.txt` (matches `data/expected.txt` with no `diff` output) | Failing to filter out non-matching statuses or including the CSV header row |
| No match | 0 records | `0` as the first line of `evidence/edge.txt` | Counting the header row or counting non-matching rows (`paid,2`) as matches |
| One added match plus a look-alike | 4 records | `4` as the second line of `evidence/edge.txt` | Prefix matching (`ok-late,99` counted if the trailing comma is omitted), summing numeric values (`+7` instead of `+1` record), or overwriting the earlier `0` by using `>` instead of `>>` |
| Missing input | empty stdout, diagnostic on stderr, nonzero status | `evidence/stdout.txt` empty, `evidence/stderr.txt` contains `cat: data/missing.csv: No such file or directory`, `evidence/status.txt` contains `1` | Mistaking a missing-file error for a valid count of `0`, or failing to separate diagnostic messages (`stderr`) from data (`stdout`) |

## Explain the Commands

1. **Why does the comma in `grep '^WORD,'` matter?**
   The trailing comma forces an exact match on the entire first CSV field (`^ok,`). Without the comma, `grep '^ok'` would perform a prefix match and wrongly include look-alike values such as `ok-late,99`.
2. **Why does `wc -l` count records here, rather than add quantities?**
   `wc -l` counts newline characters (lines of text) passed to its standard input rather than parsing or summing numeric values inside the columns. Adding `ok,7` adds one line, so the line count increases by `1` rather than `7`.
3. **Where did you use `>>`, and what would `>` do instead?**
   `>>` was used on the second edge-case command (`grep '^ok,' data/changed.csv | wc -l >> evidence/edge.txt`) to append `4` below the existing `0`. Using `>` instead would truncate the file first and overwrite the `0` from the `no-match.csv` test.
4. **What does `tee` do that `>` alone does not?**
   `tee` splits standard output so the data is both written to the target file and passed forward to standard output (the terminal or next pipe stage), whereas `>` redirects standard output solely into the file and leaves standard output empty.
5. **Why must `echo $?` immediately follow the command being checked?**
   `$?` is overwritten by the exit code of every foreground command that runs. Running any intermediate command (such as `cat` or `ls`) before `echo $?` replaces the target command's status with the intermediate command's exit status (`0`).
6. **Why can `cat missing-file | wc -l` report pipeline status 0?**
   By default, a shell pipeline's exit status (`$?`) is the exit status of its final command (`wc -l`). Even though `cat` fails and prints a diagnostic to `stderr`, `wc -l` receives empty `stdout` (0 lines), prints `0`, and exits with status `0`.

## Limits and Evidence

These commands assume simple comma-separated text without quoted commas or embedded newlines. Saved results describe one run on the workspace CSV inputs (`data/events.csv`, `data/no-match.csv`, `data/changed.csv`, and `data/rocket.csv`).

All required files are included in the submission tree:
- `checkpoint.txt` (containing `2`, the exact `ok,` row count from `data/rocket.csv`)
- `evidence/commands.txt`, `evidence/selected.txt`, `evidence/fields.txt`, `evidence/normal.txt`, `evidence/edge.txt`, `evidence/stdout.txt`, `evidence/stderr.txt`, `evidence/status.txt`, and `evidence/checkpoint-selected.txt`
## Optional Work / AI Note

Record any Plus/Challenge observations and one suggestion you tested, if applicable.
