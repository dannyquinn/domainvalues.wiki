At a minimum, a template must consist of the following elements.

![Detail Block1](https://github.com/dannyquinn/domainvalues/blob/master/Images/Wiki/Block1.png)

This is called a block.

The entire document is case insensitive.

#### Comments

Comments can be used in the file by starting a line with the hash (#) character.  

![Detail Comment](https://github.com/dannyquinn/domainvalues/blob/master/Images/Wiki/Comment.png)

#### Table 

Table must be the first keyword in each block.  

![Detail Table1](https://github.com/dannyquinn/domainvalues/blob/master/Images/Wiki/DetailTable1.png)

Table expects a single parameter, the name of the table that the data will be pushed to.

The parser will validate that the parameter exists.

![Detail Table2](https://github.com/dannyquinn/domainvalues/blob/master/Images/Wiki/DetailTable2.png)

#### Key 

Key always follows Table.  When creating the sql code the key is used to determine if a row should be created, updated or deleted.

Key expects at least one parameter

![Details Key1](https://github.com/dannyquinn/domainvalues/blob/master/Images/Wiki/Key1.png)

To provide multiple key values, separate each one with a space.

![Detail Key2](https://github.com/dannyquinn/domainvalues/blob/master/Images/Wiki/Key2.png)

The parser checks that each key is unique.

![Detail Key3](https://github.com/dannyquinn/domainvalues/blob/master/Images/Wiki/Key3.png)

#### Data 

Data is just a placeholder keyword that lets the parser know that the next row contains the column names.

There are no parameters for this keyword.

![Detail Data](https://github.com/dannyquinn/domainvalues/blob/master/Images/Wiki/Data.png)


On the next line a list of the columns used by the sql statement and to create the enum.  Each column is separated by the pipe character (|).

![Details Column1](https://github.com/dannyquinn/domainvalues/blob/master/Images/Wiki/Column1.png)

Names must be unique.  

At this stage the parser will check to see if the parameters following 'Key' exist in the column list.  

![Details Column2](https://github.com/dannyquinn/domainvalues/blob/master/Images/Wiki/Column2.png)

After the column values comes the data. 

Each time the pipe character is pressed the table will realign the data to ensure it stays readable.

![Details Column3](https://github.com/dannyquinn/domainvalues/blob/master/Images/Wiki/Column3.png)

If there are lots of rows of data then the column headers may not be visible, making it difficult to know what each column represents.

![Details Column4](https://github.com/dannyquinn/domainvalues/blob/master/Images/Wiki/Column4.png)

The column headers can be added again to make reading easier.

![Details Column5](https://github.com/dannyquinn/domainvalues/blob/master/Images/Wiki/Column5.png)

This can also be used to group related data.  In the next example, by CategoryID.

![Details Column6](https://github.com/dannyquinn/domainvalues/blob/master/Images/Wiki/Column6.png)

To use the pipe ('|') character as part of the data instead of a separator, use \\|

![Details Column7](https://github.com/dannyquinn/domainvalues/blob/master/Images/Wiki/Column7.png)

To add related data to several tables, create many blocks in the same file.

![Details Column8](https://github.com/dannyquinn/domainvalues/blob/master/Images/Wiki/Column8.png)

