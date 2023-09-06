https://robocorp.com/docs/languages-and-frameworks/robot-framework/while-loops

# While 迴圈

* 簡單範例
```
WHILE  ${Frue} == ${True}
	Log    Demo
END
```

* 判斷元件是否存在範例

````
    ${element_present}=    Set Variable    False
    Log    Value of my_variable is: ${element_present}
	
	Log    判斷下一題按鈕是否Enable
	${element_present}    Run Keyword And Return Status    Page Should Not Contain Element    css=.pageCtl2 button:nth-child(2).disable	
		
	WHILE  ${element_present} == ${True}
		
		Log    依題型判斷作答
		依題型判斷作答
		
		Log    下一題
		下一題		
		
		Sleep   3s		
		Log    判斷下一題按鈕是否Enable
		${element_present}    Run Keyword And Return Status    Page Should Not Contain Element    css=.pageCtl2 button:nth-child(2).disable
		
	END
	
	Log    交卷
	交卷
```