* RF 中執行 javascript ，使用 querySelector 進行 DOM click
```
# Execute JavaScript to simulate clicking on an element using CSS selector
Execute JavaScript  document.querySelector('button[id="myButton"]').click();

# Alternatively, using CSS selector directly
Execute JavaScript  document.querySelector('button#myButton').click();
```

### 使用CSS選擇器來找到並點擊"Login"按鈕
```
Click Element    css=#loginButton
```

### 使用XPATH選擇器來找到並點擊"Login"按鈕
```
Click Button    xpath=//button[text()='Login']
```

### CSS Select 語法

* [CSS Select 語法](https://github.com/daniel-qa/Web_UI_Test/wiki/CSS-Selector)

```
:first-child   ，後面不要加()，會報錯
```