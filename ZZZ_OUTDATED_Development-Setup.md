# Using a Virtual Machine
RCOS students will not be permitted to test development code on a live SUBMITTY server.  Therefore, Labstaff provides these instructions to build a Virtual Machine ("VM") to mirror an SUBMITTY server that can be used for development and testing, without interfering with the live server.  To develop on a VM, it is imperative that your computer has at least 8GB of RAM, but more is better.

# Oracle VirtualBox
Labstaff at RPI has tested and documented the use of Oracle VirtualBox for developing/testing SUBMITTY.  VirtualBox was chosen because (1) it is also free and open source software, and (2) is free to use in an academic production setting.  **These instructions were written for VirtualBox 4.3.x**, and the screenshots come from VirtualBox on Macintosh OS X Mavericks.  VirtualBox on Windows has a slightly re-arranged UI, but it still operates very similarly.

If you haven't already, go download the Ubuntu 14.04.x server ISO.  Also, download the Oracle VirtualBox software.
* <http://www.ubuntu.com/download/server>
* <https://www.virtualbox.org/wiki/Downloads>

## Create a New Server
Click on “New” to bring up the new VM dialog, which is mostly self-explanatory.  SUBMITTY is a very complex system consisting of multiple processes.  It is necessary to give SUBMITTY as much RAM as possible.  Set "Base Memory" as high as you can afford.  The "affordable area" is in _green_, so allot as much RAM as the very edge of the _green zone_.  **Do not move the slider into the _red_ zone, or you may cripple your computer's host operating system.**

Here are some quick RAM calculations.  Consider that 1 GB is 1024 MB.  Therefore, 4 GB is 4096 MB, 8 GB is 8192 MB, and 12 GB is 12288 MB.  The following screen capture example is from a Macintosh workstation with 16 GB of RAM; 12 GB being "affordable."

![](http://www.cs.rpi.edu/~bailip2/hss_wiki/img/base_memory.jpg)

## Installing Ubuntu From ISO File

