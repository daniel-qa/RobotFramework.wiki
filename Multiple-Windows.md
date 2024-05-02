# Multiple Windows

* 新分頁和獨立新視窗的差異

在处理新标签页和新窗口时，handles 的控制略有不同。虽然它们都是通过 Get Window Identifiers 关键字获取窗口句柄列表，但是在某些情况下，它们的使用可能略有差异。具体取决于你如何在浏览器中打开新标签页或新窗口。

* 新标签页：

当你在浏览器中打开一个链接并创建一个新标签页时，**新标签页与原始窗口共享同一个浏览器窗口句柄。这意味着你无法仅通过窗口句柄来区分它们**，因为它们的窗口句柄相同。

在这种情况下，你需要使用其他方法来识别和操作新标签页，比如通过在标签页之间切换。

* 新窗口：

当你在浏览器中打开一个链接并创建一个新窗口时，每个窗口都有一个唯一的窗口句柄。在这种情况下，你可以使用窗口句柄来区分和操作每个窗口。

你可以使用 **Get Window Identifiers** 关键字获取所有窗口的句柄列表，并使用它们来**切换到指定的窗口、执行操作**等。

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
