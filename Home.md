# Welcome to the audioserver wiki!

How to start and to use:

First of all, you have to decide, what system you want to set up:

Zero Player for Raspberry Pi Zero Wifi:<br>
- Accesspoint provided by ZeroPlayer. This means, you don't have to configure anything, but you need to connect to the ZeroPlayer Accesspoint to start playing.  
- Wifi Access to an existing Accesspoint. This means, you need to do some extra configruation for your Accesspoint.

If you want to create a full Raspberry Pi zero Wifi image, please switch to [Zero Player Build](https://github.com/yorns/zeroPlayerBuild) . It is not part of this wiki.

Audio Player on your local host:
This means, you use your local PC for playback. Here you can configure multiple files 

This point is what this wiki concentrate on.


***

Get the sources from the git repository:

``` bash
git checkout -b wifi_client https://github.com/yorns/audioserver.git
```

compile audioServer with cmake:

``` bash
cd audioServer
mkdir build
cd build 
cmake ..
make -j8
sudo make install
```

The following direktories will be created (cmake/createdirs.cmake):

``` bash
$ ls -la /usr/local/var/audioserver/
drwxr-xr-x 7 root root 4096 Mär 12 13:21 html
drwxrwxrwx 2 root root 4096 Mär 12 14:26 mp3
drwxrwxrwx 2 root root 4096 Mär  7 14:06 playlist
drwxrwxrwx 2 root root 4096 Apr 14 15:40 stream
```

now you can start the audio server.

from build directory
``` bash
$ ./audioServer 0.0.0.0 8080 /usr/local/var/audioserver
```
## Description:
- **0.0.0.0** is the interface ip address, the server should receive connection from (0.0.0.0 is "every interface")
- **8080** is the listening tcp port
- **/usr/local/var/audioserver** is the base path for the server itself, where he can find everything, that is needed (audio files, playlists, html skeleton for the player interface).

or from installation directory leaf out **./**:
``` bash
$ audioServer 0.0.0.0 8080 /usr/local/var/audioserver
```
if you use the mpv interface (normally gstreamer is used), you need to start mpv befor on a different shell:
``` bash
$ mpv --no-video --idle=yes --input-ipc-server=/tmp/mpvsocket
```
after that, you can follow up with audioServer default interface usage.

for the impation:
start your favorite webbrowser with the url:
``http://localhost:8080``
