The I2C card lets you connect your framework device to the I2C interface as either a client, or as a host device. The card runs at 5V logic level, so be careful for devices with 3.3V logic. The card uses the MCP2221A USB to I2C/UART interface chip, and the pinout for each is printed on the circuit silkscreen.

**Required parts:** <br />
1x5.1K 1206 SMD Resistor <br />
1x I2C Card PCB (Make sure to get it manufactured at 0.8mm thickness) <br />
1x MCP2221A SOIP Chip
1x Molex 105444 USB C Connector <br />
2x 0.22-0.47uF Capacitors (Either 2 1206 SMD or 1 1206/3216 Metric SMD and 1 THT capacitor) <br />
1-2x Right angle 2.54mm connectors (Male or Female) <br />
0-1x Omron_A6H-4101 SMD Switch <br />
1x 1206 Fuse (up to 3A) <br />

**Assembly Instructions** <br />
1: Solder USB C Port to the pads labeled USB1, Use a fine tip soldering iron and a magnifying glass or microscope to inspect for bridging between contacts. Bridges may cause unwanted behavior or damage. <br />
![USB1](https://github.com/user-attachments/assets/637a9b03-9d38-4173-b8bd-7540b02e9c7d)<br /><br />

2: Line up the dot on the MCP2221A Package with the dot on the U1 Silkscreen, solder down a corner and then the rest of the pins. Kapton tape can be useful with this step. Inspect legs for bridges, as this can cause issues later on. <br />
![MCP2221A](https://github.com/user-attachments/assets/dd4c78bd-9349-47cd-beb2-958a755c1881) <br /><br />

3: Solder a 0.22-0.47uF SMD capacitor to C1 and C2 <br />

4: If not using a switch, bridge the contacts on the back together to ensure I2C functionality. <br />
5: If using a switch, solder it down to the SW1 contacts on the board as indicated by the silkscreen. Make sure none of the pads are bridged. <br />
6: Solder fuse F1 to the board, otherwise there will be no power to your peripherals. <br />
7: Solder down your pins or sockets of choice. The board is designed to support right angle male and female 2.54mm pin pitch headers with the V1 Design. <br />
8: Test if there are shorts between power and ground before plugging in with a multimeter. <br />
9: You should have a fully functional card! <br />

**Usage Instructions** <br />
Ensure that the drivers are installed correctly, Windows and most Linux distros should have drivers either automatically fetched, or already installed when you plug in the device. <br />
Tools and software for the MCP2221A chip can be found [Here](https://www.microchip.com/en-us/product/mcp2221a#Tools%20And%20Software). <br />
The examples in the github repository utilise the EasyMCP2221 Library. The documentation for which can be found [Here](https://easymcp2221.readthedocs.io/en/latest/). <br />
