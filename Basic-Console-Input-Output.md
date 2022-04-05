## Output methods
### Standard output method
In Java, we can use  
1) **System.out.print()**: Prints a string  
2) **System.out.println()**: Prints a string and then moves the cursor to a new line   
3) **System.out.printf()**: Prints a formatted string  
to send output to the standard output (screen).  

Where

* System is a class
* out is a public static field: it accepts output data.

## Input methods
The most basic input method is using the InputStreamReader with the BufferedReader class.  
One way to instantiate it is using System.in as a parameter like so:
```
BufferedReader standardInput
        = new BufferedReader(new InputStreamReader(System.in));

```
And can be used in the following way:
```
String name = input.readLine();
```

Java contains various input streams, each for a specific purpose  
Some of the input streams are the following:
* **FileInputStream**: Obtains input bytes from a file in a file system.
* **ByteArrayInputStream**: Contains an internal buffer that contains bytes that may be read from the stream. An internal counter keeps track of the next byte to be supplied by the read method
* **ObjectInputStream**: 