# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p49-P49-克隆与临时表--BV1QMAgzBE2F_p49-

Hello， all students。Well， our class today is very interesting。

 let's talk about clones and temporary tables in our MySQL。

 and we know people that it is necessary for us to work with cloning tables because it makes things much easier if you want to use the same structure。

 for example， you want to make or even make a backup。In quotes， so you can keep a table。

So if someone comes to remove the old one， then we can clone it very simply。So for example。

 you can here we will use the show tableable Test database to show the tables already created。

We have the middle and expert profile members， but we can test any of your preference。



![](img/262708ef638ed3b51d9f3601047bc1fe_1.png)

To create people， what do you have to do， create a table using the Create T command。

The name of the table you want to be created like I。e。 How。

So this word like an English would be liked。That is as equal， the middle。

And then we obviously don't have table too。But we can clone one using the Create tableable command。

 half2 like half， you're using the table show here。Medium2 was created。

 but it doesn't have any kind of content。Select the asteriskis Go from。

Half a semicolon It doesn't have any kind of content， we only copy the table structure。

If you want to insert some type of content or clone it， so to speak。

 you need to enter the insert into command。Then insert into select asterisk from middle。



![](img/262708ef638ed3b51d9f3601047bc1fe_3.png)

You can use where to restrict what you want to clone。



![](img/262708ef638ed3b51d9f3601047bc1fe_5.png)

So always use the ID to make it easier or the primary key of your tables sky。

Or you use where sourceurce user equalsGN for example， then you can use Select。

 obviously it will take all the data exactly the same from one table to another without any problem。



![](img/262708ef638ed3b51d9f3601047bc1fe_7.png)

![](img/262708ef638ed3b51d9f3601047bc1fe_8.png)

![](img/262708ef638ed3b51d9f3601047bc1fe_9.png)

So you can do that and test it out。Using Uber if you want， for example， to use Test1。



![](img/262708ef638ed3b51d9f3601047bc1fe_11.png)

Then you can copy， you can choose a column for you to copy。



![](img/262708ef638ed3b51d9f3601047bc1fe_13.png)

It's usually like I said。

![](img/262708ef638ed3b51d9f3601047bc1fe_15.png)

The primary key or id。So it's very simple for you to clone one table with another。

So if you want to create a table temporarily， that is， it is temporary and expires。

Automatically we have several types of syntax for you to create。

 I'll even leave here for you the link to our reference for today's class。

Then you can use the command， createate temporaryary table， table name， and enter here。In bracket。

To our columns， if you want to separate between commas， that's fine or some existing table。

 for example， create。Temporary Table New Table like original table。

 what is the advantage of using this type of command？😡，O create temporary table。And there are many。

 okay， because you can， for example， have a table hidden from the original table。

For the duration of its existence， so you can also create a copy of an already created table。

 or if you come to do。A backup in quotes to make a backup。

 because if you make a mistake in the original table or even delete it。

Content write people who shouldn't do this， it's very helpful that you do this。

 so you clone a table from the original to save it and when you go to edit the original table。

You can't or there may be some kind of error， especially in the program。No De drop command。Anyway。

 and it could cause some kind of problem， and for you to recover only with backups。

There is no way you can do this or create a temporary table。

 so this is the biggest advantage of using Create temporaryary table。So， for example。

 let's go to testing， let's create a temporary table in the middle of the original table。

 half from half。We will create。Technically， a temporary table can have the same name as a permanent table。

No problem at all， then you can use the count command to see if it really is the same。



![](img/262708ef638ed3b51d9f3601047bc1fe_17.png)

Okay， so let's give the delete command。For example， someone is going。

 did some guy there delete everything？

![](img/262708ef638ed3b51d9f3601047bc1fe_19.png)

Then despair struck his heart。No， guys， we have a clone table because if you do a drop。

 obviously a select on the middle table。Nothing will appear， right， we have 16。



![](img/262708ef638ed3b51d9f3601047bc1fe_21.png)

Now we have nothing left， but we did a drop table and went back to the select count。



![](img/262708ef638ed3b51d9f3601047bc1fe_23.png)

Look here She came back， so look here the biggest advantage of using it will be using it。

 so although tables are created like Create T， it has the best benefits。



![](img/262708ef638ed3b51d9f3601047bc1fe_25.png)

We just talked and we have some types of observations， such as"You cannot create a。

Second temporary table with the same name， OK， no way， it won't give an error。

 and if you want to do that， you have to discard the first one。

And some APIs in mySQL support persistent connections or pulse connections。

 and this prevents the temporary。Be discarded。So this is very commonly used by most database administrators。



![](img/262708ef638ed3b51d9f3601047bc1fe_27.png)

Okay， that's the key。The temporary keyword is useful if a temporary table has already been dropped。

To avoid， let it be to avoid the fall。From any type of temporary table that has the same name。

 All right guys， so you can use the Drop table command。So the key， the key word， right， let's say。

Our main tip is to use Drop temporaryary table if exists， so you do this to avoid the drop。

From any permanent table that has the same name。So guys， that's it， a very interesting tip。

 you can see how our clone table works。Either you can clone or you can create a temporary table。

 so there are some backup techniques or tactics in quotes。So we can preserve a table。

 since some tables are very important。So if you are going to delete some kind of table in your MySQL。

 without any kind of copy， cluster。Anyway， backup， that's it， right guys。

 so we know that the D deletete command。Anyway， you have to be very careful when deleting any type of data in a database。

So that's it， let's move on to our next lesson in the MySQL course。

Questions and doubts are always on the course forum， folks， hugs tall。



![](img/262708ef638ed3b51d9f3601047bc1fe_29.png)