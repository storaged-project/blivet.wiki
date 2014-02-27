### Testing/Sanity
* working pylint config
* improve unit test coverage
* high-level tests
* run tests as part of build

### New Functionality
* container member set management
* snapshot support
* lvm raid segment types
* event handling
* resize of btrfs
* resize of LUKS

### Organization
* devicelibs library
* move iscsi, fcoe, zfcp into devicelibs
* refactor partitioning code to be more useful outside the context of OS installation

### Miscellaneous
* slop handling for lvm
* port to python 3