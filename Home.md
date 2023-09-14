Welcome to the installation-instructions wiki!

1. su
2. apt update & apt upgrade
3. apt install sudo
4. gpasswd -a username sudo
5. exit exit
6. sudo apt install xserver-xorg i3 slim tmux firefox-esr 
7. sudo apt install network-manager  network-manager-openvpn
8. sudo nmcli connection import type openvpn file myopenvp.ovpn
9. nmcli connection up myopenvpn & nmcli connection show
10. setxkbmap us,ru -option 'grp:caps_toggle,grp_led:scroll'
11. sudo apt install alsa-utils
