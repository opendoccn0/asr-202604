# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p149-P149-使用mongorestore进行不同类型恢复--BV1QMAgzBE2F_p149-

Hello everybody How are you guys Well， one more class here and we'll work on restoring our files from our backups。

And we're going to work with several different types of backups。

Backups are a very simple subject too， but it is very essential that you know all of them practically Okay。

 so the first thing we're going to do is connect our MongoDB1 let's create。

Let's create any database here。Let's make an insertion here that doesn't exist。

So we can work here with the database here， we will insert approximately 1。

000 documents here randomly。Random and let's back it up。So we can see how it works。

 so let's come here， give an edit。It's very simple， we're backing up the database as we saw。

 and also restoring it even more。So let's see here how to make the backup first。

 let's give it an upgrade。In the case of the table problem。

 the scan backups dumps and we will now do our restore with Mongo。

Restore So what's it like How does it work if Mongo restorestore command drop？

Let's drop all the ones that already exist。All the databases that already exist。

 and we will know about all of them， very simple。So here it is， look。

 if you go and see here in our command here。He will prepare all the collections， right。

 so we can do the restorations。It will read all databases OK。

 I have them all and I'm going to make a copy and restore them all。If you have index。

 also all collection settings， all documents you can see。Here look。

All documents were made successfully。They were all saved。All of them。All collections。

So all this is all saved。All directly。If you want to see， for example。

 more verbosity in your Mongo store and don't want to actually do。Restoring data。

 then we have a very interesting command， which is this one。The store， thus bringing the。

Who does what， basically it is very useful when you want to double check the integrity of your data and。

Of your restore parameters to be restored， but it doesn't。In fact。

 it does not actually restore the data itself。So it's a preview of what's going to happen。

 if some kind of error is going to happen， if it's going to happen。Some kind of problem。

So you can see here all the settings， all the collections， databases， etc。If you want to see， right。

 beforehand what the result will be， if there will be any kind of error。

 if there will be some kind of problem， so this is very useful indeed。

 so he dribbles or he just does the restore test here， but he doesn't actually restore。

I use the data Okay， so it's another type of configuration here so you can restore， for example。

A specific database or collection。So for example， you want to restore just one database。

 then you use the MongoDrop command。Less sees less the directory where your files are。

Of Re and S include。That is， we will include only the mock Data database and only the mock Data collection。

Okay， so everything else， all other databases， all other collections will be deleted。

Then everything else will be deleted。If you want， for example， to work with exclusion。

 there is also another very interesting one。Then which command are you going to use。

 the same command as the In will be the exclude， so you will exclude。For example， I want to save。

 I want to restore all databases except this database。Here。

 which is a local data and accept this collection here， so you can see here。

Then I did our restoration。You can see that even the command itself。

 it even takes a little longer because it will redo the restoration of all the databases。

Except what we have predetermined。So here's the drop， C。

 so it won't copy any kind of configuration that I don't want。So guys， so if you want， for example。

 to restore just one database， for example。And from one collection only。Then you use it， for example。

 I want to back up only one database from a specific collection for example。

You can use the M and Cisco or the asterisk here。What would that be， all all collections？

I want to make that database mock data。So you can do it too。So this asterisk here is a wild card。

It determines generic things。Oh， so that's very useful too All right now guys。

 so we can restore our data。From one collection or database to another， for example。

So what can you do？You can use a very similar configuration， which is iCloud。

 but in the end you will change。The configuration name。

So how does it work here I will use the Restore directory where our cloud database files are。

We will perform a restore of the database and the mock data collection。Beauty。

 but we're going to change it。Let's change the database name from data to DB2， for example。

Will the collection be maintained or not， you can also change it too。

 if you want to change the name for that database and that。Collection2， you can too。

So let's see how it turned out。So the database is DB2。Let's give it here， let's put on a show， show。

DBS。Is DB2 seeing this？Give a user here， DB2A show Collections。Do you see here mock data。

 so this is what we visualized that we did here， our backup， our restoration。Sorry， so this here。

 you can see it's the same thing， so this restore utility is very useful for you to create an interesting collection as well。

Or， if you want， for example， to do or restore to restore data from backups of several。

Collections for a new collection。A new collection that you don't have。So how does it work here？

Then you can come here and give this command here。Very interesting。

So let's back up this NS include mock data， let's front， that is， download the mock data。

With names so that data copies off with names。So we will generate a new and a new configuration and a new collection of new name from the same database。

Mock Data data。So here finishin Restore mock data， here are our documents and you can even view them。

Let's give the command Mongo Day use mock data here so we can visualize it here and let's put on the show。

Collections， you can see that in the same database。Here is the copy off。

You are seeing a copy of this collection here。Just with a different name。But it's exactly the same。

The same thing。You can even give copy find for you to view。😡，Here。😡。

Do you see that copy find or does the same thing for you to see here？Let me show you here。

It's the same thing here。You can see it here。Exactly the same thing， inclusive O object ID。C。

 from one to another。Okay， it was an identical copy， only the name of our collection has changed。

So that's it， this is a very interesting， very simple class for you to work with restorations in your MongoDB。

 questions should only be asked on the course forum and they will be answered Hus to all。



![](img/502a6a7d1c08f6ea1eda86660f48f788_1.png)

![](img/502a6a7d1c08f6ea1eda86660f48f788_2.png)