## List
* <a href="#1">1.Mac “'chromedriver' executable needs to be in PATH”</a>
* <a href="#2">2.selenium.common.exceptions.WebDriverException: Message: unknown error: failed to change window state to maximized, current state is normal</a>
* <a href="#3">3.Selenium Compound class names not permitted</a>

## <a name="1">1.Mac “'chromedriver' executable needs to be in PATH”</a>
参考https://blog.csdn.net/tymatlab/article/details/78649727

## <a name="2">2.selenium.common.exceptions.WebDriverException: Message: unknown error: failed to change window state to maximized, current state is normal</a>
Updating chromedriver to version 2.44 solved the problem for me (sort of). Don't get the error anymore, but window is maximized horizontally beyond the screen. However, the tests work.

**Option 1. Install via homebrew**

If you have previously installed it via homebrew, it has been moved to cask. So uninstall the old version:

`brew uninstall chromedriver`

Then install the new version from cask:

`brew tap homebrew/cask`

`brew cask install chromedriver`

Now you should have the new version in your path and the error is gone.

**Option 2. Download the driver**

Download the driver from

> https://chromedriver.storage.googleapis.com/index.html?path=2.44/

And place it to your path.

参考：https://stackoverflow.com/questions/52883098/webdriverexception-unknown-error-failed-to-change-window-state-to-maximized-c

## <a name="3">3.Selenium Compound class names not permitted</a>
参考：https://stackoverflow.com/questions/37771604/selenium-compound-class-names-not-permitted