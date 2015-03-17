### Testing/Sanity
* improve unit test coverage
* high-level tests
* run tests as part of build

### New Functionality
* improve tracking of active mounts ([Issue#13](https://github.com/rhinstaller/blivet/issues/13))
* lvm raid segment types
* event handling ([Issue#11](https://github.com/rhinstaller/blivet/issues/11))
* resize of btrfs
* resize of LUKS
* cache devices (lvm, bcache) ([Issue#19](https://github.com/rhinstaller/blivet/issues/19))
* lvm thin pool metadata lvs ([Issue#18](https://github.com/rhinstaller/blivet/issues/18))
* ssd-aware automatic partitioning and devicefactory
* d-bus API
* partitioned md (not fwraid)
* transient swap on luks (via crypttab's swap option)

### Organization
* handle missing external utilities cleanly ([Issue#12](https://github.com/rhinstaller/blivet/issues/12))
* add \_\_all\_\_ to all modules
* move iscsi, fcoe, zfcp into devicelibs
* refactor partitioning code to be more useful outside the context of OS installation

### Miscellaneous
* port to python 3

### dwlehman's wishlist
* rewrite partition allocation from scratch
* finer-grained action dependencies
* implement a coherent error handling and reporting strategy