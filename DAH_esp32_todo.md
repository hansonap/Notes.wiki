1. Think about how to apply influxDB's data structuring: `house_power,device=mech_room,mac=some_mac_address sensor_a=True, sensor_b=False timestamp`
   - How should we use tags?
   - How do we get timestamp formatted correctly?
     - Hint: use [utime](https://docs.micropython.org/en/latest/library/utime.html) functions to accomplish this.
     - Hint: test using micropython's REPL on MobaXterm, will need to do `import utime` first
