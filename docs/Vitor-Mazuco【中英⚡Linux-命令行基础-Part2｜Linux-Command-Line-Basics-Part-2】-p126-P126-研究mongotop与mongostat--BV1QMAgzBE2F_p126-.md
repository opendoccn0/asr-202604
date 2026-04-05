# Vitor Mazuco【中英⚡Linux 命令行基础 Part2｜Linux Command Line Basics Part 2】 p126 P126 研究mongotop与mongostat [BV1QMAgzBE2F_p126]

Hello everybody Well， our class was very interesting。

We will study the Mongols and Mongol's top commands， which are two widely used utilities that。

Its objective in our world is to visualize all the statistics it has。So it's a very important thing。

 because we can more or less visualize the statistics， how many operators have crud operations？

How much memory is the cash being consumed？How many users are connected or not？

So all of this is calculated and displayed by Mgastt and Mgatop， they are commands very similar to。

Linux is own top and stats， so you can even see us。For this we need to keep our MongoDB busy。

 so we need to keep our MongoDB in sync， in constant movement for you。Be able to view the numbers。

 otherwise， just using the precise command with zero values won't help much。

But if you don't have one， then don't do this on production servers。That's okay。

 because it's not the right thing to do， so I'm going to create a JavaScript script here called ServerBy。

So you can see here the server is busy JS is a JavaScript script， he's basically people。

 it creates some types of documents， more than 1，000 documents， then it inserts them。

Then it does the update， then it gives a while。Then he deletes it。

 then it does the insert update and remove a drop， then it comes back again。

So we create an eternal while true loop。So we actually create an eternal loop in our MongoDB。

 so what are we going to do， run this script in JavaScript so we can leave it busy on our MongoDB server。

So how do we do this Age？We have to let it run forever， so just run it here。Monggo admin。

 in this case you have mandatory authentication， the name of your JS file and the box 4。Do not show。

 so as not to show it here in the terminal， so that he can run this command silently， so to speak。

Then you come here， let it run your Mongo DB。He's running this script forever。

And you finish this run。

![](img/730eeb3b7758afe310e69e8202653b98_1.png)

Let's open another terminal or another little key for your MongoDB。

Let's go back into our MongoDB and let's see here the static MongoDB command that everyone。

These commands， including the file and script， are in our classes for you to download。Mongo State。

 at least for your password of your user who wants to log into the admin Authentation database。

Then we run the MongoDB Start command， then it will show you all the main statistics that are contained in our MongoDB。

It's always updating， so we have all of the Crushes commands here。Insert， updated， deletete。

So all this is done， how many insertions， deletions， selections were used at that time。

At that time we tried the date and time， we have how much bandwidth is incoming bandwidth。

We also have here they used， how many percentages， each type of user and each type of command he is using。

We also have other types of commands here， such as oversize， the maximum size of your store， your。

Entire database of your entire MongoDB， the overall size of it。

 we also have other types of commands as well。How many commands are being executed2211221。

 so you have some very interesting information here。From your Mongo start。

 I'll even leave the links to the docs so you can study more about what each command means。

But this is cool for you to view all the main statistics of your MongoDB， so you can see here。

 and of course， we have to always keep this type of file running to really keep the server busy。

In your Mongo DB， then we are here running our commands。Let's stop here。

Now there is also the top module， which is a little more summarized， it is more generalized。

One top minus1 is the same thing as the other， just changed a Mongo top。But here in winter。

 it will show you which databases and collections are being changed。So there's the total。

We have reading and writing。We know that writing takes a little longer。

 reading is a little more basic。We are not doing any kind of reading， just writing。

 which would be the delete and remove and update。We are not using any fine command。

 here in our JavaScript script there。We have here the name of the admin database。Your bank right。

 which is there with your database that you are managing is the name of the monitoring collection。

Test， which is the name of the collection that we created at that time in our JavaScript。

We have other types of collections here。My old name。

 Ro's user system version are some default collections that are already installed when。

You use your own Mongo DB We show here how many milliseconds are being used to read and write。

And its total value。So it's really interesting for you to see if you have a larger database and more users。

 your monitoring will be greater。All right， so this is a really cool analysis for you to visualize your MongoDB Okay guys。

 so this is a very important part of any kind of network administrator or administrator。Of database。

 so that's it， let's go to the next class。

![](img/730eeb3b7758afe310e69e8202653b98_3.png)