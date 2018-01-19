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
```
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