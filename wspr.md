# How to install rtlsdr-wsprd

by SA7BNT

```
sudo apt-get update
sudo apt-get upgrade

sudo apt-get install build-essential cmake libfftw3-dev curl libcurl4-gnutls-dev ntp libusb-1.0-0-dev librtlsdr-dev git

git clone https://github.com/Guenael/rtlsdr-wsprd
cd rtlsdr-wsprd/
make
```

Then config `/bin/wspr.sh` with your data.

![WSPRD Log](https://sa7bnt.funkerportal.de/autowx2/wiki_bilder/Bildschirmfoto%202019-04-04%20um%2020.58.12.png)

![Spot´s showing on wsprnet.org map](https://sa7bnt.funkerportal.de/autowx2/wiki_bilder/Bildschirmfoto%202019-04-04%20um%2020.59.41.png)