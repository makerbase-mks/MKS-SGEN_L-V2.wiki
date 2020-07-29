MKS TMC2208 and MKS TMC2225 are used in exactly the same way.The only difference between TMC2225 and TMC2208 is package.The package of TMC2225 is HTSSOP,and the package of TMC2208 is QFN, so TMC2225 have better heat dissipation performance.

# How to buy
- MKS TMC2225 on Aliexpress  [MKS TMC2225](https://www.aliexpress.com/item/4001149124672.html)

- MKS TMC2208 on Aliexpress  [MKS TMC2208](https://www.aliexpress.com/item/32888980385.html)

# Video Tutorials
- MKS TMC2225 and MKS TMC2208 used on MKS SGEN_L V2.0 is the same as MKS SGEN_L V1.0. It can be referred to [MKS TMC2208 V2.0 Use tutorial](https://www.youtube.com/watch?v=6RcrgmNvyeA)

# Dir/step mode set
- Setting method of jumper cap can be referred to Video Tutorials,Microstep setting recommend 16.

- Driver current regulation
  - Verf measures the voltage of Gnd and potentiometer middle
  - Please DO NOT connect the motors when measuring the voltage, or it's easy to burn the drive
  - Please connect the power supply when measuring voltage as well, do not connect only the USB power
  - I=Vref    Default I=1.25A


- Visual Studio Code can be freely downloaded, after you have edited Marlin and the necessary parameters,you can compile it and upload your new firmware to the printer.

- How to install Visual Studio Code and PlatformIO,edit and compile marlin,you can find from [marlinfw.org](https://marlinfw.org/docs/basics/install_platformio_vscode.html)

# Download Marlin
After install VScode, you should download the Marlin source code. There are three ways to get Marlin source code.

- You can download the version of MKS from here [MKS SGen_L-V2 Marlin 2.x.x](https://github.com/makerbase-mks/MKS-SGEN_L-V2/tree/master/Firmware),
We suggest you download it because configure(platformio.ini,configuration.h) is suitable for MKS SGEN_L V2.0 board.

- You can download official marlin from here [Marlin 2.x.x](https://marlinfw.org/meta/download/),
we usually download the firmware LATEST RELEASE, just below the word DOWNLOAD. There, click on the 2.0.x.zip link.

- In the future you can use MKS TOOL to download marlin from here [MKS TOOL](https://baizhongyun.cn/home/mkstoolview),
You can directly configure the firmware with the desired parameters from your browser and download it later.


# Configure and compile
- IF you download official marlin,you need change parameters suitable for MKS SGEN_L V2.0 board:
    - platformio.ini："default_envs = **LPC1769**"
    - configuration.h:"#define MOTHERBOARD **BOARD_MKS_SGEN_L_V2**"

- IF you download the version of MKS,the configure is ok,you don't need to change it.

- You can configure the firmware with the desired parameters, [Reference documents](https://marlinfw.org/docs/configuration/configuration.html),

# Update marlin firmware
- After compile marlin firmware,copy "**firmware.bin**" file to root directory of TF card [from: Marlin -> .pio - > build -> LPC1769]

- Reset or repower on update firmware