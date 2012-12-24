Teabag allows using Selenium when running specs from the rake task.  This allows you to support a broader spectrum of browsers, but is a little more complex to setup on CI etc.

This page is dedicated to how to get this setup and running.

## Setup

You'll need to include the `selenium-webdriver` gem in your Gemfile.
```ruby
gem "selenium-webdriver"
```

Configure Teabag to use the selenium driver.

config/initializers/teabag.rb
```ruby
Teabag.setup do |config|
  config.driver = "selenium"
end
```

Now when you run `rake teabag` it should be using firefox to run your specs.  This is basically the same as using PhantomJS, but does require some additional setup on CI.  For instance, to get this running on Travis CI, you'll need to add a `.travis.yml` file that contains the following:

```yml
rvm:
  - 1.9.3
before_script:
  - 'sh -e /etc/init.d/xvfb start'
env:
  - DISPLAY=':99.0'
```