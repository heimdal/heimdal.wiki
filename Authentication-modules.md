The problems with having different authentication mechanisms in place has been recognized by several vendors and several solutions have appeared to address it.
In most cases these solutions involve shared modules that are loaded at run-time.
Modules for some of these systems can be found in `lib/auth`.
Presently there are modules for [Digital’s SIA](../Digital-SIA), and [IRIX’](../IRIX) `login` and `xdm` (in `lib/auth/afskauthlib`).