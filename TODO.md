### Testing/Sanity
* improve unit test coverage
* high-level tests
* run tests as part of build

### New Functionality
* improve tracking of active mounts
* lvm raid segment types
* event handling
* resize of btrfs
* resize of LUKS

### Organization
* handle missing external utilities cleanly
* add \_\_all\_\_ to all modules
* replace devicelibs with libblockdev
* move iscsi, fcoe, zfcp into devicelibs
* refactor partitioning code to be more useful outside the context of OS installation

### Miscellaneous
* port to python 3