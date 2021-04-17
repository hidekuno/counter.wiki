```
apt-get install libelf-dev bison flex libssl-dev
cd /usr/src
wget https://launchpad.net/ubuntu/+archive/primary/+sourcefiles/linux/5.8.0-43.49/linux_5.8.0.orig.tar.gz
tar xvfz linux_5.8.0.orig.tar.gz
cd linux-5.8/
cp /boot/config-`uname -r` .config
make modules_prepare
make scripts
export KERN_SRC=linux-5.8
make
```