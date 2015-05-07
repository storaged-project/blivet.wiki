### Testing/Sanity
* improve unit test coverage
* high-level tests
* run tests as part of build

### New Functionality
* lvm raid segment types
* event handling ([Issue#11](https://github.com/rhinstaller/blivet/issues/11))
* resize of btrfs
* resize of LUKS ([Issue#56](https://github.com/rhinstaller/blivet/issues/56))
* cache devices (lvm, bcache) ([Issue#19](https://github.com/rhinstaller/blivet/issues/19))
* lvm thin pool metadata lvs ([Issue#18](https://github.com/rhinstaller/blivet/issues/18))
* ssd-aware automatic partitioning and devicefactory ([Issue#55](https://github.com/rhinstaller/blivet/issues/55))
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