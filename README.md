kali linux dwm rice :)

![desktop](screenshot/desktop.png)

install packages
```bash
sudo apt install libxft-dev libxinerama-dev picom xwallpaper
```

install starship

[https://starship.rs](https://starship.rs)

install fonts
```bash
wget https://github.com/ryanoasis/nerd-fonts/releases/download/v3.4.0/DepartureMono.zip
sudo unzip -d /usr/share/fonts/DepartureMono/ DepartureMono.zip
rm DepartureMono.zip
```

copy configuration
```bash
cd ~/.config && git clone https://github.com/w1zardsec/kali-suckless.git suckless
cd ~/.config/suckless
cd dmenu && sudo make clean install && cd ../dwm && sudo make clean install && cd ../st && sudo make clean install
cd .. && cp starship/starship.toml ..
sudo cp xsession/dwm.desktop /usr/share/xsessions/dwm.desktop
echo 'eval "$(starship init zsh)"' >> ~/.zshrc

echo 'done, now reboot and select dwm'
```

### troubleshoot, can't copy and paste between the host and guest
install `open-vm-tools`
```bash
sudo apt install open-vm-tools
systemctl status vmtoolsd # make sure this service running
```


dwm by default does not run `vmware-user-suid-wrapper`

[https://github.com/vmware/open-vm-tools/issues/447](https://github.com/vmware/open-vm-tools/issues/447)
