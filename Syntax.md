### Basic Syntax

As a minimum a template must consist of the following elements.

![BasicStructure](https://github.com/dannyquinn/domainvalues/blob/master/img/Syntax1.png)

The entire document is case insensitive except for the data values which will appear in the merge statement as they are entered.

**Comments**

Comments can be used in the file by starting a line with the hash (#) character.  Note - comments at the end of lines is not supported.

![Comment](https://github.com/dannyquinn/domainvalues/blob/master/img/Syntax2.png)

**Table**

Table must be the first keyword in each block.  It expects a single parameter, the name of the table that the merge statement will target.  The parser will validate that the parameter exists but not the parameter itself.

![Table](https://github.com/dannyquinn/domainvalues/blob/master/img/Syntax3.png)

For example the following are all valid.

```
Table [dbo].[Test]
Table Test 
Table My Test 
Table [My Test]
```

Just because the name is valid in the template doesn't mean that it will be valid in the SQL statement.  In the above "Table My Table" would not be accepted by SQL Server.  

Errors like this will be caught when the database project is compiled or when you attempt to publish the database.

**Key**

The *Key* keyword must always follow the *Table* keyword.

The merge statement needs to know how to compare the data in the file to the data in the target table.  Key expects at least one parameter but you can specify multiple key values if needed.

Separate each key value by a space.  

![Key](https://github.com/dannyquinn/domainvalues/blob/master/img/Syntax4.png)

The parser will check that each key value is unique and exists in the header row of the data block.  Note - the validation does not start until the header row in entered.

![Key](https://github.com/dannyquinn/domainvalues/blob/master/img/Syntax5.png)

**Data**

Data is just a placeholder keyword.  There are no parameters for this keyword and adding one will result in a validation error.

![Data](https://github.com/dannyquinn/domainvalues/blob/master/img/Syntax6.png)

This keyword tells the parser that the next line contains the header row (or column list).

**Header Row**

The Header Row contains a list of the columns to include in the merge statement.  Each column is separated by a pipe character (|).

![Data](https://github.com/dannyquinn/domainvalues/blob/master/img/Syntax7.png)

To include a pipe character as part of a column name, escape it (\\|).

![Data](https://github.com/dannyquinn/domainvalues/blob/master/img/Syntax8.png)

Each column name should be unique.  A validation error will occur for any duplicate columns names.

![Data](https://github.com/dannyquinn/domainvalues/blob/master/img/Syntax9.png)

**Data Row**

Immediately following the Header Row add the data rows.  Again each item is separated by a pipe.  The number of items must match the items in the header row.

After any number of *Data Row* items you can repeat the headers an below.

![Data](https://github.com/dannyquinn/domainvalues/blob/master/img/Syntax11.png)

As with the header row you can escape pipe characters to have them be treated as part of the data instead of a separator.

### Enumerations 

To include an enumeration in the output you need to add two additional keywords to the template file.  These keywords *Enum* and *Template* must be placed between the *Key* and *Data* keywords.  Both keywords need to be used and they need to appear in the correct order (*Enum* first, followed by *Template*).

**Enum**

Enum expects at least one parameter, the name of the enumeration as it will appear in the code file.

![Enum](https://github.com/dannyquinn/domainvalues/blob/master/img/Syntax12.png)

On the same line you can also add the following parameters.  All parameters need to be separated by a space.

*Access Type*

This can either be *public* or *internal*.  If not specified then the default is *public*.

*Base Type* 

The type the enumeration should inherit from.  If not specified then the default is *int*.

Acceptable values are...

- byte
- sbyte
- short
- Int16
- ushort
- int
- Int32
- uint
- long
- Int64
- ulong

*Flags*

The flags keyword add a Flags attribute to the enumeration.  

The order does not matter and the following is considered valid.

![Enum](https://github.com/dannyquinn/domainvalues/blob/master/img/Syntax13.png)

**Template** 

The Template keyword is used to describe which data items to use for each enum member.  An enum member will be created for each data row in the template.

The example below demonstrates another feature.  In the sample data none of the columns contain values that are suitable for an enum member.  To solve this, add another column and end the column name with an asterisk.  This tells the parser to exclude this column when creating the SQL merge statement.

![Template](https://github.com/dannyquinn/domainvalues/blob/master/img/Syntax14.png)

You can specify an initial value for each member with the following.

![Template](https://github.com/dannyquinn/domainvalues/blob/master/img/Syntax15.png)

And you can add a description.

![Template](https://github.com/dannyquinn/domainvalues/blob/master/img/Syntax16.png)

*It is also valid to have a description and member name without the member init value.*

![Template](https://github.com/dannyquinn/domainvalues/blob/master/img/Syntax17.png)

### Document Level Options 

There are three options that you can specify at the top of a document that change behaviour.  These are *Space As*, *Null As* and *Copy Sql To*.

**Space As & Null As**

By default, the SQL parser treats an empty or blank cell as null rather than an empty string.  To have the SQL generate a space rather than a null, enter *$space* in the cell.

To have the parser treat blank cells as spaces you can add the line 

```
Space As Default
```

To the top of the file.  If this option is specified and you want to include a null value, use $null.

As well as specifying default you can also pick a custom token to represent a space.

```
Space As MySpaceToken
```

When using a custom token the default null behaviour remains the same.

You can also set a custom token to indicate null values 

```
Null As MyNullToken 
```

Both of these keywords are optional but if they are included, *Null As* has to be the first line in the file followed by *Space As* and both must appear before a *Table* keyword.

**Copy Sql To** 

On the [Getting Started](Getting Started) page is an example that shows how to link the SQL file to a database project.  This works perfectly well and the *Copy Sql To* keyword simply offers another way of doing things rather than fixing a problem.

*Copy Sql To* will create a copy of the SQL output and the location specified.  Note - this location must be a valid solution item not just a location on disk and it must be a folder.

For example 

```
Copy Sql To Sample.Database\Scripts
```

Creates a new file in the Scripts folder of the Sample.Database project.  The paths are relative to the solution.

If you change the content of the template and save the file both copies of the SQL file will be updated.  Also, renaming the template file will rename the files associated with it include this copy.

One thing to note - If you delete the template file, a copied file will not automatically be deleted.  This must be done manually.

As with the *Null As* and *Space As* keywords, *Copy Sql To* is optional but if it is used then it must appear after any *Null As*, *Space As* lines and before any *Table* keywords.






