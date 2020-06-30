1. Check out the panel bootloader and application source codes from the repositories. Alternatively you can only download the [bootloader](https://github.com/reiserlab/Panel-G3-Software/blob/master/resources/panel_bl.hex), [panel.hex](https://github.com/reiserlab/Panel-G3-Software/blob/master/resources/panel.hex), and [panel.eep](https://github.com/reiserlab/Panel-G3-Software/blob/master/resources/panel.eep).  
2. Once the panel is in place, connect the programming device to the 6 pin header, labelled Panel ISP.
3. Open AVR Studio and start the AVR programming tool STK500/AVRISP from the tools menu.
4. Test the connection by selecting the Atmega168 device from the drop-down menu, and then try to read signature. If these match, move on, otherwise check the connections, restart, etc.
5. Press Erase Device to make sure no code in the flash memory
6. Program the fuses - this is done from the Fuses tab - these options should be set:
    - BOOTSZ choose Boot Flash size = 1024 words start address = $1C00
    - BOOTRST
    - EESAVE
    - BODLEVEL  choose  Brown-out detection at VCC = 4.3V
    - SUT_CKSEL  Ext. Full-swing Crystal; Start-up time PWRDWN/RESET: 16K CK/14 CK+
7. Program the bootloader.  Go to the program tab, and choose panel_bl.hex for flash. Program it.
8. Program the panel codes.
    1. make sure uncheck "Erase device before flash programming" because it will erase the bootlader if checked.
    2. select the panel.hex as input Hex File  for Flash and program it
    3. select the panel.eep as input Hex file for EEPROM  and program it
9. If this is all done correctly the LED should display 127 and the display should be bright with no flicker. If it appears dull or flickery - the clock was probably not set correctly. It is always a good idea to verify both the program and the fuses to make sure    these are set correctly.
10. Once a panel is programmed it needs to be addressed, this is done using the PControl software. 

A combined version, which include both the bootloader and panel code, can be download [here](https://github.com/reiserlab/Panel-G3-Software/blob/master/resources/panel_combined.hex). Hou can also build the combined hex file with this [directions](How-to-build-a-combined-hex-file-for-panels).
