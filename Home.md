## Useful links

* https://docs.snapcraft.io/core/usage
* https://tutorials.ubuntu.com/tutorial/create-your-first-snap
* https://tutorials.ubuntu.com/tutorial/snap-a-python-application
* https://docs.snapcraft.io/build-snaps/python
* https://gist.github.com/popey/1d4782a3dd762924436ee4ccadca3448  Script to automate cleanup and build of snap 

## Base snaps, tutorials and other links

* https://snapcraft.io/blog/introduction-to-snapcraft
* https://snapcraft.io/docs/base-snaps
* https://kyrofa.com/posts/develop-your-snaps-faster & https://snapcraft.io/blog/development-tips-and-tricks-snap-try-and-snapcraft-pack
* https://snapcraft.io/docs/snap-try & https://snapcraft.io/docs/iterating-over-a-build
* https://snapcraft.io/blog/zero-to-snap-rev-up-your-packaging
* https://snapcraft.io/blog/zero-to-hero-snap-me-up-before-you-go
* https://documentation.ubuntu.com/lxd/en/stable-4.0/storage/#growing-a-loop-backed-zfs-pool

## Snapcraft 3.0

* https://snapcraft.io/docs/t/upgrading-snapcraft/11658
* https://snapcraft.io/docs/release-notes-snapcraft-3-0
* https://community.kde.org/Guidelines_and_HOWTOs/Snap

## Timeline 2.0.0

* https://medium.com/@abulka/getting-python-and-wxpython-apps-into-the-ubuntu-app-store-ccca7ae537a3

## wxPython

Switch from `python3-wxgtk4.0` stage-packages to `wxPython` python-package on core22 ref https://github.com/yt-dlg/yt-dlg/blob/264699bb425efd988523ebb8bbfb8f67d009f884/snapcraft.yaml#L45C9-L45C78

See https://github.com/Splawik/pytigon-tools/blob/90983479c0e05e0291b58366227d1fa3446f403d/pytigon-snap/snap/snapcraft.yaml#L92 for core24 example using `python3-wxgtk4.0`

## Multipass cleaning

```
snapcraft clean will clean the specific instance
multipass delete will delete vm instances in the background
manual deletion of content under /var/
```

Ref https://bugs.launchpad.net/snapcraft/+bug/1814274

`multipass purge` & `rm -rf ~/snap/multipass/` are also handy...