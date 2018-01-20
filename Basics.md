# Resources

Resources are units of configuration, e.g.: users, services, files, groups, hosts, sshkeys, yumrepos,...

There are [built-in resource types](https://puppet.com/docs/puppet/latest/type.html) and you can also use other types available from additional modules.

Examples of how resource configuration looks:
```ruby
file { '/home/irina/configfile1':    # specify the namevar or name of your resource
  ensure => file,                    # validate your resource exists and is a file type on the machine
  content => 'hello world',          # makes sure the content of your file resource is the one specified
}
```
Other resource example:
```ruby
service { 'crond':
  ensure => running,     # for services, you can ensure they are running|stopped|absent
  enable => true,        # ensuring the service starts at boot
}
```
