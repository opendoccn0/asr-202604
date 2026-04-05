# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p47-P47-如何创建Ansible清单--BV1bjAgzAEAg_p47-

Hello to all students。This time we are going to talk about how we can configure or create our。

Inventory of our anible。So we will practically work with text format。A text file。

And for that you need to choose an IDE where you will work， create your own， your file。

Create your inventory and I suggest you use the Id of your choice。A VS code， a sublime。

 some kind of Id of your preference。

![](img/dbfc39e5710892a77b218eda87758eae_1.png)

I'll choose Min here， which is my default Linux text editor， but you can choose like me。"。

He said one of his own。It is necessary， even better or still you can choose if you are a little more rude。



![](img/dbfc39e5710892a77b218eda87758eae_3.png)

The VIm editor is available via the terminal， but I find it more interesting to work with an IDE。



![](img/dbfc39e5710892a77b218eda87758eae_5.png)

So， in simple terms， an inventory will be a list that will contain the IP addresses or names of our hosts that we will manage。

This is very important because it is through it that we will make our configurations。

 through it that， let's do our tests。And it is also through him that， obviously。

 all our information and specific criteria。So once that's done， let's create our file。

First we create our directory， our Anciible directory。In it we create a CFG file and a file。

A file called Test is here in it。Inside it， we will create a file calledHosts。

Let's create a new file here。Open， it is。And inside it， what are we going to do。

 let's define here the files that we are going to create our configuration。

So here we don't even need to do our demonstrations。We have four web servers。1， Web2， DB1 and DB2。

These are servers that we configured in previous classes。So with this， we can do our creation。

 so it's very simple， it's in brackets。For example。

 put the wordWe server and right below it the wordsWe and web2。

Since we already have it configured on our hosts， we don't need to put the IP addresses as。I said。

 and much less work with the name than with the number， so as we've already worked here。

 we've already configured our hosts， so just putting a name is enough。



![](img/dbfc39e5710892a77b218eda87758eae_7.png)

If you run ping ping We1 here， the machine will already know who is Web1 and who is Web2。Look。

 we already have their communication and IP address as well as RDB1。What about R DB2？

Then our machine already knows who it is， these hosts then just put the name here in brackets here。



![](img/dbfc39e5710892a77b218eda87758eae_9.png)

The title， let's say。And then here are our other database servers。For example。

 then DB1 logo below DB2。Simple as that， this is our file in any format。

We also have it in other formats too， something too， but since it's a little more complex。

 we'll leave it a little further ahead about this type of configuration。

 most of the settings it will work with are in this format， it's very simple， very peaceful。

 so we classify our hosts into a few groups。Webserv groups and database groups。So。

 groups are logical arrangements that our ensemble will do our detection。

But we can also have several groups。Among other types of configurations， for example， Wow。

 our operating system group， for example， by Uuntu。So we have two systems here。

That would be the web one that runs on it。A Nuntu operating system and the debug that also runs on it。

 and Nbutu operating system， and we also have SentosOS operating systems。

 which in my case is our Linux， which would also be Web2。And our Db too。

So here I have several different types of groups， web server groups， database groups。

Operating system groups， Uuntu and Linux operating System Group。

 which is equivalent here to our Red Hat Sos system。All right， so this is our format here。

Already saving， it is important to save。So here's our formatting。Very simple。

And remembering that group names are case sensitive， that is called。

Case sensitive must always start with a letter。Must not contain hyphen。

 which would be a dash and should not contain spaces。Okay。

 so that's why you have to use an IDE for this， the ID program itself will help you know whether they have space or not。

And you will succeed， you will be able to find out in a much easier way。

And there are two standard groups。These are standard groups that are standard names。

These are names that we already use within our own system， which would basically be what all。

Groups are their final form。And we also have another group， which is the one group or group gods。

You can call it something like this here。So the word is all。

All others in our inventory EO1 group that is every host at all that is not a member of some other group。

 they are the bastards， they are the excluded， in quotes。

 but we can also define groups based on specific patterns， for example。

 the group that includes a name range or hosts。For example， we can do it like this， look。

 the most practical way is to delete here。Let me do it here below， here with the same name。

The web server cannot have the same name； I'm just showing it for practicality's sake。

So you come here， type Word web as I have Web 1 and Web 2， I have a naming logic here。

So you put here between square brackets 1， two periods， two closing brackets So this here。

 folks is the same thing as this here， So imagine you have a lot of servers to manage。

This makes your life a lot easier。So always maintain a standard， it is not mandatory。

 but always maintain a standard， good usage practices， good name usage practices。

 that's very important for you there。Have better， better future maintenance。

Always use best practices as much as possible。It's there in the future when you have a lot of machines to manage。

This will make not only management much easier， but also the creation of scripts and everything else。

So this here is the same thing as this here。It's the same thing。

Just so you know how good you are at following a pattern。And we also have by IP address。

 not just by names， for example， the word all Sers and put， here are the IP addresses of your ranch。

 for example， a 92。68。15 in square brackets， for example。My servers are numbered 11。

Two points and 15， for example， two close the brackets。

So these are all my servers that are on this network here。Okay。

 so we have them defined here as beginning and end， start and end in the documentation itself。

It's written there。So another way we can see here is to make our nomenclatures。

We had it too furthermore， let me zoom out here。We also have groups that can be nested or。

 so to speak， groups with other groups。And in this type of nomenclature。

 we use a suffix called children。Which would be children， for example。

 we can define the server groups， our web servers， which？

This basically includes the Uuntu and rock groups， for example。Then we can create another subgroup。

So we can call them， for example， children servers。There you put the names of the Uuntu groups。

 which is what this isR。This one doesn't need to be left in brackets， this here is another block。

So this is basically ours， a group that contains other groups as well。

So this is another way for us to create our nomenclature here。

It's another way for us to define our file here。

![](img/dbfc39e5710892a77b218eda87758eae_11.png)

So here we go， so now let's start all over again。

![](img/dbfc39e5710892a77b218eda87758eae_13.png)

Let's delete everything here， deleting everything。Let's create a new file， our host CFG。

Let's create it now from scratch Okay， let's go， we have already seen our nomenclatures here。

 now let's create a group of web servers here web1 web 2。

Let's keep the database naming of B1 and B2 here。Let's also leave it here also created by operating systems。

 Whyhy is this important， because sometimes a Ubuntu command doesn't work for a Linux command？

Those differences between Red Ha Sos on Debian systems。

So it is also important that you separate the operating systems by Uuntu， Debian， Sanos。

Linux finally， and all of them， obviously， in order to also facilitate。

 all of them must maintain or must be in the same version。Okay， that's also an important thing。

 it must also be respected。So the best practices here for usage and our rock Linux web 1 and 2。

And we're also going to create a children's server as well。In other words， we have two servers here。

 Uuntu and our system。Rock Operating System Group。Exactly。So this is our file。It's very simple。

 let's save it here， then save the web server in your eye。

One Web2 database debug and DB2 Ubutu Webb1 and DB1 and Linux Systems。

 which is Web2 and DB2 servers have that Ubutu is the rock。So this here is our very simple file。

 it's very quiet。

![](img/dbfc39e5710892a77b218eda87758eae_15.png)

It's a very user friendly format， not too difficult。And here we go。

Let's go back to our Linux terminal。Important， let's go into the directory we created in the last class。

 do an LS here。You can also give a PWD so you can see the full path you are on。

These are our text host files， which is the file we created just now。It is the default file。

 which is the CFG。This file will change it later。But in the meantime， let's do the test now。

 let's go， let's save the inventory file and let's validate。

We need to validate before we can do the tests， so to be able to do this。

 just run the Anible inventory command。Put the letter Z the name of the hosts file and the file we created。

 like a dash list and let's go。Formit in on format。

 which is the same format we used in the Kubernetes class。It's the same file pattern that we created。

 so this is our command。Remembering that these commands are there in the extra resource field so you can do that。

Download and follow correctly， the commands for these classes。

 let's just press En and here's the hall。So here's the Hall nomenclature Soha is a keyword。

 so it's already in the system itself， so there's no way you can change it for everyone， right。

 let's put it that way and not everything is a word either， it is also a keyword。



![](img/dbfc39e5710892a77b218eda87758eae_17.png)

So here all， all our servers and everything and children are the servers that we have。



![](img/dbfc39e5710892a77b218eda87758eae_19.png)

Basically， Ra and Uunntu。We have other one group servers here。No， we don't have any No。

 none are excluded， let's put it this way， everyone is here together， everyone belongs to some group。

Any group， here we have the Web Sers group， which is Web 1 Web 2。

Here we have our groups from our database， which is DB1 and 2。

Here we have our operating systems separated by Linux operating systems， which would be DB2。

Web2 We have already configured other Uuntu operating systems。

 which belongs to the DB1 and Web1 system。Exactly， so this is like this， there are four。

 there are four hosts， four systems。But it belongs to several types of configurations that we created。

And this will make things a lot easier， because sometimes you will want to create a script that is only useful for banking of data。

 sometimes you will want to make a script， a configuration that only serves web servers that is。

 running an Apache for example， or an engines for example。

Or you may only want to script or update updates that pertain to a specific operating system。

Why the difference between Sos， Deian？Anyway， so here I have all our settings separated by categories and this makes it much easier too。

Everyday time， at the time of configurations， at the time of maintenance， so this is very important。

 you already configure everything correctly， what each system， what each host。Belongs。 That's it。

 Our Facebook is already configured， we are already， let's say with， let's say。So， in the inventory。

 saved and validated， because we have already validated it with this command of ours here and now。

What do we need to do？We now need to create our default file。

So we need to edit our Ansible CFG file and add our default。



![](img/dbfc39e5710892a77b218eda87758eae_21.png)

So let's go back here to our file， to ouride。In fact。

 it is editing our CFG file and putting our default word that is， what will be the？Diectctory。

 which will be the inventory that it will read and which will be our file。File， it's there。

CFG So this will be our standard inventory， exactly。That's all， and now we are ready to do what？

Be able to execute commands。So in the next class we will make the changes in remote commands。

So it's a class already， the practical class is interesting， as we will now be handling our servers。

In the next class， so guys， that's it， I hope you enjoyed it if you have any questions or queries。

 you can ask them in our course below for everyone。



![](img/dbfc39e5710892a77b218eda87758eae_23.png)