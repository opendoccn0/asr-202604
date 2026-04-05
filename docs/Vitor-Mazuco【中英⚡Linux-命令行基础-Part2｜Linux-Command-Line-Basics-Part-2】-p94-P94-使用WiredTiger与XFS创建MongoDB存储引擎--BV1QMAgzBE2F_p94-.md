# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p94-P94-使用WiredTiger与XFS创建MongoDB存储引擎--BV1QMAgzBE2F_p94-

Hello to all students Well guys， in our class today。

 we are going to do a very important configuration that we can change。R storage。

Our file system type in our MongoDB and changed our XFS type partition end。

Change our engine to Hardy Tiger So if you enter， for example， the sky in your Mongo shell。

 you can see that it。Release here some notices， some warnings of。

Our MongoDB best practices say that you have to work with XFS type partitions of the type。

File our file system and our engine is Tigerer。So from version 4 of RDB。

 these are the good practices and you need to change them。

Your partitions where your MongoDB databases are stored and that the file is of the type。

XFS So these are good practices and safer， you will make your data more secure in our engine and wire target too。

It makes our database system much faster。Okay， so this is the best practices that we will follow and we will do our configuration here。

In Aubunntu， so the first thing you're going to have to do is see if you're born your machine or server has a partition available for this。

Then you can use FD， I don't have it by default， but you don't either。No， it's not a problem。

 if you are working in virtual box， there is no problem at all。😡，What are we going to do。

 Let's create a new virtual disc and our virtual box is on this virtual disc is where we will play our。

Databases from our Mongo DB and let's make all the configurations to our partition and our engine so we can actually conclude。

Good configuration practices。So let's turn off our server here。



![](img/2295c3a4e9cc2c86ddbe197bf39c4eec_1.png)

Let's open our virtual box here so we can do our configuration。



![](img/2295c3a4e9cc2c86ddbe197bf39c4eec_3.png)

And let's create a new virtual disk， which is the VHD。

So let's come here and open it here in our Uuntu server in the Se field and in the storage field。

This server of Rs here on the Seta controller。Do you see here， let's look at Ad hard Drive here。

Do you see here， and we're going to create a new virtual hard disk that in practice will be an HD。

 an internal HD that we're going to。Attached to our server， which will simulate the same effect。

So let's come here and create a new disk and this will be the HD Virt hard disk。

Everything is very close， dynamically allocated， and you are the one who defines the size。Okay。

 this is something that you will define for yourself how much space do you have available？

How much space will be needed since this is just a learning experience， you can leave 20 gigabs。

 10 gigab here， anyway， the time the space you need OK。

 so let's leave 34 gigabs here okay just so we can see。And that's it， it's already been created here。

 press the word。Don't forget to stop clicking on the word。If you have it， if you need it。

 go back again and see if the file is on our virtual HD。Here again Okay。

 so it will be coupled with our server， our Mongo DB。

Then we will start our server and our virtual box again， which we have already attached a new one。

Disk tower system。

![](img/2295c3a4e9cc2c86ddbe197bf39c4eec_5.png)

Let's see here， let me go here to my server and give the same command F disc。Less L。

 you can see that a new disk has been created here， here is the SDB。Okay。

 so a new disk has been created， it is not configured yet and this is where we will use all of our settings。

Here in our MongoDB， How are you， so here we go， let's create a new partition here。

So pay attention to the commands。So let's run FD SDB here。The letter N just means En。The standard。

 all standard。Just press the En key。Pattern 248 The last sector2 and that's it。

 here we create a Linux type partition， it's 34 gigabytes and we're just going to go out and save it。

Then to access and save。So what about W Okay， so let's go out， save the disk again。Les L。

See if our new partition was created here， the STB is the STB1 with the Linux type partition。

Now let's format this partition as MongoDB。Then run SuMKFSXXFS。

 which is the partition we need except Mongo Db Devev SDB。So let's go dark configuration。

Let's create our Mount point here now， MKDIR Mount MongoDB。About Mongo Db。

Now let's set up this new system。In this new partition that we created， we will mount it as T。

 the type of partition that our MongoDB。Asks for SDB to be used as a MongoDb mount。Well。

 now we're going to leave this partition as a persistent form so that if， for example。

 you reboot your Uuntu server， this， this， this partition， it stays， it stays。

In the system and don't get lost or need a out again。So what are we going to do。

 let's use the BLKI command。And let's create our canon here， let's see what our ID is。

So this is the most important part， because it is a unique identification of our hard drive and it is in it。

That we will add here in the file。FSTAB Okay， so what are we going to do？

Let's copy our ID and mount it in our file。So let's copy the ID here。Okay。

 let's edit this file here FSTAB， let's put it at the end here on the last line。

So let's put it here how？Our partition that we made。Let me see here/MT/ MountmongoDb。

 the partition type and the hash and the XFS default1。Okay， so it will be configured as a startup。

You can also leave it here at the same time， no problem。Save and exit your Vm in your text editor。

What are we going to do， let's create a directory for our MongoDB there in MongoDB MongoDB。

Let's give our MongoDB permissions to read， write in short full MongoDB permissions for this new partition Okay。

 so let's use the floor MongoDB MongoDB， what is group and user， our partition here？MgoDb data。

And then we will change our configuration。Let's copy this partition here， this path。

 sorry and let's edit it。Monggo。Conference and let's change our path。Patchches no longer live。

All right， now it's MountDB data。Let's copy our directory here。We will then delete it here。All done。

Hi， do you know anything， you recorded it correctly。And now let's copy。

If you have some kind of configuration， if you have some kind of file here in your lib。

Just do the backup， just do the data transfer。So， for example。

 if you have something that you obviously should have in the lib。Let's see here， Lib。

Here we have all these types of content， and there in the world a date， No， we don't。

 so you can see here that it's not the same content or not。No， we have nothing， so how can we do it。

 let's stop our Mongo DB system。Stop right there。Then System CTL stop。

 you can review the status and see if it is actually finished。

And let's copy everything we have in Lib。Let's play there in our directory。Is everything okay。

 so it's CP re everything？Let's copy it there at no。What I posted there on Mount that we set up。

Let's see here then， just copy MongoDB here。Do you see here？And here it is look all our content here。

All right guys， so that's it This is the most important part。

 so if you have some kind of a new directory。I just came here。

So this one can view exactly the same content as Lib and MongoDB。If you changed it here。

 just come here to change it again。But you can see that all the files and directories remain exactly the same。

So if you come here and see， let's edit it again。Guys， did you change our field here？So that's it。

 Okay， so let's go。Let's do a restart， let's get started and our Mongo DB so we can get started。

And let's give a status here。OPA status。Well， guys， something wrong appears on your restart。

 what do you have to do？Remember to remove this file here， the log you see here is this file。

Here is the log too。Okay， it's obvious remember to do all your permissions if you change directory。

Here's another one using Zion。Or so you can add the new permissions for our new directory for MongoDB here。

All good， and remember to do all the things from our start。So that's it。

Let's get into our Mongo here。 Did you see that it's still the same thing？It's great here at DBS。

There is even our database that we created here in previous classes。So that's it。

 I hope you liked it。

![](img/2295c3a4e9cc2c86ddbe197bf39c4eec_7.png)

Doubts， questions only in the course forum， hugs tall。

