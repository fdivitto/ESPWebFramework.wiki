You need:
- Windows 64 bit
- Python 2.7.9 ( https://www.python.org/downloads/ )
- MinGW ( http://sourceforge.net/projects/mingw/files/latest/download?source=files )

Install Python pyserial and slimmer (to reduce webcontent folder size):
```
easy_install pyserial
easy_install slimmer
```

Move to ESPWebFramework\projects\ESPWebFramework directory and double click on:
```
winconsole.cmd
```

Now run:
```
make
```  
  
Switch ESP8266 to programming mode, then run ((change COM7 if necessary):
```
make flash PORT=COM7
```