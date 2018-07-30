## Upstream Release Procedure
### Merge Changes from Older Devel Branches
Make sure to merge everything from 2.0-devel to 2.1-devel, and so on up through the devel branch you're going to cut a release from.

#### Short Version
```bash
$ git fetch

$ git checkout 2.1-devel
$ git reset --hard origin/2.1-devel
$ git merge --no-ff origin/2.0-devel && git push

$ git checkout 2.2-devel
$ git reset --hard origin/2.2-devel
$ git merge --no-ff 2.1-devel && git push

$ git checkout 3.0-devel
$ git reset --hard origin/3.0-devel
$ git merge --no-ff 2.2-devel && git push

$ git checkout 3.1-devel
$ git reset --hard origin/3.1-devel
$ git merge --no-ff 3.0-devel && git push

$ git checkout master
$ git reset --hard origin/master
$ git merge --no-ff 3.1-devel && git push
```

NOTE: It's best to merge from the remote tracking branch to avoid merging the wrong version of the branch, eg: `git merge --no-ff origin/3.0-devel`. We don't do that in the above example after the first merge because having done the hard reset in the previous step assures that each local branch matches its remote tracking branch.

NOTE: Make sure to do non-fast-forward merges so they are explicit by passing the `--no-ff` option to `git-merge` (as in the examples above).

### Merge Devel Branch onto the Corresponding Release Branch
Once all of the branches have been merged up, update the release branch you plan to make a new release on and merge the devel branch into it:

```bash
$ git checkout 3.1-release
$ git reset --hard origin/3.1-release
$ git merge --no-ff origin/3.1-devel
```

### Update the Release Notes
Scan through the changes in the new release and add any that seem relevant to `release_notes.rst` using that file's existing structure from previous releases. You will commit the release notes changes along with the other release artifacts in the next step.

### Make the Release
To bump the version, update it in all of the necessary places, and generate the changelog for the rpm spec file, run `make bumpver`. Take a look at the changes using `git diff` to make sure it all looks correct. Then commit the new version using `git commit -a -m "New version: <version>"` (eg: `git commit -a -m "New version: 3.1.0"`).

Next, tag the new release with the command `make release`. This will prompt you for a GPG key passphrase in generating a signed tag, and will generate a tar archive containing the new release along with current translations. (NOTE: The upstream release on github does not contain the translations.)

Push the new release and tags to the upstream remote (`git push && git push --tags`).

## Fedora Build Procedure
### Set up dist-git
If necessary, install the fedpkg package (`dnf install fedpkg`).

If necessary, create a new directory for dist-git (`mkdir -p ~/src/fedora`).

Change to the dist-git directory (`cd ~/src/fedora`).

If necessary, clone the python-blivet repo (`fedpkg clone python-blivet`).

Change the the python-blivet clone directory (`cd python-blivet`).

If necessary, switch to the appropriate branch (`fedpkg switch-branch master`).

### Prepare for the Build
Copy the new archive and spec file to the dist-git clone:

``` $ cd ~/src/blivet
$ cp blivet-3.1.0.tar.gz python-blivet.spec ~/src/fedora/python-blivet/
```

Upload the new release archive to the lookaside: `fedpkg new-sources blivet-3.1.0.tar.gz`.

Generate a changelog: `fedpkg clog`.

Stop and check the `clog` file and the output of `git diff`. Does everything look right? If there are changes aside from the new archive version and associated new changelog entries, you may have to sort out the confusion before you proceed.

Commit the changes: `git commit -a -F clog`.

Now is a good time to do a test build: `fedpkg mock-build`.

Assuming the mock build was successful, push the changes: `git push`.

### Do the Build
`fedpkg build`

During certain periods of the release cycle you may also have to do an update: `fedpkg update`.