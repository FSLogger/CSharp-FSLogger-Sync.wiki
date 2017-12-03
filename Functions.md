This logger script uses standard class structure with three functions only:
<br /><br />

### **Constructor**
***
Constructor function of the class which initializes the logger.<br />

### **CreateLog**
***
Function used to retrieve and flush log texts into a file. This function takes in two parameters. First is an integer for defining the log level and second is a string containing the texts to be logged.<br />

### **Destructor**
***
There is no explicit destructor function due to framework garbage collection.<br />

<br /><br /><br />
The CreateLog function flushes log on every call due to synchronous style of logging.