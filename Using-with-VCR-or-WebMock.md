You may get this error when using `webdrivers` with [VCR](https://github.com/vcr/vcr) or [WebMock](https://github.com/bblimke/webmock) gem:

```ruby
Selenium::WebDriver::Error::WebDriverError: unable to connect to chromedriver
```

This is because the request to download the drivers is being blocked by them. Add the following download URLs to the list of `ignore_hosts` or `allowed_sites` to unblock them:

* Chromedriver - `chromedriver.storage.googleapis.com`
* Geckodriver - `github.com/mozilla/geckodriver/releases`
* IEDriverServer - `selenium-release.storage.googleapis.com`
* MicrosoftWebDriver - `developer.microsoft.com/en-us/microsoft-edge/tools/webdriver`

### VCR

```ruby
VCR.configure do |config|
  config.ignore_hosts(
    "chromedriver.storage.googleapis.com",
    "github.com/mozilla/geckodriver/releases",
    "selenium-release.storage.googleapis.com",
    "developer.microsoft.com/en-us/microsoft-edge/tools/webdriver"
  )
end
```

### WebMock

```ruby
allowed_sites = [
  "https://chromedriver.storage.googleapis.com",
  "https://github.com/mozilla/geckodriver/releases",
  "https://selenium-release.storage.googleapis.com",
  "https://developer.microsoft.com/en-us/microsoft-edge/tools/webdriver"
]

WebMock.disable_net_connect!(allow_localhost: true, allow: allowed_sites)
```

**Sources**

https://github.com/titusfortner/webdrivers/issues/57
https://github.com/titusfortner/webdrivers/issues/66