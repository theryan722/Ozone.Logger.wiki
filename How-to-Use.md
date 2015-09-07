Once you have tweaked the log settings to your liking (if you changed them at all), then writing to/using the log is extremely easy.

There are five methods in the class **Ozone.Logger.Logger**:

* WriteToLog
* WriteExceptionToLog
* ClearLog
* GetLocationOfLogFile
* GetLogText

**WriteToLog** writes the specified text to the log file. **WriteExceptionToLog** acts the same as *WriteToLog* except you supply it with an *Exception*. **ClearLog** clears the log, obviously. However you have the option of displaying a time stamp of when the log was cleared (simply set the optional parameter to true.) **GetLocationOfLogFile** returns the file location of the log that is being written to. **GetLogText** returns the contents of the log file as a string.