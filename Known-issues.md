## Deb

`dpkg-deb: error: control directory has bad permissions 777 (must be >=0755 and <=0775)`  

solution:  

edit `/etc/wsl.conf`

```cfg
[automount]
 enabled = true
 root = /mnt/
 options = "metadata,umask=22,fmask=11"
 mountFsTab = false
```

## AppImage

1. dlopen(): error loading libfuse.so.2

> AppImages require FUSE to run.
> You might still be able to extract the contents of this AppImage
> if you run it with the --appimage-extract option.
> See https://github.com/AppImage/AppImageKit/wiki/FUSE
> for more information

2. fuse: failed to exec fusermount: No such file or directory

> Cannot mount AppImage, please check your FUSE setup.

3. ERROR: The host system is too new.

> Please run on a system with a glibc version no newer than what comes with the oldest
> currently supported mainstream distribution (Ubuntu Focal Fossa), which is glibc 2.31.
> This is so that the resulting bundle will work on most still-supported Linux distributions.
> For more information, please see
> https://github.com/probonopd/linuxdeployqt/issues/340