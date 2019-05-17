### Replace 'codename' with your ubuntu version codename (eg. bionic) in BOTH lines below. 



```
sudo sh -c 'echo "deb http://qgis.org/debian codename main" >> /etc/apt/sources.list'

sudo sh -c 'echo "deb-src http://qgis.org/debian codename main " >> /etc/apt/sources.list'  

wget -O - http://qgis.org/downloads/qgis-2017.gpg.key | gpg --import

gpg --fingerprint CAEB3DC3BDF7FB45

gpg --export --armor CAEB3DC3BDF7FB45 | sudo apt-key add -
sudo apt-get install qgis python-qgis qgis-plugin-grass

```

