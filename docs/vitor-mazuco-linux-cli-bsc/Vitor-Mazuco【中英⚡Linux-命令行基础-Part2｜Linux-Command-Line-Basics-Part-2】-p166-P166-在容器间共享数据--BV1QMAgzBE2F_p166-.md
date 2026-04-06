# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p166-P166-在容器间共享数据--BV1QMAgzBE2F_p166-

Hello to all students。How are you， honest people， here we will learn how we can share data。

Our volumes here between our containers， between different containers。

So this is that kind of sharing， although it is very interesting and very cool。

It can generate several types of conflicts in the concurrency requirement， that is， a type of docker。

Is creating another type of Docker is removing and or a third Docker as container is reading？So。

 so that it is in a more organized way， so that one is not， so that one does not interfere。

On the other， which is basically the purpose of Docker is to create。

They are the creation of containers independently， precisely so as not to interfere in another case。

People want， sometimes we also want it to be shared。Share with Tnner。

 share data between our containers。So we can avoid this type of conflict。

How can we do this We can create an application， for example。

 that only performs our process of creating or modifying。Data。

 while all other processes just did the readings。So that's an example。

So a container does only data creation and removal。It's another application， it just reads the data。

So we can have better organization and simply have a more interesting process。

We can also modify a volume as read only。As I said in the last class。

 we can protect this data by modifying it and only。A container can， for example。

 have the power to remove that data。Okay， so let's now create a new beginning。

 in case you want to create， for example， a new container。Let's give an example here。

Here is just one example， you don't need to create a volume， no， but supposing we do。

 a volume called Share data will be indexed， it will be mounted on our Linux alpine there at best。

And here we will create a container， so let's create a read only read write Mo container。

 which is the default。So here you have our little key。We run the echocho command so we can create。

We created a file。Our file is there。Our data sample。Hey。

 let me see here here's what we have here if everything goes well。

 leave press control+ V and run this command here， which is to create a new Docker， a new one。

A new Linux， in this case， 1。24 and let's create a container called Reader。The reader， in this case。

 please translate into Portuguese which has the same volume as currently assembled， reading。

 which is shared data。Then we create our Uuntu here。Any other Linux？

I'm just changing it for educational reasons here。Then we'll get into his thing。

 we'll get into his best thing。First of all， let's see。

 let's make sure that the file created in the container is actually created。

As we use the same volume。Theoretically it should be the same file， right。

 so let's create a simple TXT right after that we will try to create any file here is any file with some kind of test here。

A command echo any sentence here in the same directory。Let's see here what is data protected。

 right protected， and red only protected。So you can see here the Read only file system In other words。

 it is a way for us to protect ourselves by default， as I said， containers by default。

 they are independent shapes， so one does not interfere with the other。

And what we are trying to do here is exactly the opposite try to share the data here。

Between our containers， so let's go out here， give one or more D。

It also works and let's go back to our face。Let's clean up all of our containers and all of our volumes。

 so we can start from scratch here， let's clean everything up here， let's clean our containers。

 let's remove all of our volumes。Let's remove everything。Now let's create our new container。

So in this case here， how？How do you create it， for example， let's create our Docker command here。

So say if you want to create a volume that mounts a folder on a specific host， then you。

You can create a volume here with the dollar， PWD， Vole source， and a specific folder on your Linux。

For example。So this is just one example of creation。How can we do this， but how can we do it？

In the most practical way or in the most interesting way。So first， let's create a new folder。

I think it's more interesting because we can create a new folder more independently。

Starting from a mount point of our Linux。So let's give our MKDIR here。Create a directory here。

Simple okay， let's go into our directory called Web because this is where our application will be。

Web that will separate our HTML， CSS， JavaScript files and so on。Next。

 we're going to create a simple web page， but we're going to create a really simple web page。

Here index HTML and now let's create a Docker file。

 remembering that we created it in the previous classes。So let's go ahead and recreate it normally。

 let's take a Docker file here let's insert here， we're going to work with our Alpine。

 even though this time we're going to work with。An engine that is a web server。

Web Engine Ser with a Linux Alpine and we will copy here。Let's use a copy。In fact。

 we are going to copy all the files from the directory on our current host to our folder here。

Our shared engines。Well， let's save it； let's leave now， here's ours；

 all files in our engines are active。Now let's build our image。

So let's run our Docker Iage build command。Remembering to be inside our web directory。

 which is an important part， let's look for our。Website user T。Basically。

 it will run our alpine engines and our copy command will work here。

So let's run our container unnecessarily。So let's run it again， our Docker container run。

Let's create a new name here， My site， which will run on port 8000 and port 80 from the outside in。

But on the inside it goes to Port 80。In other words。

 we are going to do this by redirecting ports Later on。

 we will talk about how this type of concept works。There's our Docker。

How can we handle our ports through Docker？Well， once that's done， our Doc is now running。

 we have one running successfully here with a simple HTML file folder。



![](img/16d8775a952f53d0dd3ea95dc3786527_1.png)

Now let's sail。Now let's see if it's actually working， open the browser。

Make sure your Linux IP address In my case here it is 9-2，220。

 but it shouldn't be any different and we're going to go into your folder here in 9。290。

20 at Do 8080 Since our Docker is already running， we have already run it， so it is already working。



![](img/16d8775a952f53d0dd3ea95dc3786527_3.png)

So here it is successfully working on our website。If you want， for example。

 to come here and want to change your index file to any other type。Content。

Let's look at another type of content here。Let's save， let's get out。

Our doc is running in the background， it's running here in the background， so let's save it。

 let's exit。

![](img/16d8775a952f53d0dd3ea95dc3786527_5.png)

You can see if we go to recall our web page。Press control F5 Cl the cache；

 you can see that it will not be updated。So our doc， what do we have to do here？



![](img/16d8775a952f53d0dd3ea95dc3786527_7.png)

This here is an example， we will be able to leave it automatically， but how can we change this？

We have to stop and remove our current container， rebuild the image。And again， run again。

 so what would it be like？So let's remove our container here。

Let's stop our image here and build our image and run it again on port 8080。Our website。



![](img/16d8775a952f53d0dd3ea95dc3786527_9.png)

So yes， it was updated successfully。

![](img/16d8775a952f53d0dd3ea95dc3786527_11.png)

But it is obvious that this is impractical。Imagine you。

 a developer who when you want to create a website， you have to do this every time。

So how can we do this in a more practical way？It's time to use volumes， remember。

 so this is how we can do it。So once again， last time we will remove our current container。Again。

 let's recreate it again here， only with a volume with our PWD， which is the directory。

Current that we are working on， what is our current directory correct？

And that's why we can attach it。You can attach more content our files。Nothing has changed， right。

 but if we come here and do an LS here， change our index here， indexex， I don't know， updateate。

Any type of content here， write anything here。

![](img/16d8775a952f53d0dd3ea95dc3786527_13.png)

Hello， hello。You can see here that it has already updated on time， so this is good practice。

 so you can see that our changes are already made on the spot， so you don't have to stay。



![](img/16d8775a952f53d0dd3ea95dc3786527_15.png)

Stopping the container， Up no， you already use the volume with this kind of trick here that our volume is our current directory。

 which？Is the motto of our PWD command， which indicates our current directory and which actually shows our。

Current directory， so this is a way for us to create a much more practical volume。

So you don't need to create a separate volume and then index it。Anyway。

 you created directly using our current directory， which is our web and insided it。

Is indexed to the directory there in EngineX。There're in SRC。Bachelor's De in HTML Okay。

 so this is the most practical way for application， program and software developers。

Sites to use Docker in a more practical way。And with that。

 just by changing the contents here in your VIm file for example， you already do it here。

All are automatic change。

![](img/16d8775a952f53d0dd3ea95dc3786527_17.png)

Let's go， let's get out here you can see successfully。Has it been updated， so guys， that's it。



![](img/16d8775a952f53d0dd3ea95dc3786527_19.png)

So I hope you enjoyed our class today。Don't forget to leave your review。

 it's there in our course and if you liked it， you can leave a comment later。

There are if you have any doubts， questions or even suggestions for classes。

 you can go to the forum of our course， get in touch， so that's it。



![](img/16d8775a952f53d0dd3ea95dc3786527_21.png)

Hugs to everyone。