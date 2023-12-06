* EX: 切換到最近新開分頁

```
    Log    切換新頁面
    ${handles}    Get Window Handles
    ${handles_count}    Get Length    ${handles}
    ${latest_index}    Evaluate    ${handles_count}-1
    ${latest_handle}    Set Variable    ${handles}[${latest_index}]
    Log    Latest handle: ${latest_handle}
    Switch Window    ${latest_handle}
```

* 取得最新 Handle (簡易版)

要获取最新的 handle，你可以使用Python的索引功能，因为Robot Framework中的列表是从零开始索引的。所以，要获取最后一个 handle（最新的 handle），你可以这样做：

```
${handles}    Get Window Handles
${latest_handle}    Set Variable    ${handles}[${handles_count}-1]
Log    Latest handle: ${latest_handle}
```

* 切換最新視窗(最簡易，待驗證)
```
    Log    切換到最近開的新視窗
    Switch Window    NEW
```

### [Switch Window](https://robotframework.org/SeleniumLibrary/SeleniumLibrary.html#Switch%20Window)

* **Arguments**
```
locator = MAIN <list> <str>
timeout = None <str> <None>
browser = CURRENT <str>
```

預設情況下，**locator** 與**視窗句柄、名稱、標題和 URL **進行比對。匹配按該順序完成，並**選擇第一個匹配視窗**。

locator是 **NEW**（不區分大小寫），則**選擇最近開啟的視窗**。如果這與目前視窗相同，則會出錯。

locator是 **MAIN**（默認，不區分大小寫），則選擇主視窗。

locator是 **CURRENT**（不區分大小寫），則不執行任何操作。這實際上只是返回當前視窗句柄。


* 切換到最近開的新視窗
```
Switch Window    NEW
```

* Ex

```
*** Settings ***
Library           SeleniumLibrary

*** Variables ***
${URL}            http://example.com

*** Test Cases ***
Switch Windows Example
    Open Browser    ${URL}    Chrome
    Maximize Browser Window
    Click Element    //a[@target='_blank']    # 假設這個鏈接會打開一個新的窗口
    Switch Window    index=1    # 切換到新窗口，index=0代表原始窗口
    # 在新窗口中執行操作
    Title Should Be    New Window Title    # 你可以確保新窗口的標題是正確的
    Switch Window    index=0    # 切換回原始窗口
    # 在原始窗口中執行操作
    Title Should Be    Original Window Title

    # 最後關閉瀏覽器
    Close Browser
```
* 取得 Window Title
```
    ${titles} =    Get Window Titles
    Log    Window Titles: ${titles}
```

* 取得目前 Window Index
```
  ${identifiers} =    Get Window Identifiers
    Log    Window Identifiers: ${identifiers}
    
    ${current_window_index} =    Evaluate    ${identifiers}.index(Get Window Handle)
    Log    Current Window Index: ${current_window_index}
```