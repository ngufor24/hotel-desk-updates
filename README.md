# Hotel Desk updates

Installers and signed update files for Hotel Desk. No source code and no keys are kept here.

- `update.json`: the latest version, signed with the supplier's key. Hotel Desk refuses any file not signed with it.
- `vX.Y.Z/setup.partNN`: the installer, cut into parts of 22 MB (GitHub refuses files over 100 MB). Hotel Desk downloads and joins them, then checks the size and SHA-256 before installing.

To install by hand, join the parts in order (`copy /b setup.part00+setup.part01+... HotelDesk-Setup.exe`).
