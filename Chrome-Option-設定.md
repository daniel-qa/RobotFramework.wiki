
https://jolivehodehou.medium.com/how-to-download-file-using-selenium-python-6a31e3530f40

# Chrome Option 設定  

```
#Google Chrome
       options = Options()
       prefs = {"download.default_directory" : PATH}
       options.add_experimental_option("prefs",prefs)
       self.driver = webdriver.Chrome(options=options)
```


options：這允許您設定 Chrome 瀏覽器的首選項。

download.default_directory：允許修改預設下載目錄。預設下載資料夾將是我們的 PATH 變數中定義的路徑

add_experimental_option：允許使用者將這些首選項新增至其 Selenium webdriver 物件。

我們的 conftest.py 檔案現在應該如下所示：

```

import unittest
from selenium import webdriver
from selenium.webdriver.chrome.options import Options
 
class Browser(unittest.TestCase):
   def setUp(self):
       PATH = "/Users/macbookair/Desktop/how_download_files_selenium_python/download"

       #Google Chrome
       options = Options()
       prefs = {"download.default_directory" : PATH}
       options.add_experimental_option("prefs",prefs)
       self.driver = webdriver.Chrome(options=options)
       self.driver.get("https://www.lambdatest.com/selenium-playground/")
 
   def tearDown(self):
       self.driver.close()
 
if __name__ == '__main__':
   unittest.main()

```