# Dot-Files

## My ZSH rice

![neofetch](https://raw.githubusercontent.com/raghav18gupta/dotfiles/master/imgs/neofetch-ss.png)



## Configs:
- Themes
	- GTK3: [Flat Remix GTK Blue Darkest (solid & noBorder)](https://www.gnome-look.org/p/1214931/)
	- Shell : [Flat Remix Darkest (fullPanel)](https://www.gnome-look.org/p/1013030/)
	- Cursor : [Bibata Ice](https://www.gnome-look.org/p/1197198/)
	- Icons : [Paper](https://github.com/snwh/paper-icon-theme)

- GNOME Extentions
	- [Simple Net Speed](https://extensions.gnome.org/extension/1085/simple-net-speed/)
	- [Dash to panel](https://extensions.gnome.org/extension/1160/dash-to-panel/)
	- [Desktop Icons](https://extensions.gnome.org/extension/1465/desktop-icons/)
	- [Remove Dropdown Arrows](https://extensions.gnome.org/extension/800/remove-dropdown-arrows/)
	- [User Themes](https://extensions.gnome.org/extension/19/user-themes/)

- Sublime Extentions
	- Anaconda
	- BracketHighlighter
	- GitGutter
	- Material Theme
	- Package Control
	- Side Bar

- Keyboard
	- `Tweaks> Keyboard and Mouse>Additional Layout options>Miscellaneous compatibility options>"Num Lock on: digits; Shift for arrow keys. Num Lock off: arrow keys (as in Windows)"`

- Git

	- `git config --global user.email "18raghavgupta@gmail.com"`
	- `git config --global user.name "raghav18gupta"`
	- `git config credential.helper store`
	- `git config --global credential.helper 'cache --timeout=9999999999999'`

- ### [Swap File](https://access.redhat.com/solutions/103833)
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
	
## Conda Env: Project Dependencies
- [green-corridor](https://github.com/raghav18gupta/green-corridor-v2)
	- `pandas`
	- `firebase-admin`

- [news-feed](https://github.com/raghav18gupta/IndianExpressBot)
	- `telegram`
	- `telegraph`
	- `feedparser`
	- `beautifulsoup4`

- [naidunia](https://github.com/raghav18gupta/naidunia-epaper-downloder)
	- `telegram`
	- `PyPDF2`