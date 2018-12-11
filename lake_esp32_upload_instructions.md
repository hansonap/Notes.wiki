1. connect esp32 to computer with USB cable
1. make sure no other interfaces to esp32 are open (MobaXterm, putty, etc).
1. open Anaconda prompt
   - ![Anaconda Prompt](https://github.com/hansonap/Notes/blob/master/docs/anaconda_prompt.png?raw=true)
1. find correct python environment using "conda env list"
   - should be "esp32_py36"
1. swap to env using "activate esp32_py36"
1. cd to Dropbox/iot/tools
1. use `ampy --port COM11 put main.py` as needed
1. use `ampy --port COM11 put sensors.py` as needed