# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p165-P165-创建与挂载数据卷--BV1QMAgzBE2F_p165-

Hello to all students How are you guys Well， in this class we are going to create and mount data volumes in our Docker。



![](img/5d21805ef1eaa0dbaaac135c99478f32_1.png)

Remembering that data volumes are very important because it is where all the data will persist。

Our containers will be created and with that we have to learn how we can handle this。And obviously。

 leave this type of volume beyond the lifecycle of our containers。That is。

 if you are going to remove your container or your data， they must be preserved。

So we're going to learn how we can do this。So let's quickly demonstrate， so， in a simple way。

 running a container and running a script that can create a new file。

Here the command echo a TXT file， so let's create our Docker Run name demo command here。Okay。

 it's going to be an alpine again and we're going to create a file here with a simple。

 fragile file with。A test and a TXT file。It's a very simple thing。

So let's create an alpine here with a demo and if you want to find out what has changed in the system。

Fileles relative to the original image， we can use the Dff command。

 which is the Docker container diff demon。Here you can see that the only difference we really made was the creation of our file here。

OTxt。So this is our new file。Was he created？Okay， but if we want， for example， to create a volume。

In other words， a volume in our container so that if we make a change or even the。

Removing our container， our data， they will be untouchable。

They are preserved and will not be removed。So if you haven't created a volume。

 let's say if you're going to remove this container of ours。

 all data that was entered into it will be automatically removed。So we need to create a new volume。

Then you can create a volume with our C volume Docker volume， create command and name it。Okay。

 so let's come here and create our Docker volume， create command。

With this we can create a volume that is a persistent volume， which， in addition， any。

Type of other doctor can have access。If you are going to create it later， you can do that too。

In fact， you should， then when you create a volume， you can see where that volume is located。

 then you can run the command Docker Vol inspection sample。



![](img/5d21805ef1eaa0dbaaac135c99478f32_3.png)

So we have some important information here， like which driver is which and which is the local driver。

In this case here。Where was it assembled， our Mountpoint and our Linux Docker？Undated volume。

 undated。The name， mainly。Write this name down here because that's where we're going。Later。

 when we create a Docker， we will index this volume。To the name， here is Lib Docker。

You can even give a CD。Herear what it really is。It's empty， obviously。

 but it exists here in our setup。We can run a container in privileged mode to gain access。

The protected part of our system， which is a special touch。



![](img/5d21805ef1eaa0dbaaac135c99478f32_5.png)

Let's run this command here， which is our Docker run， which consists of accessing the support folder。

Of our volume in our sample and create that we created previously。



![](img/5d21805ef1eaa0dbaaac135c99478f32_7.png)

So let's run our Docker。The fundamental Docker is an author here who created this type of docker。

 especially for us to be able to run。And with our privilege option here。

 he obviously has our privacy， our privilege。That is any type of application running from our Docker。

Within our container， it will have access to the host devices。And however， this host of ours here。

 it means that our container has permission to access。The process tree of our host。We have here。

 in this case， our Linux。Now our previous container， it runs our Linux， the NS Center， the center。

 and for us。Being able to enter our Linux namespace and then execute a little voice here inside it。

So， within our container you can navigate to your folder， for example。



![](img/5d21805ef1eaa0dbaaac135c99478f32_9.png)

We navigated here， what we navigated and viewed inside this container we can also。



![](img/5d21805ef1eaa0dbaaac135c99478f32_11.png)

![](img/5d21805ef1eaa0dbaaac135c99478f32_12.png)

Do this， a test， let's go into the directory CD Varlib Docker Vole 100 by date。Can we get in。

 there's nothing， obvious， there are no files of any kind in the folder。

 it's empty because we haven't stored anything yet so we can leave。

You can press the control D keys to exit and after we created a volume with the name。Right。

 we can mount it in a type of container。

![](img/5d21805ef1eaa0dbaaac135c99478f32_14.png)

So let's see here。Let's move our Docker test that we created in the previous classes if we have one。

 obviously。And then we will make our creation so let's run our command here。

 Docker container One name Test。Let's create a new container。V minus VC that is the volume；

 we created the sample volume which will be indexed to the data directory of our container。

So that's the logic here So we're going， let's use our sample volume and we'll index it to our data in our container and we'll use Alpine。

And then we'll go straight into his key。So that's what we did here。And let's create some data here。

 let's go into the data directory and create a new file。That's what we're going to do。

 so let's go in here and create one more file just in case then。LSC here and let's give an S。

XD let's get out of our container and now what are we going to do？Let's remove。

 let's remove our accounts and our lockers so we can see。If you want to remove it。

 just use our Docker RunErm Privige command in our directory。Direectctory there at 100 by date。

I'm sorry。You see that the data here remains。You can even generate new content。

You can give a CAD on data too， which was the same data we created here as the summary data。

So here it is， it's all right， it's preserved， it's working correctly。

So let's try to create another type of file。How did we get it into mode？Did not remove。

His privileged way。So we won't be able to edit anymore。It's our kind of setup， so we leave it here。

We created another file。

![](img/5d21805ef1eaa0dbaaac135c99478f32_16.png)

Let's remove it， here we go out against D。And now let's remove our Docker test so we can remove it。

Let's remove it。And let's recreate our Docker container name test with another type of name。2。

Just to make sure we don't create the same docker， the volume that we'll use is the same time end。

Will be indexed to a date， only this time we're going to use a 187 or 101，108 anyway。

 the latest version of the center you want。And we'll go right after， then to get into it。

Let's see here。All done， let's change directory to IP data and do an LSL。Look at the data here。

 so this here is the proof that we have that even if you remove Docker and use another type of image。

Your data will be preserved。So that's the most important part， here are our volumes。

So if you remove Docker， rest assured that your data will be preserved。



![](img/5d21805ef1eaa0dbaaac135c99478f32_18.png)

So this is proof that I created a Docker， right， which has a volume before。Then I created a docker。

 inserted data， removed that docker， that container， I removed it completely。

 created another container with another name using the same volume and managed to preserve it。



![](img/5d21805ef1eaa0dbaaac135c99478f32_20.png)

All data。Now if you really want to remove a control here so we can exit if you want。

Actually remove the data volume Our data， there is another Docker volume or sample command。

So we can use it here， let me see。Let me delete Test2， done。And he is protected。Because it is in use。

 so it tells you here that it is in use， but here is ours and we can remove it。



![](img/5d21805ef1eaa0dbaaac135c99478f32_22.png)

![](img/5d21805ef1eaa0dbaaac135c99478f32_23.png)

TheEm text  too。Then we can remove our document completely。

And then if you want to remove all running containers in order to clean up our system， you。



![](img/5d21805ef1eaa0dbaaac135c99478f32_25.png)

You can use Docker container UMF and we can clean all of them。



![](img/5d21805ef1eaa0dbaaac135c99478f32_27.png)

So guys， that's it， so that's our lesson today on how to handle and create， mount and remove volumes。

Of data and index and assemble them in our lockers so we can try to have greater security in。

Our data。So guys， that's it， so I hope you enjoyed it and we will continue our course here in our next class。



![](img/5d21805ef1eaa0dbaaac135c99478f32_29.png)