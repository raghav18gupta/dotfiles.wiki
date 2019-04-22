### [Swap File](https://access.redhat.com/solutions/103833)

- `sudo fallocate -l 4G /swapfile`
- `sudo chmod 600 /swapfile`
- `sudo mkswap /swapfile`
- `sudo swapon /swapfile`
- Add lines to `/etc/fstab`:
	```
	# swap file
	/swapfile	swap	swap	defaults	0	0
	```
- Check status: `sudo free -h`
- Check swappiness: `cat /proc/sys/vm/swappiness`. Default is `60`.
- Change swappiness: Create file `/etc/sysctl.d/swappiness.conf`  and add line `vm.swappiness=50`.
- Remove/Edit Swap File:
	- First deactivate it: `sudo swapoff -v /swapfile`
	- Delete: `sudo rm /swapfile`
	- Remove swap entries in `/etc/fstab`