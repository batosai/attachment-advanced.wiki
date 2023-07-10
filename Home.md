Installation dépendencies

## Install ubuntu

```
sudo apt-get install -y poppler-utils
sudo apt-get install -y libreoffice libreoffice-core
sudo apt-get install -y ffmpeg
```

## Install static bin in [alwaysdata](https://www.alwaysdata.com/fr/)

### Create .bin repository

`mkdir .bin`

### ffmpeg

```
wget https://johnvansickle.com/ffmpeg/releases/ffmpeg-release-amd64-static.tar.xz
tar -xJf ffmpeg-release-amd64-static.tar.xz --strip-components=1

chmod u+x ffmpeg 
```

### libreoffice

```
wget https://appimages.libreitalia.org/LibreOffice-fresh.basic-x86_64.AppImage
chmod a+x LibreOffice*.AppImage
/LibreOffice*.AppImage --appimage-extract

mv ~/squashfs-root ~/.bin
```

### alias

```
alias ffmpeg='~/.bin/ffmpeg/ffmpeg'
alias ffprobe='~/.bin/ffmpeg/ffprobe'
alias soffice='~/.bin/libreoffice/usr/bin/libreoffice*'
```