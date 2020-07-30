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
- 1.Enable BLTOUCH for 3D Touch
    -  Configuration.h： #define BLTOUCH

- 2.Enable  AUTO_BED_LEVELING_BILINEAR
    -  Configuration.h： #define AUTO_BED_LEVELING_BILINEAR

- 3.Enable SERVOS
    -  Configuration.h： #define NUM_SERVOS 1 

- 4.Set pin port for servos
    -  针对 sgen_l v2.0说明配置值

- 5.Enable  EEPROM_SETTINGS for store parameters 
    -  Configuration.h：  #define EEPROM_SETTINGS  

- 6.Set endstop inverting type for 3D touch
    -  Configuration.h： #define Z_MIN_PROBE_ENDSTOP_INVERTING false

- 7.Set pin port of 3D touch connection
    -  Configuration.h：#define Z_MIN_PROBE_PIN 32 ；分别针对sgen_l说明配置值

- 8.Set probe to nozzle offset to measurement before
    -  Configuration.h：#define NOZZLE_TO_PROBE_OFFSET { 10, 10, 0 } //Measure probe to nozzle offset

- 9.Set distance between probe and the edge of the hotbed to prevent the probe from exceeding the hotbed
    -  Configuration.h：#define MIN_PROBE_EDGE 10

- 10.Setting leveling range
    -  Configuration.h：PROBE_SELECTED && !IS_KINEMATIC

- 11.Set the number of grid points 3*3 
    -  Configuration.h：#define GRID_MAX_POINTS_X 3

# Notice
- TMC2208 and TMC2225 default direction opposite to A4988/DRV8825, if you change from A4988 to TMC2225 ,maybe need edit fireware
    - Configuration.h:#define INVERT_X_DIR  false-->true   or true-->false