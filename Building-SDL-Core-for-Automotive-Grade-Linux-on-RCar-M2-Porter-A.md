This guide describes how to build and run the SDL Core project for the Automotive Grade Linux demo platform.


## Building AGL for Porter Board (Linux Machine or VM)

This section primarily taken from the [Getting Started with AGL](https://wiki.automotivelinux.org/start/building_for_the_renesas_r-car_m2) page on the AGL wiki.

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

Download the [Renesas Graphics Drivers](https://www.renesas.com/en-eu/software/D3017410.html) and [other Linux Drivers](https://www.renesas.com/en-eu/media/secret/solutions/automotive/rcar-demoboard/R-Car_Series_Evaluation_Software_Package_of_Linux_Drivers-20151228.zip) for the Porter board

* Place the zip archives in your ~/Downloads directory (no need to unzip the package, it is done automatically by the setup script). 
* Which version of the drivers you need will vary based on the version of AGL that you are building, running the AGL setup script will give you an error message indicating what packages are necessary if they aren't present.

Set up your environment for building AGL
```bash
source meta-agl/scripts/aglsetup.sh -m porter agl-devel agl-demo
```

Build the AGL demo platform
```bash
bitbake agl-demo-platform
```
**NOTE:** This takes up a very significant amount of space on your machine (somewhere between 60-100GB depending on configurations), and will take several hours to complete 

For more details on building and running AGL on your machine (including instructions on how to install it on the Renesas Porter board), read [the meta-agl README](https://git.automotivelinux.org/gerrit/gitweb?p=AGL/meta-agl.git;a=blob_plain;f=README.md;hb=HEAD)

## Cross-Compiling AGL

Set up the cross compilation by building the cross-compilation tools and running the generated "environment-setup" script
```bash
cd $AGL_DIR/build
bitbake meta-ide-support
cd tmp
source environment-setup-cortexa15hf-neon-agl-linux-gnueabi
```

Compile SDL using the provided toolchain for AGL
```bash
git clone https://github.com/smartdevicelink/sdl_hmi.git
mkdir $SDL_BUILD_DIR
cd $SDL_BUILD_DIR
cmake $SDL_SRC_DIR -DCMAKE_TOOLCHAIN_FILE=$SDL_SRC_DIR/rcar_m2_agl_linux.cmake
make install
```

Once the build is finished, a set of libraries and headers will be generated as part of building the logger, move these to the porter board using:
```bash
sudo scp -r $AGL_DIR/build/tmp/sysroots/porter/usr/local root@$PORTER_IP_ADDR:/usr/
```

Then, you can copy the build over to the board using
```bash
scp -r $SDL_BUILD_DIR/bin root@$PORTER_IP_ADDR:/home/root/smartdevicelink
```

You will need to modify the /etc/ld.so.conf on the Porter board in order for SDL Core to load the 3rd party libraries correctly.

On the board, run:

1. `echo /usr/local/lib/ >> /etc/ld.so.conf`
2. `ldconfig`

Set up bluetooth

* You may need to unblock bluetooth before you can use it (`rfkill unblock all`)
* Pair your device using bluetoothctl: https://wiki.gentoo.org/wiki/Bluetooth#BlueZ_5

Run SDL Core
```bash
cd /home/root/smartdevicelink
LD_LIBRARY_PATH=. ./smartDeviceLinkCore
```

## Setting up a test HMI

You can either run the Generic HMI directly on the board or use the SDL HMI by connecting to SDL Core over WiFi

### Generic HMI

It is possible to run the Generic HMI using the example browser provided with QTWebkit

* Clone the Generic HMI repo: `git clone https://github.com/smartdevicelink/generic_hmi.git /home/root/generic_hmi`
* Start the Generic HMI: `/usr/share/qt5/examples/webkitwidgets/browser/browser /home/root/generic_hmi/index.html`

### SDL Example HMI

QTWebKit-based browsers cannot run the SDL HMI on their own, which are currently the only browsers which work with AGL. As a result, in order to use it with the AGL Port of SDL Core, it must be run on another machine

* On the board, change the "ServerAddress" field in **smartDeviceLink.ini** from "127.0.0.1" to the IP address of the Porter Board
* Clone the SDL HMI Repo on the host device: `git clone https://github.com/smartdevicelink/sdl_hmi.git`
* Change the IP address in the "WEBSOCKET_URL" field in `$SDL_HMI_DIR/app/Flags.js` to the IP address of the Porter Board
* Start the HMI: `chromium-browser $SDL_HMI_DIR/index.html`