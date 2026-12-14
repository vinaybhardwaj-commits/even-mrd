# even-mrd (archived)

**This repo was merged into [`vinaybhardwaj-commits/even-doc-classifier`](https://github.com/vinaybhardwaj-commits/even-doc-classifier) on 14 Dec 2026, with its full history.** Work there; this repo is read-only.

Where things went in even-doc-classifier:

| Was here | Now |
| --- | --- |
| `upload/`, `intake/`, `deploy/`, `mrd/`, `taxonomy/`, `docs/` | same paths |
| `common/` | `mrdcommon/` |
| `tests/` | `tests/mrd/` |
| `mrd/` frozen classifier copies (`build_lexicon`, `u_*`, `v3_*`) | dropped; `classifier/` is the only copy |

The live services (`mrd-upload`, `mrd-intake`, `classify-v2`, the Drive sweeper) redeploy from even-doc-classifier; see its README. The last commit here before the merge was 597609c.
