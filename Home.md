# How to build on Debian and Ubuntu using these packaging bits:

## First time create the /var/cache/pbuilder/base.tgz
on debian:

    sudo pbuilder create --distribution ${DISTRO} --mirror ftp://ftp.us.debian.org/debian/ --debootstrapopts "--keyring=/usr/share/keyrings/debian-archive-keyring.gpg"

## Procedure

This isn't quite executable, but real close.

Where SERIES is something like 3.4, VERSION is something like 3.4.1, and RELEASE is something like 2 in a complete package filename like glusterfs-common_3.4.1-2_amd64.deb...
DISTRO is one of jessie,stretch, buster on Debian; trusty, xenial, zesty, artful, bionic on Ubuntu.


    SERIES=X.Y
    VERSION=${SERIES}.Z
    RELEASE=N
    DISTRO=$distro
    mkdir build packages glusterfs-${VERSION}-${RELEASE}
    cd ~/build
    wget http://download.gluster.org/pub/gluster/glusterfs/${SERIES}/${VERSION}/glusterfs-${VERSION}.tar.gz

    ln -s glusterfs-${VERSION}.tar.gz glusterfs_${VERSION}.orig.tar.gz
    tar xzf glusterfs-${VERSION}.tar.gz

    cd glusterfs-${VERSION}
    # cp -a ~/src/github/glusterfs-debian/debian .             # copy the debian folder 
    { vi debian/changelog -- or use dch }                       $ bump the version number, add changelog messages

    # will require gpg passphrase twice
    debuild -S -sa -k<pubkeysig>

    # go up from source tree to ~/build
    cd ..

    sudo pbuilder --build glusterfs_${VERSION}-${RELEASE}.dsc | tee > build.log
    cd ~/packages
    cp /var/cache/pbuilder/result/glusterfs*${VERSION}-${RELEASE}*.deb .

    # pubkey passphrase once for each package (i.e. four times)
    /usr/share/debdelta/dpkg-sig -v -k <pubkeysig> --sign builder glusterfs-*${VERSION}-${RELEASE}*.deb

    # /var/www/repos/apt/debian is where reprepro.tgz was created from/is extracted
    cd /var/www/repos/apt/debian/
    # (check ./conf/distributions for the correct SignWith: key)
    rm -rf pool/* dists/* db/*
    # pubkey passphrase several times.
    for i in ~/packages/glusterfs-*${VERSION}-${RELEASE}*.deb; do reprepro includedeb ${DISTRO} $i; done
    reprepro includedsc ${DISTRO} ~/build/glusterfs_${VERSION}-${RELEASE}.dsc
    tar czf ~/glusterfs-${VERSION}-${RELEASE}/buster-apt-${VERSION}.tgz pool/ dists/
    cd
    mv build packages glusterfs-${VERSION}-${RELEASE}

## References
https://wiki.debian.org/SettingUpSignedAptRepositoryWithReprepro
