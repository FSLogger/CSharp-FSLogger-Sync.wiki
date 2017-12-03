This logger script is made to be simple for debugging purposes:
<br /><br />

### **Debugger**
***
For catching debug messages, just change ```catch (Exception)``` on line 41 to ```catch (Exception ex)``` and use ```ex.Message``` string on your preferred command between it's delimiter.

<br /><br /><br />
Catching error messages using this method might flush unexpected output to the log file.