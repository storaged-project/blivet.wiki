### Testing/Sanity
* improve unit test coverage
* high-level tests
* run tests as part of build

### New Functionality
* improve tracking of active mounts ([Issue#13](https://github.com/dwlehman/blivet/issues/13))
* lvm raid segment types
* event handling ([Issue#11](https://github.com/dwlehman/blivet/issues/11))
* resize of btrfs
* resize of LUKS

### Organization
* handle missing external utilities cleanly ([Issue#12](https://github.com/dwlehman/blivet/issues/12))
* add \_\_all\_\_ to all modules
* replace devicelibs with libblockdev
* move iscsi, fcoe, zfcp into devicelibs
* refactor partitioning code to be more useful outside the context of OS installation

### Miscellaneous
* port to python 3