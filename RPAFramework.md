## rpaframework

＊[安裝 Accessibility Insights for Windows](https://accessibilityinsights.io/docs/windows/overview/)

### RPA.Windows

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