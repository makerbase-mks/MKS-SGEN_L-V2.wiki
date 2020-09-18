# How to buy
  - MKS TS35 on Aliexpress [MKS TS35](https://fr.aliexpress.com/item/1005001446396197.html)

# Motherboard connect
  - MKS TS35 connect to MKS SGEN_L V2 by EXP1/EXP2 interface.

# Marlin firmware setting
  - Use MKS SGEN_L V2 path [MKS TS35 for MKS SGEN_L marlin](https://github.com/makerbase-mks/MKS-SGEN_L-V2/blob/master/Firmware/Marlin-bugfix-2.0.x-MKS%20TS35%2BSGEN_L%20V2/Marlin-bugfix-2.0.x.rar)
  
  - Color Marlin UI  
    - You needn't change it. MKS has config is OK.Default is Color Marlin UI

  - 12864 Marlin UI
    - Configuration.h : disenable #define TFT_480x320_SPI and enable #define SPI_GRAPHICAL_TFT

  - Notice: **MKS SGEN_L V2 doesn't support MKS UI**

# TEST
  - Display like this
  ![MKS_SGEN_L_V2_TS35](https://github.com/makerbase-mks/MKS-SGEN_L-V2/blob/master/Hardware/Image/MKS_SGEN_L_V2_TS35.png)