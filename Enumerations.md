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
