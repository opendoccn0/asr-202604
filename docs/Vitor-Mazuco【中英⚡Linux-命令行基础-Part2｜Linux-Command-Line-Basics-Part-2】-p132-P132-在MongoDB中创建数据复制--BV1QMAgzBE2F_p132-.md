# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p132-P132-在MongoDB中创建数据复制--BV1QMAgzBE2F_p132-

Hello to all students Well， in our class today， we are going to work with replications in our world as well。

 so we are going to start this class here with a simple MongoDB replication of multiple MongoDB instances on our server here。

So guys， we need to have at least minus22 virtual machines， that is two machines。

 it can be a virtual machine， it can be a real machine in short。

 any type of distribution of your preference， OK， you can work with Sanos with fedora。

 with Ubutu with Debian， it makes no difference here in the commands， but before that， guys。

 and we need to be aware that all machines must be connected to each other。

All of them must be perfectly connected and if you are using a Sos machine。People， Red Hat。

 fedora Finally， you need to see if your firewall is enabled by default to block connections。

All right， so guys， this is a problem。Let's say aity of the machines from Central West Day， fedora。

 Red Ha， that they already。By default， when you install it。

 a firewall comes with it for you to block。So it kind of blocks the firewalls。

 so you need to see if there is some kind of firewall on your Sanos。

 disable the connections so that the connections are made correctly。

And we also need people to visualize the hosts as well。Always here in the hosts file， all your files。

 all your MongoDB instances that are going to。Do here with our replication。

So we also need to register all these settings in your MongoDB， the IP address of your。

Machine and its host name。For example， let's work with MongoDB here。

Mongo DB1 and we're going to work here with MongoDB2， which would be our second instance here。

Which would be the backup server， let's say， our secondary server in our MongoDB。

So we need to create a simple replication。Okay， so we can even see it on the website。

 on the official MongoDB website。

![](img/42981aa7e1d3b659c6db1bfdcdc48a47_1.png)

If you click on the links here， they are there for you to view。We will create to do what。

 create a simple replication。So here we have our primary server there we have the secondary server。

 you can put 1， 2， 3，4，5， 6 in short， how many secondary servers of your preference can you create and work there？

In your MongoDB， you can also create two， 3，4，5 secondary vendor nodes for your。

MgoDb So this here is one， a simple setup that we are going to do today。



![](img/42981aa7e1d3b659c6db1bfdcdc48a47_3.png)

So let's take our MongoDB1 here Let's go now you can see that everyone is connected so you can test whether your MongoDB is actually connecting。

To your other Mongo Db without any kind of error or blocking。

What can you do use the MongoDB MongoDB command， the I address of your server that you want to be made to？

The secondary server is the port that is running， see if it will connect properly or not。

You can see that some debugging has been connected。My primary server's IP is 210， right。

 the end of it gives an enter， make sure you are entering the door directly。

Check if there is any type of blockage， see if both machines can log into each other without any problems。

So what are you going to do here？Let's erase， let's create，W people， as it is a replication。

 we will create secondary files here than the standard file。

Fileles are archives of our database data config log files。Well guys。

 so let's create a directory apart from the default directory， it's our MongoDV。

 so let's delete any kind of data that's in here Let's create MKDIR here。

Let's create data from our MongoDB instances here。Server 1 Ser 2 Ser 3。

If you want to put four or five or six more servers， just continue here in your script。Config。

 logs and DB files that would be our databases for these files here。How are you guys。

 so we're going to have to do this in both， in all of our instances here。

MongoDB2 Also here we will also create in all its instances as well。

Let's go back here to MongoDB1 forever Gu， be very careful with the commands。

 I don't make any changes or anything different of this class。

 unless you have a more advanced type of knowledge。Then we will restart our Mongo Db。

Remembering people that you also need to configure the Bd in MongoDB Conference。

So using Bd IP 000 here gives a restart in heaven and your MongoDB always gives a restart。

After some kind of configuration， we will go back to a MongoDB1 here。Now let's run our MongoDB。

 a primary one， it will be our primary server， so it will be our main server of this replication node。

 so guys， for this we are going to create an instance here with this command here about MongoDB。

In fact， it is being done like this bind IP or to not block any type of IPDB path connections。

 that is。The path of our database。This bar shows the debug data。

 which is the name of our application and the port it will run on。

Always use nonstandard ports so that we don't have any conflicts。

 each instance runs on a different port， in this case， 2720 is enough。Run it and press enter here。

See if you got to this part here， O network waiting for connections on port 27020。In other words。

 it already is， it has already been started correctly you can see it here in the options tab here。

Ne bindd and on the other hand， the port that is running replication， the name of your replication。

And where will the storage be， where these types of data and settings will be stored。

 among other things。So all of this is very interesting。

 we need to always be aware of where our data will be stored， files。

 so let's open another instance of our MongoDB。Let's open another instance here。

Let's enter port 27020 so we can boot our machine。So let's run the Mongo command like this Port 27020 see if you entered another little key here。

Leave the other terminal running here in the background OK。

 let's do an RSC so we can see the replication。There's nothing， nothing was done。

People can bo into the specific configuration。Gives a status again there you can see people that it has already been configured as the primary server。

 so when you first configure a machine， it will always be the server， primary。

 we can change this later if you want。Okay， then you give the RSC status command。

 then you will see some of the settings here。Including the main part， which is the members's part。

 What are the members， what are the MongoDB instances that are part of this cluster member？

So we have ID equal to0 here， his name is Mongo 11 here what is he？It is primary and secondary。

 so here we give information about what it is。It's important that you observe this from here。

All right， guys， and it's already here， including the primary name。So， guys。

 whatever you're going to do， he， he's a primary server， okay。

 it's a server that will be a primary server。Now guys， what do we need to do。

 we need to create our second instance of our MongoDB to create a secondary server is our MongoDB。

 so guys we can create a secondary server and then we will create a node under this primary server。

Our MongoDb now on another machine here， our secondary machine。

We must always leave the same firewall host settings。All of this must be observed， all good。

 creation of directories， logs， config and database must also be done。

Check if everything is correct in the settings， check if all the files have been created here on the data server。

Okay， everything has to be properly observed in everything。Now guys， what are we going to do。

 let's start by initializing our second instance in our MongoDB。So here is the secret Mongo DB。

 Mongo DB， Bd DB dataset DB Data Server 2 DB。The name of your replication is port 27021；

 it is important to let different ports be used for each instance type， so that there is no。

Type of conflict between one and the other， then you have to press enter and see if it stops here Oh network。

 waiting for connections on part， 27021。Then you will open another instance of your MongoDB here。

 obviously， and enter MongoDB at the port。Respectively。

 remembering that the port can differentiate the instance type。So why， because everything。

 everything， everything changes， the database， all of that changes。😡，So you come here to DB2。

 then you enter here in the Mongo Tracingial part。27-021 is where this application instance is running here。

Then you're going to come back here in our Mongo DB1。A primary server and what will it do。

 add MongoDB2 on node。So automatically， when you add it。

 it will be the secondary server and our Mongo DBB2 Are you coming here？

A2Co the name of the port that Mongo DB is running on Okay， it's port 27021， you can see here027021。

Come here， press enter， okay。We show the status here and see if it was actually added to the member。

Remember you can see here， look in brackets。MongoDb about  he is the primary server。

If your host name is in brackets， the other server here is Mongo2。Okay。

 he's a secondary server All right guys， so we show here exactly what a primary server is what a secondary server。

 remembering that all data creations， all database creations， collections， documents。

Are inserted in that directory that was created at the beginning of the class How are you guys。

 so not only database but configurations and logs are all there。All right guys。

 they're all in that data directory， it's okay that it's a directory apart from the default directory of your MongoDB that was configured at the beginning of our course All right guys。

 so you need to make this very clear to yourselves when you go to work。Here is our Mongo DB2。

 we can even see here the ops。The Sta2， to see if it is a secondary server。You can update。

Automatically here， the name of the replication and secondary server。

 you can see that it gives you the same information as the primary server。Members here。

 the primary server is here。Your secondary server too All right guys。

 in case you lose your connection。In case you lose your connection for， for example。

 if you need to turn off one machine or another， you just need to always run this same command。

 here it is that it will always be the secondary server。

 it will always be the secondary server because in。

Settings it will always be a server with the cluster settings you created。

So if you want to come here to create a collection or a database， a document type it is。

Just you do the commands， all the same， all settings， all the same。There will be no difference；

 the only difference is that it will all be replicated， so you can see it here。

When you look at the primary server， it will always replicate to the secondary server。Here is the ID。

So whatever you create collections in MongoDB2 in MongoDB1 was also created here too。

 so they are in perfect sync， so， everything you create on Machine 1 will be automatically replicated on Mach 2。

 3，4，5， and so on。So there is no difference in data between one and the other。

If you want to remove a node in a collection， remember that this node you。

Will always remove will or should always be secondary。You can never remove the primary node OK。

 if you want to remove a node， just use or remove 12 and it will no longer be node 2。



![](img/42981aa7e1d3b659c6db1bfdcdc48a47_5.png)

You can see here the end connection， so it will no longer be a secondary server。

You can give here the status a node。He went， he disappeared the nod of his limbs here。So that's it。

 very interesting， very simple， very easy， follow this step by step guide to configure a very interesting replication server here。

That's it， let's go to the next class。

![](img/42981aa7e1d3b659c6db1bfdcdc48a47_7.png)