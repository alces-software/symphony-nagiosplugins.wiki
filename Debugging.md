Use the check_nrpe command on the monitor node to check the command that would be run by the monitor node against the node to be checked.

```[root@symphony-monitor(csf) ~]# /usr/lib64/nagios/plugins/check_nrpe -H block1 -c check_H7X0_PF```

This would run the `check_H7X0_PF` command against host block1.

On the node to be checked - ensure that the command is defined in `/etc/nagios/nrpe.conf` 

```command[check_H7X0_PF]=sudo /usr/lib64/nagios/plugins/alces/check_H700_PF```

