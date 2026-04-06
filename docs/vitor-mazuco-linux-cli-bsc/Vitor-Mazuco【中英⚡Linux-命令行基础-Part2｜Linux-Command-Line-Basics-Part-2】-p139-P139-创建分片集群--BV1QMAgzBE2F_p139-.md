# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p139-P139-创建分片集群--BV1QMAgzBE2F_p139-

Hello to all students。 How are you guys。 Well， today we are going to work on it in practice。

 How can we create a shared cluster with MongoDb？😊。

So remember that you can work for tests for testing and learning purposes。

Then you can have just a single virtual machine in your MongoDB。But obviously。

 the ideal is when you are going to put it into production to have separate machines， Okay guys。

 it can be a virtualized machine， but on machines with hardware or separate hardware for your MongoDB。

So we will do everything on a single machine， but when you go there to create the machines。

 shared configuration， do everything on separate machines， is that okay， guys？So in our scenario。

 we will have to or we would have to have four separate machines。Okay。

 it could be spiritualized machines anyway or not， four more separate machines， but no。

 in our class we will create only a single machine。

 because we will create multiple instances of MongoDB。On different ports all right， guys。

 so this is going to make all the difference in our class here， so guys。

 the first thing to do is to disable the firewall。If you are using an S there。Okay。

 it's a Debian Uuntu。Viewing children is as is， as allowed。The ports we will or will not use。

 the second thing I'm going to have to do here， guys is create our directories。

 so we have to have four machines。The server configuration。A shared server。2 and3 In other words。

 there are four machines in total you can see that we have four machines here that you can create as many machines as you want。

 as many shared machines as you want 4，5678910， just one network there is no limit of any kind Okay we're going to create a directory for each one here let's go to our machine first。

Let's set this up as our configuration machine。Okay， his path here。The port here is 27019。

 you need to maintain it， pay attention to port 27019 in replication mode。

Let's initialize the port here。Let's open another terminal here for us。

Let's go through that door in this zero instance 19。So we can go in here and start our replication。

Let's give it a go， initialize it as primary， here the primary。Then fine OK as a primary。

 you can see if it is a configuration type， configuration or not status config。SVR。

Beauty is set correctly。Now guys， let's go to other machines。

If you are going to work with separate machines， take the shared one machine。

Take the shared machine from one。And let's create a new chariot machine here。DB path data sharedum。

Okay， guys， be careful。Door 27027 always different doors， okay。

 it's important to have different doors here。Let me open another terminal here on my Linux。

 which would actually be our second machine。Shared port with port other than port 27。

28 Sha2 Look here， always pay attention when you are creating our third and final machine。Shared 3。

 which will also rotate on a different port than port 27029。Here the shared 327-029 gives an enter。

They are all waiting for the connections。Guys， let's go back to Machine One now。Let's go back here。

 now on Mach one here， another terminal。Here we will create the Mongoes。Okay。

 so let's create the Mongos here Hey guys， where will you work on Machine One， the setup machine。

 including their IP here is Mach 1 from configuration is a port on instance 27 to 19。



![](img/2f3af91d0b0f729c91b188b684d46618_1.png)

Press enter If there is an error here with the address， it is already being used in everything。

If there is any kind of will to be used， the address address， you kill the Mongo。

 the default Mongo yours。Otherwise， it won't work， it won't work， it won't be much of a problem。

But if it didn't work here， no problem， let's open another terminal here on the same machine。

And let's go， but we opened the Mongoes。Now let's get into the machine itself。

 it's in the machine that you Ma one， and let's open it here from a different door。

27017 and see if it's here as the wordmongoes。Look up here， here。

Remember that the wordmongoes must appear now we can add our other instances to the other shared servers。

Here in our shared cluster。So let's come here and add a shared one to the machine。

Let's add machine2 Sha two here。Remember to put the door。And finally， our Ma three shared three。

And see if we have three sharing machines in total。Status。Look here shared。

 we have our three machines with their respective shared IDS plus 001001 and 002。

We have the IP address， remembering that it has to be a different IP for different machines。

 the door should also be different too， state1 all versions of both worlds are configured。

If it's balanced here， it's properly balanced， yes。And there it is， folks。

 our Mongoes are now correctly configured。Okay， you can enable sharing。For example。

 let's create a database here， but Sha DB for example， you create a database here of data。No more。

 Bbe。Give DBSA show to see if anything has changed in your database here or not。

And let's create a collection here。My people language。A DBS show。Here。

 our database has been created and is now properly shared。It's in cluster mode here， properly shared。

Here the collection shared。So this people collection here that we created is already properly balanced。

You can give it a status and see if it is really balanced or not。Here the database that is balanced。

 but Sha DB here the most shared DB is the People collection。We even have a unique key here。

The reminder that we will use that list of languages that we used here， so it is already properly。

Balanced this database here， so guys， let's go。Import it into this type of。Database here。

Let me open another terminal here on the machine； one is on Domingo's machine。

Give a LS here Remember this file here OMkey Data SCV Let's import it， it's Mongo。

 import less port 27，227 type of CSV file less people the name。

Of the database is the most DB minus C， the collection is the people collection and the file we want to import。

It will make the connection and import the databases and files here。

You can see the DBS here here we already have the OS contents， here we will give a DB。

And let's see if it's properly balanced。Let's give an explain， here we will give a find explain。

You can see that the share shortcut for 000 already exists here。The connection is all fine。

 so everything is working here， guys。Yours， you're sharing。Of servers is already properly shared。

Okay， so you can even put on a show a status。For you to see and visualize clearly here。

 the database is already properly balanced。So guys that's it Okay。

 it's already properly balanced all your machines and your MongoDB So guys this is how it's done。

 it's very simple， very easy if you are going to work with separate server machines with separate hardware。

 remember。To put the IP address。You don't have any kind of firewall blocking between them。

 any kind of well， any kind of blocking if it appears between one machine and another All right guys you can do the test on just one machine。

 it's okay for you to learn how to do it， and then you make separate machines to put into production so that's it our class for today。



![](img/2f3af91d0b0f729c91b188b684d46618_3.png)

I hope you enjoyed it and I hug you all。