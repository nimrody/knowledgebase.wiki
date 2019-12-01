### Useful

* Iterate over lines of stdin: `ruby -nle 'print $_'` (or use `a=$_.split` to get the words of the line)


* [Enterprise Rails](http://dan.chak.org/enterprise-rails/preface/)

* [Rails UUID](http://blog.bigbinary.com/2016/04/04/rails-5-provides-application-config-to-use-UUID-as-primary-key.html)

### Rails authentication

* [Rails JWT - web token authentication](http://tutorials.pluralsight.com/ruby-ruby-on-rails/token-based-authentication-with-ruby-on-rails-5-api)

* [Simple Auth Token for Devise](https://github.com/gonzalo-bulnes/simple_token_authentication)

* [Devise_auth_token](https://github.com/lynndylanhurley/devise_token_auth)

### Rails console

* Execute SQL from the rails console

    ActiveRecord::Base.connection.execute("TRUNCATE table_name")

* Test path helpers, routes

    routes = Rails.application.routes.url_helpers
    routes.payments_url(10)

### Assets

* [Replacing Sprockets with Webpack](http://pixelatedworks.com/articles/replacing-the-rails-asset-pipeline-with-webpack-and-yarn/)
