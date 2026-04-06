The I2C card lets you connect your framework device to the I2C interface as either a client, or as a host device. The card runs at 5V logic level, so be careful for devices with 3.3V logic. The card uses the MCP2221A USB to I2C/UART interface chip, and the pinout for each is printed on the circuit silkscreen.

**Required parts:** <br />
1x I2C Card PCB (Make sure to get it manufactured at 0.8mm thickness) <br />
1x MCP2221A SOIP Chip
1x Molex 105444 USB C Connector <br />
1x 1206 5.1k Resistor <br />
1x 1206 0.47uF Capacitor <br />
1x 1206 0.22uF Capacitor <br />
1x 1206 10uF Capacitor<br />
1-2x Right angle 2.54mm connectors (Male or Female) <br />
1x 1206 Fuse (up to 3A) <br />
1x Top and Bottom case for card.

**Optional Parts** <br />
1x Omron_A6H-4101 SMD Switch <br />
1x LTC4412xS6 <br />
1x DMC2053UVT <br />
1x 1206 470k Resistor

**Assembly Instructions** <br />
1: Solder USB C Port to the pads labeled USB1, Use a fine tip soldering iron and a magnifying glass or microscope to inspect for bridging between contacts. Bridges may cause unwanted behavior or damage. <br />
![USB1](https://github.com/user-attachments/assets/637a9b03-9d38-4173-b8bd-7540b02e9c7d)<br /><br />

2: Line up the dot on the MCP2221A Package with the dot on the U1 Silkscreen, solder down a corner and then the rest of the pins. Kapton tape can be useful with this step. Inspect legs for bridges, as this can cause issues later on. <br />
![MCP2221A](https://github.com/user-attachments/assets/dd4c78bd-9349-47cd-beb2-958a755c1881) <br /><br />

3: Solder the 0.47uF Capacitor to the C1 pads<br />
![C1](https://github.com/user-attachments/assets/97a3c2cc-a593-4948-bb03-3e90b10a291a) <br /><br />

4: Solder the 0.22uF Capacitor to the C2 pads<br />
![C2](https://github.com/user-attachments/assets/818d13b2-d1af-4d21-84e6-7c4d0c230860) <br /><br />

5: Solder the 10uF Capacitor to the C3 pads <br />
![C3](https://github.com/user-attachments/assets/b88c2f52-5241-4aa6-8d81-500898b6a754) <br /><br />

6: Solder the fuse to the F1 pads <br />
![F1](https://github.com/user-attachments/assets/740b6df5-0b64-4550-aba1-0186c91b3522) <br /><br />


**Optional feature assembly instructions** <br />
1: Solder the Omron switch to the SW1 pads <br />
![SW1](https://github.com/user-attachments/assets/700cb51e-3f4b-4143-b004-7218c6d5fff8) <br /><br />
OR<br />
1: Bridge switch override pads on backside of board <br />

2: Solder the LTC4412xS6 chip to the U2 pads. Align the dot on the chip with the triangle on the board <br />
![U2](https://github.com/user-attachments/assets/df2511d5-910e-412b-ab30-3864dd282bac) <br /><br />

3: Solder the DMC2053UVT chip to the Q1 pads. Align the dot on the chip with the triangle on the board <br />
![Q1](https://github.com/user-attachments/assets/1339b255-9c48-4043-a541-361d896de697) <br /><br />

4: Solder the 470K Resistor to the R2 pads. <br />
![R2](https://github.com/user-attachments/assets/e00dc280-b574-483d-8b50-6be5268a543e) <br /><br />

OR<br />
2: Bridge OVP Bypass pads on backside of board <br />

Inspect board for unwanted solder bridges. <br />
Place board into 3d printed shell and use screws to secure lid.<br />

**Usage:** <br />
Install MCP2221A drivers to your machine if not installed already.<br />
Select either I2C or UART on the switch if you installed it. If not the card will always be I2C.<br />
Connect peripherals in accordance with the pinout on the card itself.<br />
Run script that can interface with the MCP2221A chip on the card (Usually python with EasyMCP2221 library)<br />


