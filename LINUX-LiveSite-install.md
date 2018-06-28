git clone https://github.com/linux-sunxi/sunxi-livesuite.git

cd sunxi-livesuite/

sudo apt-get install dkms

cd awusb/

make

sudo cp awusb.ko /lib/modules/`uname -r`/kernel/

sudo depmod -a

sudo modprobe awusb

cd ..

./LiveSuit.sh