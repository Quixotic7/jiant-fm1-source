# JIANT source (mirror of pinned commits, without history)

This repository keeps the source of two commits of [juanjiant-bit/JIANT](https://github.com/juanjiant-bit/JIANT),
custom firmware for the M-VAVE FM-1 by Juan Ignacio Antonucci (Juan Jiant), based on
[Felucca](https://github.com/hugelton/Felucca) by Leo Kuroshita (Hügelton Instruments). RemoteFM1's `.rfm1` builds
([Quixotic7/RemoteFM1FW](https://github.com/Quixotic7/RemoteFM1FW), glue in
[Quixotic7/FM1VST](https://github.com/Quixotic7/FM1VST)) are pinned to these commits. In the author's repository they
sit on working branches, not on tags or `main`, so their source is kept here in case those branches go away.

## What is here

Each tag is a single commit with no parents. Its tree is the author's commit's tree, unchanged: the git tree ID below
is the same in both repositories, so every file is byte for byte the author's. Only the history is left out (it is
mostly ~135 versions of the documentation's cheat-sheet images, about 340 MB).

| Tag | The author's commit | Tree ID | What it is |
|---|---|---|---|
| `jiant-fm-V10.9.07` | [`c1fb157`](https://github.com/juanjiant-bit/JIANT/commit/c1fb1571a3e45f51f63936446ad8ed27ab84171c) | `e119f597b27cf3a622583e7b3f0af77908408272` | JIANT FM V10.9.07: the commit the author's `web/STABLE` names (the public installer's build) |
| `jiant-ear-beta104` | [`ee52203`](https://github.com/juanjiant-bit/JIANT/commit/ee522039da8adbcb2b300c2e5cf5e19dfb1cb161) | `740f9ae0231630e04b1a26db6bc61deb72ee9cbb` | JIANT EAR beta104: the commit that built JIANT Studio's `felucca-EAR-beta104.fwsc` |

To check a tag against the author's commit: `git rev-parse <tag>^{tree}` here and `git rev-parse <commit>^{tree}` in
the author's repository print the same ID. The `main` branch holds only this file.

## Licence

JIANT is licensed under the GNU General Public License, version 3 only (`LICENSE` in each tagged tree). See
`LICENSING.md` and `LICENSES/` there for the third-party parts and for the assets that are not under the GPL. The
mirror does not change anyone's rights in any file. Ask the author about anything this repository does not state.

Report problems with JIANT itself to [its author](https://github.com/juanjiant-bit/JIANT/issues).
