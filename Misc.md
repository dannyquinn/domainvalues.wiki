### Running in Debug

This code requires Visual Studio 2015 or 2017, and the extensibility tools (SDK) to be installed.

Download and open the project.  

The program will not start in Visual Studio without the configuration changes below as source control does not hold these settings.

- Open the Property Pages for the DomainValues project.
- Select the debug tab.
- Set the Start Action to *Start External Program* with the value *C:\Program Files (x86)\Microsoft Visual Studio 14.0\Common7\IDE\devenv.exe* (Change 14.0 to 15.0 if using VS2017).
- Set *Command Line Arguments* to */rootsuffix Exp*
- Save and run the program.

### SQL Data Types

The parser does not know anything about the underlying table and so cannot determine which datatypes to use.  Instead the SQL merge statement is created with every data item using the nvarchar format.

This was chosen as most SQL types will implicitly convert from nvarchar. 

![Conversion](https://github.com/dannyquinn/domainvalues/blob/master/img/Conversion.png)

Image taken from [https://msdn.microsoft.com/en-us/library/ms191530.aspx?f=255&MSPPError=-2147217396](https://msdn.microsoft.com/en-us/library/ms191530.aspx?f=255&MSPPError=-2147217396)

The types that do not implicitly convert (binaries) do not seem to be a good fit for this code due to the lengths of the data usually associated with these types.  For the time being, binary types are not supported.