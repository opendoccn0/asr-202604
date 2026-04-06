# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p82-P82-为InnoDB引擎在ALTER-TABLE中调优--BV1QMAgzBE2F_p82-

Hello， how are you guys Well， in today's class， we're going to talk about another tip。

 another tip that a class is some kind of static content， let's say more Want that。

Is how you will modify a table with Alar table？And if it has millions of contents， millions of lines。

 it can cause some kind of problem。Some kind of overloading the action of your IO， your input output。

 your HD， thus generating a lot of。Slowness and can crash applications， systems， etc。So guys。

 one way we can deal with this is to use AlarT。With direct changes using change commands。

 it can be column changes， index changes。When adding an index like that。

 how can we do this on our MySQL's official website？



![](img/026f653da534615683c52d9b7ac560fc_1.png)

He has some types of databases here， examples so we can work with them。So， for example。

 we have a database calledEmployees， it's not there on GitHub itself either。

You can see it there on GitHub itself， and in it we have some interesting types of databases with some of the most interesting types of content。

Used So here we have some interesting content that we can use in our candidates。



![](img/026f653da534615683c52d9b7ac560fc_3.png)

My SQL， so first of all， let's do a GitHub here。Let's give it a GitHub， let's take a clone。Actually。

 right， we clone here in the GitHub repositories。

![](img/026f653da534615683c52d9b7ac560fc_5.png)

Or if you don't know how to do it， you can copy the zip download link here and do it。



![](img/026f653da534615683c52d9b7ac560fc_7.png)

Here is the link to your database file。Well guys， once that's done， after downloading it。

 we'll go into our database and。Diectctory bank name and we have these files here。

The file we are interested in is this one， SQL。So let's get this file。

 let's throw it into our database in our MySQL with the same database with the same name。

So to use less， you have to copy that same name。So we are necessarily creating a database with this name here employees。

We throw it in there， then it will create the database， it will start the engine， it will be。

Of Type NODB， which is the default， which is the default in our MySQL database will load all the。

Tables， departments， employees in short， they will load everything and then we will enter the kitchen。

And perform a modification here。This is valid not only for this type of modification。We'll show you。

 but for any type of configuration。This is one of the ones that catches the most。

 show databases databases。Let's use employees and this data here employees show tables。

If you want to view the tables， we have some interesting tables and the most important is employees。

We have here 100 megabytes of just this type of file， here our database and people in parallel mode。

 let's open another one， another terminal of ours。MySQL So I have two terminals here。

 MySQL is two lines in our MySQL。So that we can perform the change time between one and the other。

 we want to do it here。So I'll even paste this command here。So let's do the table alter。

So whenever you are going to change any type of table， especially large， huge tables。

A few million contents， as I said， right， it can cause slowness on your HD with a lot of activity。

Of I so this can generate a lot of slowness in your database and consequently hinder a lot of。

Your systems， applications， among others， so what are we going to do instead of us and in the traditional way？

How to change a table type？First， a new table is created with the modified definition。

 copying all the data from the original table。And then finally switch to the newly created one。

So it modifies to an original， this can cause a lot of trouble。

Because you have to create two types of tables。So you have to have more disk space and the copy of the president's on disk。

You have to fill up with the remaining space， otherwise you may further harm your system。

It's there too； there are people who think that MySQL has this type of configuration here。

 which is another tip for you to perform。A type of alteration in your altar table。So guys。

 we can stop this in this case you have to work with NODB So guys， what do we need to do？

We can make all these modifications at once。That's us。We save time and also wear and tear on your HD。

So what are we going to do， let's first add a new column， the Al table command。😡，All good。

 and then we'll add a new index to the second one。So let's combine both into a single statement。

As always， the after command。So that's what's interesting。Press enter and here is our other table。

Let's put on a show for process。Here， then again， it shows you the commands that are being used。

So here it shows you the time that is being used here that is performing it。Employees Dce banked。

 the command is a query， and here is the complete command Al table， so that we can change the state。

 it shows you that you are changing a table。So changing tables means a lot of wear and tear In this case it took about 69 halves。

 but you can perform this on different types of machines。Mainly by slower machines， more machines。

Machines with lower processing， so this is a very interesting tip。Now it's over here。

Arm My SQL state is empty。We have nothing left。So guys， that's it， without changing a database type。

 always do it with the after command。Because then you can do more than one operation with a single command。

Just that。You save time and get much better performance from your MySQL database。



![](img/026f653da534615683c52d9b7ac560fc_9.png)

How are you guys， so that's it Hus to all。