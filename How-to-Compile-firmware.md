This page show the procedure how to compile the source code of ThirdRealithy LinuxBox Dev edition:


1、download the source code from github

`
git clone git@github.com:thirdreality/LinuxBox.git
`

Here is the similiar log:
`
Cloning into 'LinuxBox'...
remote: Enumerating objects: 84723, done.
remote: Total 84723 (delta 0), reused 0 (delta 0), pack-reused 84723 (from 1)
Receiving objects: 100% (84723/84723), 497.58 MiB | 1.13 MiB/s, done.
Resolving deltas: 100% (56121/56121), done.
Updating files: 100% (11012/11012), done.
`

2、quick way to compile the source code

`
cd LinuxBox; ./make_armbian_for_hubv3.sh
`

Here is part of the compile log:
`
** Board selected: [ trhubv3 ]
** Destination selected: [  ]
** HomeAssistant supported: [ no ]
cp: cannot stat '/root/github/LinuxBox/custom/*.deb': No such file or directory
[ o.k. ] This script will try to update
[ o.k. ] Create example config file using template [ config-default.conf ]
[ o.k. ] Using config file [ /root/github/LinuxBox/userpatches/config-hubv3-images.conf ]
[ o.k. ] Command line: setting BOARD to [ trhubv3 ]
[ o.k. ] Command line: setting BRANCH to [ current ]
[ o.k. ] Command line: setting RELEASE to [ bookworm ]
[ o.k. ] Command line: setting BUILD_MINIMAL to [ no ]
[ o.k. ] Command line: setting BUILD_DESKTOP to [ no ]
[ o.k. ] Command line: setting KERNEL_ONLY to [ no ]
[ o.k. ] Command line: setting KERNEL_CONFIGURE to [ no ]
[ o.k. ] Command line: setting COMPRESS_OUTPUTIMAGE to [ sha,gpg,img ]
[ o.k. ] Command line: setting INSTALL_HEADERS to [ no ]
[ o.k. ] Command line: setting WIREGUARD to [ no ]
[ o.k. ] Command line: setting DOWNLOAD_MIRROR to [ (empty) ]
[ o.k. ] Command line: setting BUILD_DOCKER to [ no ]
[ o.k. ] Extension manager [ processed 2 Extension Methods calls and 2 Extension Method implementations ]
[ o.k. ] Preparing [ host ]
[ o.k. ] Build host OS release [ bookworm ]
[ .... ] Installing build dependencies
[ o.k. ] Syncing clock [ host ]
[ o.k. ] Checking for external GCC compilers
[ .... ] downloading using http(s) network [ gcc-linaro-aarch64-none-elf-4.8-2013.11_linux.tar.xz ]

...
`

3、custom way to compile the source code

`
./compile.sh hubv3-images BOARD=${board} BRANCH=current RELEASE=bookworm \
        BUILD_MINIMAL=no BUILD_DESKTOP=no KERNEL_ONLY=no KERNEL_CONFIGURE=no \
        COMPRESS_OUTPUTIMAGE=sha,gpg,img INSTALL_HEADERS=no WIREGUARD=no
`

More usage please refer to [Armbian Document](https://docs.armbian.com/Developer-Guide_Overview/)

4、About the output image

`
LinuxBox/output/images/*.burn.image
`


