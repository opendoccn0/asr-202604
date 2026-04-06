# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p140-P140-使用块进行数据分区--BV1QMAgzBE2F_p140-

Hello， everybody。Well， in our class today， we are going to work a little more with chunks or fragments in Portuguese。

Well， guys， since we've already learned how to work with MongoDB in a cluster in a balanced or shared way。

Between servers， it is necessary to try to understand or comprehend how this type of division works。

We call them chunks well guys， what is a chunk for starters， chunks， folks， is that the data。

 they are divided evenly across Mongo DB servers。So， for example。

 we need to choose our fields to do this type of division。The name of this is called cherish。So guys。

 this field must accept a minimum value。Okay， it's a maximum value So guys。

 these intervals here and each fragment will be saved on each type of server。In other words。

 people is a somewhat abstract concept that it is， the piece is not a given。

 it refers to each of the intervals that we divide the data into。So for example。

 we have the minimum value and the maximum value and we have some kind of ranges minus 75 or 25 and 175。

Actually， the key value。So it's divided here between pieces of a collection， for example。So。

 dividing it between servers All right， Gu， when we create an empty collection for example。

 MongoDB creates a chunk and assigns it to the fragment where it is the database it belongs to。So。

 for example， if we come here in our command。Very interesting for example。

 we have this type of command here， TB test exemplo collectionions when we work with a collection in a shared cluster。

 we have people here。Let me get the shared here that these people。The choice of fieldX。

 then is where MongoDB will work。In which field， the chunks folks are the shared servers 0000 would be the name of the server that is being？

Shared in this case， here the ranges of the type that goes from the value of the minimum possible。

The maximum possible value that will be stored on a shared server is 000。Well。

 folks so this is how our collection setup works。Is this okay in a cluster database？All right， guys。

 so I even left this link here for you to study。Very interesting， it no longer exists。

 but it is saved here on the wayback machine， Well guys， let's get to practice， how does this work。

 let's get our Mongoes here。

![](img/818cd726838724e61638ad35cdf90677_1.png)

Let's always work people， we have to work on our banks， let's use the database here。

More cherished Db， let's delete it。Let's drop it here。Let's see if he'll drop it。

 let's create this database again from scratch。Enableable shared My shared DB we will create here。

Let's import some data into it All right， so let's get it here。Let's do a Mongo import。

 let's importGs， mock data2， it is an Excel CSV file。

It is available for you to download this file here。It's another type of file。

So what are we going to do， it will do the import okay， for our Mongoes， it's at door 27。

In the Mshare DB database。And the user's collection user's collection。We will import about 100。

000 documents here。Not a reasonable value。And let's see here the status if it was balanced or not。

Let's give our share here then。So here are all the databases that are being balanced。

In addition to traditional sweets， we have a cartoon here。He's basically here， Look。

 you can see here his range value， the value of 000。

Here we have the minimum value of an ID share and the value of charge 002。

This one is also partitioned as well， so we have the minimum to maximum value on the Sha server and Sha Ze。

And we don't have any here， basically in the share of 02 or 01。

 we don't have any kind of data on it here。So what are we going to do， what to balance？

Here we will give the admin user which I find very interesting。Let's move on actually。Come on， guys。

 let's create here。O shared the users Let's click here an average age of 50 years。Let's move it。

So we can move。And since it is not balanced， since it is not shared， we perform an operation here。

To start our shared， see the status。To see if it is balanced。And our Mongo Db here， look is balanced。

True So guys， that's it Okay， we've already handled the shared server documents and said everything to two。

 right？So we are playing there the same value as a 2002。

We can exchange it too in case you want to exchange2， you can also exchange it if you want。

Different types of servers So this type of data partitioning is very interesting。

 so you can see it here。The shared range plus 010000。We have it here and we have 00002 as well。

 if you want， you can move to 0001 if you want。Okay， so he tells you。

If you had any kind of migration in the last 24 hours， then it shows you right here， what？

There was even a mistake， here of migration。So you can also move by shared 001。If you want。

 you can also move the chunks and move all documents with the age of。52 per shared per server， 01。

So it's really interesting to remember to stop again， your balancer will move the shared。

 then reset your balancer on your servers。Here everything is fine people， so you can handle it。

 so you can change in a very interesting way。Or change from a document collection to other types of servers if you want。

This part is very interesting and also useful。We can learn here and we always visualize this status very well。

So this is where you will be able to see if there is any type of error if it is balancing or not。

So all of this here is very interesting for you to observe and see your MongoDB in cluster very clearly。

Shared。So let's go to the next class here， doubtubs， questions only in the course forum。



![](img/818cd726838724e61638ad35cdf90677_3.png)