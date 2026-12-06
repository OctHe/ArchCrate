# Use the official Arch base image.
# base-devel already includes make, gcc, and other common build tools.
FROM archlinux:base-devel

# Update the package database and install archiso.
# archiso pulls in everything needed to build an ISO:
#    mkarchiso, pacstrap, xorriso, mtools, dosfstools,
#    squashfs-tools, e2fsprogs, libarchive, etc.
RUN pacman -Syu --noconfirm archiso
