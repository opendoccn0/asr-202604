# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p57-P57-使用条件语句--BV1bjAgzAEAg_p57-

Hello to all students Guys， Another lesson here， this time we're going to talk about how to use conditionals here in our ansible and conditionals and basically。

Depends on a condition of a state in which it is found。This state he can this condition。

It can be a value of a variable， it can be through a fact or some result of some other previous task。

So all of this in some condition， and we use the condition here， not the word when， right when。

In translation， it would be when， when something is some kind。For example。

 we will show you the conditional when we have several conditionals。Okay。

 we're going to use conditionals in this class， how can we make specific commands depending on the type of distribution。

 the type of operating system that we are running on our computer network？



![](img/19d972fecd8e9af8c136a32f5cb75d8c_1.png)

Then， the most。The most common facts that we use a lot。

It would basically be the kind of system we have here。For example。

 if we have a Ubuntu system here and we also have Linux systems that are equivalent to the system。

From Red Hat， here he has a list。Our Anible facts Command。

And here we have the value of distribution so， for example。

 I want to create a command so we can automate the update of all the。

Hands of all my operating systems。

![](img/19d972fecd8e9af8c136a32f5cb75d8c_3.png)

So， until a few classes ago， we used the direct command。

So let's take an example here of what it would be like in past classes。

 remembering this command here， using the app module so we can update the operating system on Ubuntu systems。

We used this in past classes so we could see the modules。So when we create， for example。

 a playbook with some conditional the Ubutu system。

 it has a different command than the Midwest system from Red Hat， for example。

 so this would be something I won't run， right， so it doesn't crash。

 but this would be the Ubutu Upgrade disk updated system command for Red Hat Midwest System。

It would be this command here， that would be module 1。So the module is different， it's the command。

Obviously it's different， so this is the command here that we use to update Red Hat systems， systems。

 etc。So how can we automate this in our playbook？We use our value in and within it we can use our conditionals。



![](img/19d972fecd8e9af8c136a32f5cb75d8c_5.png)

Not all operating systems are supported， so the vast majority， obviously he will allow it。

We have two， you can read it in the documentation itself。

 it is important for you to read it in the documentation itself， I'll leave the link there for you。

 but we have ansible facts and the distribution。That is， what kind of Linux is he using。

 we have some names here and they have to be respected。So for example。

 I have Uuntu Uuntu server systems here， I am using it， and I'm using our Linux system。

 which is a derivative of S。But he doesn't have Linux here。He has Uubuntu systems， for example。

 he has here in Red Hat's own Oracle Linux system too。Whi is widely used， Alpine2。

 which is used a lot for Docker， for cloud systems， so there is here， but he doesn't have it。

 everyone has Sos， fedora， Debian， here are the main ones。O Arch Linux， O Suus。

So he has the main systems here， but not all of them For example， Linux is missing here。

 so you can use it here， going down here， he has the family version here， that is。

 the family that is the base of that system。For example。

 Debian system is equivalent to the family system， the Ubutu system you have as a Linux mint。

 for example， from the Debian family。Write， Linux W， which is a relatively new system。

 which was released by a family。Red Hat family， just like Santos。

 also belongs to the Red Hat family or fedora， also belongs to the Red Hat family。The Red Hat family。

 among other systems。For example， Windows Systems， systems， Windows Server， Windows Detop。

 Windows 8 10， 11， finally。So here we can also use it to find more specific things too So for example。

 you have the system version here and you want to specify， for example， 0。04 or 0。20 something。

 so you can find more specifically what kind of distribution that is and that's the。

 I think it's more interesting that it has a control， but it has this module already ready。A list。

 OK， you can't change that， so if it's not on this list， you won't be able to use it。

It will give an error， so what would it be like here？Let's apply it here。

 let's create a new file called Install Updates so we can work here。

Remembering that this file is available for you to copy。



![](img/19d972fecd8e9af8c136a32f5cb75d8c_7.png)

For you to follow our classes here。Let me see here。

 let me get into my machine here and install updates。

So I'm going to set it here directly and my host's all header。Okay。

 so that's the difference in this class， I'm not going to define it here in the host section。

If we are going to use it， we will get the entire host file。And let's select everything。

Let's get them all Why， because it is our conditional that will determine exactly what will be done on each machine。

 on each server。So here in our tests， there will only be a single test。So for example。

 let's put our task here， which is our name， install updates on。Sentos are Santoos or Linux systems。

 anyway。So what would it be like， let's come here and use the specific command that the module is one。

And we'll keep it updated。

![](img/19d972fecd8e9af8c136a32f5cb75d8c_9.png)

With this command here， it is the same command that we use。

Let me see if the command we used in the last update classes is here。



![](img/19d972fecd8e9af8c136a32f5cb75d8c_11.png)

The code is the same。Then you use the word here。The novelty uses the word when that is when I saw it here。

 in my case I'm using rock Linux， so it won't be possible to use it。



![](img/19d972fecd8e9af8c136a32f5cb75d8c_13.png)

We're born together。Or distribution S。So there will be no way use this one， this little rule here。

 why？Because it's not here on my list， do Ansible。In the future， when updates come。

 maybe they will update their list。But while it doesn't。

 but it's also important that we know how to do it。So there's only S。

 there's fedora and there's Red Ha or Oracle Linux。

 which are systems that are systems derived from Red Ha。But they don't have our Linux system。

 which is a relatively new system， so we'll have to。To do what， use the host family right。

 which is more comprehensive， which isjihad， which is the family that you want to belong to。



![](img/19d972fecd8e9af8c136a32f5cb75d8c_15.png)

So I'll use the code。😊，Oh， Ansible。Open brackets here between single quotes and put the Red Hat family here。

Because this belongs to my family and I put the word rock here， which is the name of my distribution。

Which is Linux Rock？So this is a little more specific。I'll even update here， it's not rock。

So this is my update on Red Ha systems， which belong to the family。

Rock Linux systems that belong to the Red Ha family and here it can be fedora， it can be Oracle。

Linux 100 in short， any type of family that belongs to the direct distribution of the systems in the system itself。

 Red Hat。Now let's use Uubuntu。I will use another module， this one will be exclusively Uuntu that is。

 I will use this module here。

![](img/19d972fecd8e9af8c136a32f5cb75d8c_17.png)

This command here， the distribution。

![](img/19d972fecd8e9af8c136a32f5cb75d8c_19.png)

I'm going to use this here， the distribution， which is obviously already listed。

 the point is a very common system， very， very used， obviously。So it will be here on our list as apt。

This is the module that we call the app module， and this is the update command。

And let's use the word one in a semicolon。

![](img/19d972fecd8e9af8c136a32f5cb75d8c_21.png)

Now I'm going to use Dis Deception， which is our command here。



![](img/19d972fecd8e9af8c136a32f5cb75d8c_23.png)

How accurate he is， so I put， I call it like this， a dash between double quotes。

There is a brief change in syntax， but this is the syntax we use exactly the same。

So we use it here as my Uuntu server， it will work correctly。

I've already done the tests if you are running it on a system other than Ubuuntu。

 it will skip even if the command is。Exactly the same。So you upgrade the Debian Uuntu。

 Linux systems it will work， but in this case it won't。Because the module doesn't allow it。

 then he leaves more。You need to pay attention， What kind of system will you want to use， right？

So guys， that's it。Now just run the file and wait for the result。If there is any kind of problem。

 he will skip it if he is not satisfied or in certain cases if he is not， is fulfilled。

This conditional will skip and jump to the next task， otherwise it ends。Okay， so that's it。

So this is our file for our class using the when Cla。Very simple， if you don't comply again。

 if you don't comply with that satisfaction of when he jumps and skips and passes on to the next one。



![](img/19d972fecd8e9af8c136a32f5cb75d8c_25.png)

So let's save it here and now let's run our beloved Ansible Playbook file。

And the file name install updates。Let's give Enter a chance and see our result。

You have to update the systems； we have our facts， that it is， they are our facts。

It would cut all the data from our host and here it is。Look how interesting he caught all the faces。

Everyone then sure and the first task is what update rock Linux System， but the Deian system。

 the Uuntu system and the Debian system are not rock Linux He is Uuntu so look here at my skip。

Then he will jump， not him， as I said here in the file， it does not satisfy this condition here。



![](img/19d972fecd8e9af8c136a32f5cb75d8c_27.png)

![](img/19d972fecd8e9af8c136a32f5cb75d8c_28.png)

In that condition in， then he will jump。

![](img/19d972fecd8e9af8c136a32f5cb75d8c_30.png)

He gives the skip here and it will do the update according to the distribution。



![](img/19d972fecd8e9af8c136a32f5cb75d8c_32.png)

What's left， what ODB2， sure。He was able to identify here that DB2 is a Linux system and the web system is too。

 sure， because Web1 was skipped。Then Web2 will be able to update correctly。Then just wait。

 it takes a little while。This command is a little annoying。Depending on your upgrade。

But he will finish it， so here I took a brief break from the video so that it wouldn't be too long。

 otherwise it would be very tiring。But here on our Linux side it worked。

Here change C So in DB1 and in Web1 it wasn't， skip it， and in DB2 Web 2， which is Linux， it worked。

 The updates have already been made here。Now he jumped here at our task to do the Uunntu system update exclusively and he。

Automatically skip Web2 and DB2 because it equates to Linux。

And now he is updating the DB1 and Web1 systems， which has been a leap forward。

He's skipped before and now he's updating these， and that's how it works。 Okay guys。

 I'm going to end the video here， but if there's any kind of problem you'll be able to watch it。

But it worked here， right， it is updating the other system here according to its distribution。

 in a very simple way。

![](img/19d972fecd8e9af8c136a32f5cb75d8c_34.png)

Using our conditional， we have many conditionals。It is important that you look at the documentation itself。

 what are they？We have some main and important ones that we use， not just for system distribution。

We have， for example， the number of cores， number of processors， number of memory。Available。

 what type of IPV4 address are you using？Okay， so we have a lot of distribution here that we can use。

One of them is the type of operating system。

![](img/19d972fecd8e9af8c136a32f5cb75d8c_36.png)

So that's it， folks， I hope you enjoyed it if you have any questions。

 you can send one of our courses and show it to everyone。



![](img/19d972fecd8e9af8c136a32f5cb75d8c_38.png)