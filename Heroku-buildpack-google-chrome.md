**Update** (06/21/2019): The latest version of [`heroku/heroku-buildpack-google-chrome`](https://github.com/heroku/heroku-buildpack-google-chrome) no longer needs the workaround described below. We've updated the SHIM to support `webdrivers`. See [heroku/heroku-buildpack-google-chrome#73](https://github.com/heroku/heroku-buildpack-google-chrome/pull/73/) for more information.

This workaround now only applies to **CircleCI** (and other such services) where the custom shims do not respond to `--product-version`.

------------------------------

When using CircleCI, you need to set `Selenium::WebDriver::Chrome.path` to the path that `$GOOGLE_CHROME_BIN` points to. This will allow `webdrivers` to get the Chrome version and download the correct (compatible) `chromedriver`. 

The `GOOGLE_CHROME_SHIM` should only be used to initialize the browser.

```ruby
require 'webdrivers'

Selenium::WebDriver::Chrome.path = ENV.fetch('GOOGLE_CHROME_BIN', nil)
options = Selenium::WebDriver::Chrome::Options.new
options.binary = ENV.fetch('GOOGLE_CHROME_SHIM', nil)
driver = Selenium::WebDriver.for :chrome, options: options
```

**Source**

https://github.com/titusfortner/webdrivers/issues/72

https://github.com/heroku/heroku-buildpack-google-chrome#selenium