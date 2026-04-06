# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p152-P152-定位慢查询与操作--BV1QMAgzBE2F_p152-

Hello， everybody。Well guys， in this class we are going to do some experiments with our tuning in our MongoDB and one of them。

Is to do or try to locate the slow running queries， queries and operations， basically liked。

That works。In our class we will try to capture， that is。

 we will capture the queries with the longest execution time in our MongoDB， so when we can identify。

 for example， these queries， we can work to implement them。

Together with the database index in a more appropriate way， or we've already seen that， or even。

Even optimize our code in our application。Also， also， in addition to these two tips。

 we can also create a profile。This is what we are going to do in our class and create a profile of a database。

 which is A。Feature unavailable in our very useful MongoDB that allows you to log slow queries or operations。

And after you've registered this， we can change this creation information。

We already have about three levels in our MongoDB level0， which is the full activation of creating A。

Level 1 profile， which is for you to be able to log slow queries。It's levell2。

 which is for you to be able to record slow operations。So we have these three levels here。

 so by default profiling。Profiling for all databases is set to level zero。So how can we see this。

 we will import our mock Data database at the beginning of our class。If you didn't。

 that's okay here it is step by step， let's download our mock data file here。He has 100，000。

Documents。

![](img/f568f291ac3dae3f7121da3df9e7106c_1.png)

Let's work on it。So let's give it an import。Let's import 100，000 documents here Okay。

 let's get into our Mongo here。We will work with this database here， the mock data。

 and be able to visualize and give you account。View we have 100，00 100。

000 documents and we can also view our query profile， give the command there。

Status this and this and this type of database。So a0 would basically be what indicates the current level of profiling while the slow field。

Which is slow？It indicates the maximum execution time allowed and thousands of a second for the operations。

Shall we change this， how can we change this， Give DB7 profile level 1 which would be was？

So let's switch to levelve 1， which will log S queries and 20 which will change in。

Milliseconds the maximum execution time allowed。It's ready。Let's go here again， the status look here。

 was hass been change。A listener already， it was already。But you can also change it， it's 40。

 for example。An example here for you to visualize， so here it is。We change here。

So all operations that take longer than the slowest limit that we recorded here。

They will be registered by the profilefi creator in our database。So this is basically what it says。

We set level 1 is profile and the parameter is 20 or 40。

We've changed it here to indicate that any type of query lasting longer than 40 milliseconds must be recorded OK。

 so you can decrease this value。I don't know， it's just an example for you to see。And also。

 in addition to this， we can also see the status of our profile as well。Look here at DB status。

 there is a lot of information。

![](img/f568f291ac3dae3f7121da3df9e7106c_3.png)

And here there is a lot。But one of the most important things would be capped。



![](img/f568f291ac3dae3f7121da3df9e7106c_5.png)

Here is capped。O capped， if it is enabled， it is its maximum size。

This one is the most important if you want to change， for example， this capped。

Here you can delete our profile。This is where we have it。If there's an error， what do you do first。

 turn off our registration there。Like levell 0。And give a drop。

Then you will be able to remove something like that， let's change the carpet。Light for example。

 10 mega， which is very interesting。Then check the status again to see if it has actually been changed so that you can perform a tuning。



![](img/f568f291ac3dae3f7121da3df9e7106c_7.png)

On our profile here。

![](img/f568f291ac3dae3f7121da3df9e7106c_9.png)

Here。😡，You see here change successfully。The target is also successfully configured。

 and now the size of our systems collection is approximately 10 megabytes， but it can increase。

Here if you want Gu， that's it We did some very interesting tuning here and visualized， right。

 our configuration。

![](img/f568f291ac3dae3f7121da3df9e7106c_11.png)

And if you need to change it， anyway， if you need to change it， just come here and change it again。



![](img/f568f291ac3dae3f7121da3df9e7106c_13.png)

All right guys， so that's it， I hope you enjoyed it。Doubts， questions only in the course forum。

 Hus tall。

![](img/f568f291ac3dae3f7121da3df9e7106c_15.png)