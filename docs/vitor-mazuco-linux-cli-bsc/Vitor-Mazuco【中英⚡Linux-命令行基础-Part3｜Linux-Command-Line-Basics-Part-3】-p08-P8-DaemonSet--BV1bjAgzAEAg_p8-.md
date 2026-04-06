# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p08-P8-DaemonSet--BV1bjAgzAEAg_p8-

Hello to all students。How are you guys Well one more lesson here。

 this time we are going to talk about theMets， which allow us to implement the systems demons。

As log and log collectors。Logs and monitoring agents， what about our system？

And our demon sets are very similar to the replica sets。Both。

 it basically serves to allow us to create pots for long term use， and guarantee that state。

But unlike our replica， we have the demon。It is more for you to use as a single copy in your app to run on all nodes。

So he covered。It covers all the nodes in your cluster， your cluster， your Kubernetes。

So this is by default， we can determine which pots will be executed if a new node is born。A new node。

Remember our nodes that we saw at the beginning of our Kubernetes session。At the very beginning。

 when we created it， we selected three virtual machines。We configure， install， and so on。

 back in the beginning when you add a new node and a new node in our cluster， Kubernetes nodes， the。

The mom set， he goes and sets the demon。It will see that there is a missing pod and will automatically add it to that new node。

Okay， so let's create a new diamond set here in our server API and do the configurations。

Let's move the node around a bit so we can see it in everything。So let's create our manifesto。



![](img/783b689b0c9b5548219d6d006197baa4_1.png)

Let's create our file here， Let's get started I'm going to call it fluluent。

 which is a new file here that we're going to create。So we can work here， so we can create。

So let's go。Let's call our file here。Leaving a basic comment here is not important。

It will be a basically normal file， there's not much news here。

So the most important thing here is the name。The metadata name must be unique。It cannot be the same。

 otherwise it will give an error。Here the client， the guy， we have seven。

 and the rest is basically the same， there won't be much new configuration here。

We can use here the memory limits， the volume。Let me copy it here， otherwise you will waste time。

 but just by passing by quickly， we can see it。Here are our lips and so on。

Name our container image there。R Docker。There are sources which are the resource limits for memory。

 CPU， and volumes。Here we can also， we， the volume to be used， the path。Anyway。

 that doesn't really matter here。The most important thing here is the name， it's all in our demon。

 it must be unique。Okay， this is important， you won't make any mistakes。

And here we need a single name that we can use。So we create a pod on each node。

 on each node in our cluster。Let's save our ID here， Let's go back to our terminal and let's go。



![](img/783b689b0c9b5548219d6d006197baa4_3.png)

First， let's see our status before making any changes。So that CTL gets set demon。

Remembering that all these commands are there for us to use， so we don't have any。Okay。

 let's make our creation here。So CTL， same thing。Apply May knowss F。The name of our file。Okay。

 so that's the command。See if it has already been created。

Then you can give our get on describe again。Anyway。

 you have to know the configuration part as just for you to see。So we created a new diamond set。

You can useDescribe and to be able to filter here。😡。

The name then gives us a CTL described so we can see it in detail， right De。Set the name of our file。

Our demon name defined here as two nodes。It is being run on two nodes。Here is the number of us。

So that's the number I have。By default。Here is the number of us， plus our master。

 so the important part would be this one， for us to see this is what makes the difference。

So our number of scaled nodes， the maximum to which it is already updated and where is it？Available。

 where is it available？We also have our pods here， know how our people are doing。

 we have two here already created。And our event， where was he raised， we have two points here。

The ID of each one。We can also see our ports， let's see here whether it was created or not。

 there's a KUBCL jackpots Hub。Less wide in a wider way。

Here we both have others that we worked on in previous classes； anyway。

 what's important is what we're creating now。So here we have two our fluent and their ID that were created。

Let's see how it works。We have two nodes besides our master。

 let's turn one of them off so we can see。Shall we give it a CTL， do a test there， give a KIB CTL。

 get nodes。I have two， one that is the most that does not count， and we have two slaves。

 which is what it is， where they were raised， try to cancel it， what do you actually try to do？

Let's turn off a new slave note here。Any of them。

![](img/783b689b0c9b5548219d6d006197baa4_5.png)

I'm on my virtual machine here， I'm going to turn off one of them。Let me see what it is；

 I'm going to connect the O20 Sla2， which is this one， and I'm going to turn it off。



![](img/783b689b0c9b5548219d6d006197baa4_7.png)

Obviously it will be ready， right， will it change， it takes a little while。Of course not。

 then I'll only have one， it just takes a little while to update。It's not that fast。

Then we will check get noteses to see if it will actually update。

 and then we will go back to our command。For our pod， so we can see how it turned out。

Here it is a few seconds later， it takes a little while， a few seconds。Soon。

 we are ready now let's see our right here。Let's see our creation here and let's see our set here again。

We see。Look here， updated to a CR nodes。So it's down to just one， we have two running。

 but there's only one here that's actually working and are not。So you can see that it has decreased。

 automatically ours， ours us。Our note， if we call it again。

 you can see that it will change number two。

![](img/783b689b0c9b5548219d6d006197baa4_9.png)

So let's see here。I left it off， I'm going to reconnect my other note again。There it is。

 it will take a little while until the system is uploaded and updated anyway。



![](img/783b689b0c9b5548219d6d006197baa4_11.png)

So you can see here， so I called right away。So automatically， he creates it。It updates。

 according to our notes， so I hope it appears like here， and then we'll see it in the De4。

See how it turned out。Then a few seconds after a get notes see if the two were missing correctly。

 let's do a describe again。Look here， see。He went back to two。

The number of nodes has been set correctly。We can do it too。It's automatic。If you do nothing。

 it will use all possible nodes。But then you might ask me something like， oh。

 but I want it to run on just a few nodes， on some specific nodes that one runs two。

Imagine if I have 20 knots。Will it run at 20， No， I can create a label， a label。

That's where the importance of creating a label that you can filter and create this demon of ours comes in。

It runs on only the nodes you specify by the labels。So how does this work？First thing。

 let's first have Rs here。Let's apply a label。Let's apply a label to a specific node on the node we want in this case。

 and on Sla2。How does this work？We use the CTL command。Here label。Nodes。Put the name K8S Slave2 here。

And let's add a new label， a new label generally。For example， hear whatever you want， for example。

 an SSD。In other words， that note of Rs， that note of Rs， it runs on an SSD disk。

How do we add a new label？Let's see our get nodes here。If you want to see it in more detail。

 also use our label so we can see it。Our get Pos with。

 we can see if it was created here with ours and our label。

So we can see how the show turned out here， labelbels， sorry for the command。

 it's show labelbels so we can see this one。The labels show you can see here and here the new label was added here。

You see this on slide too。You can see that others don't have our label。He has other labels。

 but what does he have， it has an SSD and that's all it has。So we saw added a new。

 a new label to our name。And now let's see Now let's configure our selector。

Let's give a CTL selector Tru Club。You can filter it too instead of seeing everything and searching。

 here you use our selector to be able to film。To be able to catch everything。

 and now that we have assigned a label T node， let's create theM set so we can create for。

It can only run on the specific node。

![](img/783b689b0c9b5548219d6d006197baa4_13.png)

Let's create another manifesto， let's call it SSD endings， which is the other side of the disk。

So let's see here， let's call himJs， Are you going to run a web server？Actually。

 that's not what we're going to do， so I'm going to delete it here。

Create a comment here and create our manifesto。Let me stop at the important part。So， so far， so good。

The Diamond 7， our kind API version all the same。What will change here on our label we will already put here？

This is not the defining part， but just to help with the labels。

And the part here that we run is our node， selector show， and even the part that interests us。

Being able to save time and not see repeated things。So here in our spec is our match labels。

We will choose our new node。Where will it be filmed， which is here on the selector。

 that's our command。

![](img/783b689b0c9b5548219d6d006197baa4_15.png)

You can even search here in the documentation，I don't know exactly where。

Let me see if he finds it here like this。So we have this type of configuration here in the selector。

So with that we can run， and in this case， it is a diamond。It's not a podium per se。

 but it's a diamond in the node specifically。So you first need to put a label on that node and if you want to run on those specific nodes。



![](img/783b689b0c9b5548219d6d006197baa4_17.png)

USAO node selector。This is the main part。Then you put exactly the same level here。

The same label that was created in our node correctly and the rest is the same。

You choose the exact pattern， the image， the name， etc， so that's the main part。



![](img/783b689b0c9b5548219d6d006197baa4_19.png)

Let's give an apply that CTL apply clubs apply less。F is the name as an SSD。

All done Now let's see which node it's running on。Let's do a CTL scribe。Demon。

Set is the name that is the engine's engines。All done。Look how cool I have two knots。

But only one was created， so it's only running on one。Look here， so I only have one pod。

It's a knot easy spinning。It's not running on all of them， it's only on one。

In case you want to see USAO Pod's wide selector。If you want to see one you have。

 it might be white selector HD true。Look here what has our label， you can see。

It's just running on S node2 correctly， and it's already running。It's already running here。

All right guys， you already have the address， IP and everything， so guys that's it。

 this is an important part， the main part， and if you want to remove and undo everything we。

Did same command as deletelete， let's undo here。It is also important to know how to remove it。

Let's go through the file， through fluluent， through the EngineX file that we created correctly。

They are no longer running at all， it's ending here， so in a little while he'll be turning off。

In a little while it will actually remove it and we will remove our label。

We saw at the labels show that we created an SSD。I want I want to remove the same command as the CTL note that the CTL label is notes。

Put his name， which is this K8 versus Sla2， which is the name of our SSD machine， which is our key。

Just the key， the value doesn't matter， it's a negative dash which is the removal sign。

Are we going to watch our labels show again or are we going to see the before and after。

 correctly removed successfully？

![](img/783b689b0c9b5548219d6d006197baa4_21.png)

Well， that's it then I hope you enjoyed it if you have any questions。

 ask them on our course forum and view our files， which are all there。

The manifests and commands that we used in this class here for you to learn with better quality。

And more calmly， so that's it below for everyone。