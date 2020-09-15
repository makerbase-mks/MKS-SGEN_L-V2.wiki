# How to buy
  - [MKS TS35 on Aliexpress](https://www.aliexpress.com/store/group/Robin-Series/1047297_515236210.html)

# Motherboard connect
  - MKS TS35 connect to MKS SGEN_L V1 or V2 by EXP1/EXP2 interface.

# Marlin firmware setting
  - Use MKS SGEN_L V2 path [MKS TS35 for MKS SGEN_L V2 V1 marlin](https://github.com/makerbase-mks/MKS-SGEN_L-V2/blob/master/Firmware/Marlin-bugfix-2.0.x-MKS%20TS35%2BSGEN_L%20V2/Marlin-bugfix-2.0.x.rar), you only setting UI type:

    - Use Color Marlin UI
      - Configuration.h ：enable #define TFT_480x320_SPI
      - Configuration.h ：enable #define TOUCH_SCREEN
   
  - Compile marlin firmware and **.pio->build->LPC1769** copy firmware.bin to TF card and insert motherboard update it

# TEST
  - You can touch it and operating, display like this
![MKS_SGEN_L_V2_TS35_2](https://github.com/makerbase-mks/MKS-SGEN_L-V2/blob/master/Hardware/Image/MKS_SGEN_L_V2_TS35_2.JPG)