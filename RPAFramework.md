## rpaframework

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