Follow https://sailfishos.org/content/uploads/2020/06/SailfishOS-HardwareAdaptationDevelopmentKit-3.3.0.0.pdf with the following changes

4.3.2  Entering Ubuntu Chroot

After running:

ubu-chroot -r $PLATFORM_SDK_ROOT/sdks/ubuntu

The ubuntu chroot is outdated so if you try to refresh the repos you will get a gpg error. run:
`sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys A1715D88E1DF1F24` 
then:
`sudo apt update`

You need to install imagemagick and ccache. You may want to install nano and wget as well.
`sudo apt install imagemagick ccache nano wget`

5.1  Checking out Source of the Android base

After running:

sudo mkdir -p $ANDROID_ROOT

sudo chown -R $USER $ANDROID_ROOT

cd $ANDROID_ROOT

Following command will fail:

repo init -u git://github.com/mer-hybris/android.git -b hybris-16.0

instead of running it in same terminal, try running it in different terminal in ~/hadk/ path

repo init -u git://github.com/mer-hybris/android.git -b hybris-16.0 --depth=1

--depth=1 will save data

Next, we need to grab the manifest file which contains all the device-specific repos.


`mkdir $ANDROID_ROOT/.repo/local_manifests && wget https://github.com/SailfishOS-MI-A2/local_manifests/raw/master/jasmine_sprout.xml -O $ANDROID_ROOT/.repo/local_manifests/jasmine_sprout.xml`

then sync using

repo sync -j$( nproc --all ) --force-sync -c --no-clone-bundle --no-tags --optimized-fetch --prune --fetch-submodules

5.3  Configure Mountpoint Information

rm -rf ~/hadk/hybris/hybris-boot && cd ~/hadk/hybris/ && git clone https://github.com/SailfishOS-MI-A2/hybris-boot

5.4  Building Relevant Bits of your Android base

Before doing anything, run the following commands:

cd $ANDROID_ROOT/external

rm -rf libhybris

git clone --recurse-submodules https://github.com/mer-hybris/libhybris.git

cd $ANDROID_ROOT

hybris-patches/apply-patches.sh --mb

cd hybris/droid-configs/sparse/usr/libexec/droid-hybris/system/etc/init

```
for file in disabled_services.rc hwservicemanager.rc vndservicemanager.rc; do
    rm $file
    wget https://github.com/sailfishos-oneplus5/droid-config-cheeseburger/raw/hybris-16.0/sparse/usr/libexec/droid-hybris/system/etc/init/$file
done
```

nano vendor/xiaomi/wayne/Android.bp

and remove module type "android_app_import"

cd system/update_engine/

wget https://raw.githubusercontent.com/sailfish-oneplus6/android_system_update_engine/a0a496d401bd4553e4d6d44f4df924f722bd670e/dbus-constants.h

Remove "kind" parameter from frameworks/av/services/camera/libcameraservice/CameraService.cpp

void CameraService::loadSoundLocked(sound_kind kind) {

5.5  Common Pitfalls:

sdk-assistant create SailfishOS-3.3.0 http://releases.sailfishos.org/sdk/targets/Sailfish_OS-3.3.0.16-Sailfish_SDK_Tooling-i486.tar.7z

sdk-assistant create xiaomi-jasmine_sprout-armv7hl http://releases.sailfishos.org/sdk/targets/Sailfish_OS-3.3.0.16-Sailfish_SDK_Target-armv7hl.tar.7z

DO NOT USE THIS:

sdk-manage target install xiaomi-jasmine_sprout-armv7hl http://releases.sailfishos.org/sdk/targets/Sailfish_OS-latest-Sailfish_SDK_Target-armv7hl.tar.7z --tooling SailfishOS-3.3.0 --tooling-url http://releases.sailfishos.org/sdk/targets/Sailfish_OS-latest-Sailfish_SDK_Tooling-i486.tar.7z

If you do so, for some reason, "sb2 -t $VENDOR-$DEVICE-$PORT_ARCH gcc main.c -o test" does not work

If running rpm/dhd/helpers/build_packages.sh --mw returns error, follow this:

rpm/dhd/helpers/build_packages.sh --mw=https://git.sailfishos.org/mer-core/nfcd.git

Then try running rpm/dhd/helpers/build_packages.sh --mw (I don't know if it is required to run this command again after building with nfcd, but doing it anyway)

Running rpm/dhd/helpers/build_packages.sh --version returns error, so run this

sb2 -t $VENDOR-$DEVICE-$PORT_ARCH -R -msdk-install zypper in droid-config-$DEVICE -ofono-configs-mer

For fingerprint we need this

[HADK]

git clone https://github.com/piggz/sailfish-fpd-community.git hybris/mw/sailfish-fpd-community && source build/envsetup.sh && git clone https://github.com/erfanoabdi/fake_crypt.git external/fake_crypt && export USE_CCACHE=1 && breakfast $DEVICE && make libbiometry_fp_api_32 fake_crypt && hybris/mw/sailfish-fpd-community/rpm/copy-hal.sh

[SDK]

rpm/dhd/helpers/build_packages.sh --build=hybris/mw/sailfish-fpd-community --spec=rpm/droid-biometry-fp.spec --do-not-install && rpm/dhd/helpers/build_packages.sh --build=hybris/mw/sailfish-fpd-community --spec=rpm/droid-fake-crypt.spec --do-not-install && rpm/dhd/helpers/build_packages.sh --build=hybris/mw/sailfish-fpd-community

For missing libncicore (needed by nfcd)

rpm/dhd/helpers/build_packages.sh --mw=libncicore

For Slot Switcher App

rpm/dhd/helpers/build_packages.sh --mw=https://github.com/SailfishOS-MI-A2/Switch-My-Slot-SailfishOS

For ambience-holiday

rpm/dhd/helpers/build_packages.sh --mw=https://github.com/SailfishOS-MI-A2/ambience-holiday

If there is an error about conflicting bluetooth files, try this and when prompted, type "yes"

sb2 -t $VENDOR-$DEVICE-$PORT_ARCH -m sdk-install -R zypper  install droid-config-$DEVICE-bluez5

8.4  Building the Image with MIC

In case there is an error about missing modprobe, run this

zypper in kmod

If there is an error about missing dummy_netd:

repo problem: nothing provides dummy_netd needed by pattern:jolla-hw-adaptation-jasmine_sprout-1-202007012102.noarch

rpm/dhd/helpers/build_packages.sh --mw=https://github.com/mer-hybris/dummy_netd

If nfcd gives error about old libraries we can build old version

rpm/dhd/helpers/build_packages.sh --mw=https://github.com/SailfishOS-MI-A2/nfcd

If there is an error with  libnciplugin, old version can be installed

rpm/dhd/helpers/build_packages.sh --mw=https://github.com/SailfishOS-MI-A2/libnciplugin

Missing sailfish-connman-plugin-suspend can be installed with

rpm/dhd/helpers/build_packages.sh --mw=https://github.com/mer-hybris/sailfish-connman-plugin-suspend

libdbuslogserver-gio "MIGHT" be needed to be installed with zypper as well (or may not) (sudo zypper in libdbuslogserver-gio)

If there is an error about missing RELEASE variable in ~/.hadk.env , add these to the file

export RELEASE=3.3.0.16

export EXTRA_NAME=-shouko

If there is a weird error like this:

Installation of droid-hal-jasmine_sprout-kernel-0.0.6-202007212008.armv7hl failed:
Error: Subprocess failed. Error: RPM failed: error: unpacking of archive failed on file /boot/boot-initramfs.gz;5f17d8ad: cpio: open failed - File exists
error: droid-hal-jasmine_sprout-kernel-0.0.6-202007212008.armv7hl: install failed

Try this: sb2 -t xiaomi-jasmine_sprout-armv7hl -m sdk-install -R chmod 755 /boot

## Bugs:

- Bluetooth and Video recording are kind of broken

- Double tap to wake causes touch not to register after wakeup and reboot so it is disabled

- Some codecs don't work i.e. some telegram videos don't work at all (change made, yet to be tested)

- When phone starts screen is black/blank or just keeps showing default splash screen of device. Also screen stays awake unless you press power button to suspend the phone and wake up the phone again.

Others:

- SSH over USB cannot be enabled if we enable MTP over USB
- No bootanimation so that screen stays on boot splash during entire boot sequence? I am unsure if SFOS devices even have it.


Notes about bluetooth:

I speculate that building without the following commit:

https://github.com/SailfishOS-MI-A2/droid-config-jasmine_sprout/commit/2e36b29ce520afb7591e240028df97eb86c621d1

and doing the changes directly on device i.e. setting up a systemd service manually as stated in commit fixes bluetooth bug, this is probably an error related to sfos source itself.

You can try the below command to try fixing bluetooth on your device but your mileage may vary... 

curl -o droid-post-startup.service https://raw.githubusercontent.com/SailfishOS-MI-A2/droid-config-jasmine_sprout/2e36b29ce520afb7591e240028df97eb86c621d1/sparse/lib/systemd/system/droid-post-startup.service && curl -o droid-post-startup.service https://raw.githubusercontent.com/SailfishOS-MI-A2/droid-config-jasmine_sprout/2e36b29ce520afb7591e240028df97eb86c621d1/sparse/lib/systemd/system/graphical.target.wants/droid-post-startup.service && curl -o droid-post-startup.sh https://raw.githubusercontent.com/SailfishOS-MI-A2/droid-config-jasmine_sprout/2e36b29ce520afb7591e240028df97eb86c621d1/sparse/usr/bin/droid/droid-post-startup.sh && devel-su mv droid-post-startup.service /lib/systemd/system/ && devel-su droid-post-startup.service /lib/systemd/system/graphical.target.wants/ && devel-su mv droid-post-startup.sh /usr/bin/droid/ && chmod +x /usr/bin/droid/droid-post-startup.sh && devel-su systemctl enable bluetooth.service && reboot

Notes about buggy video recording:

I also speculate similar theory about video recording bug, if we don't pick the following commit while building:

https://github.com/SailfishOS-MI-A2/droid-config-jasmine_sprout/commit/bf34ae16f867c8e8c89e577dbcd503a7608e8bfe

and install one or both of these packages manually on device, it sometimes makes video recording possible.

devel-su zypper in audiosystem-passthrough-dummy-af

and then try entering 3 or 2 and enter