# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p120-P120-使用Prometheus与Grafana监控--BV1bjAgzAEAg_p120-

Hello， everybody。Well， today we're going to talk about monitoring with Postgress。

 but it will be a crossover class you are coming to my Linux course class about Prometheus。

 it's this same class。I will also be offering my Postgres course in the monitoring area， Okay。

 so what are we going to do？Let's monitor our Postgress server with our Prometheus。

 which is an excellent monitoring system。It has many metrics。

 we will show you it is very complete and then we will create our dashboards。By Grfaa。

 then ours will be fantastic。 Our panel here with our monitoring， and I assure you that no。

 you won't miss much。For our Xabs you use ZabX as monitoring with Prometheus。

 but the graph looks really cool too。We have many metrics， we're going to have many， many。

 many metrics there， depending on the size of your database， how much bigger database， template。

 these things， more metrics there will be， so it's very complete and very cool okay。

 this class here I'm going to start with the assumption that you already have your Prometheus installed。

So if you're watching this class in your poster course， I have a multiclass session。

About Prometheus in my Linux course， just so you guys are aware。

 and in case you're viewing our Prometheus on Linux course， I have a Postgres course。Very complete。

 so it's a crossover class this same class will be in both of our courses。

 because it is a class that is highly requested by our students， users of our students， write users。

This is what I'm talking about for all the administrators who use the database and our students。

I've personally been asked a lot about this， so I'm here for you。Well， I have our Prometheus here。

 it's already fully functioning， it's working， it's already installed。

 and our system of knowledge of our Portuguese is also working。



![](img/8d3cb88a8f8f3cf70d5f6c225fa81257_1.png)

Our Postgress instance is also fully operational。So these two systems are in separate posts。

 so you can easily use them to monitor。Via Cloud2， easily， no problem at all， all right。

 so let's go then， what do we need？

![](img/8d3cb88a8f8f3cf70d5f6c225fa81257_3.png)

We need this post， is it okay， spoiler is a little problem here。Very cool。

 it already does all the metrics for Prometheus to do very complete monitoring， so it is very。

Complete and widely used。So I guarantee you won't regret using it。So there's quite a lot。

 there's a lot here just for you。Okay， step by step。

But it is also very similar to the creation of our ZabX。

 I will have to create a user with a password。With monitoring permissions。

Then we will install our demon here。We need to create a demon just for it。For our server Explorr。

To work correctly， and then we will make the interconnection with our Prometheus and pull all。

The metrics to be able to visualize and finally finishing everything， I already said。

Let's create our dashboards using Rafana to create our monitoring system via dashboard。

It looks really cool with the key metrics， it doesn't have all the metrics， but it has the main ones。

 it's on our dashboard via the graph。But it's the basics needed for us to be able to manage our system well。

So it's going to look really cool here， so let's go then So here， as I have two machines。

 two separate machines， two separate faces， you can work on the same face， No problem。

 but just to make it a little more real。

![](img/8d3cb88a8f8f3cf70d5f6c225fa81257_5.png)

![](img/8d3cb88a8f8f3cf70d5f6c225fa81257_6.png)

Leave everything separate， so I have my Prometheus working perfectly here and my Postgress also working。

So here we go， so let's create our post Explorer。In our Prometheus， so let's adhere。

 let's create a folder， a user， a demon。

![](img/8d3cb88a8f8f3cf70d5f6c225fa81257_8.png)

So that we can manipulate our system here in an easy way。Let's go then。Our Prometheus system Okay。

 let's create it here， our little folder called Opt Postgres Explorer。Our little folder here。

Let's create a specific user for him， so he can manipulate here。

 I will create here as a Postgress user。Okay， it's an ad user Postgress。

 but you can create the username whatever you want。Your choice is also free。

So let's go ahead and choose his permission here。Let's change the tone。

 let's change the owner of our user directory。Newly created Postgress。

Then everything is Linux I don't need to go into much detail about this Let's give it a 706 so we can leave the read。

 write and execute permissions correctly as well。Just so you can see。So let's go there。

 let's go here to our CD folder， not CDO Postgres Explorer。



![](img/8d3cb88a8f8f3cf70d5f6c225fa81257_10.png)

It's empty and we're going to download our file here from our GitHub。

So all the development is right here， there is none， no website as far as I've seen。

 official or anything。So let's download it from GitHub itself。



![](img/8d3cb88a8f8f3cf70d5f6c225fa81257_12.png)

So let's go then， I'll leave the link for you。It's all complete so we can follow it step by step。

So there's a widget there for us to download here。Our files are compressed。

So it gives a tar minus x9。Postgres Explorer in its version OK， so let's use Cre a folder here。

 let's see what we have。We only have the binary， so we have a binary file here。

 we're going to throw this binary file there to our bin in this case at our location。

Let's copy this binary of ours here， which is inexecutable， and throw it there to our directory。

 here the local user。I'm working with Linux。The Red Hat system， there you can work with Red Hat too。

 and even fedora too you can。All right， so just so you guys are aware Well。

 now let's create our ENV file so we can create our post Exper。

Make our connection to our Postgres database here， we can do our collection。

Write correctly of all the parameters of our database。So。

 but before that we have to test our connection。So I don't even need to say that our post also has our remote Access remote command。

Ready， so I won't go into details because this is also a Postgres class there in the installation part。

 in my course posts I talk step by step about how to set this up。Okay， but just so you're aware。

 you basically have to configure two files， which is ours。Post Postg SQL Conference。RRPG Underline。

So these two files here to be able to have remote access， permissions and also release access。

So in relation to this， I don't even need to go into details， so as not to be repetitive。

Here in our Prometheus we have to make our remote connection， so we will have to use。

What is our PSQL client？If you don't have it yet， then you can take the test here。Let's go back here。

 PSQL， it doesn't have it， so we have to do our installation of our Postgres client。Is this a client。

 okay， I'm not installing or we're not going to install the server here we will only install a client utility for remote connection to work here。

 so let's do the installation。For red Ha systems。Linux DNF， install。

 Postgress for Uuntu and Debian systems， that kind of thing。

We can use the command app to install Postgress clientient。

So just so you guys are aware of our difference here in the installation command， okay？

Come on then give it a DNF， I'm going to do a DNF Postgress。

 I'm just going to install the client and then I'm going to do a remote test that。Our PSQL。

 which is our in our PSQL command to access remotely here， install here too。

Remotely access our Postgres， correct， so as not to have any type of authentication problem。

Dedication， ready and very quick， it didn't take long because， as I said。

 it's just the client PSQL is now working。I got an error here。But we already have our binary。

Now we have to access it remotely。So with your host name， your IP address， host name， IPV4 and IPV6。

 finally， access your post。Remotely， the port that is running here is the default and user post。

 the Postgres candidates， everything administratively。Then PSQL， the Postgres user。Less than that。

 yes， our host here IPV4 IPV6 host name minus port 5432。The default port。

 but may be running other ports and the posterss database， he will ask for the password here。

I said 1，2，3，456， so it's pretty simple 1，2，34，5，6 All right， now you're entering our creation。

So let's create a specific user here so we can use it in our Prometheus and monitorit。

Calmly our metrics so as not to have any kind of problem。

 so we will do the same thing here that we did with ZabX。

So let's go then create User CBX Monit as the same nomenclature as our Zabs to keep here。

The pattern is with the password， 12，3，456。And let's give our main grant here。

Grant PG Monit to DBX Monit Use。Okay， this is also important。

 so this is also important and it is important to give the permissions correctly。All right。

 so now let's get out of here。We will now do the test through our ZabX Monitor user。

We created it here。So let's change here except the monitor user。And that's it。

 then put the password here， we created1，2，3，4，56。All done， we connect。

 then we make sure that the remote access of our Prometheus， our Postgress is。Working properly。

 so we need to make sure about that first you can see that the symbol has even changed here。

 which proves that I am using a common user， not a user with superpowers just to monitor。

Here is our database。So save these credentials IP address， database， user port， things like that。

Because we are going to use it now， so let's go back here to our app Explorer and let's create a file。

Here， it is a post Explorer type file， which is our nomenclature。People use it。A new little file。

 and in it we will configure the remote access that we just configured here。

So let me paste our file here。Remembering that all these commands and files are all there for you to download。

 follow， step by step， so our variable that you should not change is the data source name there here you put your credentials。

Connecting to your post。Username in this case CBX monitoritor password 123456 that we just create an IP address or host name。

DNS Dy DNS。Here， Port 52， the default port。So if I have another port， change it。Postgress databaseb。

 which is De too。And let's disable SSL so here it is configured successfully。

Here if you go to LocalHost， there is this module here。I'll show you just for observation， okay？

Local host。So how remote is it， so you put all your credentials here， then save and exit your file。

If you are using nano winee。Anyway， we have several text editors here，Okay， now it's working。

 what do we have to do now？We have to create our demon， our demon is our system D。

So let's go there so we can make our correct configuration here。So here is our great command。

It is actually a command that creates an entire file， which is our little file here， Postgress。

 Explorer Services， New service Arch System。Well， everything is standard here。 Okay。

 I'm not even going to talk much about it。 The important thing is this here， look。

 the directory is the。It's the complete command。四。What does this mean we will call our binary post Explorer here。

 which we ended up installing and downloading from。GitHub。

 it will all be through WebWe Listen headers。😡，The port is 9，187。

 so we're going to go into our Prometheus here at Do 9187。

That's where the metrics of our political system will be。

So be careful not to leave this door exposed。Not just the post。

 only Prometheus must have access in a local host way， so to speak。

Being able to access the metrics that we are going to use here。

 so that's something to pay attention to as well。You administrator。So let's go then。

And our Port ofmetrics website where all our files will be located。So we created our demon。

 so by default here is Linux。After creation， you check your files here if everything is correct in our configuration and change。

The permissions， here it is from our Postgress file。This is important。

 the root user changes our user to the Postgres user。Okay。

 this is important so that there are no problems。So if you do。

 run the XON command again in the CH mod。Here， this is important。Become executable。

 we change the usage permissions here， this will not give an error。Because here， look。

 let's go up here just so you understand what we're going to execute as the Postgress user。

 so it's important to have full access to our file that we just created。Okay。

 so this is a Linux topic， but just so you can recap， it's because of you， review the read。

 write and execute permissions for this file。So， just so you're aware。

 here reading execution is writing。It's all here。Good， once that's done。

 let's now create a demon file。What do we have to do。

 we have to do the famous reload to reload all our files， then give a demon reload。

 and let's do the famous system enable now so we can start it。And then enable automatically。

So that's our enable Explorer Postgress Explorer command。In our archive。All done。

So it was created successfully and we can see our status。

Let's see here our status then configuring successfully。Running so no error of any kind。

 and here are the latest， the last logos are our last logs so we can create our archive。

Are you listening yet？So our door is now open， 9187。So we can know， so let's go。

 let's look at our metrics。

![](img/8d3cb88a8f8f3cf70d5f6c225fa81257_14.png)

So let's come back here， Our Prometheus system is working perfectly。

Let's open it here as it's on the same IP address， just open port 9187。So let's copy it here。9187。

Look at him here， see。So here we have our Explorer， it's our metrics for us to be able to visualize。

That's quite a lot， it's a lot， so you can see it here and it keeps growing。

As it gets more metrics from some data， it increases。For example。

 if you are going to create new databases， new templates， etc， these things， it keeps increasing。

 it just keeps increasing。It's a lot， look here， I can only believe that there are more than 100。

 that's easy。Over 100 metrics even more than that， but if it's 200 I didn't count。

 but there are a lot of metrics， there are a lot of metrics， so it's quite interesting。As I said。

 our Prometheus owes almost nothing to ours as； I'm going to use the graph so you can visualize our dashboard。

There are many parameters， there's no way I can tell you all of them here。

 but deep down we're going to talk about some， but we。You have to see the main ones。

 what is the memory consumption， the size of our databases， the size of our disks， how much？

Of transaction that has， reading， writing， removing， inserting。These are all important metrics。No。

 you won't be able to monitor all of them because there are a lot of metrics。He can do it。

 he picks up a lot of things。It pulls a lot of information from its database for us。

DBA R administrators。But it's impossible for our files， right， which are our files for backup。Backup。

 replica， everything， cluster， all that too， it is monitored， but it is a lot， it is a lot。

So there's no way I can tell you all of them， okay？But here's another test that is working。

 it is being monitored。Then we create alert metrics for some important parameters。

 for some parameters。Which are vital， so to speak for our database。

Now we need to make our interconnection。So our method is already working Now we need to make the interconnection through our Prometheus。

 so let's go back here to our Prometheus and let's make our connection with our exporter。



![](img/8d3cb88a8f8f3cf70d5f6c225fa81257_16.png)

Let's create and edit our Prometheus YML file。If you don't know how to give the locatecateOops command and look for your file。

 where is it located？It is usually in C OK， but it's here， let's edit this little file here。Okay。

 so let's go then。Here comes our alert about file rules。Let's go here to the scrap Configug part。

I'll edit here with my text editor。Better， because like this file it is quite annoying。

 because it has the temptationations part。Spaces， those things to him。He alerts， gives warnings。

So I'm going to open this file here for an IDE。I recommend that you do this too。

 because it makes our day to day lives much easier， so through our remote file here。

 you can use As samba。

![](img/8d3cb88a8f8f3cf70d5f6c225fa81257_18.png)

Using Windows smoothly using Sammba， I recommend remote access。Let's see here edit our file here。



![](img/8d3cb88a8f8f3cf70d5f6c225fa81257_20.png)

We will be able to edit our file here。All done， our file is here， it's much better。

 I opened it here with my eyed， so let's put it here。Here below in the Sc Config section。

 if you have others， just go and put them here。Let's put it on then， let's put a new jobs here。

Job name。Be very careful with identification， Okay guys。Here our alignment has to be perfect。

 without any excess or deficiency。It won't give an error， so here's our name， our scrap。

That's our scan。Collection monitoring Update are collections， Five Hves。

You can change this here as much as you want。

![](img/8d3cb88a8f8f3cf70d5f6c225fa81257_22.png)

And the metrics here。Our patch method is Matrix， which is this one here。Matrix。



![](img/8d3cb88a8f8f3cf70d5f6c225fa81257_24.png)

And where are our metrics for our Prometheus to collect data from our database？Postgre is our target。

 that is our target， our purple purple itself。

![](img/8d3cb88a8f8f3cf70d5f6c225fa81257_26.png)

1 billion270，19，187。Could this be our little door here in the matrix， so that's all。



![](img/8d3cb88a8f8f3cf70d5f6c225fa81257_28.png)

Just these， one， two，3，4，5，6 lines that we will add here，Save， let's go then。



![](img/8d3cb88a8f8f3cf70d5f6c225fa81257_30.png)

Saving our file here， I already saved it， I've already edited， I already saved it， now let's do it。

 let's restart our Prometheus diamond。😡，We edit the file every time there is an edit。

 you have to have a demon， we have to restart， then restart and Prometheus。



![](img/8d3cb88a8f8f3cf70d5f6c225fa81257_32.png)

All set， right， it's not difficult。Now let's look here at our browser。

Let's press controll F5 to clear our cache； This is important， clear your cache to renew here。

Let's see our target status here。Here is the post op。So it's working now then。Oh。

 and also our collections， if our scrap scans， we will see here。

So let's start with PG top PG underline， so here we have all of our， so we have all of our metrics。

But everything， everything that's here， all of them， everything， everything。

 everything that's here is here， so here you choose a metric if you want a database。

Then you see the size of each database here。So here we have all our databases already created and we have our size here。

Inbittes， if I'm not mistaken。Just so you can see it here。Okay， here's the chart too。

 in case you want to see all of our charts here too。The size of each one， but as I said。

 the graph itself is the graph。But it doesn't， it doesn't。

There is no way the good thing about Prometheus is not what I say there， the metrics are good。

 it's actually very good for that， but for graphics we really need a graphics so we can have it。

It's perfect for that Come on， let's go then， so in the next class we will install the graph and synchronize our Prometheus。

With the graph and download the specific dashboard for our Postgres here from our monitoring。

Then it will look really cool， I guarantee it， So guys that's it， okay， now it's over here。

Let's continue in the next class so it doesn't get too tiring， but there it is。

 our Postgres database is now synchronized with our Prometheus and fully functional。

So guys that's it， I hope you liked it， and let's go to our next class。



![](img/8d3cb88a8f8f3cf70d5f6c225fa81257_34.png)