https://robotframework.org/SeleniumLibrary/SeleniumLibrary.html#Handle%20Alert

# Handle Alert


```
Handle Alert			# Accept alert.

Handle Alert	action=DISMISS		# Dismiss alert.

Handle Alert	timeout=10 s		# Use custom timeout and accept alert.

Handle Alert	DISMISS	1 min	# Use custom timeout and dismiss alert.

${message} =	Handle Alert		# Accept alert and get its message.

${message} =	Handle Alert	LEAVE	# Leave alert open and get its message.
```