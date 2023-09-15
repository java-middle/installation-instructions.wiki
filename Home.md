Welcome to the installation-instructions wiki!

1. su
2. apt update & apt upgrade
3. apt install sudo
4. gpasswd -a username sudo
5. exit exit
6. sudo apt install xserver-xorg i3 slim tmux firefox-esr 
7. setxkbmap us,ru -option 'grp:caps_toggle,grp_led:scroll'
8. sudo apt install alsa-utils & alsamixer
9. sudo apt install ntfs-3g
10. sudo apt install scrot
11. sudo apt install nautilus
- sudo apt install network-manager  network-manager-openvpn
- sudo nmcli connection import type openvpn file myopenvp.ovpn
- nmcli connection up myopenvpn & nmcli connection show  
https://habr.com/ru/companies/lanit/articles/537596/