# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p18-P18-创建单例--BV1bjAgzAEAg_p18-

Hello to all students。So in today's class， we are going to study a concept that is widely used in Kubernetes。

Called Singleton is a type of configuration that we use and that guarantees the existence of only。

A single instance of a class。Maintaining the global access point to your object。

And what does that mean it's okay if you don't understand anything， for example。

 we have an application that needs a log infrastructure， which would be a hub。Of logs， data logs。

 for example， there is a very well known system called log。

 which is a concentrator and analyzes logs， sends them。Lerts anyway。

 so this type of logging system it can implement a standard singleton class that is this way there is only one object responsible for logging your entire application and it is。

Makes it accessible only through a singleton class。So with this。

 we can change a little of the concept that we saw in Kubernetes in the。Cluster。

 which default behavior is typically to run and maintain multiple replica versions of the application。

 for its high availability。But a web application， for example， runs on just a single instance。

For example， an engine， an Apache， it is vulnerable to downtime or if it is crashed。

 or if it is rebooted。Ultimately， any type of movement of this type becomes vulnerable。

But in this case， sometimes in some types of environment it may not be useful。

 so this microservices architecture， an application can be used with a singleton so we can consume it。

For example， a web application that needs to consume a message from a message queue in a。

Sequential it should not have more than just a single instance running at the same time。

 it does not give， it is not applicable in these cases。

 so the Singleton pattern has an article on Wikipedia that has also been translated and shows how it works。

In some programming languages。So here are some examples of the benefits。Anyway。

 but we have several types of applications that we can use here。And one of them is our MySQL。

 we're going to do some tests， how can we use a MySQL instance。

 and in it we will use the concept of persistent volume。

And we're also going to use the text claim volume， so this would also be another novelty in this class here。

 with some other concepts。We've already seen how deployment can be done Anyway。

 we've already seen that， but in this class the real novelty is using the singleingleton concept。

Only a single instance， this will be the new thing about our class here。



![](img/a3910b270bbc6e25d6d76d6304bdfa88_1.png)

So let's open a new terminal here， let's start with the basics。Let's create our persistent volume。

 since it is a database and we have already seen this in previous classes， let's go。

 persistentent is a volume that cannot be removed， it has to be static。She can't get lost。

 so she has to have a guarantee regarding that， so that's what you're going to do。



![](img/a3910b270bbc6e25d6d76d6304bdfa88_3.png)

I look here on our server， I'll create a folder， I've already created a folder called MySQL to be more organized。

Here I will create a file of our persistent volume， I will rename it here to my SQL。



![](img/a3910b270bbc6e25d6d76d6304bdfa88_5.png)

I'm going to use my bookmark here so I don't get lost。So this will be our file。

 so far there isn't much new in what we saw in the last class， we've already seen this。

 we've already seen this type of concept， we're going to use it locally。

 version 1 persistent volumee。Here's the name。PV volume our spec that our capacity 1 GB capacity is important。

Because as we use a database， it is important that you define the size of Rs of R。

Instance here in our mySQL。So be very careful， especially with its size。

 so I'll just use one gig for testing purposes anyway。We also have another concept， which is Ridge。

 which is the type of access we are going to use， which。

Are we going to use it only a single instance？A single， the name already says something unique。

 something singular， so we will only use it once， that is access to only one pod。

 we're going to show you how it works。We have several other concepts as well， we can apply。

And the new thing here is that we give a little dash， little dash。

Let's create a persistent kin volume， which is another type of concept that is。

 we can ensure security and reliability， which in this case the Kline volume serves only to isolate。

R storage。Our K volume can be translated as yield volume indication。

And we can maintain our specifications for the shaped pots independently of our。Cloud on our server。

So this would basically be the configuration that we are going to use。



![](img/a3910b270bbc6e25d6d76d6304bdfa88_7.png)

And here， what would basically be another type of concept that we can use？We have several others。

 I'll leave you the link to the documentation， important only a single node， only a single node。

We have several others， read only many。In other words， it can only be used for reading。

 writing and reading to many nodes。For many， we， we。Sorry， and red hat can only for a single can。

 but it can only be used in version 12，22 Okay， we won't use this for now。



![](img/a3910b270bbc6e25d6d76d6304bdfa88_9.png)

Only these two here that we can use， and I will use this read write in the read right only once。

Let's finish our volume， Klein will have basically the same logic。

It's 1 gigab of memory and the volume will also be 1 gigabte。Okay。

 it's important to keep the same specification as the other one。😡，So this is our file。

 our manifest of our persistent volume， all right。Let's save it here Oh and remember。

 our directories will not be saved our database How is it working with database？

Where will it be saved here in the MMT bar data bar that no？If he doesn't have it， it will create it。

 so it's okay if it doesn't exist and if you remove， for example， yours。

Persistent volume or to remove its deployment。And by removing everything。

 you will not lose your data from your database。Today we are going to show you how it works。

 you won't lose it， so let's save it here。Now let's apply。



![](img/a3910b270bbc6e25d6d76d6304bdfa88_11.png)

Let me go here to the MySQL directory， the file we have is this one here。We will apply my SQL now。

Are you going to create both of them？Volume of our clay。As we can see， give a CTL there， get PV。

It's like Bo。So look here， one giga has the correct manual。So that's it， what are we going to do now。

 let's create our deployment。So we can create our singled and type code。

 so let's leave it at a high level。If there is any type of failure。

 then we can have full guarantee of use or our deployment。



![](img/a3910b270bbc6e25d6d76d6304bdfa88_13.png)

The MySQL deployment。We will use our comment here to leave the specified file。

It will be the same thing here。Let me copy the code here and paste it。

 then it will be the same thing。Here we have our MySQL 569 MySQL。

Our strategy is about recreation if there is any problem， it will be recreated， no， no， no。

 it's OK our MySQL version is version 5。6， but you can delete it here。

 use version 8 or some other version if you want。No problem at all。

 and here we've already seen all of that。Here we have our port and password configuration to use the MySQL rootot password。

 which is our environment。Would you better use the secret method？For you。

 if you use it in production， it is safer。The name， the value is obviously there。

 without a shadow of a doubt。Then， configuring our port here Do 336 here the door is duplicated 336s no My SQL。

 no mounts， then we will call our volume mount that we created in the previous configuration。

 but create。Stories that we created。So that we can create， we have here our MySQL PV Vole。

 our PV claim， which is this one here， the right volume and it will stay there at the bar。

This is ours， which is the internal default of our MySQL and where it always stays。

And now we're going to create a service so we can display it。

We also have to create a service as well， let me call it a service so we can expose ourselves。

Then create the service and the deployment， no same manifesto to buy time； such service is basic。

But the real port will be port 30330 on our server。There won't be。

 so this is the logic of our singleingleton。Just a single instance， really。All done。Simple as that。



![](img/a3910b270bbc6e25d6d76d6304bdfa88_15.png)

Let's save。Let's now apply CTL type。That CTL apply less FR file in our deployment and service。

We have our service， our deployment。Let's see how CTL described turned out so we can see deployment。

Let's see here my SQL deployment。How great it was in controlling scaling the replica to just a single node？

And look here at our event。This is important here， a replica was just created and has other interesting messages here。

Our normal persistent claim was also made as well。The default image port is MySQL 5。6。

 but you can change that here， remembering Do 30330。

Here the replicas are just a single replica and just a single pod that we created correctly。

Just a single pod。Let's get our pod。

![](img/a3910b270bbc6e25d6d76d6304bdfa88_17.png)

We created a hair if I'm not mistaken。

![](img/a3910b270bbc6e25d6d76d6304bdfa88_19.png)

Come on， come on Let's fight for the label here， My SQL app then give a CTL getpots so we can filter which app it was so we can locate it。

Better。We can see， oops， there's no space for us to do that here。Hey， it's exactly the same here。

So it's like an app like My SQL， forgottengo， it's already great。

 it's already running and you can see the volume。Also， important。

 it gives a type of PVC if the PV is for persistent volume， that is， our clan。

 we will give the name here。

![](img/a3910b270bbc6e25d6d76d6304bdfa88_21.png)

EO， my SQL。

![](img/a3910b270bbc6e25d6d76d6304bdfa88_23.png)

This one， right， and this little guy here。How did it turn out， we have some protection notes。

You see here we can protect fileile system。And just for our one single pod。And now how can we do it。

 it's already running right， how can we access our shell， So our my SQL just runs the command。

MySQL say Tver restart，N， it is not necessary， we will use the MySQL clientient command。

 which is our client。Our instance is my SQL， it is our host。RMySQL even asks for a password。

And that's it， with just this type of command， we can access my SQL。Let's see here Show databaseb。

Database， database。S Michaelellen。Look here at our databases All right。

 so our MySQL is working normally。Let's create a create database test。Okay， it was created here。

 let's go out and delete it， it's ours， but only our client is only。The client is not the server；

 if I run the same command again， I will enter the shell and run the same command。

Show database command。Semicolon。Here is our test， so with this we have more reliability。

Let's leave here， press by and it will be deleted when you leave， okay。And if we were to remove。

 for example， we would remove ours here by accident， for example。You come here。

 remove our deployment and our service。We also unintentionally removed our persistent volume。

And PV also removed everything by accident， for example。But we don't lose our data。

Let's recreate our files again。Let's create our clearest deployment here。It's our exact PV。

Let's review here again。Describe system get pods。Is it running， let's go back into our shell。

Hear the same command。Let's enter here our key of our MySQL show databases semicoollon。

Look at him here。He didn't disappear， so that's the guarantee he doesn't lose。Why doesn't he lose。

 we're not going to leave here， not here， it's there in MT。Surehar date。It's here in our directory。

 so here is where all our files are saved。Sure of database。Look here at the test database。

 there's even a folder for him here， a directory here for him， here， exactly。

 so I don't lose anything。The configuration files the auto。

You also have our configuration files here， the ID is useful， anyway， it doesn't get lost。

 so that's our guarantee， we accidentally removed our home from our Kubernetes。

We don't lose anything， everything is saved here， so， guys， that's it， so I hope you enjoyed it。

If you have any questions， you can take our course right away and see you later。



![](img/a3910b270bbc6e25d6d76d6304bdfa88_25.png)