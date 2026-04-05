# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p35-P35-在GitHub上创建新仓库--BV1bjAgzAEAg_p35-

Hello， all students。 How are you all？Well， in this class we are going to take a brief break from GitT。

 we are going to start some introductory classes。And basics about GitHub。

 we've already said that GitHub is one of the largest public and private Git repositories。

If you have knowledge there， okay， there's GitHub too and another one on the other alternative。

 an excellent alternative to GitHub， but this time we're going to work with GitHub。

 we're going to create a new repository from scratcht and make our。Introduction。

 our synchronization so to speak on our GitHub with our local machine here on our Linux。



![](img/5402d5f97b2f2fbe2374d5c6edb33308_1.png)

So we're going to do all of that in this class here。



![](img/5402d5f97b2f2fbe2374d5c6edb33308_3.png)

So the first thing we're going to have to do is obviously， create an account on GitHub。

I already have mine and after that you have to create your account on GitHub and do our synchronization。



![](img/5402d5f97b2f2fbe2374d5c6edb33308_5.png)

That is， put our public key from our SSH on our Linux， in our account， on our GitHub。



![](img/5402d5f97b2f2fbe2374d5c6edb33308_7.png)

So for you to do this， after you have logged in， created or created your GitHub account， in short。

 you have registered correctly。Let's do our key synchronization here。So let's go。

 let's see the link for you here in settingstting。It's in settings here in the SSH and GPG keys section。

Let's open it here， here we put all our keys。You can put as many as you want it's from several machines or several servers that you are working on then。

So once that's done， let's go back here to our Linux， our terminal。



![](img/5402d5f97b2f2fbe2374d5c6edb33308_9.png)

And let's create a public SSH key。If you don't have it yet， no problem。

 let's start everything from scratcht here again by opening our Linux here。

Remembering that you need to know what type of Linux user you are creating this key as。

It can be created in any type of user， both user and common user。Normal Use on Linux。

I will create Ro user Okay， I work， there's no problem with that。So to create a public key。

 just run this command here， SSH， Keegan and 4096 bytes as your identification。

It's good that you use your email， or you can use the same email you used on your GitHub。

 for example。So you can do it， it's good to leave a unique identification here in our system。

So let's do this， It shows you where our private key will be saved， press enter。

You can only press enterter and enter again。No password needed。

You don't need any other type of configuration， just press enter。And that's it。

We have our random key of 4，096 bytes and with 56 encryption。Here is our identification， right。

 let's say VTor， what your email is。To make it more interesting， here is our public key。

It shows you here the full path， our public key so we can use it in our。

GifitHub so we can do our synchronization， so here's the private key。You should never be given away。

It's an important key， it must never be seen or disclose。

Only the public key itself can even give a CA command to be able to view it。

In the full path of our key， in this case it is in a hidden directory and it is this whole size here。

To taste， so with that， with us copying it all， we can authenticate ourselves in our。

Account on our GitHub without having to use the username password every time。

This will make our development much easier Our repository is here， Git is our location。

 so let's copy it all。It's really whole。Including here until the last character that usually ends with our email。



![](img/5402d5f97b2f2fbe2374d5c6edb33308_11.png)

We did it here， copy it in its entirety； Let's see， here in SSH， we will create a new text title。

Whatever you want and paste it all together。Come here， add。It will ask you for your confirmation。

 username and password。It really is you and that's it。Our key is already registered here。

 you can create a new one or remove the one you made without any problem。



![](img/5402d5f97b2f2fbe2374d5c6edb33308_13.png)

So with that， our machine。My local machine， which is a Ubuntu。In this case。

 here you can do it on any type of Linux。It is already synced with our GitHub account。

Then we just need to make other configurations， for example。



![](img/5402d5f97b2f2fbe2374d5c6edb33308_15.png)

Now let's create a new repository that will host our code。

Remembering that it does not necessarily need to be open source， public code。

You can use private code， but it is paid for by GitHub。

We are going to create an audience so that we don't have any problems in this regard。

So let's see here， let's create our repository here。Let's visualize， I already have several here。

 including one that I already created here in previous classes， but I'm going to recreate it。

Recreate it again， including deleting it here。Let me delete this repository so I can recreate it again。

 There is no problem here。Or you can create another one you want。No problem at all。

Let's recreate one more here again。So when we create a new repository， we have its owner here。

 the name of your account。And the name you want to be given。

I'll give it as GitHub text still the same name， but then you give it whatever name you want。Okay。

 it's a brief description in case you want to add it and it's here。Whether public or private。

 when you put it as public， theoretically you are considering it as open source as open code。

Anyone can do it， anyone can view， anyone can fork， including within our repository。

Other settings are， let's say， not mandatory。You put it， come on， we can put it later。Inclusive Oget。

Oh go normal We have our public license， so if you want to put it。You can do it too。

 Cho one of the available public or open source licenses， but you don't have to。It's a read me。

 we will do this on our Linux。So that alone is enough。

Let's create our repository with our new repository。And here is the most important part。

 which is where we need our link。We have it via HTTPS， which is via the web， it is via SSH。

 which is where we are going to work here， which is the most practical part。

 so we can do our synchronization here， so let's copy our Git here。



![](img/5402d5f97b2f2fbe2374d5c6edb33308_17.png)

Remember to leave it saved here and let's go back to our terminal。

So let's create our repository here on our Linux and then do our synchronization or。That is。

 throw it here on our GitHub。So let's create our new repository here。

 create a directory actually MKDIR minus GitHub testing。Here on our Linux。

 we will enter our repository。We just created it。At LS we have nothing。

 including any type of hidden files or directories。

Let's create a new file called Readme MD which is our initial file that will be shown on the homepage of our repository there。

GitHub Let's create a normal file called GitHub Test， just so we can actually create our。

Read me file。MD now we are going to use our get in it and in this command we have already made it possible to initialize。

Our Git repository is a hidden directory and we will add this readme file that we。

Just created To our GiD repository， we will give the command GidAd which we have already done as well and we will create the。

Our first commit。So let's create it here with a commit message。

You can give the message any shape you want。And now what are we going to do， let's play。

 let's add actually the URL， AOSSH。

![](img/5402d5f97b2f2fbe2374d5c6edb33308_19.png)

Sorry， our repository here is this one。Sure， so let's run our Gid remote Ad Orig command where our original repository will be。



![](img/5402d5f97b2f2fbe2374d5c6edb33308_21.png)

![](img/5402d5f97b2f2fbe2374d5c6edb33308_22.png)

And let's copy our code here。Each one will have their own。

 it has the username of your account user and the name of your project。



![](img/5402d5f97b2f2fbe2374d5c6edb33308_24.png)

Repository， and with that we'd come here， copy it in its entirety。And paste it here。

Once this is done， we are registering our repository on our GitHub。When we do our git push。

 we put it in there。Now yes， once that's done， let's run our Git pushush command。

Let's do our colonization。If it is the first synchronization。

 it will ask you here if you want to make our key。Our Exchange key Exchange yes。And there you go。

 he goes， it will contact GitHub servers， show the IP address， and do the enumeration。

Of our objects will count。Go write it on our GitHub and that's it。

Three were written Delta 0 has no variation whatsoever。And there you have it。

 we have a new account here。

![](img/5402d5f97b2f2fbe2374d5c6edb33308_26.png)

We can even， if you are on this page， still press enter press F5。

You will see that our first commit has already been created here， you can see our hash here。

Our shortened identification two minutes ago。The term that was created and has our commits and our configuration here here。

We have our branches here too。If you wanted to create another branch too， you can see it here。



![](img/5402d5f97b2f2fbe2374d5c6edb33308_28.png)

And with that， we have all our settings。I'm going back here to our terminal If you want to see the logs。

 you can use the Git log command。You can even view our commit。Our red hash for the master。

The author in this case was Vdor， to Victorctor。This is our first commit， here is a template。

 then he says our first confirmation message。If you want to view our commit in more detail。

 just take our ID and copy it here。Each one will have their own and we can view Git show in more detail here。

So we even have our Dff here， to be able to visualize it， we created a new readme file here。

You can see here that test is our repository。

![](img/5402d5f97b2f2fbe2374d5c6edb33308_30.png)

If you want to create a new branch。Work with just one。

 We only have one here in the house and he wanted another one， Can you do this？



![](img/5402d5f97b2f2fbe2374d5c6edb33308_32.png)

We can run the Git checkout description command and run our Echo command to be able to see it here。

Creating a new description， for example， and adding it back to our file。

Our readme is to give a gi commit here so we can add our header。

Our newtar new commit and then push it to be able to add a， so to speak。



![](img/5402d5f97b2f2fbe2374d5c6edb33308_34.png)

Our second branch， you can even press enterter from here。Other branches were created。

 do you see here， so if you come back here， we have other branches here created in our configuration。

 in case we。

![](img/5402d5f97b2f2fbe2374d5c6edb33308_36.png)

Want， for example， that it is another branch then you can use it again。

 let's go back to our master and create a new branch called New feature For example， a new one。

 a new feature is to get pushush again based on our original。



![](img/5402d5f97b2f2fbe2374d5c6edb33308_38.png)

So we have other branches， we have three branches， Look。

 here we have our master new feature as the Edge description。



![](img/5402d5f97b2f2fbe2374d5c6edb33308_40.png)

Here we can visualize。

![](img/5402d5f97b2f2fbe2374d5c6edb33308_42.png)

So guys， that's it。A simple and basic part， we will continue working with GitHub here。

 seeing some things that we。You've already seen in the past GitHub classes get in practice on GitHub here so we can see it step by step。



![](img/5402d5f97b2f2fbe2374d5c6edb33308_44.png)

So I hope you enjoyed it。Remembering that all of our commands here that we used step by step are available for。

 you download in the resources field。So that's it below for everyone。



![](img/5402d5f97b2f2fbe2374d5c6edb33308_46.png)