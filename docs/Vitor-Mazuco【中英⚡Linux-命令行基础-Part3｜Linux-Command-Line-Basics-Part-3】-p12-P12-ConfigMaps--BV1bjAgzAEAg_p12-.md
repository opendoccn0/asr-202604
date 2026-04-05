# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p12-P12-ConfigMaps--BV1bjAgzAEAg_p12-

Hello to all students。How are you guys Well， another lesson here and one of many that we've seen talking about config maps。

It's our Kubernetes， which is basically an API object that is used to be able to store nonsensitive data。

By default， that is， they are data that do not have any type of security。

This is data that does not have any type of encryption。It is used as its use。

It is a key value pair type。In other words， it is very similar to the formats we have already seen。

 for example， JSON format What about the points they can consume our config maps as environment variables or as line arguments Command OK but also。

 obviously we can use it as a bulk configuration file。

 we will see this soon when releasing our config maps。

It allows you to decouple the specific configuration in your environment from your container images too。

So you can manage your applications more easily。With that in mind。

 Kubernetes defines a small file system that we also use in our settings；

 it is attached to the config map attached to our pod and at the same time during our execution int the。

We can reuse it in different applications just by changing our config map。Remembering that again。

 they are not encrypted， so to use secrets we will see this in the next class， so stay calm， OK。

 we'll see this in the next class， we'll work with data in a flat context， let's say。

So some people tell us to be able to work。So the first thing is to create a simple TXT file。

 a simple file that we。We'll create here with our configuration。

So let's see here create a new file here。TXT is a standard configuration file without much fuss。



![](img/9a2894bfca67d87d5f12fcdd6644aebe_1.png)

And what are we going to do here， Are you going to configure our files？So here you can put a comment。

This is a config map test file， whatever， OK， this doesn't really matter。

Then you create a parameter here with the value1， which would be the key value logic。

And parameter 2 with value 2， OK， it's just a test file。So let's see here。

 let's save and then let's create a small config map， but by command。Same。

 through the command of our terminal itself， so remember， you have to know where you。



![](img/9a2894bfca67d87d5f12fcdd6644aebe_3.png)

So here for example， on my Linux， my Config conference。😊，Let me see where he is here。He's here， look。

 he's in my root directory。So it's important that you know where it is so you can create your config map in the same directory。

Okay， there's no， no， no problem whatsoever。What CTL same thing create。Config。

Map here is the name of the sky of your Config map config。

I'm going to create it because it's an agent， I'm going to create ours， we're going to attach it。

So it's important to use the same， the same name as the CTL createate Config Maap。Here。

 the name you want is inverted， press enter， we can continue our command here。Now。

 let's add from file。In other words， now we are going to add our files， in this case the config。

TxT is correct。Let's add a new one， but this time it will be literal， so dash dash from literal。

Literal。Then you put a file here that you want an extra parameter for me。

Exactly the same as extras value。Right， so from literal and dash an extra parameter and extra value。

 which are the values and parameters too， be used。Oops， I think I did something wrong。

So here is the config from literal this extra parameter， and I'm going to add one more here。

 which is the parameter。In another value。So here we have our file。We have two parameters here。

We were able to create and our Config map was successfully created， you can preview it if you want。

So how does one work？Get Configug maps， no plural。Then put the name of your Config map Sky filele here。

For example， config。Except in standardized text format。So look here， we managed to catch it。

We didn't create the manifesto， obviously， remembering that it is not interesting to do this is not always good for good practices。

 they always tell you to create， so just so you can see， so version 1 data is not a parameter。

 we have our parameters here， but our file can see that it takes all the contents of the file。

So this part here is quite interesting， you can see that it takes all the file content， parameter。

 and value。Including the extra parameters。I already wanted the client ConfigMap metadata API version OS Fields OS parameters Look here at the parameters we put in。

 which are the fields， our fields then have the parameters。Config the parameters。Very interesting。

 so an ID here so we can configure it。So guys， remembering that the Config map is used in three situations in file systems where。

If you can configure the pod in it， the file will be attached as the name of our key that you will see。

It is environmentron variable。Used to be able to define a dynamic form。

 for example by command line argument， which is also variable by our environment。

 the one most used by us， so we see it through the file system。Okay， so we can do that too。

Let's create a manifesto， a file here， a template that we speak English to bring all this together。

That we did。So， remembering that we are going to use our app that we created。

 so remember the name you created and let's go back here at Dar Eye。



![](img/9a2894bfca67d87d5f12fcdd6644aebe_5.png)

Let's create a new file。Save Config。We will be able to create here。This case is already here。

I think it must have already。No problem， I remove it， create a new config cut。Okay。

 now let's create a new one here， a new manifesto that we talk about。It's all declared。But you can't。

 in fact， what we are going to create is a pot， but this post will be indexed to our and our Config map。

So here you will find ours。Spect container's image everything looks all default。

There's something new here Where will it change here in our command？Our command。

 we're going to index an extra parameter in a quarter， and then what are we going to do？

Attach another parameter and its values。Key value a new parameter with an extra parameter。

So there are two。It will even take our Config map as a reference。

Our Config file has another parameter， which is our key that we created as a parameter as well。



![](img/9a2894bfca67d87d5f12fcdd6644aebe_7.png)

We created this parameter in our file and our command do you see that we created it here correctly？



![](img/9a2894bfca67d87d5f12fcdd6644aebe_9.png)

So we're going to take it and assemble our volumes。So let's a new volume here' a new name here。

A new volume in our pot， let's call it the config bar。Here is the name you give。

So in this case here I gave a configuration， there you have it。The name is the Config map name。



![](img/9a2894bfca67d87d5f12fcdd6644aebe_11.png)

It has to be the same name we created here。So if you gave another name here。

 you have to configure the same name correctly。

![](img/9a2894bfca67d87d5f12fcdd6644aebe_13.png)

Here you configure it creates。That doesn't matter here， the important thing is this。

 here is the name， it has to be exactly the same。😡，So we create our pod。

 indexing our Config map here。Now let's create it now and let's test how it would look。

So I'm using T， my image。

![](img/9a2894bfca67d87d5f12fcdd6644aebe_15.png)

Are you remembering that？Let me save it here。Let's go。

 let's apply and then create a port forward that CTL we will configure here。Apply。

FCt Config right If I'm not mistaken， this will create a strong CTL port so we can access it through our Ford browser。

Then we will call our file here， which we called， which we created under。80，80 already a door 80， 80。

Remembering that this is for IPV6， this is for IPV4 so let's fight for our local host anyway。

 here is my Firefox Local host 880， which is my default port exactly。



![](img/9a2894bfca67d87d5f12fcdd6644aebe_17.png)

Now let's open it， now let's see our AMV， which is this parameter here。Our second column look here。

We have some new parameters here， we have here the ones that have already been created， look here。

 the new parameters， remember， those didn't exist， we created a new one here。

 so look how interesting this is。So we have here a new two key value parameters。

 which is what we created here。And we also have our file system。

If we go there through the fileile System browser， look here。

 we have all the file systems and we have。Our config that we created in our config。Look at it here。

 our parameters。Look here is our Config file that we created。



![](img/9a2894bfca67d87d5f12fcdd6644aebe_19.png)

Look how cool。So the Config map， it shows the exact same file。A config。From our little file。



![](img/9a2894bfca67d87d5f12fcdd6644aebe_21.png)

That's what our config map， our Kubernetes is for。We can also see our parameters here that have this value here。

 which was。

![](img/9a2894bfca67d87d5f12fcdd6644aebe_23.png)

What we created？Here the key value is right。That's what we wrote down， key value and the other two。



![](img/9a2894bfca67d87d5f12fcdd6644aebe_25.png)

So guys， that's it then， I hope you liked it， remembering that this is a configuration without secret。

 in the next class1 will teach you where this type of concept is most applied。So that's it。

 I hope you liked it， if you have any questions or concerns， you can ask them on our course forum。

 remembering that all these commands that we use the link here as an important reference we always。

Is studying here， so here's our extra file that I'm going to leave for you。



![](img/9a2894bfca67d87d5f12fcdd6644aebe_27.png)

So that's it， hugs to everyone。