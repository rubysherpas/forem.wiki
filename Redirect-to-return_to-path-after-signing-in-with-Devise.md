Forem stores `return_to` path in `session[:return_path]`, so to enable redirecting after a successful sign in to a page which requires to be signed in, such as creating a topic, which we've tried access while not being signed in, when you are using Devise, overwrite Devise's stored_location_for(resource) method in your ApplicationController like this:

    private
    def stored_location_for(resource)
      session.delete(:return_to) || super(resource)
    end