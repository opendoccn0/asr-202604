# Vitor Mazuco【中英⚡Linux 命令行基础 Part2｜Linux Command Line Basics Part 2】 p117 P117 使用TTL索引实现文档过期 [BV1QMAgzBE2F_p117]

Hello， how are you guys Well， in our class today we are going to work with inspirations from documents with the TTL Inex in our world。

 it's actually one of the most interesting features in MongoDB， because it automatically manages to。

 expire certain types of documents in collections after a predetermined time interval。In our MongoDB。

 this is very useful when we want to delete some older data types from。A certain period， or。

 for example， creating a temporary password for a user of some。System of some application。

 so this is very useful in our database and it already comes with this。

We already have commands with this by default， so we have to work with a kind of a collection。

So we have to deal with a set of commands in JavaScript。But we've already made that easier。

 we created a file for you there which is in our additional resources for you to download。

Come on guys， create a function that within this function contains several types of commands in JavaScript。

What he's going to do here， all the necessary configuration for us to be able to create documents。

Let's just keep three documents in any collection here and let's see it being deleted over time。

Of seconds， then it automatically turns off。Our MongoDB has native commands that perform this type of function。

So let's get here guys， our JavaScript TTL file and data。

 so we're going to come here and get this function。We have two functions in this file。

Be careful not to take on both functions。Let me paste it here then it is a function similar to this one。

The Add TTL data text function。So they are actually several types of commands， okay。

 with him it's kind of mixed。Functions commands。Comalm JavaScript and commands with MongoDB。

 so here we have a print first， so we can print here， print a message later。It starts here。

 the new data client then drops it here。So it will delete the TTL Test drop collection if it exists。

 obviously， then he creates a document here OK， he's going to create the three documents here。

 so I've already created the ID for you here。Equal to 1 ID equal to 2 and the ID equals 3 What's inside it doesn't really matter because it's just the date。

 the current time。So you can see here subtracted here。

4 minutes minus3 minutes The current date time is minus2 minutes from the current time。

So you can see that there is even a comment here to help。What does this type of document mean。

 then it ends here？With the other doc。Mus two minutes， and then he ends here with an insert。

Look here， it calls the Doc variable and it inserts all three of these documents here in the TTL collection。

Then he will give the print here， he calls the print here。

 and this doesn't make any difference either， then he sends it to you here， at the end。

 use the command for you， so we can create the index command。We have the index command。

It's a command， so to speak， it's old， but it's adaptable to MongoDB with new versions。

But remember that the version itself is the createate indexd version。

 so you can switch to the Cate index version or still use the obsolete index version。Okay。

 so you can press enterter here and now we're going to have to call this function here。

So you come here， grab your terminal， call the Add TTL Test data function press enterter。

Then he shows you what he painted。The texts we create。And now， in order to finish。

 we have to create this type of index。Okay， but what's the difference here here we have the index with unique numbers。

 just with the creation date and the novelty。Here it is， look。The Spirit of Seconds Command。

 which is a Mongo DB command for you to get all the dates that。Were created after a few seconds。

So every time you create documents in this type of collection here， the TTL test， it will always。

Turn off after 300 seconds， which will last approximately5 minutes。

So it automatically deletes all the content。You can see here in the TTL test find command。

 so you can see here that we have three documents。We are。

 so we have the three documents still here in our database if you wait about 30 to 40 seconds。

You can see here that the documents are being deleted over the course of 30 to 40 seconds。

Everything will be erased forever。You can see here， look。

 let's wait a little while so we can turn it off so we can see it。It is being deleted automatically。

So let's see the result here， here is our test。Always remember to create。

Your index is occupying the DBTTL Test Inex here in Pressenter。

And now we just have to wait for the documents to be deleted in 30- 40 seconds。

All of them found missing in your Mongo Db。You can even see the DBTTL find command here。

You can see that after a few seconds the first document has already been deleted。

So this will wait longer until all the other two documents remove themselves here in our MongoDB。

Then it will delete itself because the index is what does that？Okay guys， this is the index we made。

 it's this command here。So， this after seconds is what always deletes all documents after this period in your MongoDB。

All right guys， so this is an interesting pattern for us to test。But guys。

 we also have another way for us to be able to work on our DB bank for us。

Be able to create data here in it。So you can， for example， instead of it being something more fixed。

 more rigid。Exiration time we can， in some cases， create documents that expire at different times。

What is more interesting？You can see that you have already deleted document number two here。

 then all that's missing is document number3。So how do we manage to create documents here that expire randomly and not all at once？

Fixed way for everyone。So it's very simple， let's upload another function here。



![](img/8e7e4ce7036689db7cbe627800860b92_1.png)

Let's upload another function here， which is a version 2， right of the other version here。

DTL test data 2 will show here what is being created。The three records in the database。

So here we have it， it deletes if there is any other type of collection with the same name here。

The Three docks。But the doc itself already deletes itself， with the command here， expert data。

 then it automatically deletes this created document by itself。

So we have a concatenation here and it automatically deletes after the minutes。

That you wanted to be expired。So it comes here with a new date， then it takes your current time， OK。

 and deletes it after five minutes。Look here， we put the value of+5 here。

 so it automatically deletes after it was created at the time now。Okay。

 so if you don't put any kind of value here， it automatically turns off when it。It's created。

 so it creates and normally removes itself。So we need to put some kind of time in minutes。

 you can put datetime， month， year here。Just put it here people one more value is the number， so。

 for example， one more， one more year， one more here in the month field， one more month。

 so you add up here two years， three months， four days。Then you can manipulate your range here。

In these fields， here， all right guys， so it's highly flexible。

 then you choose the type of time that the document will expire when it is created。Well folks。

 that's it， basically， so here we have the five minutes， we have four minutes here。

 which is seven minutes。So we have three documents that will expire in four to seven minutes。

All right， so we have three documents that are going to expire in this time frame here。

So you come here， call the function， create the index。

So the difference between this index and the other， guys， just press enter here。

 and what doesn't expire after seconds is zero。So， whoever will determine who will expire is the command function itself。

We created it here and the date is validated。So this kind of command is。

You can see that it even exists here， okay？So， in fact， instead of calling the seconds command。

 it will call the sprint date。It's here in our document。

It is concatenated and here we determine when that document will expire。When is the hour， minute。

 second that the document will expire。So you create in a completely personalized way。

 according to your needs。So you can see here， including the fine point。

 whether it was created or not。And we have to wait， right， people。From now on。

 between4 to seven minutes again there。I'll show you guys as homework。

 run this fine command again and see if documents are being highly removed。

This is a DB after their creation。So that's it， today's class is an interesting class。

 working with indexes in a more automatic way。So you already have everything automated。

 the removals in your database。So that's it， Hus tall。



![](img/8e7e4ce7036689db7cbe627800860b92_3.png)