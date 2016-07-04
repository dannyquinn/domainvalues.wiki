**Installing the component and creating a file**

Download and install the vsix from the [Visual Studio Gallery](https://visualstudiogallery.msdn.microsoft.com/41adddea-6410-4e5f-b36b-a8c31146d6ab?SRC=Home)

Open a C# or Visual Basic project and open the new item dialog.  The Domain Values template is located in the Data category.

![Add Item Dialog](https://github.com/dannyquinn/domainvalues/blob/master/img/AddItem.png) 

Enter a name and click Add to create the item.  



**Basic SQL Template**

In the document enter the following 

```
Table dbo.Product
    Key ProductID
    Data 
        | ProductID | ProductName  |
        | 1         | ProductOne   |
        | 2         | ProductTwo   |
        | 3         | ProductThree |
```

and then save the document.

![Template 1](https://github.com/dannyquinn/domainvalues/blob/master/img/Template1.png)

When the file is saved, a new file is created directly underneath the template file.  This file contains the generated merge statement.

![Sql1](https://github.com/dannyquinn/domainvalues/blob/master/img/Sql1.png)

To use this file in a database project, create a post-deployment script as below.

![Sql2](https://github.com/dannyquinn/domainvalues/blob/master/img/Sql2.png)

There are various options when generating SQL including setting null and empty string behaviour and copying the SQL file into a database project.  See the [Basic Syntax](Basic Syntax) page for more information.


**Adding an Enumeration**

Go back to the template file and add two additional lines before the data keyword.

```
Enum Products 
Template ProductName = ProductID
```

![Enum1](https://github.com/dannyquinn/domainvalues/blob/master/img/Enum1.png)

Another file is created under the template containing the enumeration code.  The language is determined from the project.

![Enum2](https://github.com/dannyquinn/domainvalues/blob/master/img/Enum2.png)

For more information on enumerations see the [Syntax](Syntax) page for more information.



**Additional**

You can add as many templates to a file as you like.  This can be useful to ensure scripts run in a certain order, when one table is dependent on another.

![Template2](https://github.com/dannyquinn/domainvalues/blob/master/img/Template2.png)

Repeat the header column when you have a lot of data to improve readability or to categorise data.

![Template3](https://github.com/dannyquinn/domainvalues/blob/master/img/Template3.png)

