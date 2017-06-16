# Configuring your computer for RMP
The RMP driver is setup such that all configuration is stored in the environment. This requires sourcing the `poli_RMP.bash` file which has the correct configuration.

## Configuring ethernet
_note: this is pre-router and thus pre-bridged connection(s) configuration_
Add this to `/etc/network/interfaces`
```
auto eth1
iface eth1 inet static
address 10.66.171.4
netmask 255.255.255.0
```

# References:
[RMP wiki](https://github.com/StanleyInnovation/segway_v3_robot) (its cringily written, limit your exposure)