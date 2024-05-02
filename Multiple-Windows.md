# [Multiple Browser](https://github.com/daniel-qa/RobotFramework/wiki/Multiple-Browser)

使用多個 webdriver


# Multiple Window

一個 webdriver，操控多個 windows ( 新分頁)


***

* 切換子視窗 [#](https://qaautomation.expert/2023/05/03/how-to-handle-multiple-windows-in-robot-framework/)

* 開新分頁，切換視窗

```
*** Settings ***
Library    SeleniumLibrary

*** Test Cases ***
Open Multiple Windows
    Open Browser    http://www.example.com    Chrome    alias=window1
    Execute JavaScript    window.open("http://www.google.com", "_blank")
    
	Sleep    3s
	
	Switch Window    title=Example Domain
	Sleep    5s	
	Switch Window    NEW
	Sleep    5s
        Switch Window    Main
```


## Multiple Windows

* 新分頁和獨立新視窗的差異

在处理新标签页和新窗口时，handles 的控制略有不同。虽然它们都是通过 Get Window Identifiers 关键字获取窗口句柄列表，但是在某些情况下，它们的使用可能略有差异。具体取决于你如何在浏览器中打开新标签页或新窗口。

* 新标签页：

当你在浏览器中打开一个链接并创建一个新标签页时，**新标签页与原始窗口共享同一个浏览器窗口句柄。这意味着你无法仅通过窗口句柄来区分它们**，因为它们的窗口句柄相同。

在这种情况下，你需要使用其他方法来识别和操作新标签页，比如通过在标签页之间切换。

* 新窗口：

当你在浏览器中打开一个链接并创建一个新窗口时，每个窗口都有一个唯一的窗口句柄。在这种情况下，你可以使用窗口句柄来区分和操作每个窗口。

你可以使用 **Get Window Identifiers** 关键字获取所有窗口的句柄列表，并使用它们来**切换到指定的窗口、执行操作**等。

*  查找視窗

```
Handle Lookup Window
```
在 Robot Framework 的 SeleniumLibrary 中，可以使用 Handle Lookup Window 关键字来查找窗口或标签页的句柄（窗口标识符）。

这个关键字通常用于查找与指定条件匹配的窗口，例如标题或 URL。它会返回第一个匹配条件的窗口句柄。如果找不到匹配的窗口，则会返回一个特殊值 None。

```
handle Lookup Window    locator
```
locator：指定要匹配的窗口的条件，可以是标题、URL 或其他属性。可以使用通配符 * 匹配模糊条件。
例如，如果要查找标题为 "Example" 的窗口，可以这样使用：

```
${handle}=    Handle Lookup Window    Example
```
这将返回第一个标题为 "Example" 的窗口的句柄，如果找不到匹配的窗口，则返回 None。

## 操作指令

* This will take you to the latest window launched.
```
Switch Window  locator=NEW
```
* Use Title Switch Windows
```
Switch Window  title:New Window
```

* Use locator Switch Windows
```
Select Window    locator=Certificate
```

* Use Handles Index To Switch Windows 

```
 Switch Window   ${handles}[0]
 Element Text Should Be  tag:h3  Opening a new window  timeout=5
 Switch Window  ${handles}[1]
```
