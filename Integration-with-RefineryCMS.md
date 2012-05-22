## Refinery CMS Integration

Requires Refinery CMS [master branch](https://github.com/resolve/refinerycms/tree/master)

Run:

    rails generate refinery:forem
    rake db:migrate

If you're using Forem with Refinery then you will need to specify the `user_class` option like this:

```ruby
Forem.user_class = Refinery::User
```
