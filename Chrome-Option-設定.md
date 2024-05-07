
https://jolivehodehou.medium.com/how-to-download-file-using-selenium-python-6a31e3530f40

# Chrome Option 設定  

```
#Google Chrome
       options = Options()
       prefs = {"download.default_directory" : PATH}
       options.add_experimental_option("prefs",prefs)
       self.driver = webdriver.Chrome(options=options)
```