Open CMD and navigate to where you installed python.
Use this command to erase the board:
`esptool.py --port COM3 erase_flash`
Use this command to flash the board:
`esptool.py --port COM3 write_flash 0x00000 d:\program\python\scripts\firmware.bin`
