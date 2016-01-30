You need:
- Python

Download following files:

- [app.out-0x00000.bin](https://github.com/fdivitto/ESPWebFramework/raw/build/app.out-0x00000.bin)

- [app.out-0x11000.bin](https://github.com/fdivitto/ESPWebFramework/raw/build/app.out-0x11000.bin)

- [webcontent.bin](https://github.com/fdivitto/ESPWebFramework/raw/build/webcontent.bin)

- [esptool.py](https://github.com/fdivitto/ESPWebFramework/raw/script/esptool.py)

Now run (change COM7 if necessary):
```
   python esptool.py --port COM7 write_flash 0x11000 app.out-0x11000.bin 0x00000 app.out-0x00000.bin 0x6C000 webcontent.bin
```