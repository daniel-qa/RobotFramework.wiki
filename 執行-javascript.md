### 執行 javascript
```
Execute JavaScript    document.querySelector('.ivu-upload-input').value = 'D:\daniel\Pictures\Princeton.jpg';
```

### arguments[0].click()
```
    ${ele}    Get WebElement    css=.list-view .exercise-item .ivu-icon-md-create
    Execute Javascript    arguments[0].click();     ARGUMENTS    ${ele} 
```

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


