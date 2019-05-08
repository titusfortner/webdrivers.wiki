When using [`heroku-buildpack-google-chrome`](https://github.com/heroku/heroku-buildpack-google-chrome), you need to set `Selenium::WebDriver::Chrome.path` to the path that `$GOOGLE_CHROME_BIN` points to on Heroku. This will allow `webdrivers` get the Chrome version and download the correct (compatible) `chromedriver`. 

Only use the `GOOGLE_CHROME_SHIM` to launch the browser.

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