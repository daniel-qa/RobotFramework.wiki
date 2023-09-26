## Desktop[](https://rpaframework.org/libraries/desktop/#desktop)

RPA.Desktop

## rpaframework

＊[安裝 Accessibility Insights for Windows](https://accessibilityinsights.io/docs/windows/overview/)
 > 適用於 Windows 的 Accessibility Insights 中的 FastPass

### [RPA.Windows](https://robocorp.com/docs/libraries/rpa-framework/rpa-windows)

```
*** Settings ***
Library    RPA.Windows
```

* **Get Os Version**

```
*** Tasks ***
Get Os Version
	${ver} =     Get OS Version	
	Log	To Console ver: ${ver}
```