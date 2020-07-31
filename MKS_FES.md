# How to buy
- MKS FES on Aliexpress  [MKS FES](https://www.aliexpress.com/item/32853300525.html)

# Video Tutorials
- If display is LCD12864. It can be referred to [LCD12864 FES](https://www.youtube.com/watch?v=6Hk5Zk_G968)

- If display is MKS TFT35. It can be referred to [MKS TFT35 FES](https://www.youtube.com/watch?v=LYCn9KCoLLA)

# Working process
    The material detection module MKS FES uses the level transition detection method. When with material in, the detection level signal should be high, and when no material, the material port level signal goes low. When the system detects a determined transition from high to low level, it will regard it as the material exhausted, then the board executes the pause command operation, and after the replacement of the material, it will continue to print.

# Wiring:
- Used with MKS TFT35:Connect to “PB1” on MKS TFT display;

- Used with LCD12864:Connect to "Z+ endstop" on MKS SGEN_L V2.0 Board:
![sgenlfes](https://github.com/makerbase-mks/MKS-SGEN_L-V2/blob/master/Hardware/Image/sgenlfes.jpg)

# MKS SGEN_L Firmware setting
- 文字说明设置方法

# How to use
- Work with MKS TFT35
  - Parameter setting
    -  文字说明设置方法
  - Usage method
    -  文字说明配合MKS TFT35使用方法

- Work with LCD12864
  - Usage method
    -  文字说明配合LCD12864使用方法