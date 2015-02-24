##Server Software##
_This page contains information regarding typical software that may need to be installed on a Server._


### VNC Server ###

> VNC is a graphical desktop sharing system that allows you to remotely control the desktop interface of one computer from another. It transmits the keyboard and mouse events from the controller, and receives updates to the screen over the network from the remote host.

**Resources:**

http://www.raspberrypi.org/documentation/remote-access/vnc/README.md
http://www.raspberrypi.org/documentation/remote-access/vnc/windows.md


***


### Apache 2 ###

> Apache is a popular web server application you can install on the Raspberry Pi to allow it to serve web pages.	On its own, Apache can serve HTML files over HTTP, and with additional modules can serve dynamic web pages using scripting languages such as PHP.

**Resources:** 
http://www.raspberrypi.org/documentation/remote-access/web-server/apache.md

**Installing:**
`apt-get install apache2 -y`

**Starting/Stopping:**

1. Start: sudo /etc/init.d/apache2 start
1. Stop: sudo /etc/init.d/apache2 stop

**Connecting:**

1. Open browser
1. Enter the loopback IP address: 127.1.1.0 if accessing from server or localhost (or server's address).