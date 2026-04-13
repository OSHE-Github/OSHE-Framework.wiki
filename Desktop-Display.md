# 16x2 Display Instructions

**Required Materials**: <br />
1x [16x2LCD](https://www.amazon.com/Freenove-Display-Compatible-Arduino-Raspberry/dp/B0B76Z83Y4?dib=eyJ2IjoiMSJ9.KbkFF5Phxvs3jUkctMNx9NiRlKWTTvKY2YfXoPZsxP92r7TmNl8SCsABmIx2fF5eXsGRlKN_-6ORcEuDRv-fK4dk6orqDdyuJFMOkl3Y_TENRiC3A2n7w-C9AsUZisXArOGxp-g_93HlWp6ldrvAe5L1q9tVMY4sYlMJPD-1uPfSdR7Q0oRvB4Y9Y_PXoAmtYPNuTcihfORXimlpvYdLKC6aR1H3xmx11jqimY5P3E8.1VepMRx_wXfDvDX1ExDrOaPt8W3sIK52_hEmr9-vsxE&dib_tag=se&keywords=i2C%2BLCD&mfadid=adm&qid=1764116841&sr=8-5&th=1) <br />
OR <br />
1x [SPI OLED](https://www.amazon.com/DWEII-Display-SSD1309-Interface-Electronic/dp/B0B2R6892R?crid=257Q4OB5GU6G9&dib=eyJ2IjoiMSJ9.dR_2A9xqv3NfGx64Erf5a-cwmmTyi_S60PE3nYGf_kTKB5xO0rwb8dGHsMmwDukgguW6Bt7feZnlIVcyJN8ZkWXzu2GUZzvQ7GfqBZ3PsMfPOjVgQDu-5343ot8f5MmhzgclMEd5NuRprI_m6XOvDkwzBvqhlj-h4kK9soIOWF-BA-R-9Gd-DwQiE7PZE_9pmtXUtJX7jszKxalCxmqnTR9raE61XX3gNl7ziMbEKkE.NqH3kUcX0M30gybo33Cug97I4PEFivn1uRCU2RkxFQQ&dib_tag=se&keywords=Arduino%2Bspi%2Boled&qid=1776084655&sprefix=a%2Caps%2C755&sr=8-10&th=1) <br />
All 3 components of the housing of your choice <br />
1x USB C Hub (USB 3.0 is ideal) <br />
1x USB Type E to Type C adapter <br />
1x USB to USB type E adapter <br />
1x Adafruit TinyUSB Compatible microcontroller
4x M3x12 screws (I will revise this when I get to the lab on monday) <br />
[Display zip file from our releases page](https://github.com/OSHE-Github/OSHE-Framework/releases)

**Assembly instructions**
1: Desolder the 4 pin connector from the LCD and solder wires to the holes. These will need to be routed through the case to the interior. Be careful of bridging. <br />
2: Place the LCD in the middle portion of the display case, and route the cables through the hole in the bottom, as well as the hole in the 3x2 tile. <br />
3: Place the top part of the case on top of the LCD portion of the case. Post-process 3d prints as needed to make them fit snugly. Every printer is different. <br />
4: Connect your USB hub of choice to your USB-E to USB-C Connector, and secure it to the inside of the case. Make sure you can still plug in the connector to the motherboard. <br />
5: Add the USB-C to USB-E adapter to your hub and plug the cable you unplugged into it. This will ensure that you don't lose an expansion port. Use a USB3 port for full speed. <br />
6: Plug your I2C interface or Micro controller into any open port on the hub. <br />
7: Plug your wires from the LCD into the correct pins for I2C on your board or I2C interface. This WILL differ between boards, so do your research on which pins are the default! <br />
8: Assembly should be complete. Running the display depends on if you are running the I2C direct or Micro controller COM based implementation. <br />

**Running the program (I2C Direct)** <br />
If you are using an I2C card or other MCP2221A based interface, use this <br />
1: Go to CMD in admin, or the terminal and run "pip install -r requirements.txt" in the directory the scripts are unzipped to. <br />
(if on linux, you WILL need to create a python virtual environment.) <br />
2: Once the packages are installed, on Windows, run "python displayI2C.py" or on Linux, run "bash runI2C.sh" <br />

**Running the program (Micro controller)** <br />
If using the Micro controller based implementation, use this
1: Go to CMD in admin, or the terminal and run "pip install -r requirements.txt" in the directory the scripts are unzipped to. <br />
(if on linux, you WILL need to create a python virtual environment.) <br />
2: Once the packages are installed, on Windows, run "python displayMicro.py" or on Linux, run "bash runMicro.sh" <br />

# OLED Display Instructions

### Renaming Controller in Windows
You must rename the micro controller for the program to be able to detect your device. Follow these steps to do this on windows:
1. Plug in the microcontroller to whichever device you will be using
2. Open device manager, find the microcontroller under "WILL FILL IN LATER", and open its property window
3. Select the details tab and in the property drop down select device instance path
4. You should see a long string of numbers and letters in the "Value" field. Copy this string to your clipboard.
5. Open Notepad or any other text editor, and copy the below into it adding in your string in the specified brackets.

Windows Registry Editor Version 5.00

[THE STRING YOU COPIED HERE]

"FriendlyName"="OSHE Framework Desktop Display"

6. Save the file with a .reg extension, such as "USBDeviceName.reg" ensuring you select "All Files" as the file type.
7. Right-click on the file you just saved and select "Merge" from the context menu. You may have to click more options to see this.
8. You will receive a prompt asking if you want to allow the registry editor to make changes to your computer. Click "Yes" to continue.
9. You should now see the updated name for the USB device in the Device Manager.

### Auto Startup for Windows (WIP)
You may want to make it so that your display automatically turns on with your PC. On windows this can be accomplished by doing the following:
1. Press Windows Key + R to open the run command window
2. In the popup window type shell:startup and click ok. This should open a folder named Startup
3. Copy the provided python script into the folder and voila. This script should now run on start.