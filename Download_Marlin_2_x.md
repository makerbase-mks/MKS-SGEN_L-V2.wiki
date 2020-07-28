# Download Marlin
After install VScode, you should download the Marlin source code. There are three ways to get Marlin source code.

- You can download the version of MKS from here [MKS SGen_L-V2 Marlin 2.x.x](https://github.com/makerbase-mks/MKS-SGEN_L-V2/tree/master/Firmware),
We suggest you download it because Registration documents(platformio.ini,configuration.h) is suitable for MKS SGEN_L V2.0 board.

- You can download official marlin from here [Marlin 2.x.x](https://marlinfw.org/meta/download/),
we usually download the firmware LATEST RELEASE, just below the word DOWNLOAD. There, click on the 2.0.x.zip link.

- In the future you can use MKS TOOL to download from here [MKS TOOL](https://baizhongyun.cn/home/mkstoolview),
You can directly configure the firmware with the desired parameters from your browser and download it later.



    - platformio.ini："default_envs = **mks_robin_e3**"
    - configuration.h:"#define MOTHERBOARD **BOARD_MKS_ROBIN_E3**"

Please note, however, that new updates and revisions are released regularly. So it is possible that when you read this article there is a higher version and its name is different. In that case it would not be a major problem, download the latest version and that’s it.

Another option is to download the version of the manufacturer Bigtreetech, although I do not know the configuration that will be established and of course it will not adapt to the mechanics of your machine. Firmwares are available on Github at next link.