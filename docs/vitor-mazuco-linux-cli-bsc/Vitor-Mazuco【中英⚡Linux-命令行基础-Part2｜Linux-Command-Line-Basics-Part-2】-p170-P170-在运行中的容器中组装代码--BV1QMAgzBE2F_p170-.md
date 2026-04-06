# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p170-P170-在运行中的容器中组装代码--BV1QMAgzBE2F_p170-

Hello， everybody。I think we're going to learn how we can assemble our code in a container while it's running。

So the first step is to make the changes immediately and execute them。

By basically using a text editor and automatically we can do everything more automatically。

Inside our container So in the last classes we saw how we can map a map like a folder， a directory。

Of hosts arbitrarily within our container。So we're going to want to reuse this。So， for example。

 if we want to create a folder or directory with our projects。In a container too， so， for example。

 how would our volume work？

![](img/b4445e405dde0dd7678d55ca4b741bcb_1.png)

We already did it， said the Docker container。We would choose our volume， for example。

 in our projects and leave it in our app。So this is our line here from our volume。

 which contains our host here， our folder。Our folder， so to speak。Our absolute path in our Linux。

 and what would our portfolio look like， so to speak， our path is a mapping。Inside our Docker。

 So how can you do this？Let's go to the NodesC Food directory。Note that we already did this in class。

 in past classes。Let me see full load。And here we have our files that we created。

Let's map out how we can do this in a more practical way。Using our Docker。

 including in a more practical way， using our PWD， which is our directory current here。

 so we don't need to do indexing。We climb and in its place our absolute path will already work。

So if you want， for example， to try to have the current order mapped to our host。

Let's do a configuration here。Let's open our index file here。

JS let's edit here at the end of our file。But a path is no longer a get， but a root。

 so to speak in our get。Let's put the status here so he can respond with a simple， OK。That's enough。

 let's save and exit our text editor here and then let's run our container again。

Only this time we are going without reconstructing the image， first， let's go with it directly。

 then a container on， and let's create our app here。Our volume of our current path in the app。

So you think that browsing our browser there on Port 3，300， you can see that it will work here。



![](img/b4445e405dde0dd7678d55ca4b741bcb_3.png)

![](img/b4445e405dde0dd7678d55ca4b741bcb_4.png)

Usually are Docker using or reusing our files。We did it on our laptop。

So if we even go to another terminal here， open another terminal in your Linux enterter。Again。

 in the same directory。You can come in if you want。

And give a curl command so you can see that your status will actually work correctly as it did there。

Our status will also work here with the word OK。

![](img/b4445e405dde0dd7678d55ca4b741bcb_6.png)

Here we will also run the Sta command。I'm okay， will he appear normal， all good？

So if we want to make a change that is not reflected in our running applications。



![](img/b4445e405dde0dd7678d55ca4b741bcb_8.png)

Yes， so we have to run this command here。So let's run this with our file already running。

Here we will run our Docker Exec command and you can see that we managed to execute it again。

Our file。So this is a way for us to configure it and then we can run it again。

Our previous command and see our file status there in year 3，300 on port 300 and in the status。

That our command will continue to appear here。But it's still a little more difficult because we have to restart it manually。

 but in the next class we will make all of this more automatic。

 let's leave all this in automatic mode and even when we change some type of file。



![](img/b4445e405dde0dd7678d55ca4b741bcb_10.png)

Within our node， we can reuse automatically， both in the node and on the machine。Real as our Docker。

Remembering that this type of configuration is valid not only for node， but for Python， for Ne， etc。

 for various programming languages that we will learn in the next class。



![](img/b4445e405dde0dd7678d55ca4b741bcb_12.png)