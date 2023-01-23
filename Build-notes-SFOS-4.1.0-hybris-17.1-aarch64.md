Note: Not booting yet!

The environment required for building is the following:

* `Ubuntu 20.04` or `Debian 11` (Higher versions may have issue with python2 package not being available)
* 16 GB of RAM for building android parts (12 GB may work if your distribution is running on bare metal hardware)

The commands written under [HOST] are supposed to be run on your system directly but commands under [SDK] are to be run under ubuntu chroot provided by Jolla. You do not have to set up the chroot yourself as the commands listed under the [HOST] will do it for you.

The following build instructions are for building aarch64 architecture.

[HOST]

$ `sudo apt update && sudo apt install python2 repo curl wget git -y && cd ~ && wget https://raw.githubusercontent.com/SailfishOS-MI-A2/env/aarch64/.hadk.env && wget https://github.com/SailfishOS-MI-A2/env/raw/aarch64/.mersdkubu.profile && wget https://github.com/SailfishOS-MI-A2/env/raw/aarch64/.mersdk.profile && export PLATFORM_SDK_ROOT=/srv/mer && curl -k -O https://releases.sailfishos.org/sdk/installers/latest/Jolla-latest-SailfishOS_Platform_SDK_Chroot-i486.tar.bz2 && sudo mkdir -p $PLATFORM_SDK_ROOT/sdks/sfossdk && sudo tar --numeric-owner -p -xjf Jolla-latest-SailfishOS_Platform_SDK_Chroot-i486.tar.bz2 -C $PLATFORM_SDK_ROOT/sdks/sfossdk && echo "export PLATFORM_SDK_ROOT=$PLATFORM_SDK_ROOT" >> ~/.bashrc && echo 'alias sfossdk=$PLATFORM_SDK_ROOT/sdks/sfossdk/mer-sdk-chroot' >> ~/.bashrc ; exec bash && echo 'PS1="PlatformSDK $PS1"' > ~/.mersdk.profile && echo '[ -d /etc/bash_completion.d ] && for i in /etc/bash_completion.d/*;do . $i;done'  >> ~/.mersdk.profile`

$ `sfossdk`

[SDK]

$ `sudo ssu domain sailfish && sudo zypper ref && sudo zypper in android-tools-hadk tar kmod && cat /etc/os-release && TARBALL=ubuntu-focal-20210531-android-rootfs.tar.bz2 && curl -O https://releases.sailfishos.org/ubu/$TARBALL && UBUNTU_CHROOT=$PLATFORM_SDK_ROOT/sdks/ubuntu && sudo mkdir -p $UBUNTU_CHROOT && sudo tar --numeric-owner -xjf $TARBALL -C $UBUNTU_CHROOT && sudo sed -i 's/jessie/bullseye/g' /usr/bin/ubu-chroot && exit`

[HOST]

$ `git config --global user.name "USERNAME" && git config --global user.email "USER@email.org" && mkdir ~/hadk && cd ~/hadk && repo init -u git://github.com/mer-hybris/android.git -b hybris-17.1 --depth=1 && mkdir ~/hadk/.repo/local_manifests/ && cd ~/hadk/.repo/local_manifests && wget https://github.com/SailfishOS-MI-A2/local_manifests/raw/hybris-17.1/jasmine_sprout.xml && cd ~/hadk && repo sync -j$( nproc --all ) --force-sync -c --no-clone-bundle --no-tags --optimized-fetch --prune --fetch-submodules && rm -rf ~/hadk/hybris/hybris-boot && cd ~/hadk/hybris/ && git clone https://github.com/SailfishOS-MI-A2/hybris-boot && cd ~/hadk/external && rm -rf libhybris && git clone --recurse-submodules https://github.com/mer-hybris/libhybris.git && cd ~/hadk && hybris-patches/apply-patches.sh --mb && git clone https://github.com/piggz/sailfish-fpd-community.git hybris/mw/sailfish-fpd-community && git clone https://github.com/erfanoabdi/fake_crypt.git external/fake_crypt && sfossdk`

[SDK]

$ `wget http://releases.sailfishos.org/sdk/targets/Sailfish_OS-4.1.0.24-Sailfish_SDK_Tooling-i486.tar.7z && wget http://releases.sailfishos.org/sdk/targets/Sailfish_OS-4.1.0.24-Sailfish_SDK_Target-aarch64.tar.7z && sdk-assistant create SailfishOS-4.1.0 Sailfish_OS-4.1.0.24-Sailfish_SDK_Tooling-i486.tar.7z && sdk-assistant create xiaomi-jasmine_sprout-aarch64 Sailfish_OS-4.1.0.24-Sailfish_SDK_Target-aarch64.tar.7z && ubu-chroot -r $PLATFORM_SDK_ROOT/sdks/ubuntu`

Edit `~/hadk/build/soong/ui/build/paths/config.go`

Under `var Configuration = map[string]PathConfig{` add the following entries

`"cpio":     Allowed,`

`"xmllint":  Allowed,`

[CHROOT]

If you get error regarding `sudo` you will need to add your username to `/etc/shadow`. While you are in SDK, find out your username using `whoami` and append it to end of the file. The resulting line should look something like this `shou:*:18779:0:99999:7:::`. You can install `nano` using zypper while in SDK to edit the file, `sudo zypper in nano`.


$ `git config --global user.name "USERNAME" && git config --global user.email "USER@email.org" && sudo apt update && sudo apt dist-upgrade -y && sudo apt install cpio ccache imagemagick -y && sudo chown -R $USER $ANDROID_ROOT && cd $ANDROID_ROOT && export TEMPORARY_DISABLE_PATH_RESTRICTIONS=true && export USE_CCACHE=1 && breakfast jasmine_sprout && make -j$(nproc --all) hybris-hal droidmedia hybris-boot hybris-recovery libbiometry_fp_api_32 fake_crypt && hybris/mw/sailfish-fpd-community/rpm/copy-hal.sh && exit`

[SDK]

$ `rpm/dhd/helpers/build_packages.sh --droid-hal && rpm/dhd/helpers/build_packages.sh --configs && rpm/dhd/helpers/build_packages.sh --mw=https://github.com/sailfishos/yamui && rpm/dhd/helpers/build_packages.sh --mw=https://github.com/SailfishOS-MI-A2/Switch-My-Slot-SailfishOS && rpm/dhd/helpers/build_packages.sh --mw=https://github.com/SailfishOS-MI-A2/ambience-holiday && rpm/dhd/helpers/build_packages.sh --mw && rpm/dhd/helpers/build_packages.sh --build=hybris/mw/sailfish-fpd-community --spec=rpm/droid-biometry-fp.spec --do-not-install && rpm/dhd/helpers/build_packages.sh --build=hybris/mw/sailfish-fpd-community --spec=rpm/droid-fake-crypt.spec --do-not-install && rpm/dhd/helpers/build_packages.sh --build=hybris/mw/sailfish-fpd-community && rpm/dhd/helpers/build_packages.sh --gg && sb2 -t $VENDOR-$DEVICE-$PORT_ARCH -R -msdk-install zypper in droid-config-$DEVICE -ofono-configs-mer && sb2 -t xiaomi-jasmine_sprout-aarch64 -m sdk-install -R chmod 755 /boot && rpm/dhd/helpers/build_packages.sh --version && rpm/dhd/helpers/build_packages.sh --mic && exit`


If you were successful in building and generating flashable zip files, you may now use TWRP to flash LineageOS 17.1 build first and then SFOS zip in the order. After rebooting from TWRP you can begin debugging the device with telnet and SSH.