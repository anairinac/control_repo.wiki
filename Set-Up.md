# Learn Puppet Basics

## Set up a Dev Env

### Using:
* Vagrant 2.0.1
* VirtualBox 5.1.4
* Puppet
* Git
* r10k
* CentOS 7.1.1

### Instructions:
1. Install VirtualBox and Vagrant on your machine
2. Create a working directory named as you prefer: [WORKING_DIR]
3. Create a file inside named `Vagrantfile` and add the following code:
```vagrantfile
CPUS="1"
MEMORY="1024"

Vagrant.configure("2") do |config|
  config.vm.box = "centos/7"
  config.vm.hostname = "master.puppet.vm"
  config.vm.provider "virtualbox do |v|
    v.name = "master.puppet.vm"
    v.cpus = CPUS
    v.memory = MEMORY
  end
end
```
4. In your console (e.g. PoSH in Windows, bash in Linux), navigate to [WORKING_DIR]
5. Verify vagrant is installed: `vagrant --version`
6. Create your master vm: `vagrant up`
> If you get a `command-line line 0: garbage at end of line;` issue and your Vagrant version is <=1.9.8, install a newer version, since there is a [known bug](https://github.com/hashicorp/vagrant/issues/8932) with spaces in the working path for those.
7. Once the vm is created in virtualbox, connect via ssh: `vagrant ssh` 
> If you get an issue with trying to connect via ssh it may be due to the terminal you are using. I got the issue using git bash on Windows, but PoSH worked perfect.