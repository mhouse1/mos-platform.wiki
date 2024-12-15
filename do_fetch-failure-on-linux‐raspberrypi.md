12/15/24 
“ERROR: linux-raspberrypi-1_5.15.84+gitAUTOINC+8ea2a2c470-r0 do_fetch: Fetcher failur”

solved:
solution1:
you can use a local download tar.gz instead of fetching from github
https://yocto.yoctoproject.narkive.com/yagHh0MG/raspberry-pi-do-fetch-failure#selection:17.1031.74

which shows my recipe mods to look like:

-SRC_URI = "git://github.com/raspberrypi/linux.git;protocol=git;branch=rpi-3.2.27 \
+SRC_URI = "git:///home/rpjday/oe/dist/t/linux;protocol=file;branch=rpi-3.2.27 \


solution2:

from: https://github.com/agherzan/meta-raspberrypi/issues/1216

i will leave the solution here for everyone
1-increasing buffer
git config --global http.postBuffer 52428800
2-Turn off the compression
git config --global core.compression 0


solution3:

Suggest to have a try to manually download from https://github.com/nxp-imx/linux-imx.git and place it to directory <imx-yocto-bsp>/downloads/
 
