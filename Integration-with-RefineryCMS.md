## Refinery CMS Integration

Assuming you already have a [Refinery](https://github.com/refinery/refinerycms)-based application, and have created at least one admin user:

1. Add `forem` to the Gemfile (see the [README](https://github.com/radar/forem/)), **after `refinerycms`**.
  * You don't need to add `kaminari` or `will_paginate`, because Refinery already requires `will_paginate`.
2. `bundle install` to get the latest version of the Forem gem.
2. `rails g forem:install`
  * User class: `Refinery::User`
  * current_user helper: `current_refinery_user`
3. If you get an error under `Creating default forum and topic`, it means #325 hasn't been fixed yet. You'll need to manually add this to `config/routes`, **before `Refinery::Core::Engine`**:
  * `mount Forem::Engine, :at => "/forums"`

And you're done! Yaaay! Run `rails s` and visit `http://localhost:3000/forums`.

