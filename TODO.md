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
* add \_\_all\_\_ to all modules
* devicelibs library
* move iscsi, fcoe, zfcp into devicelibs
* refactor partitioning code to be more useful outside the context of OS installation

### Miscellaneous
* port to python 3