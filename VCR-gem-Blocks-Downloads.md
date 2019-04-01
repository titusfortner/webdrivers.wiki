You may get this error when using the [`vcr`](https://github.com/vcr/vcr) gem:

```ruby
Selenium::WebDriver::Error::WebDriverError: unable to connect to chromedriver
```

This is because the request to download `chromedriver` is being blocked by `vcr`. Add the `chromedriver` download URL to the list of `ignore_hosts` to make this work:

```ruby
VCR.configure do |config|
  config.ignore_hosts 'chromedriver.storage.googleapis.com'
end
```

**Source**: https://github.com/titusfortner/webdrivers/issues/57
