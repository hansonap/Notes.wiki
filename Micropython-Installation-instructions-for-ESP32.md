These instructions apply to Windows
# Setup env #
1. Install anaconda
1. Open anaconda prompt
 - ![Anaconda Prompt](https://github.com/hansonap/Notes/blob/master/docs/anaconda_prompt.png?raw=true)
1. create env
```
conda create -n esp32_py36 python=3.6
activate esp32_py36
pip install esptool
pip install mpfshell
```

# Erase flash / write flash #
> On Windows, do not run `esptool.py` but `esptool` otherwise you may get the error "failed to create process."
1. `esptool --chip esp32 --port COM7 write_flash -z 0x1000 esp32-20190113-v1.9.4-779-g5064df207.bin` (current directory doesn't yet matter)
   - COM7 or COM11 for DAH
   - To resolve error: `A fatal error occurred: Failed to connect to Espressif device: Invalid head of p
acket (0x08)`:
     - Unpluged board from breadboard and other capacitance causing sources, AND / OR 
     - hold `BTN 0` at start. If you fail to do this you may see  error.
1. [Download](http://micropython.org/download#esp32) micropython esp32 firmware
1. Change directory to location of esp firmware, example: cd \Users\DAH\Downloads\Alex_Lake_SZT_Project
1. `esptool --chip esp32 --port COM7 write_flash -z 0x1000 esp32-20180511-v1.9.4.bin`