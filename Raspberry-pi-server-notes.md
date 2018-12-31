# Hardening SSH #
1. Connect to server using ssh
1. Modify server's /ect/ssh/sshd_config
   - Make backup first
   - Need to edit using sudo.
   - Disable log in of root. Make sure the line `PermitRootLogin yes` does not appear, and that the following line does `PermitRootLogin prohibit-password`
   - Disconnect Idle Sessions with lines:
     ```
     ClientAliveInterval 300
     ClientAliveCountMax 2
     ```
   - Whitelist Users with the line `AllowUsers pi`
   - Un-comment the following line `AuthorizedKeysFile      .ssh/authorized_keys .ssh/authorized_keys2`
1. Test config file `sudo sshd -t`
1. Reload configuration file `sudo systemctl reload ssh`
1. Disconnect from server.
1. Follow [this](https://devops.profitbricks.com/tutorials/use-ssh-keys-with-putty-on-windows/) link to create private / public key, transfer to server, and test connecting with keys.
1. Connect to 
1. Disable password authentication on server
1. Continue modifying server's /ect/ssh/sshd_config
   - Change `PasswordAuthentication yes` to `PasswordAuthentication no`.
   - Change `X11Forwarding yes` to `X11Forwarding no`.
1. Test config file `sudo sshd -t`
1. Reload configuration file `sudo systemctl reload ssh`
1. Other items not yet implemented such as Fail2Ban, milti-factor authentication, custom banner, message of the day, SSH audit, and regenerate moduli, can be found [here](https://medium.com/@jasonrigden/hardening-ssh-1bcb99cd4cef)

# Install TICK #
## Install telegraf ##
On server:
1. Add apt-get stuff
   ```
   sudo apt-get update && sudo apt-get install apt-transport-https

   # Add the InfluxData key
   curl -sL https://repos.influxdata.com/influxdb.key | sudo apt-key add -
   source /etc/os-release
   test $VERSION_ID = "7" && echo "deb https://repos.influxdata.com/debian wheezy stable" | sudo tee /etc/apt/sources.list.d/influxdb.list
   test $VERSION_ID = "8" && echo "deb https://repos.influxdata.com/debian jessie stable" | sudo tee /etc/apt/sources.list.d/influxdb.list
   test $VERSION_ID = "9" && echo "deb https://repos.influxdata.com/debian stretch stable" | sudo tee /etc/apt/sources.list.d/influxdb.list
   ```
1. Install
   ```
   sudo apt-get update
   sudo apt-get upgrade
   sudo apt-get install telegraf
   ```
1. Start telegraf service ```sudo systemctl start telegraf```
1. Edit configuration file...


# other random notes #
https://cheapsslsecurity.com/