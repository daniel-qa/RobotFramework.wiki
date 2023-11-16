## [Timeouts, waits, and delays](https://robotframework.org/SeleniumLibrary/SeleniumLibrary.html#Timeouts%2C%20waits%2C%20and%20delays)

* Implicit wait 隱式等待

[Set Selenium Implicit Wait](https://github.com/daniel-qa/RobotFramework/wiki/Set-Selenium-Implicit-Wait)

**隱式等待指定 Selenium 在搜尋元素時等待的最長時間。**

[它可以透過使用Set Selenium Implicit Wait](https://robotframework.org/SeleniumLibrary/SeleniumLibrary.html#Set%20Selenium%20Implicit%20Wait)關鍵字或[匯入](https://robotframework.org/SeleniumLibrary/SeleniumLibrary.html#Importing)庫implicit_wait時的參數來設定。有關此功能的更多信息，請參閱[Selenium 文件。](https://www.seleniumhq.org/docs/04_webdriver_advanced.jsp)

有關支援的語法，請參閱下面的[時間格式](https://robotframework.org/SeleniumLibrary/SeleniumLibrary.html#Time%20format)。



## [Set Selenium Implicit Wait](https://robotframework.org/SeleniumLibrary/SeleniumLibrary.html#Set%20Selenium%20Implicit%20Wait)

```
rom selenium import webdriver

# Initialize the WebDriver
driver = webdriver.Chrome()

# Set the implicit wait time
driver.implicitly_wait(10)  # 10 seconds - adjust as needed

# Use the WebDriver to navigate or interact with elements
driver.get('https://www.example.com')

# ...perform actions on the web page...

# Close the browser window
driver.quit()
```


```

```


