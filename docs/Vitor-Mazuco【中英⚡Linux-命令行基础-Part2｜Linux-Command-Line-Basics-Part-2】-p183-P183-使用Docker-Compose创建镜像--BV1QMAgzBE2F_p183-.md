# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p183-P183-使用Docker-Compose创建镜像--BV1QMAgzBE2F_p183-

Hello to all students。 How are you guys。 Well， today we are going to learn how we can create images with our name。

😊，I composed a tool provided by Docker that is mainly used for us to be able to run in。

Orchestrate containers， running on just a single host。In our Docker， okay。

 this basically includes continuous integration。We can also do automated testing， quality control。

 among other things。So basically our Docker compose， it basically uses our I file。

 which is a kind of XML like standardization as input here。We have here， for example。

 an example of how it works， there is version 3 version 3 onwards。

 which already has more to do with the Kubernetes part with Docker has version。

Two that can also be used and more used more to even compose the same。

So basically I'll leave it here for you how it works here。



![](img/a6d037177fb764acf2c20591cc468e96_1.png)

For version 2， it's not much different from version 3。But for example， what would it be like here。

 here we have our version， which would basically be version 2。So being 2。

4 in the latest version version3 as well here in this part we will study just more forward OK。

 so we have here some types of services that are， for example。

 if you do not specify these types of services， they make up our application in the block。

 of services that all go here。Sorry， here in this configuration， for example。

 we have a web service here， which is the name you want to be given。

The web service will be using an image here in this case here。

Our image here that is there on our Docker hub。Okay， so it must be an image that is available there。

In our Docker hubub we can use。We have a build here that is also a type of configuration。

Once we build our service， where will it be built？And the doors Port 80， for example。

 is publishing on Port 3000 of the container， it is on port 80 on our host。

 so it's a port forwarding here， okay。Our service here at DB， for example。

 is using another name here。Our DB here 2。0 that would basically be our version。

 which will basically be a custom database， so you can basically use a post as a MySQL database。

So in this case here， a Postgres which here is our volume in our library。

The data from our database So if the image， this again， this image here is not in our Docker cache。

Just as we have done on other occasions， it will be built from the Docker file app。

We have to be built， there it is； finally we have our volumes here it is basically used by any of the services that should be declared in our configuration here。

So this is our volume that we made， our configuration。Okay， so this is pretty straightforward。

 so you can run multiple types of contours all in one。

 only once is it necessary to install this Docker compose because it is not installed by default。



![](img/a6d037177fb764acf2c20591cc468e96_3.png)

So here on our Linux， we need to do our installation。Okay， so we have to install it on GitHub。

The version we want to choose is 1。201。274。You can choose other types of versions。

 an updated version， but on Linux it's quite smooth， we just download it here and make it executable。

An executable binary with the modD+ Z create a link so we can leave it there in the links。

Are binary for them on the spot。And from there we can use this type of command in our shell。

Example that composed verses so we can see here what is running smoothly。Also。

 please use the minus H so you can visualize。We all have ours here， we are in command。

 our command here is already working perfectly。Here is our configuration。

So many other commands that we will use throughout our file Anyway。

 we'll basically explain how it works， but here's a brief description of all the features。

 commands and if you obviously want to know how to install it。



![](img/a6d037177fb764acf2c20591cc468e96_5.png)

Here are our updates。Both for Mac， for Windows， Windows also works for Linux 2， so guys。

 what are we going to do now， let's test how our Docker compose works。



![](img/a6d037177fb764acf2c20591cc468e96_7.png)

How does it actually work in practice， so if we follow， for example。

 our previous logic here that we did， we will。

![](img/a6d037177fb764acf2c20591cc468e96_9.png)

![](img/a6d037177fb764acf2c20591cc468e96_10.png)

Create a file called Docker， composeose YML， and that we use。But since there are several files。

 so there in our GitHub， we will download it in our GitHub Here is a clone in our directory on our Linux and let's go to the Docker Compposed directory for。

We can study Linux here inside a Docker directory that was created inside it。

Here we have a Docker Comp file， which is the YML。This one is a default name okay。

 it's a default name and this is the file we want to use。We can even visualize how it works。

Let's give you a wine that we can already see here。So it basically has the same logic。

We have our web and database services here。And in it， we have our images。

These images are there and our Docker as available。

 which we will be able to view here in this link here。



![](img/a6d037177fb764acf2c20591cc468e96_12.png)

Any type of Docker image。You don't necessarily need to use these images here。

 so here are some pictures in our Docker hub you can use the port that we defined as port 3000。



![](img/a6d037177fb764acf2c20591cc468e96_14.png)

And what volumes will we want to use？Then。We'll use a volume setting here。

It's a post I made here with our database。So basically ours is our base image from our here。

 from our first image。She's basically an Alpine， We're going to use an Alpine version 12 here。

 and here， since the database is our baby， we will use an Alpine Postgre 12。There is no GitHub。

 so there's nothing like this in terms of image creation that doesn't already exist。

 so that's basically what we did。If you want to view it here on R right， browse our web panel。

 for example， R。DockerFile is here real images here of node the 12 December that we will use here。

Our node is going to use our database， our database。We also have a Docker file here。

If you want to view a CAT here。There will also be a Postgres Alpine OK。

 this is in version 12 post so you can change it。Obviously， if you want， that's fine。

 it's so that we can run it all at once。And we can first build our images， we have to run it。

We can initialize the command Docker compose up up as our installation initially， then it will。

See if it already exists in our cache， then it will create a build， if not it will download them all。

 right？So you can see here， we will also create other types of configurations as well。

 and you can see our configurations there， after you have downloaded it。

 it will initialize our Postgres here。So he goes here to our web campus。

It will extract all our settings here and will initialize our database Uza。



![](img/a6d037177fb764acf2c20591cc468e96_16.png)

Linux Alpine Let's create our table remembering that we have an initialization file which is the NDB。

 which are some files that did the。

![](img/a6d037177fb764acf2c20591cc468e96_18.png)

Our database resets and as you can see here， in blue or green。Sure， maybe we have the log here。



![](img/a6d037177fb764acf2c20591cc468e96_20.png)

Our database generated log output。And in yellow or orange， anyway。

 that was service was generated by our web service。So it's already activated in our database。

 it's already activated， receiving connections in its， running an application on Port 3000。

So if you want to enter here on Port 3000， you can anign200。20 at Do 3000。

 we have a simple application here okay， it's just so we can see it running here and working。



![](img/a6d037177fb764acf2c20591cc468e96_22.png)

If we want to run it， for example， and leave it in the background， because here we are using it。

Our terminal， so we have to leave it activated here。If we press C C， it will wait to finish。

Then it will close， it will stop。In fact， our database containers。

 which is a Postgres and our web application。Which is the node that is using a node in our configurations？

So we both stopped in a calmer manner。Let's say it's the stop。

 which is you stopping in a more sophisticated way and we can run the command。Docker with less D。

 which then goes up in the background。

![](img/a6d037177fb764acf2c20591cc468e96_24.png)

In other words， you can also have access and you don't need it。

 you can press enter here or pressF5 and run it anyway。



![](img/a6d037177fb764acf2c20591cc468e96_26.png)

If you want to see what is running or not。You can run the compose command the same command as in our Docker container。

 remember that we used it here too。It's the same thing， so we can see our database here。

 which will be our Postgres。Being used here on port 5432， which is the default port for our Postgres。

And our node that we have here on the Web port that we call Docker Compose Web running on Port 3000。

From our host and is also running on Port 3000 in our application。You can view it here。

 and if you want to， for example， stop and clean up the application， you can do that too。

 you can run the Docker compose post command so you can stop both containers in a。

More peaceful or even remove our configuration。You can run our compound down and remove our volume。

 which is the minus V that you then remove。Not only the volume， but the network as well。

 and the volume that was created as well， so remember that weve worked with volume and networks。

 we can remove these too。Settings using the minus V option When you use down， down。

 you just turn it off and just turn it off。Basically， it just turns ours off。In our configuration。

 it turns off less V。You actually remove both the network and the volume。

 so you have to be a little careful therewith。Relation to this type of configuration。

 if you want to define another name， for example， if you don't want to define this name that we。

Created can define another name for your application； for example， unless my app is going up。

 then it will go up anyway。It will use the node files。The Postgress files。

 so it will use the same thing and in this configuration so we can run it。

You can see that it will work perfectly， and it will work smoothly。You can see what ended up here。

My app， do you see here？So we can change our name if we want。If we want， for example。

 to scale services， for example， suppose our， application is active on the web and if you want。

 in a more professional way to make our。Scaling In other words， to avoid system slowdowns。

 neutralize these types of problems and LiA。More powerful service， that is。

 running on more than one service is our configuration。

So you can run the Docker command with upscale to scale by 3 equals3。

You can see that there is going to be some kind of error， it's normal here we have our Web 1。

 it will give an error， Web 2 will also give an error。

 only Web 3 will give success why did this happen， because we need to specify the ports of our container。

And issue the port of our host。Then you issue the port of our host， which would be my real machine。

And specify the port of our container。So how can we do this to be able to improve our scaling？

Let's close our application； give a compose not only to be sure it has been closed。

So we can actually go there and turn it off。It might take a little while， that's okay。

But we are guaranteed that everything has already been stopped and removed and then we will change our file herewith。

A compose。YML。 So let's change this little guy here。Let's edit。

 he uses his text editor or his eye on his Linux， and what do we have to do here？

Change our build here and our port here。Let me get it here for you in a quicker way。

Let's basically change our build here， leave our port without the host port， leave it。

Like an empty field itself。Porourt 3000 here， and here we put our build。

 our directory would be the database and our volume。

Then it would be the same volume that we did in the last configuration。

So this is basically what needs to be done for us to be able to scale our。

Application If it was obviously a success， you then avoid some types of errors or problems。

So you have here the same image， the same image， Let's work with node。The post was the same。

 we're just going to scale it up。Our docker with our Docker composed， All right。

So that's basically it。Let's save， let's exit here， and let's climb again。So let's give our compound。

To boot and let' scale them into three。We can see that it is made up of less than three scale web。

So there you go， you can see that it's already working， the debug was already active。

 so you won't just need web web2 and Web3 you need。Be done。

 so if you want to see if it really was or not， let's do a test here as a Docker composer。

PS look how cool it is， we have three Dockers running the same application。

This way we can have three instances of the same database。

Here is our Postgres and we have three web applications here， one running on Port 327683276，970。Okay。

 but they all have the same direction to port 3，000。Come on， you can view the ports， for example。

 here， this one here is for link 1 link 2 is for link 3， for example。

So you can finally use a load balancer。A port forwarding finally。

 so you can use this to scale the application。Let's do a test here Give a kill command here4 to be IPV4 on port 3277768。

In that case here you can see here， the PAs application ran smoothly。

Let's kick here the also worked successfully。

![](img/a6d037177fb764acf2c20591cc468e96_28.png)

It is070 also successfully。Okay， so let's see if it will work here too。Let me see here 076，970。



![](img/a6d037177fb764acf2c20591cc468e96_30.png)

38， right？All done， all three gave the same result here so we can scale our settings。In other words。

 we have our docker composed， fully functional and scaled。So guys， how do you do it？

So do you have any questions or concerns that you can ask during our course？So hugs to everyone。



![](img/a6d037177fb764acf2c20591cc468e96_32.png)