# Classes
Classes are wrappers of resource declarations.
E.g.:
```ruby
class irina_env {
  user {'irina':
    ensure => present
  }
  package {'tree':
    ensure => present
  }
  file {'/home/irina/configfile':
    ensure  => file,
    content => 'hello world',
  }
}
```
They are used for node classification:
```ruby
node default {
  class {'irina_env':
    ensure => present,
  }
}
node 'irina.vm' {
  class {'irina_env':
    ensure => present,
  }
}
node 'ana.vm' {
}
```
They can be included elsewhere:
```ruby
node default {
  include irina_env
}
node 'irina.vm' {
  include irina_env
}
node 'ana.vm' {
}
```
Or in other classes, creating nested classes:
```ruby
class some_class {
  include irina_dev
  class { 'some_other_class':
    ensure => present,
  }
  file {'/home/irina/somefile':
    ensure  => file,
    content => 'hello world',
  }
}
```
# Modules
Modules are packages of Puppet code. You can access modules shared by others on [Puppet Forge](https://forge.puppet.com/). They have a specific structure to be expected and there are certain types:
* Supported modules maintained by Puppet
* Approved modules are reviewed by Puppet
* Community modules are submitted by community but not yet approved

You can include modules to your code by adding them in your Puppetfile. Module use will be detailed in its Forge page. Remember to include its dependencies as well.
```ruby
mod 'puppet/nginx'
mod 'puppetlabs/stdlib'
mod 'puppetlabs/concat'
```