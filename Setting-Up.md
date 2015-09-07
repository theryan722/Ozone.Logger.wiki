While setting up the log is optional, these options are here to provide you with a level of customization.

The class used for the customization of the log is **Ozone.Logger.LogSettings**
It contains four properties:
* UseDefaultLogLocation (boolean)
* LogLocation (string)
* DisplayTimeStamp (boolean)
* TimeStampFormat (string)

**UseDefaultLogLocation** determines whether or not to use a custom location for the log file, or the default one (the default is a file called *log.txt* in the directory of the DLL.) This is set to true by default. **LogLocation** is the location of the log file that is used if the default one is not. This must include the filename. **DisplayTimeStamp** determines whether or not to display a time stamp when text is written to the log. By default this is true. **TimeStampFormat** is the format of the time stamp. This uses the [.Net Time and Date Format](https://msdn.microsoft.com/en-us/library/8kb3ddd4(v=vs.110).aspx).