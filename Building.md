# Build the game

Use a full clone of the public repository and check out `main`.
Install LLVM-MOS SDK 23.4.0 and Python 3. The Christmas build also needs
NumPy and Pillow.

```sh
git clone -b main https://github.com/retrodores/x16-pinball-port.git
cd x16-pinball-port
python3 packaging/build_release.py regular --ram 512KB
python3 packaging/build_release.py regular --ram 2MB
python3 packaging/build_release.py christmas --ram 2MB
python3 packaging/build_release.py clone --ram 512KB
python3 packaging/build_release.py clone --ram 2MB
```

The output directory is `build/releases/` by default. Set `MOS_CC` to
the absolute path of `mos-cx16-clang` if LLVM-MOS is installed outside the
default path documented in the [release handoff](https://github.com/retrodores/x16-pinball-port/blob/main/docs/release-status/v1.0/HANDOFF.md).

The standard and exemplar builds use their approved engine source revision
from Git history. The Christmas build uses the Christmas source in the
checkout, including the score generator, synchronizes the lamps and packages
the exact runtime artwork. See the [release handoff](https://github.com/retrodores/x16-pinball-port/blob/main/docs/release-status/v1.0/HANDOFF.md)
for source revisions, validation and the frame-budget results.

The [exemplar runtime ZIPs](https://github.com/retrodores/x16-pinball-port/tree/main/releases/1.0/exemplar)
are kept in the repository’s release archive. The [1.0 GitHub release](https://github.com/retrodores/x16-pinball-port/releases/tag/v1.0)
provides the standard and Christmas 2D downloads.
