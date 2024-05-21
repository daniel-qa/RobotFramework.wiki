### 執行 javascript

* 清除輸入框

```
xecute JavaScript    document.querySelector('.input-field').value='';
```


* DOM XPATH 點擊
```
Execute JavaScript  document.evaluate('//label[@title="問卷"]', document, null, XPathResult.FIRST_ORDERED_NODE_TYPE, null).singleNodeValue.click();
```

* DOM CSS 點擊

```
Execute JavaScript  document.querySelector('.sc-container .stu-mgt-header .tab-box .pane:nth-child(2)').click();
```

* DOM **querySelector()** Method
```
# Execute JavaScript to simulate clicking on an element using CSS selector
Execute JavaScript  document.querySelector('button[id="myButton"]').click();

# Alternatively, using CSS selector directly
# Execute JavaScript  document.querySelector('button#myButton').click();
```

```
Execute JavaScript    document.querySelector('.ivu-upload-input').value = 'D:\daniel\Pictures\Princeton.jpg';
```

* 移除屬性

> removeAttribute()

```
Execute JavaScript  document.querySelector(".lock-mask").removeAttribute('class');
```


### arguments[0].click()
```
    ${ele}    Get WebElement    css=.list-view .exercise-item .ivu-icon-md-create
    Execute Javascript    arguments[0].click();     ARGUMENTS    ${ele} 
```

### 下拉頁面

```
    Execute JavaScript    window.scrollTo(0, document.body.scrollHeight)
    Sleep    2s  # 等待捲動完成，可以根據情況調整等待時間
````

### 重新載入頁面

```
Execute JavaScript    location.reload()
```

### 模組化 keyword

```
*** Test Cases ***
Execute MyJS_Click    XPATH=//input[@value='A']
```

```
*** Keywords ***
MyJS_Click
	[Arguments]    ${myelm}	
	${ele}    Get WebElement    ${myelm}
        Execute Javascript    arguments[0].click();     ARGUMENTS    ${ele} 
```


