1. connect esp32 to computer with USB cable
1. make sure no other interfaces to esp32 are open (MobaXterm, putty, etc).
1. open Anaconda prompt
   - ![Anaconda Prompt](https://github.com/hansonap/Notes/blob/master/docs/anaconda_prompt.png?raw=true)
1. find correct python environment using "conda env list"
   - should be "esp32_py36"
1. swap to env using "activate esp32_py36"
1. cd to Dropbox/iot/tools
1. open mpfshell with 'mpfshell'
1. if esp has our software installed, kick device into programmable state:
   - click reset button
   - what for LED to start flashing
   - immediately hold down button zero until LED is solid
1. connect to esp with 'open COM<X>'
1. transfer file with 'put <filename.py>'
1. close COM port with 'close'
   - might be `close COM<X>`
1. open MobaXterm
1. Connect using COM<X>
1. press "Ctrl+D" to soft reset, putting new code into effect.

# alternate using ampy instead of mpfshell #
1. use `ampy --port COM11 put main.py` as needed
1. use `ampy --port COM11 put sensors.py` as needed