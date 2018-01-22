# Building a manifest

Inside manifests (.pp files), you will specify the desired state of your resources in certain nodes:

```ruby
node default {
  file {'home/irina/configfile':
    ensure  => file,
    content => 'This is an example of a config file content',
    owner   => 'irina',
  }
}
```
> Note: You can't declare a resource more than once in the same node. This is to avoid conflicts in the ultimate desired state of your resource.

You can use regular expressions on the node names. E.g.: "node /^master/ {}", "node /^web/ {}", "node /physical$/".