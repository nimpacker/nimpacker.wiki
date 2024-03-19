inspect remote package.  

`apt-file package_name`

make deb package boilerplate

`dh_make --native`


Lintian is a Debian package checker. It can be used to check binary and source packages for compliance with the Debian policy and for other common packaging errors.

`lintian -i your-package-name.deb`

inspect local package  

`dpkg -c initium_1.0_amd64.deb`

find dll dependecies

`objdump -p src/initium | grep NEEDED`

find dll dependecies

`ldd src/initium`