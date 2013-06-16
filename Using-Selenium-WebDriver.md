Teaspoon allows using Selenium when running specs from the rake task or command line interface.  This allows you to test on a broader spectrum of browsers, but is slower and is a little more complex to setup on CI.

This page is dedicated to how to get setup and running.

## Setup

You'll need to include the `selenium-webdriver` gem in your Gemfile.
```ruby
gem "selenium-webdriver"
```

Configure Teaspoon to use the selenium driver.

teaspoon_env.rb
```ruby
Teaspoon.setup do |config|
  config.driver = "selenium"
end
```

Now when you run `rake teaspoon` it should be using Firefox to run your specs (right now there's only support for Firefox.) You can also override the driver using `rake teaspoon DRIVER=selenium` or `bundle exec teaspoon --driver=selenium`.

## Travis CI

To get this running on Travis CI, you'll need to add a `.travis.yml` file that contains the following:

.travis.yml
```yaml
before_script:
  - 'sh -e /etc/init.d/xvfb start'
env:
  - DISPLAY=":99.0"
```