# How to buy
- MKS UPS on Aliexpress  [MKS UPS](https://www.aliexpress.com/item/4000910659196.html)

# Video Tutorials
- If display is LCD12864. It can be referred to [LCD12864 UPS](https://www.youtube.com/watch?v=kjijfYPJccI)

- If display is MKS TFT35. It can be referred to [MKS TFT35 UPS](https://www.youtube.com/watch?v=ZRHTnbK3fGM)

# Notice
- MKS UPS12V can only be used for DC12V power,MKS UPS24V can only be used for DC24V power.

# Working process
- When AC power supply is cut off, the MKS UPS detects it and send signal to motherboard;
- The power stored in the MKS UPS and PSU continues to supply power to the motherboard;
- Motherboard detects the power-off signal, stop printing, turn off hotbed and hotend, lift z axis;
- The power stored in MKS UPS is generally lift z axis 20mm-200mm;
- When power supply is restored, resume printing through LCD/TFT screen.

# Work with LCD12864
- Wiring:

![with 12864](https://github.com/makerbase-mks/MKS-SGEN_L-V2/blob/master/Hardware/Image/pwc12864.jpg)

- Firmware setting
    -   Configuration.h： #define POWER_LOSS_PIN 1(根据Sgen_L V2.0设置)
    -   Configuration.h： #define POWER_LOSS_ZRAISE  200 //rising height 200mm of Z axis after power off.

# Work with MKS TFT35
- Wiring:

![with tft35](https://github.com/makerbase-mks/MKS-SGEN_L-V2/blob/master/Hardware/Image/pwctft35.jpg)

- Parameter setting
    -  文字说明设置方法

