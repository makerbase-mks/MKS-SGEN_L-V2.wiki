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

# Wiring:

![wiring](https://github.com/makerbase-mks/MKS-SGEN_L-V2/blob/master/Hardware/Image/ups12864.jpg)

# MKS SGEN_L Firmware setting
- Configuration_adv.h：Enable POWER_LOSS_RECOVERY and set UPS parameter
```
  /**
   * Continue after Power-Loss (Creality3D)
   *
   * Store the current state to the SD Card at the start of each layer
   * during SD printing. If the recovery file is found at boot time, present
   * an option on the LCD screen to continue the print from the last-known
   * point in the file.
   */
  #define POWER_LOSS_RECOVERY
  #if ENABLED(POWER_LOSS_RECOVERY)
    **#define PLR_ENABLED_DEFAULT        true**   // Power Loss Recovery enabled by default. (Set with 'M413 Sn' & M500)
    **#define BACKUP_POWER_SUPPLY**               // Backup power / UPS to move the steppers on power loss
    **#define POWER_LOSS_ZRAISE          20**     // (mm) Z axis raise on resume (on power loss with UPS), If use MKS TFT35, need set it to 0mm
    **#define POWER_LOSS_PIN             P2_00**  // Pin to detect power loss. Set to -1 to disable default pin on boards without module.
    **#define POWER_LOSS_STATE           HIGH**   // State of pin indicating power loss
    //#define POWER_LOSS_PULL                 // Set pullup / pulldown as appropriate
    //#define POWER_LOSS_PURGE_LEN     20     // (mm) Length of filament to purge on resume
    //#define POWER_LOSS_RETRACT_LEN   10     // (mm) Length of filament to retract on fail. Requires backup power.

    // Without a POWER_LOSS_PIN the following option helps reduce wear on the SD card,
    // especially with "vase mode" printing. Set too high and vases cannot be continued.
    #define POWER_LOSS_MIN_Z_CHANGE    0.05   // (mm) Minimum Z change before saving power-loss data
  #endif
```

# How to use
- Work with MKS TFT35
  - Parameter setting and Usage method
    -  Settings -> Config -> Advance -> power off dection module select **UPS**    

- Work with LCD12864
  - Usage method
    -  The external power is cut off directly, the Z axis is improved
    -  Power on again, LCD screen choose to resume printing