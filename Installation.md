Installing Forem is easy.

## Specify Gem dependencies

    gem 'forem', :git => "git://github.com/radar/forem.git"

## Run the installer

**Ensure that you first of all have a `User` model and some sort of authentication system set up**. We would recommend going with [Devise](http://github.com/plataformatec/devise), but it's up to
you. All Forem needs is a model to link topics and posts to.

Run `rails g forem:install` and answer any questions that pop up. There's sensible defaults there if you don't want to answer them.

And you're done! Yaaay!

### Options

The installer takes some options:

* `--user_class`: Tells the installer what your user class is, skips the prompt.
* `--no-migrate`: Stops the installer automatically running the migrations.
* `--current_user_helper`: Tells the installer what your `current_user` (or similar) helper is in `ApplicationController`, skips the prompt.

## Theming

You may also want to include the basic theme (which you can then fork and alter as you see fit)

    gem 'forem-theme-base', :git => "git://github.com/radar/forem-theme-base.git"

Run `bundle install` to install these gems.

If you're choosing to use a theme then you will have to put this line inside your `application.css` file's directives to make the theme work:

    *= require "forem/{theme}/style"

Alternatively, require the stylesheet using `stylesheet_link_tag`:

    <%= stylesheet_link_tag "forem/{theme}/style" %>

This will require you to have the Asset Pipeline feature *enabled* within your application, which is the default for Rails 3.1 applications.

[You can read more about Theming here](https://github.com/radar/forem/wiki/Theming).

### Application route helpers ###

When using Rails route helpers in your application layout, or in customised forem views, you need to make it clear that they are main app links.

    link_to "Sign out", main_app.sign_out_path

Otherwise you will get errors resembling:
  
    ActionView::Template::Error (undefined local variable or method `sign_out_path' for #<#Class:0x7f4f21002090:0x7f4f20ffda40>)

Conversely to access forem paths you would use:

    link_to "Discussion", forem.root_path
