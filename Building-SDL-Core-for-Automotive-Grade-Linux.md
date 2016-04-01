This guide describes how to build and run the SDL Core project for the Automotive Grade Linux demo platform.


## Building AGL for QEMU x86_64 (Linux Machine or VM)

This section primarily taken from the [Getting Started with AGL](https://wiki.automotivelinux.org/agl-distro/source-code) page on the AGL wiki.

Install Dependencies (for Ubuntu. If you are using another linux platform see [this guide](http://iot.bzh/download/public/2016/sdk/AGL-Kickstart-on-Renesas-Porter-board.pdf))
```bash
sudo apt-get install gawk wget git-core diffstat unzip texinfo gcc-multilib build-essential chrpath socat libsdl1.2-dev xterm cpio curl
```

Begin by installing Repo, so that you can retrieve the source for the AGL project
```bash
mkdir ~/bin
export PATH=~/bin:$PATH
curl https://storage.googleapis.com/git-repo-downloads/repo > ~/bin/repo 
chmod a+x ~/bin/repo
```

Run the following commands to fetch the AGL source
```bash
repo init -u https://gerrit.automotivelinux.org/gerrit/AGL/AGL-repo
repo sync
```

Set up your environment for building AGL
```bash
source meta-agl/scripts/envsetup.sh qemux86-64 [build-dir]
```

Configure the kernel to include bluetooth drivers
* Run `bitbake linux-yocto -c menuconfig`
* Go into Network settings -> Bluetooth -> Drivers and activate each USB driver with the “Y” key

Build the AGL demo platform
```bash
bitbake agl-demo-platform
```
**NOTE:** This takes up a very significant amount of space on your machine (around 60GB), and will take several hours to complete 

For more details on building and running AGL on your machine (including instructions on how to install it on the Renesas Porter board), read [the meta-agl README](https://git.automotivelinux.org/gerrit/gitweb?p=AGL/meta-agl.git;a=blob_plain;f=README.md;hb=HEAD)


## Compiling SDL for AGL

SDL Core can either be cross-compiled on your host machine () or natively in the AGL emulator

### Cross-Compiling SDL [WIP]
Setting up the Cross-Compilation environment
```bash
cd $AGL_HOME/build/tmp
. environment-setup-poky-linux
```
Compile SDL using the provided toolchain
```bash
cd $SDL_BUILD_DIR
cmake -DCMAKE_TOOLCHAIN_FILE=$SDL_CORE_DIR/toolchain-yocto.cmake $SDL_CORE_DIR
make install
```

### Compiling directly in the emulator
Edit the local.conf to support native compilation
* EXTRA_IMAGE_FEATURES = “tools-sdk”
* IMAGE_INSTALL_append = “ cmake python-argparse”
* Add “ openssh-sftp-server” to the IMAGE_INSTALL_append if you want to modify the file system from the host device

Build the AGL demo platform
* Run `bitbake agl-demo-platform`
* The max_user_watches field of inotify might need to be expanded in order to complete the build (the default value is 8192)
    * sysctl -n -w fs.inotify.max_user_watches=16384 (Temporarily)
    * Add fs.inotify.max_user_watches = 16384 to /etc/sysctl.conf and run sudo sysctl -p (Permanently)

Resize the emulator disk
* Run `e2fsck -f agl-demo-platform-qemux86-64.ext4 && resize2fs agl-demo-platform-qemux86-64.ext4 4G`
* If your system has VT support, you can add the “kvm” option to the runqemu script in order to make the emulator significantly faster
     * To enable VT support in VMWare Fusion go to Settings/Processors & Memory/Advanced Options and check the “Enable hypervisor applications in this virtual machine” option

**Note:** for some reason it appears that the usb device must be added to the emulator without kvm before adding it to the emulator with kvm, otherwise it will glitch and not be able to add the device, not certain why...

Run the emulator
```bash
runqemu bzImage-qemux86-64.bin agl-demo-platform-qemux86-64.ext4 serial qemuparams="-m 2048"
```

Clone the SDL source (in a new terminal) 
```bash
cd $SDL_HOME
git clone https://github.com/smartdevicelink/sdl_core.git
```
Remove all instances of sudo from the SDL source (sudo is not included in the AGL demo platform and the user is already root)
```bash
find $SDL_CORE_DIR -type f -exec sed -i 's/sudo //g' {} \;
```

Copy the modified sdl_core to the emulator 
```bash
scp -r $SDL_CORE_DIR root@192.168.7.2:/home/root/sdl_core
```

Build sdl_core in the emulator
```bash
cmake ../sdl_core
make (This will take a LONG time if you don’t use kvm, I would leave it overnight)
make install
cp bin/mykey.pem src/appMain
cp bin/mycert.pem src/appMain
```
You may need to do this in order for the libraries to link correctly
```bash
echo /usr/local/lib >> /etc/ld.so.conf
ldconfig
```

Make sure that you are the owner of your bluetooth adapter and not root
* Run `lsusb` and find the Bus and Device number for the bluetooth adapter from the list
* Run `sudo chown <user> /dev/bus/usb/<Bus #>/<Device #>`

Setting up bluetooth
* Using the QEMU window, press control-alt-2 to activate the QEMU monitor
* Run `info usbhost` to determine your the ID of your bluetooth device
* Run `usb_add host:xxxx:xxxx`, where xxxx:xxxx is the ID of the bluetooth device

Back in the emulator terminal
* Run `hciconfig hci0 up` to power on the bluetooth adapter
* Some apps, like Spotify, search specifically for devices named “SYNC” 
    * To temporarily change the name of the device you can use `hciconfig hci0 name SYNC`
    * Or you can use `echo PRETTY_HOSTNAME=SYNC > /etc/machine-info` to permanently change it
* Pair the device using bluetoothctl: https://wiki.gentoo.org/wiki/Bluetooth#BlueZ_5

**NOTE:** I modified the runqemu-internal script: Line 620 “PATH=$OECORE_NATIVE_SYSROOT/usr/bin:$PATH” to “PATH=$PATH:$OECORE_NATIVE_SYSROOT/usr/bin”, so that it would default to the local version of QEMU, this allows the script to be used with host USB support, which is not included in the QEMU version generated/included by poky ([They’re working on it.](https://bugzilla.yoctoproject.org/show_bug.cgi?id=7459#c1))