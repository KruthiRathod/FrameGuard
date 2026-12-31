# FrameGuard v0.1.0

FrameGuard is a standalone, read-only file integrity auditor. It records a checksum baseline of a user-selected directory and later compares the exact file and directory tree against that trusted baseline. It reports changed, missing, new, unchanged and unverified entries. It never repairs, deletes, moves, modifies or overwrites source media.

Unlike FrameSafe (safe transfers), FrameProof (media stream integrity), or FrameVault (versioned backups), this is a long-term inventory audit of a directory's actual byte content and structure. It is not a background watcher.

## Run

Python 3.10+ on Windows, macOS or Linux. No third-party runtime dependencies.

```sh
python -m frameguard --version
python -m frameguard baseline "/media/source" "/reports/day01.json"
python -m frameguard audit "/reports/day01.json"
python -m frameguard compare "/media/source" "/reports/day01.json"
python -m frameguard compare "/media/source" "/reports/day01.json" --json "/reports/audit02.json" --csv "/reports/audit02.csv"
```

Windows example:

```powershell
py -m frameguard baseline "E:\DCIM" "D:\Reports\day01.json"
py -m frameguard compare "E:\DCIM" "D:\Reports\day01.json" --csv "D:\Reports\audit02.csv"
```

The output and trusted baseline paths must be outside the audited directory. Existing output files are never replaced. Output parent directories must already exist. JSON is printed to stdout even when an optional report is saved. Optional CSV outputs protect formula-like filename cells with a leading apostrophe; JSON is the canonical unsanitized path record.

Exit codes:

- 0: baseline created, baseline structurally valid, or complete comparison with no differences.
- 2: complete comparison found differences.
- 3: audit incomplete (e.g., unreadable or unstable files, unsupported links). The baseline is **not published** if creation is incomplete. Incomplete comparison reports identify uncertifiable entries and errors.
- 1: invalid input or other fatal errors; 130: interrupted.

A changed SHA-256 hash indicates different bytes or size. FrameGuard does not decide whether a change was intentional, malicious or accidental, and cannot infer whether a file was already corrupted when the baseline was created.

## Safety / scope

- Hashes all regular files, not only media, checks source identity/metadata before and after each full read, then checks the tree inventory again. Refuses symlinks, junctions/reparse points, special files, unsafe or incompatible path names and case/Unicode-colliding entries. Unreadable subtrees are explicitly reported as unverified rather than falsely called missing.
- Baseline publication is no-clobber using a temporary file and hard-link when supported, with exclusive-write fallback on filesystems without hard links. Abrupt interruption of fallback writes may leave an invalid partial output; it is refused on later reads, rather than silently repaired. No source writes occur. Each optional report is independently written; successful JSON remains if subsequent CSV creation fails.
- Use on an idle, trusted filesystem and keep the original baseline securely in another location. Baseline structural validation is not a digital signature, authenticated proof, or atomic filesystem snapshot. FrameGuard cannot defend against an attacker who rewrites content and baseline together, and cannot prove a simultaneously changing tree remained stable between observations. Full reads are required at every audit. It checks bytes and directory paths, not permissions, ownership, xattrs, alternate streams, or encoding validity.
- CLI initial release; no GUI/installer yet. Linux local tests performed. Hosted Windows/Linux CI configured, but actual Windows/macOS and physical-memory-card validation are not yet certified.

## Tests

```sh
python -m unittest discover -s tests -v
```

Tests use synthetic files and include the actual CLI entry point, checksum mismatches even when size and mtime are unchanged, directory tree changes, partial errors, malformed baselines, and no-clobber outputs. Install locally with `python -m pip install .` if setuptools is available.

Copyright retained by the project owner. No redistribution license is granted by repository visibility.
