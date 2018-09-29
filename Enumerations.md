To add an enumeration two extra lines are required.  The first defines the enum attributes and the second how each item in the enumeration will be created.

Keywords **Enum** and **Template** must always appear together or not at all.  

The example below shows an enum definition with all options specified.

![Detail Enum1](https://github.com/dannyquinn/domainvalues/blob/master/Images/Wiki/Enum1.png)

The resulting code file...

![Detail Enum2](https://github.com/dannyquinn/domainvalues/blob/master/Images/Wiki/Enum2.png)

#### Enum 

Enum accepts between one and four parameters.  The order is not important but the name of the enum is required.

![Detail Enum3](https://github.com/dannyquinn/domainvalues/blob/master/Images/Wiki/Enum3.png)

The flags parameter adds the [Flags] attribute to the enum to allow bitwise operators.

The base type can be specified as another parameter.  The default value is <span style="color:blue">int</span> as the base type.

Valid types are <span style="color:blue">byte</span>, <span style="color:blue">sbyte</span>, <span style="color:blue">short</span>, <span style="color:blue">Int16</span>, <span style="color:blue">ushort</span>, <span style="color:blue">int</span>, <span style="color:blue">Int32</span>, <span style="color:blue">uint</span>, <span style="color:blue">long</span>, <span style="color:blue">Int64</span> and <span style="color:blue">ulong</span>.

The remaining parameter is the access modifier.  This is either <span style="color:blue">public</span> or <span style="color:blue">internal</span>.  The default is <span style="color:blue">public</span>.

As mentioned, order is not important and the following is valid.

![Detail Enum4](https://github.com/dannyquinn/domainvalues/blob/master/Images/Wiki/Enum4.png)

#### Template 

Template determines how each item in the enumeration is created.

Each item in the template must be a valid name from the column list.

For a basic enumeration use... 

![Detail Enum5](https://github.com/dannyquinn/domainvalues/blob/master/Images/Wiki/Enum5.png)

Which creates...

![Detail Enum6](https://github.com/dannyquinn/domainvalues/blob/master/Images/Wiki/Enum6.png)

to add initializer values...

![Detail Enum7](https://github.com/dannyquinn/domainvalues/blob/master/Images/Wiki/Enum7.png)

or to add a description...

![Detail Enum8](https://github.com/dannyquinn/domainvalues/blob/master/Images/Wiki/Enum8.png)

and for a description and initializer...

![Detail Enum9](https://github.com/dannyquinn/domainvalues/blob/master/Images/Wiki/Enum9.png)

Finally, the product table defined below has no columns that are suitable for creating an enumeration.

ID cannot be used as it starts with a number, and ProductName contains spaces.

![Detail Enum10](https://github.com/dannyquinn/domainvalues/blob/master/Images/Wiki/Enum10.png)

In this case create another column with a suitable enumeration name and put an asterisk immediately after the column name.

![Detail Enum11](https://github.com/dannyquinn/domainvalues/blob/master/Images/Wiki/Enum11.png)

The asterisk lets the parser know that this column should be ignored when creating the sql file.  Only ID and ProductName will be created in the sql file.

![Details Sql1](https://github.com/dannyquinn/domainvalues/blob/master/Images/Wiki/Sql1.png)


