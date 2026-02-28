# Disabled Lua Globals

For security reasons, certain Lua globals are disabled in KME's scripting environment. Attempting to call any of these will result in an error.

---

## Load Methods

The following functions for dynamically loading and executing code are disabled:

- `load`
- `loadsafe`
- `loadfile`
- `loadfilesafe`
- `dofile`
- `require`

---

## OS Package

The `os` package is partially disabled. The following methods are available:

- `os.clock`
- `os.difftime`
- `os.date`
- `os.time`

All other `os` methods are disabled.

---

## IO and File Packages

The `io` and `file` packages are disabled entirely. Scripts do not have access to the file system.