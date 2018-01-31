# Installation

1. Make yourself root with `sudo su -`
2. Get the Puppet repo: `rpm -Uvh https://yum.puppetlabs.com/puppet5/puppet5-release-el-7.noarch.rpm`
3. And install Puppet: `yum install -y puppetserver`
> You may want to install Git and Vim too, by adding them to that command like this: `yum install -y puppetserver git vim`

# Configuration
1. Change the default memory allocation for the agents:
    * `vim /etc/sysconfig/puppetserver`
    * Modify line 9 to be: `JAVA_ARGS="-Xms512m -Xmx512m -D jruby.logger.class=com.puppetlabs.jruby_utils.jruby.Slf4jLogger"`
    * Save and close the file
2. Start Puppet with `systemctl start puppetserver`
3. Enable Puppet service to start at boot: `systemctl enable puppetserver`
4. Set which server to use:
    * `vim /etc/puppetlabs/puppet/puppet.conf`
    * At the end of the file, add 2 lines:
```ruby
[agent]
server = nina.puppet.master #ADD THE NAME OF YOUR VM HERE
```
5. Add Puppet to PATH (in order to use Puppet's version of Ruby)
    * `vim .bash_profile`
    * Modify line 10 to: `PATH=$PATH:/opt/puppetlabs/puppet/bin:$HOME/bin`
    * Save and quit that file
    * Source the file to apply changes: `source .bash_profile`
6. Install r10k gem for version control: `gem install r10k`
7. Test run: `puppet agent -t`
![puppetagent-t](https://img42.com/KCyVJ+)

# Version Control
 

# Testing