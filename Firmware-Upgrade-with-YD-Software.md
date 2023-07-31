## 1. Setup
1. Connect IR-USB tool to computer and meter
2. Open YD.exe
3. Select and open Meter window
4. Open COM port with 2400, e, 8, 1 baud rate
5. Go to Special tab and click on Wake to wake meter. Clock icon will show up on meter display to indicate meter waken up successfully

## 2. Enter Boot Mode
1. Close Meter window and open Programming Unit window
2. Open COM port with 2400, e, 8, 1 baud rate
3. Enter Serial Number into meterID
4. Click on toBoot, then reset. The meter display will turn off

## 3. Download Firmware
1. Re-open COM port with 9600, n, 8, 1 baud rate
2. Click on select and open the firmware with .bin extension
3. Set startaddress as 0x1000
4. Click on Download to download firmware. The meter display will turn on to indicate download is success

