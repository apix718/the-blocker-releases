# The Blocker: releases

Signed program files for The Blocker, a Windows site blocker. This repository holds no source code.

An installed copy checks the latest release here once a week. It accepts an update only if
`manifest.json` is signed with the release key built into the program, every file matches the
signed manifest, and the version is newer than the installed one. The update then waits 24 hours
of PC on-time before it installs itself.
