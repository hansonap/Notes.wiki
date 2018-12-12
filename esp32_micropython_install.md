These instructions apply to Windows
# Setup #
1. Open Anaconda prompt
   - ![Anaconda Prompt](https://github.com/hansonap/Notes/blob/master/docs/anaconda_prompt.png?raw=true)
1. Find correct python environment using "conda env list"
   - should be "esp32_py36"
1. Swap to env using "activate esp32_py36"
1. If necessary, install esptool via `pip install esptool`

# Erase flash / write flash #
> On Windows, do not run `esptool.py` but `esptool` otherwise you may get the error "failed to create process."
1. `esptool --port COM<X> erase_flash`
   - COM7 or COM11 for DAH
   - Board must be unpluged from breadboard and other capacitance causing sources OR hold `BTN 0` at start. If you fail to do this you may see  error.
     - Which error :question:
   - Doesn't matter which directory your at (yet).
1. [Download](http://micropython.org/download#esp32) micropython esp32 firmware
1. Change directory to location of esp firmware, example: cd \Users\DAH\Downloads\Alex_Lake_SZT_Project
1. `esptool --chip esp32 --port COM7 write_flash -z 0x1000 esp32-20180511-v1.9.4.bin`