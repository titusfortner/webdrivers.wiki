You may get this error when using the [`vcr`](https://github.com/vcr/vcr) gem:

```ruby
Selenium::WebDriver::Error::WebDriverError: unable to connect to chromedriver
```

This is because the request to download `chromedriver` is being blocked by `vcr`. Add the driver download URL to the list of `ignore_hosts` to make this work:

```ruby
VCR.configure do |config|
  config.ignore_hosts '<download-url>'
end
```
**Download URLs**

* Chromedriver - `chromedriver.storage.googleapis.com`
* Geckodriver - `github.com/mozilla/geckodriver/releases`
* IEDriverServer - `selenium-release.storage.googleapis.com`
* MicrosoftWebDriver - `developer.microsoft.com/en-us/microsoft-edge/tools/webdriver`

**Source**

https://github.com/titusfortner/webdrivers/issues/57
