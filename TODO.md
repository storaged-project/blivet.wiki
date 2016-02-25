### Testing/Sanity
* improve unit test coverage
* high-level tests
* run tests as part of build

### New Functionality
* resize of btrfs
* lvm thin pool metadata lvs ([Issue#18](https://github.com/rhinstaller/blivet/issues/18))
* ssd-aware automatic partitioning and devicefactory ([Issue#55](https://github.com/rhinstaller/blivet/issues/55))
* d-bus API
* transient swap on luks (via crypttab's swap option)

### Organization
* move iscsi, fcoe, zfcp into devicelibs
* refactor partitioning code to be more useful outside the context of OS installation

### Miscellaneous
* move docs to blivet website

### dwlehman's wishlist
* rewrite partition allocation from scratch
* finer-grained action dependencies
* implement a coherent error handling and reporting strategy