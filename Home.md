# Web-Vuln

***
Web-Vuln is an intentionally vulnerable virtualbox image DVWA, Mutillidae 2, and WebGoat pre-installed. The virtual machine is provisioned using ````Vagrant````, hence pre-requisites to Web-Vuln are [Virtualbox](https://www.virtualbox.org/wiki/Downloads) and [Vagrant](https://www.vagrantup.com/downloads.html). In addition, installing the `vagrant-reload` and `vagrant-vbguest` must be installed through vagrant.

### Pre-requisites
* Virtualbox: https://www.vagrantup.com/downloads.html
* Vagrant: https://www.vagrantup.com/downloads.html
  - Plugins: `vagrant-reload` and `vagrant-vbguest`

### Limitations
The current version is only tested on a Linux host and have not been tested on a Windows host. Barring no errors, an ubuntu based cli virtualbox with hostname `web-vuln` will be provisioned with three intentionally vulnerable web applications. Note: `web-vuln` does not have a GUI interface (and is not intended to be used either).

### Installation
Once the pre-requisites are met, clone the repository and type `vagrant up`. 

