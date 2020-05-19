# Welcome to the audioserver wiki!

This page is more informal that the official readme.

To setup the system, please visit https://github.com/yorns/audioserver/blob/master/README.md

This wiki is more a Q&A for special information arround the audioServer.

## Q: What is the easiest way to use my mp3 files with the the audioServer?

Easiest is, to copy or link all your files to the directory

on raspberry pi systems:
```/var/audioserver/audioMp3```

on most host systems:
```/usr/local/var/audioserver/audioMp3```

The **audioServer** depends on id3 tags (with title, performer, album and cover art). Therefor every file needs to have these information available. If there is no cover available within the file, the system uses the ```unknown.png``` image within the ```html/img``` directory.

## Q: How are the files presented on the webpage?

All files are sorted by there album name. So every album is presented. Additionally, there are Playlists defined in m3u or json format. These are show with the group as well.

## Q: I have a huge number of albums, how can I find them?

There is a select area in the beginning of the webpage. Whenever you type, a best match is done on performer and album name. The input is case insensitive. There can be multiple blocks and these blocks can be seperated by space. All blocks are "AND" connected.

## Q: Can I use the audioServer on my host system

YES!

you need to keep some little things in mind:
* install taglib and gstreamer with development environment
* install gcc/g++ and cmake
* Install boost > 1.71 from ```https://www.boost.org/users/download/```. 
  Here are the steps, for the unpatient (boost packet is unpacket and you entered the directory)
  ```
  ./bootstrap.sh --prefix=path/to/installation/prefix (e.g. **/opt/boost**)
  sudo ./b2 install
  ```
* Install the audioServer from scratch
  ```
  git clone https://github.com/yorns/audioserver.git
  cd audioserver
  mkdir build
  cd build
  cmake ..
  # you may need to set the boost path:
  cmake -DBOOST_DIR=/opt/boost ..
  make -j8
  sudo make install 
  ```
* change config if you want to start it as normal user with more debug output (with your prefered editor):
  ```
  sudo vim /usr/local/etc/audioserver.json
  ```
  e.g. to this:
  ```
  {
	"IpAddress": "0.0.0.0",
	"Port": "8080",
	"BasePath": "/usr/local/var/audioserver",
	"LogLevel": "debug",
	"EnableCache": false,
	"AudioInterface": "gst"
  }
  ```
* run the server by:
  ```
  audioServer /usr/local/etc/audioserver.json
  ```

* open the server with your webbrowser on page:
  ```
  http://localhost:8080
  ```


