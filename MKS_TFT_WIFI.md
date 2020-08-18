# Description
  - If you use MKS SGEN_L V2 + MKS TFT24/35/70 + MKS TFT WIFI, you can use MKS TFT WIFI on MKS TFT24/35/70, don’t need to use ESP3D firmware.
  - If you don't have MKS TFT24/35/70 and want to directly use MKS TFT WIFI on MKS SGEN_L V2, you have to use ESP3D firmware on MKS TFT WIFI.
  - The difference between  MKS TFT WIFI firmware and ESP3D firmware
  ```
                                MKS TFT WIFI firmware                          ESP3D firmware
  Control                       By MKS cloud                                      By Web
  Transfer gcode file           Support                                           Support
  Transfer speed                ≈120Kb                                            Slower than MKS TFT WIFI
  Applications                  Web file transfer + control                       Web control
  ```

# Tools and preparation
  - Download bin file tool [flash_download_tool](https://raw.githubusercontent.com/makerbase-mks/MKS-SGEN_L-V2/master/Tools/flash_download_tool_v3.8.5_1.zip) 
  - Vscode, build [ESP3D firmware source](https://github.com/luc-github/ESP3D), like build marlin. you can diretly download mks provide [ESP3D firmware bin file](https://raw.githubusercontent.com/makerbase-mks/MKS-SGEN_L-V2/master/Tools/ESP3D%20firmware.rar)
  - ESP3D Filesystem [index.html.gz](https://raw.githubusercontent.com/makerbase-mks/MKS-SGEN_L-V2/master/Tools/index.html.gz)
  - USB to serial port module, like CH340, PL2302 and so on.
  - Electric soldering iron and some Dupont wires

# ESP3D wifi firmware
  - MKS TFT WIFI download mode setting
    - WIFI's S1 short circuit
    - WIFI's TX connect to USB to serial port module's TX
    - WIFI's RX connect to USB to serial port module's RX
    - WIFI's GND connect to USB to serial port module's GND
    - WIFI's VCC connect to USB to serial port module's 5V (But we need disconnect)
  
  - Run flash_download_tool and setting
    - Run flash_download_tool -> Select **Developer Mode** -> Select **ESP8266 DownloadTool**
    - SPIDownload page settings

    ![SPIDownload_page_settings](https://github.com/makerbase-mks/MKS-SGEN_L-V2/blob/master/Hardware/Image/SPIDownload_page_settings.png)    

  - ERASE (Erase the original firmware)
    - Click ERASE button and reconnect WIFI's VCC to USB to serial port module's 5V
    - Execute download and prompt download is successful

  - START (Download ESP3D WIFI firmware)
    - Click START button and reconnect WIFI's VCC to USB to serial port module's 5V
    - Downloading, Download panel 1 display:  Display information
    - Execute download and prompt download is successful

  - Connect ESP3D wifi
    - Disconnect S1, restart the WIFI module, your phone or laptop can detect ESP3D WIFI
    - SSID : **ESP3D**      password : **12345678**   Default AP mode
    - Use ladtop connect to ESP3D wifi and Upload ESP3D Filesystem **index.html.gz**
    - Setting ESP3D to STA mode and connect to your network
  
  - Connect to motherboard
    - Use Dupont wires connect to SGEN_L V2, But the TX RX line needs to be cross-connected, we will fix SGEN_L Serial3 interface in the next version
    ```
    MKS TFT WIIF                   MKS SGEN_L V2
    VCC            connect to      5V
    GND            connect to      GND
    TXD            connect to      RX3
    RXD            connect to      TX3
    ```
    - SGNE_L motherbaod firmware settings
    ```
    // In Configuration.h file
    #define SERIAL_PORT -1
    #define SERIAL_PORT_2 3   // Use MKS SGEN_L V2 serial3
    #define REPRAP_DISCOUNT_FULL_GRAPHIC_SMART_CONTROLLER  // can view the IP address in LCD12864
    
    // C:\Users\Administrator\.platformio\packages\framework-arduino-lpc176x\cores\arduino  HardwareSerial.h file
    /**********The original**********/         Change like this              /**********The new**********/  
    } else if (UARTx == LPC_UART3) {                                         } else if (UARTx == LPC_UART3) {
      // Initialize UART2 pin connect                                          // Initialize UART3 pin connect
      PinCfg.Funcnum = 1;                                                      PinCfg.Funcnum = 3;
      PinCfg.OpenDrain = 0;                                                    PinCfg.OpenDrain = 0;
      PinCfg.Pinmode = 0;                                                      PinCfg.Pinmode = 0;
      PinCfg.Pinnum = 0;                                                       PinCfg.Pinnum = 28;
      PinCfg.Portnum = 0;                                                      PinCfg.Portnum = 4;
      PINSEL_ConfigPin(&PinCfg);                                               PINSEL_ConfigPin(&PinCfg);
      PinCfg.Pinnum = 1;                                                       PinCfg.Pinnum = 29;
      PINSEL_ConfigPin(&PinCfg);                                               PINSEL_ConfigPin(&PinCfg);
    }                                                                        }
    ```
  
  - Connect ESP3D IP
    - Control SGEN_L V2 motherboard by Web
    - Upload gcode file by Web (The actual test is slow, not recommended)
    