<p align='center'>[[images/logo-web.png]]</p>

## [[images/ubuntu_log.png]] Debian, Ubuntu, Linux Mint ##
_In fact, this will work with any debian based Linux distribution_
  * Download and install the latest wfrog package **.deb** file from the [download page](http://code.google.com/p/wfrog/downloads/list?can=2)
  * Plug your station and [check notes about your station model](SupportedStations).
  * Run `sudo wfrog` and answer the questions.
  * Open http://localhost:7680/

[[images/linux_log.png]]
## Other Linux Distributions ##

  * Download and decompress the latest **.tgz** wfrog distribution from the [download page](http://code.google.com/p/wfrog/downloads/list?can=2&q=OpSys%3DLinux) or checkout from GitHub.
  * Install the dependencies
```
sudo easy_install cheetah                  # Template engine
sudo easy_install lxml                     # XML serialization 
sudo easy_install pyusb                    # (optional) If your station is USB
sudo easy_install pyserial                 # (optional) If your station is serial
sudo easy_install pyyaml                   # For reading config files
sudo easy_install pygooglechart            # Chart rendering
```
  * Plug your station and [check notes about your station model](SupportedStations)
  * Run `sudo bin/wfrog` and answer the questions.
  * Open http://localhost:7680/


## <p align='right'>[[images/windows_logo.png]]</p> Windows ##

  * Download and install the latest win32 wfrog zip file from the [download page](http://code.google.com/p/wfrog/downloads/list?can=2&q=OpSys%3DWindows)
  * Plug your station and [check notes about your station model](SupportedStations).
  * Run `wfrog.exe` and answer the questions.
  * Open http://localhost:7680/

If you want to build wfrog for windows yourself, click [here](BuildOnWindows)

<p align='right'>[[images/small-frog.png]]</p>