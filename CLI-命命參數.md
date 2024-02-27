# CLI 命命參數

```
robot --variable OS:Linux --variable IP:10.0.0.42 my_test_suite_file.robot
```


***

Robot Framework 可以接受命令列界面 (CLI) 參數作為變數。

您可以使用 **-v 或 --variable 選項來定義變數**，並在執行測試套件時將其傳遞給 Robot Framework。

* 例如，假設您有一個名為 **example.robot** 的測試套件，您想要在執行時傳遞一個名為 **username** 的變數，您可以這樣做：

```
robot -v username:myusername example.robot
```

在這個例子中，**-v username:myusername** 將名為 username 的變數設置為 myusername。
您可以在您的測試套件中使用這個變數。

在 Robot Framework 測試套件中，您可以**通過使用 ${variable_name} 來引用這些變數**。

例如：

```
*** Test Cases ***
Example Test
    Log    Username is:  ${username}

```
這樣，當您執行測試套件時，**${username} 將被替換為您在命令列中定義的值，即 myusername**。