Welcome to the open-birdhouse wiki!

1. [Setup](https://github.com/jalibu/open-birdhouse/wiki/Setup-Raspberry-Pi-(Raspberry-Pi-3)) the Raspberry
2. Grant yourself root permissions `sudo -i`
3. Install nginx
```
apt-get install nginx
```
4. [Install](https://github.com/ccrisan/motioneye/wiki/Install-On-Raspbian) Motioneye
5. Install Nodejs
```
wget https://nodejs.org/dist/v16.13.2/node-v16.13.2-linux-armv7l.tar.xz
tar -xf node-v16.13.2-linux-armv7l.tar.xz
cd node-v16.13.2-linux-armv7l
sudo cp -R * /usr/local/
```
6. Copy `systemd/birdhouse-server.service` to `/etc/systemd/system/`
7. Enable Service: `sudo systemctl enable birdhouse-server.service`
8. Install cloudflared and setup tunnel
```
## 64 bit Raspi
wget https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64.deb
sudo apt-get install ./cloudflared-linux-amd64.deb
cloudflared -v

## 32 Bit Raspi
wget https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-arm
sudo cp ./cloudflared-linux-arm /usr/local/bin/cloudflared
sudo chmod +x /usr/local/bin/cloudflared
cloudflared -v


cloudflared login
cloudflared tunnel create birdhouse-api
copy config/cloudflared/config.yml into ~/.cloudflared/ directory
sudo cloudflared --config ~/.cloudflared/config.yml service install
sudo systemctl start cloudflared
```
## Wetty
`yarn global add wetty`
