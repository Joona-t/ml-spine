# VAL-CREDENTIALS-001: Common local credential files stay untracked

Surface: cli.
Needs: repository `.gitignore` and candidate diff.
Behavior: `.env`, `.env.*` except a sanitized `.env.example`, private-key extensions, and local Trackio data are ignored without hiding project source or documentation; tracked content contains no recognized credential/private-key marker.
Evidence: `git check-ignore -v` matrix using filenames only, tracked-file inventory, and a content-aware secret-marker scan that reports only matching filenames and counts; no secret value is created or printed.
Fail: A sensitive synthetic filename is unignored, `.env.example` is ignored, a source/documentation file is hidden by a broad rule, or validation handles a live-looking secret value.
Scope: Filename hygiene only; not a substitute for secret scanning history or revocation.
