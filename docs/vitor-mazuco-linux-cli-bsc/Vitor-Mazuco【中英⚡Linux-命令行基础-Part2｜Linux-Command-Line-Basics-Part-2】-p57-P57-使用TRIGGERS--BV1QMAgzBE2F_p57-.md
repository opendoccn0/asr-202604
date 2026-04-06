# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p57-P57-使用TRIGGERS--BV1QMAgzBE2F_p57-

Hello， how are you guys Well， today we are going to talk about triggers in our MySQL。Guys。

 for those who don't know， trigger is a storage program always associated with a table in。

 specific and is set to enable some DML statements。

As the official documentation itself is the replace， delete， or update inserts in our database。

That is， a trigger can be configured to activate before or after each row processed by the。

Commands and the trigger definition includes a statement that is executed when the trigger is activated。

So we can activate it or not。And the article can examine changing new values of a data to be inserted or used to update a。

LineSo this is also widely used， this still allows you to enforce data integrity constraints。

For example， if you want to work with a percentage value from 0 to 100。

 and we can also work with data filtering as well。So guys， it's very simple， our trigger。



![](img/9d2f23f6f851f80f18074b2c9fa7703e_1.png)

I'll even get you the syntax of how it works。I'm going to join our MySQL chat here。It's very simple。

 here we have it。Let's use the Create trigger command。The name of your trigger。

Before or after when is it activated， before or after， and the commands。

 the DML we use in our MySQL is an insert。An update， a delete on the table you want。

The name of the table that is associated with it。And the commands of this trigger。

So you do the commands she gives us here。So let's do a test here。

Let's use the Test database Let's create a table here with anyT。For example。

 like with two columns and a percentage column。Integer values in another column with the date with the date and time。

The date time， the date and time of your， of your service， theme of your server。

And now let's use our MySQL。We will use the meter or limiter command。

 which is a type of system where you tell my SQL where。Your script starts and ends。

So this is quite interesting， so we use the Create trigger command。Let's create a table。

Let's use the command before， before insert an item into your table T， then for all。

So on each line before starting， we print the timestamp。So we do a set here， then new DT。

In other words， a new type of insertion， let's say。

So we automatically provide the timestamp value for the datetime column and we have the other。

The settings here we use the command if percentage zero， that is。

 for attempts to insert a percentage value。That is outside the range of 0 to 100。

So is it either less than 0 or equal to0， or is greater than 0。

 so we always let it convert to a closer value。And close the limiter here so we can tell my SQL that everything ended well here and we can do。

Oh， insert In。We can do the insert into due sleep。In other words， take a break here。

So let's insert the values of minus2 here。30 and 120， but it's wrong。

So it will do the automatic correction here。So the value of minus2 is the closest to 0 and 0 is the closest value to 100。

120。And the 100， so here it is correct， so if someone， for example， put some kind of wrong value。

So it automatically corrects， for example， the percentage because we know that percentage is from  zero to 100%。

So we make the correction here for these types of values。



![](img/9d2f23f6f851f80f18074b2c9fa7703e_3.png)

So it's really interesting to use a trigger， something automatic。



![](img/9d2f23f6f851f80f18074b2c9fa7703e_5.png)

You already create an automatic trigger。So guys， that's it。

 I've already printed the timestamp for you here。Date and time of execution。



![](img/9d2f23f6f851f80f18074b2c9fa7703e_7.png)

So guys， that's it。Very simple for you to understand， so it's a type of program， right of storage。

I always use the DML language， which is insert or replace， delete or update， that's okay。

 that's how they work。When you are going to work with triggers， read the official documentation；

 Here is the limiter。

![](img/9d2f23f6f851f80f18074b2c9fa7703e_9.png)

Always useful too， if there is any kind of error， the limiter is always people。That's it， okay。

 you liked it and let's go to the next class。