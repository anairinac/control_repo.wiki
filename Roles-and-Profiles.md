# Profiles
Usually created under `/site/profiles/`.

They are wrappers for configurations of a unit. 

E.g.: 
```ruby
class profile::base {
  user {'irina':
    ensure => present,
  }
}
```

# Roles
Usually created under `/site/roles/`.

They define the biz role of a machine and are composed of profiles. 
```ruby
class role::master_server {
  include profile::base
}
```
And are added to the nodes for classification as:
```ruby
node 'master.puppet.vm' {
  include role::master_server
}
```
> Only 1 role per machine is permitted.