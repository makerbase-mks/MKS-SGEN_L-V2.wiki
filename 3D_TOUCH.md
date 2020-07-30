# How to buy
- 3D Touch on Aliexpress  [3D Touch](https://www.aliexpress.com/item/32890485972.html)

# Video Tutorials
- If display is LCD12864. It can be referred to [LCD12864 3dtouch](https://www.youtube.com/watch?v=r2A0b7XQEaI)

- If display is MKS TFT35. It can be referred to [MKS TFT35 3dtouch](https://www.youtube.com/watch?v=CB1x841_WYo)

# Measure probe to nozzle offset
- Refer to video tutorials for measurement method

- The position of the probe in the coordinate system with the nozzle as the origin

- Z value shall be accurate, and can be adjustment by z-offset

# Connect motherboard
- 3D Touch work with z-axis endstop:

- 3D Touch replace z-axis endstop:

# Firmware set
- 3D Touch work with z-axis endstop:

- 3D Touch replace z-axis endstop:


# Notice
- TMC2208 and TMC2225 default direction opposite to A4988/DRV8825, if you change from A4988 to TMC2225 ,maybe need edit fireware
    - Configuration.h:#define INVERT_X_DIR  false-->true   or true-->false