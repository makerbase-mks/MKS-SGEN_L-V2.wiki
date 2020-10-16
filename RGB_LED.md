# Motherboard connect
- RGB LED R connect to  P1_19; RGB LED G connect to  P1_20; RGB LED B connect to P1_21
- ![MKS_SGEN_L_V2_RGB](https://github.com/makerbase-mks/MKS-SGEN_L-V2/blob/master/Hardware/Image/MKS_SGEN_L_V2_RGB.png)

# Firmware setting
- In configuration.h file
  - Enable: #define RGB_LED

# TEST
- Send cammand: M150 R* U* B*, for example, M150 R255 U255 B255
