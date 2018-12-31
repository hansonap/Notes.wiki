# Hardening SSH #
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
1. Test config file `sshd -t`
1. Reload configuration file `sudo systemctl reload sshd`
   - `sudo service sshd reload`?
1. follow [this](https://devops.profitbricks.com/tutorials/use-ssh-keys-with-putty-on-windows/) link to create private / public key, transfer to server, and test connecting with keys
1.