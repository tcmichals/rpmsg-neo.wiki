Welcome to the rpmsg-neo wiki!

# To use rpmsg-neo 

1. Need to modify the Udoo Neo kernel to support rpmsg
2. Need to use the latest FreeRTOS code from NXP


# neo-rpmsg is a Linux loadable  module

To build the module, just execute the following command

make
sudo insmod rpmsg_neo.ko



# Writing applications to use /dev/rpmsg0 

The example application uses the epoll API to provide a asynchronous interface; to simplify the application code libev frame is used to encapsulate  epoll and several other APIs.  

Installing libev on Ubuntu

libev is at http://software.schmorp.de/pkg/libev.html
(Use the command below or go to the web site and download)
wget http://dist.schmorp.de/libev/libev-4.22.tar.gz
tar xvf libev-4.22.tar.gz 
./configure
make
sudo make install

One the framework in installed then execute the Makefile in the usr directory.
.i.e 
make

The run the app.

