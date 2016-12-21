### 必備程式安裝
> installing: pngout, optipng, advpng, jhead, jpegoptim, jpegtran
`yum -y install gcc libpng libpng-devel gifsicle pngcrush p7zip lzip`

# installing: jhead and gifsicle
`yum -y install jhead gifsicle libjpeg`

> note: latest pngout can be found here:
> http://static.jonof.id.au/dl/kenutils/pngout-20120530-linux-static.tar.gz

### installing: optipng
yum -y install http://pkgs.repoforge.org/optipng/optipng-0.6.4-1.el6.rf.x86_64.rpm

### installing: advpng
`wget http://prdownloads.sourceforge.net/advancemame/advancecomp-1.17.tar.gz?download && tar zxvf advancecomp-1.17.tar.gz && cd advancecomp-1.17 && ./configure && make && make install`

### installing: jpegoptim
`wget http://www.kokkonen.net/tjko/src/jpegoptim-1.3.0.tar.gz && tar zxvf jpegoptim-1.3.0.tar.gz && cd jpegoptim-1.3.0 && ./configure && make && make strip && make install`


###採用方案 SHELL
https://github.com/imgo/imgo/blob/master/imgo

可能使用SQS & S3 方案參考
https://github.com/pxg/S3-image-compression

###安裝 mozjpeg
http://www.dakulov.com/compile-and-use-mozjpeg-under-centos-6-5/

`yum install wget autoconf automake gcc nasm  `
`wget https://github.com/mozilla/mozjpeg/releases/download/v3.1/mozjpeg-3.1-release-source.tar.gz  `
`tar xvfz mozjpeg-3.1-release-source.tar.gz  `
`cd mozjpeg  `
`./configure`
`make  `
`make install  `