# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p97-P97-创建HTTP服务发现--BV1bjAgzAEAg_p97-

Hello， everybody。Guys， another class， this time we are going to talk about a web based configuration so we can get information from our。

Hosts are our discoveryovery server via the web。So you actually need to create a web platform and a web server and our Prometheus goes there。

And get this information from our targetsrgs hosts。So then we have a difference。

We work with archives。But let's work with the web。So always work with the type format， that's fine。

And it might be a little safer， we can work with authentication， one through an encrypted key。

Our alt too as well， which is another type of authentication security as well。

 which can be worked on。Also by our Prometheus， so I find it very interesting。

 he will be able to get the information there， you edit it and get it from there， Here it is。

 here is a brief， a brief example of how this format file should be configured。Of typeype Jason。

The words target and labels should remain， okay， you can't translate it， anyway， you can't change it。

It has to stay that way， even in English。And here are our faces。Your list of hosts。

 Sure you want your list made。All right， so this is another way for us to work with our discoveryovery server。

Well， let's go then。Let's start here。

![](img/c169be42078be7e3e5b27601c2c93c13_1.png)

I have my Prometheus here； I'm going to create a web server， but we can work。

 let's work on our flask。Which is a very simple， very basic web server written in Python。

Fask runs on Python and we can make our file run on it。So I'm here working with Linux。

Working with the Red Ha system Not there， no problem， Give DNF install Python 3 PP。

If you don't have it installed， if you have great， if not， go there。

 if it is the base of Uuntu server systems， just replace DNF with Apt。

The word of our program is the same。So let's install Python PIip to be able to install the packages。

Let's install Flask， it's very simple PIP install Flask Flask for those who don't know it's a web server。

To work with Python， very simple， very light。It is very complete， too， so he's quite interesting。

 and now let's create our web page。Okay， you can open an IDE， you can work as an IDE if you want。

I recommend that you worked because you already work with more programming， so do that。I recommend。

So let's go to the Prometheus editor。Okay， let's go， let's create our file here。



![](img/c169be42078be7e3e5b27601c2c93c13_3.png)

Oops， there's nothing let's go then I'm going to create one and only one file。In Python， right？

Let's create my file here。M Python。

![](img/c169be42078be7e3e5b27601c2c93c13_5.png)

Very simple， Let me go here to my marker。Here I came up with TC Prometheus。

 which is the name of our file。So let's go then， let's import the Flask library。Let me put it here。

Our header and our Python file。You don't need anything， it's not mandatory， but it's good。

So let's come here and importm Im flask。Let's create our FlaskG and our list of services here。



![](img/c169be42078be7e3e5b27601c2c93c13_7.png)

So what is our list？We have to follow this little list here。

 the JO type format is here that will be placed on our web server that our Prometheus will pick up。

It will capture the information， our data。

![](img/c169be42078be7e3e5b27601c2c93c13_9.png)

So it has to be a little list that you follow。Follow the settings。The J type format is here it is。

It's a static list like that， but we can Let's create another class so we can make changes to it。

 you can make changes to it via the web。You can create We already have flask so we can create。

 for example， an authentication to log in and modify the lists right there。

 so it's interesting to do that here， so keep the words target and labels and put as many IP addresses here as you want。

IPV6 IPV4 is everyone's port。Where are each person's web pages respectively， if it's Windows， well。

 everything too。Everything is set up correctly。And some other tags are labels， How are they？

Where is the data center， the job， what is it？You can also use it as a database， web servers， etc。

So you can configure all of this here in our service。Well guys， this is the main part， so to speak。

 now let's finish our code in Flask。Okay， let's put it here。

 let's run it on port 8080 to avoid conflict。I generated a post method as well， you can edit it too。

😡，You can add a new service if you want。But I will show that in the next classes in our run app。

Shall we put it on port 8080， okay， let's leave it running。

But remember that you can make any type of web server， this here is just a single one。

One more suggestion。Because flask is simple and practical， it works very well。Okay。

 so here's our little list。

![](img/c169be42078be7e3e5b27601c2c93c13_11.png)

So this is the list that Prometheus will get here and our target here is our discovery server。



![](img/c169be42078be7e3e5b27601c2c93c13_13.png)

Okay， it's going to be a service bar。So you just have to enter his services bar and it will work perfectly。

Let's save then。

![](img/c169be42078be7e3e5b27601c2c93c13_15.png)

Let's create our file here， you can see that our file is already here。Now let's open the door。

 let's open your firewall port， so if you have any kind of firewall， open port 8080。



![](img/c169be42078be7e3e5b27601c2c93c13_17.png)

![](img/c169be42078be7e3e5b27601c2c93c13_18.png)

I am installing on the same machine as Prometheus， but you can do this on any machine。

 it doesn't necessarily have to be on the same machine， from the same host it can be anyone。

Let's go a CMD reload firewall and let's create a demo for our flask。Let's go， We can run it。

 let's create a demo for it， just like we created the Prometheus demons in short。

 a bunch of services。So let's create it here， I will put the server name RPR Server SD。

This will be the name of my demon， it's a discovery server， so that would be ours。

Our nomenclature services Let's create then you are of Ty Python。So it's all Python flask。

Then it will call Python。So here it is very simple。

 Flask Ser for OSDHTTP Root User Root directory and put it here in the auditorium right。

It's not in the root directory， it's in Prometheus。And here is our binary binary。

 it's important that you call him all Python 3 is there。Let me correct this here。

 it's not Prometheus。Here too。You have to put the full path to Prometheus。If you want to test it。

 test it， copy exactly the entire code here， copy all this here， saveve and exit。

Save and exit and test。See if it will run。It ran perfectly， do you see the IP address？

External address and run the internal address。

![](img/c169be42078be7e3e5b27601c2c93c13_20.png)

Let's open the services link here。Service without sililla。It worked。

 I'm seeing the J type format here。You can see that our browser already understands that this type of format already shows it to you correctly。



![](img/c169be42078be7e3e5b27601c2c93c13_22.png)

So the command is not working。So let's take it out here then Excel， so our binary is our command。

Sorry， this is it， it's calling the binary。All very well。So here it is。And that's it。

 that just how do we create a demo？So let's reload。Let's continue here， OK， step by step。

 demon reload， the same thing， and let's run it， enableable Now services。Our server SD server。

 which is the name of our file。Remembering that the name can be whatever you want。

Let's call our status here， we will be running status， running active running。Perfect。

 so it's running， it's enabled。So if you reboot the machine， you will need to restart the machine。

If she turns often and on this web service of ours， our service here will work perfectly。Okay。

 here's our memory consumption。Here are some information， the PID in case you need to kill him。

Anyway， we need to restart and here is our Flask server command。And he's speaking perfectly。

So our demo is ready and our server is always online。



![](img/c169be42078be7e3e5b27601c2c93c13_24.png)

![](img/c169be42078be7e3e5b27601c2c93c13_25.png)

You can give it a refresh。Is our server working， if you want to be sure of what is going on。

 do not give the SS command you are running on port 880。Are you listening to listen？Perfect。😊，Well。

 now everything is fine， everything is perfect， now let's edit our Prometheus file。

 we need to configure it so that it can find our web server。



![](img/c169be42078be7e3e5b27601c2c93c13_27.png)

![](img/c169be42078be7e3e5b27601c2c93c13_28.png)

So here we go， so let's edit our Prometheus file， our main Prometheus file。Well， let's put it here。

 then it goes。It will also be below our scrap config。So let's create another job name here。

 another job name， be careful with the spaces， Okay guys， be careful with the spaces。

 otherwise it will give an error， very simple。The will is on the same line。Along the same lines。

 here are the spaces， the metrics。And here is our URL。1，2， right。And our path。

You can see that we have this difference here， look。

 because by default the X path metric is our target。If I'm not mistaken。Later。

 some other name that I don't remember here， anyway。Matrix， so by default。

Our path method always searches for the matrix。

![](img/c169be42078be7e3e5b27601c2c93c13_30.png)

Our Matrix directory， but our flask is like services。



![](img/c169be42078be7e3e5b27601c2c93c13_32.png)

Services， so we have to edit this from here。Just put our metrics and services here。Okay。

 this is important， you won't find it。And here is our full URL， so it has to be accessible。

This web server or Prometheus has to see how I am working on the same machine， then no problem。

 but if it is some other machine， release the firewall access and if you have some other network on some other。

Local， that's it。As I said， these are networking issues of VPN。

I believe it is much safer to be able to maintain your access to this web server。

 as well as any other type of service。So here's the full URL。



![](img/c169be42078be7e3e5b27601c2c93c13_34.png)

Sure， and every time you edit， now you just edit this one， our web servers。😡。



![](img/c169be42078be7e3e5b27601c2c93c13_36.png)

You don't need to edit here anymore。Okay， this is going to be static。

And every time Prometheus goes there and gets the information at the configured interval。

 which is every 10，10 halves。So every1 halves he goes there and refreshes， so to speak。

 the web page and gets the。

![](img/c169be42078be7e3e5b27601c2c93c13_38.png)

Information here， so if it's wrong here， it will be wrong there too。

So you have to be careful with that All right， so let's go then。



![](img/c169be42078be7e3e5b27601c2c93c13_40.png)

Let's save it here。Notice given let's Sa let's restart our Prometheus， be careful with spaces。

 see if it works as active running。Excellent， because if there was any wrong space。

 any kind of error。

![](img/c169be42078be7e3e5b27601c2c93c13_42.png)

And now， all right， it's working， so here are our hosts Let's see here our status refreshes the web page。

Let's see in Discovery here。Look here HTTPSD， see here it is working。

We have our targets which are the tags， the labels that you can put as you wish and here they are。

The addresses addresses IP Services。It's all here。A lot of purples were placed here。四。😊。



![](img/c169be42078be7e3e5b27601c2c93c13_44.png)

So another discovery method working。So guys， that's it。 I hope you enjoyed it。We can edit this here。

 we can make our flask a little more interesting， for example， by adding authentication。

And edit our main file here， so make it more interesting。We'll look at that in the next class。Okay。

 I'll try to create a more personalized class here about this web page of ours。

 which is very interesting， and many of my students have already asked for it。So that's it。

 let's go to our next class， have a good time and let's go。



![](img/c169be42078be7e3e5b27601c2c93c13_46.png)