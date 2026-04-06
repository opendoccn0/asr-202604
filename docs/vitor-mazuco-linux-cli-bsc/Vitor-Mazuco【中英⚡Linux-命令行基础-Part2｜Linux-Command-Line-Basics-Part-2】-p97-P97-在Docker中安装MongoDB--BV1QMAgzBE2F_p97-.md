# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p97-P97-在Docker中安装MongoDB--BV1QMAgzBE2F_p97-

Hello， everybody。Another lesson here， a very interesting class。Shall we work。

 let's install and work with MongoDB with Docker and our operating system。So guys。

 it's very interesting to work with Docker so you don't necessarily need to install directly to your Linux system。

You can have multiple instances and multiple different versions。In our Docker。

 then this is very useful for our application and system developments。Finally， to test a version。

 this is also very required by companies。Obviously having knowledge of Docker is necessary for MongoDB to work correctly on a system。

So let's do our installation。First， you need to install Docker itself， then create a Docker app。

 so it's a little heavy。

![](img/37f5b4659517818cca378d984cc501b4_1.png)

![](img/37f5b4659517818cca378d984cc501b4_2.png)

So what is the advantage of our Docker？It's you using several readymade images。

 several images already preconfigured and established， without the need。

That you necessarily install on your Linux system。So it's like， in quote。

 "A virtual machine that you use on top of the system， the physical system。The real system and that。

 and besides it's very light， why will he reuse the Linux kernel itself。

 so that's why we can have multiple instances of MongoDB installed， as if we had installed。

 several different types of versions。And our system。

 then this is also our great advantage of you creating a development process， creating a system。

Development using Docker。And this also makes configuration much easier。

 without the need to configure everything from scratch。So our Docker installation has been completed。

You can do a system CTL start if you want， Docker is a status， a status， an enable and enable。

It is also important for our Docker to go up in startup form and give a status here so we can see if。



![](img/37f5b4659517818cca378d984cc501b4_4.png)

Went up or not， here， Doctor went up。In other words， when you restart your system。

 it will also start up along with the Docker system。And let's do the settings here now。

You can see what type of version you are using from your Docker， is it like a newer version or not？

I am using version 1809， so it is a supported version still in the very current version。

And now let's download a specific version of RDB， one version you can choose。

 so that's the big advantage。So let's see here the Docker pool， Mongo DB in the version。

Our server can install version 4。2。Version 4。0 finally can install version 4。4。

 any version of your MongoDB you want， you just come here and change 4。24。44。6。

Here you choose the type of MongoDB version。Obviously。

 it is already available so you can install it without any problems。

 so Docker Pool Mongo is the version of that Mongo DB that you want。



![](img/37f5b4659517818cca378d984cc501b4_6.png)

Okay， I'm going to use version 4。13 here， a slightly older version。

 but you can use whichever version you want。

![](img/37f5b4659517818cca378d984cc501b4_8.png)

Okay， this won't affect the Docker configuration at all。This is our MongoDB。

 so it will do the complete installation of the configurations here and then。



![](img/37f5b4659517818cca378d984cc501b4_10.png)

Let's run the Docker images so we can see above we have。



![](img/37f5b4659517818cca378d984cc501b4_12.png)

We have several Docker images， but it's a good idea to always use the official versions。

Official Docker images provide you。So that's a very important part。



![](img/37f5b4659517818cca378d984cc501b4_14.png)

So here it is， successfully installed， there's even a shish for you to see your art。



![](img/37f5b4659517818cca378d984cc501b4_16.png)

If the real image was actually installed， then the name of our image is Mugguza。



![](img/37f5b4659517818cca378d984cc501b4_18.png)

Okay， so you can run the Docker command。

![](img/37f5b4659517818cca378d984cc501b4_20.png)

Images for you to see。Look here， so this is our， our image， our Docker。The version with 413。

 theI here is very important。So we will always work with the image with UUID。

 that image of our Docker when it was created。With the time it was released。

This new version here and its size can be seen here 415 megabytes。

 so you don't need to install MongoDB itself on your Linux image。

You can download Docker and install it， remove it， delete it in short， all the。

MonggoDB settings on your server。Now let's create a server。

 now without a password and with the name we want it to be， which？

We may not configure the specific port。The default port， its default port is 27。If you want。

So you can run here， including the database directory type。His name here is Mongo。

 so the name you can create whatever name you want， and the name of the image you want to upload。

So the image is this one。It's okay if there is any kind of error， people。

 the address is already being used。Try using kill。The process here with the PS Mongo。

If you have any other， if you have any other binary already configured， ours here。

 if you can see our configuration our MongoDB is already running。



![](img/37f5b4659517818cca378d984cc501b4_22.png)

So if you have any kind of problem， kill all MongoDB instances， No， no， there's no problem at all。

Now let's upload our new server。Let's see then what about Docker PS here our server is already up on port 27017。

As I said， if there is another instance running on the same port， it will generate a conflict。

 you can go in there and kill the process and then bring it back up。Here's the time。

 It's been on for a while， it turns out that he was， right， that he was turned off。

 it turned out that he brought up that instance of our Mongo Db。Her version。

 the image 0403 is her name， so you can address them by name too Now you can come here and run it in Docker。

 E Zec and Mongo is the name we created。You can put any name。

 we will also create this later What about Mongo All done here we enter the key of our Mongo DB。

Here through Docker， I'm seeing it here。So guys， look how interesting we are already on MongoDb。



![](img/37f5b4659517818cca378d984cc501b4_24.png)

Show DBS here all the settings are ready and that's it。



![](img/37f5b4659517818cca378d984cc501b4_26.png)

Our Docker development is now ready and configured here。

If you want to upload a doc with specific specifications such as bindd， IP or directory that will。

Be used to use the SSL hosts。Whether you will encrypt or not。

 if you are going to run on another specific port。If you run it， run it on another port and Docker。

In your MongoDB， then you can use the same settings。From here on。

 the settings you would use if you were to upload MongoDB yourself。



![](img/37f5b4659517818cca378d984cc501b4_28.png)

Okay， you can change the name and you can even add as many MongoDB instances as you want。

How many does your system support？And the door too， different too。

So here the climb generated this ID here， give a Docker PS there for you to see all the instances and servers。

That disappeared， that rose。Look here at Docker， this was ours created here now and it has a unique ID。



![](img/37f5b4659517818cca378d984cc501b4_30.png)

You can see the unique ID here， he has it too， that's his name here too。



![](img/37f5b4659517818cca378d984cc501b4_32.png)

It should also be unique as well， a name cannot be the same， otherwise it will generate conflict；

 here are two more then you come here and climb my brother too with the。

With local host type connection。Then you define Port 27，000， for example。

 which was the port we went up。

![](img/37f5b4659517818cca378d984cc501b4_34.png)

Correct。So you come here and configure our Mongo here， Read， here we already warned you。



![](img/37f5b4659517818cca378d984cc501b4_36.png)

If there is any kind of problem， run the Docker command here and see if it is up。



![](img/37f5b4659517818cca378d984cc501b4_38.png)

If you need， you can run Dockertop for example。It's his ID Docker Stop。

 and the ID of that instance gives another Docker PS to see that it hasn't gone up yet。



![](img/37f5b4659517818cca378d984cc501b4_40.png)

And then a docker。If there is any kind of problem， the start is the ID。

 that container that you want to dockcker start。

![](img/37f5b4659517818cca378d984cc501b4_42.png)

It went up， give a PS， see if it's up here。

![](img/37f5b4659517818cca378d984cc501b4_44.png)

Then you connect to that instance of your MongoDB。All right， it went up here to door 27。

000 which is ours， our Mongo2。Our instance is configured and our server has already been uploaded here。

Well， now guys， if you want， for example， to see the logs of that Mongo Db。

Then you can see the Docker logs here For example， you can view all the configuration logs and the logs we made。

 the two。So these are the same logs we made。We worked there throughout our course。So that's it。

I hope you enjoyed it if you want to remove a container， just run the PS command again， for example。

 get。

![](img/37f5b4659517818cca378d984cc501b4_46.png)

The ID and run the Docker remove command。And your ID， for example。



![](img/37f5b4659517818cca378d984cc501b4_48.png)

This one removed one less PS as it was removed， so you can stop， reboot and remove it。



![](img/37f5b4659517818cca378d984cc501b4_50.png)

And install and download very easily。All right guys， that's it， I hope you enjoyed it。Doubts。

 questions only in the course forum， hugs to all。

![](img/37f5b4659517818cca378d984cc501b4_52.png)