Follow https://sailfishos.org/content/uploads/2020/06/SailfishOS-HardwareAdaptationDevelopmentKit-3.3.0.0.pdf with the following changes

4.3.2  Entering Ubuntu Chroot

After running:

ubu-chroot -r $PLATFORM_SDK_ROOT/sdks/ubuntu

You need to install imagemagick and ccache. You may want to install nano and wget as well.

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

wget https://github.com/SailfishOS-MI-A2/local_manifests/raw/master/jasmine_sprout.xml ~/hadk/.repo/local_manifests

then sync using

repo sync -j$( nproc --all ) --force-sync -c --no-clone-bundle --no-tags --optimized-fetch --prune --fetch-submodules

5.3  Configure Mountpoint Information

Visit: https://github.com/SailfishOS-MI-A2/hybris-boot/blob/master/fixup-mountpoints

and copy from line 1287 to 1359 and add it to ~/hadk/hybris/hybris-boot/fixup-mountpoints.sh if jasmine_sprout mountpoints are not added

5.4  Building Relevant Bits of your Android base

Before doing anything, run the following commands:

cd $ANDROID_ROOT/external

rm -rf libhybris

git clone --recurse-submodules https://github.com/mer-hybris/libhybris.git

cd $ANDROID_ROOT

hybris-patches/apply-patches.sh --mb

cd hybris/droid-configs/sparse/usr/libexec/droid-hybris/system/etc/init

rm rm disabled_services.rc

wget https://github.com/sailfishos-oneplus5/droid-config-cheeseburger/raw/hybris-16.0/sparse/usr/libexec/droid-hybris/system/etc/init/disabled_services.rc

rm hwservicemanager.rc

wget https://github.com/sailfishos-oneplus5/droid-config-cheeseburger/raw/hybris-16.0/sparse/usr/libexec/droid-hybris/system/etc/init/hwservicemanager.rc

rm vndservicemanager.rc

wget https://github.com/sailfishos-oneplus5/droid-config-cheeseburger/raw/hybris-16.0/sparse/usr/libexec/droid-hybris/system/etc/init/vndservicemanager.rc

and rebuild config packages using rpm/dhd/helpers/build_packages.sh -c     ???????

nano vendor/xiaomi/wayne/Android.bp

and remove module type "android_app_import"

cd system/update_engine/

wget https://raw.githubusercontent.com/sailfish-oneplus6/android_system_update_engine/a0a496d401bd4553e4d6d44f4df924f722bd670e/dbus-constants.h

Remove "kind" parameter from frameworks/av/services/camera/libcameraservice/CameraService.cpp

void CameraService::loadSoundLocked(sound_kind kind) {

5.5  Common Pitfalls:

sdk-assistant create SailfishOS-3.3.0 http://releases.sailfishos.org/sdk/targets/Sailfish_OS-latest-Sailfish_SDK_Tooling-i486.tar.7z

sdk-assistant create xiaomi-jasmine_sprout-armv7hl http://releases.sailfishos.org/sdk/targets/Sailfish_OS-latest-Sailfish_SDK_Target-armv7hl.tar.7z

DO NOT USE THIS:

sdk-manage target install xiaomi-jasmine_sprout-armv7hl http://releases.sailfishos.org/sdk/targets/Sailfish_OS-latest-Sailfish_SDK_Target-armv7hl.tar.7z --tooling SailfishOS-3.3.0 --tooling-url http://releases.sailfishos.org/sdk/targets/Sailfish_OS-latest-Sailfish_SDK_Tooling-i486.tar.7z

If you do so, for some reason, "sb2 -t $VENDOR-$DEVICE-$PORT_ARCH gcc main.c -o test" does not work

If running rpm/dhd/helpers/build_packages.sh --mw returns error, follow this:

rpm/dhd/helpers/build_packages.sh --mw=https://git.sailfishos.org/mer-core/nfcd.git

Then try running rpm/dhd/helpers/build_packages.sh --mw (I don't know if it is required to run this command again after building with nfcd, but doing it anyway)

Running rpm/dhd/helpers/build_packages.sh --version returns error, so run this

sb2 -t $VENDOR-$DEVICE-$PORT_ARCH -R -msdk-install zypper in droid-config-$DEVICE -ofono-configs-mer

8.4  Building the Image with MIC

In case there is an error about missing modprobe, run this

zypper in kmod

If there is an error about missing dummy_netd:

repo problem: nothing provides dummy_netd needed by pattern:jolla-hw-adaptation-jasmine_sprout-1-202007012102.noarch

git clone https://github.com/mer-hybris/dummy_netd    to /hybris/mw/    also add these changes to make it compile https://github.com/mer-hybris/dummy_netd/pull/1/commits/0d9157fa918d441974c6aaf2d0de1fc2bfeb8177

rpm/dhd/helpers/build_packages.sh --mw=dummy_netd

If there is an error about missing RELEASE variable in ~/.hadk.env , add these to the file

export RELEASE=3.3.0.16

export EXTRA_NAME=--my1

repo problem: pulseaudio-modules-droid-glue missing

rpm/dhd/helpers/build_packages.sh --mw=pulseaudio-modules-droid-glue    ????