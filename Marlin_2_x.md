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
    - platformio.ini："default_envs = **mks_robin_e3**"
    - configuration.h:"#define MOTHERBOARD **BOARD_MKS_ROBIN_E3**"

- IF you download the version of MKS,the configure is ok,you don't need to change it.

- You can configure the firmware with the desired parameters, [Reference documents](https://marlinfw.org/docs/configuration/configuration.html),

# Update marlin firmware
- After compile marlin firmware,copy Robin_e3.bin file to root directory of TF card [from: Marlin -> .pio - > build -> mks_robin_e3(or mks_robin_e3d)]

- Reset or repower on update firmware
