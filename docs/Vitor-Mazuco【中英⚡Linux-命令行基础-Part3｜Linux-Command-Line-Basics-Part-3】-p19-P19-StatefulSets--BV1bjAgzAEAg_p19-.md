# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p19-P19-StatefulSets--BV1bjAgzAEAg_p19-

Hello to all students。How are you guys？This time we are going to understand another type of concept here。

 it is another type of subject which is called stateful sets。So what would these stateful sets be？

It is basically a payload APII object that is used to be able to manage applications with status。

That is， it manages the deployment and scaling of a set of pods and provides guarantees。

About the order and exclusivity of those pots。So that's basically the difference between working with a stateful set and a replica set。

In other words， with this we can manage the bots， which are based on a specification of a identical container as opposed to a normal deployment or replica set。

 for example。In other words， a fixed identity is maintained for each of its peoples； that's the big。

 big difference there is。It also has other settings； the main thing is this。

 it is the unique identification， it can also work with persistent volumes。

Ideal for working with databases， it's almost there， whichever you want， but I want Postgres。

 MongoDB in this class we will create a MongoDB OK， it has some limitations。So。

 but it's not that big of a limitation。But it's interesting that you use it。For testing， for example。

 if you need a unique identification。We can use the storage volume that we will also see are persistent storage。

So we're going to show you。So we're also going to create our static application here with MongoDB。

How do you obviously look at the limitations part， take a look at the documentation itself。

Interesting， okay， so you can work and see if this type of configuration will really help。

Or not your application or your system， anyway。So， like I said， he's more him and he's more suitable。

 I said for database to volume storage， so let's see here create。I created a folder called Mongo。

 and in it we will create three manifestos。So we can work， so let's create a new manifest here。

 a new file。We just need to configure a name here called Mongo samplele， which is our。

 our new file here。

![](img/280144173fb213e6ba5b172342a5cf6f_1.png)

Let me come in here。Our system。I'll call here。A simple dash and I will create our API in spec here。

So I think the difference is that there will be the kind set set。

 which is the same as the documentation。

![](img/280144173fb213e6ba5b172342a5cf6f_3.png)

Oops， this one。The documentation， so that's what we're going to create。



![](img/280144173fb213e6ba5b172342a5cf6f_5.png)

It's all the same， there you will have the spec， the selector， the lips， the container。

It will be like a replica set here is the number of replicas too this part is very important because here we will define the number of replicas that we want to use。

So it's important that you know which one you want to use here， 3，4， 5， and you will。

 when we create each replica。Each pod will have a unique identification。

 so that's where it's going to be interesting to work with MongoDB。

 because as we have three replicas within MongoDB itself， then we will show you。

Let's set up a cluster internally。This is a specific MongoDB topic。

Remembering that I have a MongoDB course， if you want to learn more and more specialized in MongoDB。

 it is within MongoDB。As we have a unique pod for each。A replica。

 then you configure the primary server， the secondary server。This through our replicas。

Each one will have a unique DNS， a unique IP address。

 so this will be the big difference if you use a Staful set， so let's use our container here。

Everything is the same here， there is no difference MongoDB containers put here the image you will use from your docker。

If you want a specific version， here is the command we use， which is MongoDB Relica。Set and R0。

 which our settings are。These are MongoDB commands， here we are。As I said。

 I have a MongoDB course so you can take it if you want to specialize in it。

In this database everything is fine， the default port it runs on is 2717 that too。

 I speak in my course， is the default port and the name is a peer where we will configure a cluster。

It is a simple， stateful set manifest。So I have the minimum here to be able to run。

 then we will configure our volume mounts。Cleline too， anyway。And then now let's see how he does it。

How will it be created？Let's open our beloved terminal here。



![](img/280144173fb213e6ba5b172342a5cf6f_7.png)

See our manifesto here， and let's apply it here。You already know。Are our course that you apply？

Is the name of our manifesto， let's now see our ports that the CTL cache bos。

Here Mongo zero and you can see that it doesn't create everything at once。



![](img/280144173fb213e6ba5b172342a5cf6f_9.png)

This is also a difference when you work with the stateful type。



![](img/280144173fb213e6ba5b172342a5cf6f_11.png)

It doesn't create all three at once。Desperate way。I will run the same command。It has the mono0；

 he will create slowly and leisurely。The first one is the mono0ro he creates。

 then he will create a long one， then he runs it， then he will。Create a Mongo too， then it runs。

 and it's always like that。The unique identifier they use on set is always a dash， dash，0 dash。

1 dash。1， two， and so on。There are three sets that we are using and they are already running。

It's already running， great， then it's slow。So it's him， he goes up one， then he goes up another。

 then he goes up， the third one is ideal for us to be able to create a cluster。

We will configure the primary at the zero line。As the primary cluster and then the others will be the secondaries for MongoDB。

 this is important。So that's it， so this is the logic we are going to use。

Now let's create a service so we can create a DNS and expose these services so we can enter in the She。

 R Mongo DB。So that's it。

![](img/280144173fb213e6ba5b172342a5cf6f_13.png)

Now let's create another service Man here， or you can create it right here。

But I'm going to create another separate manifest， because I'm going to create the volumes here。

 I don't want to mix Mongo services for now。To be able to create a service， as I said。

 so we can expose our application， a basic service。

 the only way we can create a cluster is to specify the port it will run on， is that all。

 it's simple， there is nothing new， it's a service that we've already created here in previous classes。

 save command exits a CTL apply minus F。

![](img/280144173fb213e6ba5b172342a5cf6f_15.png)

Service Right so we can create the service。Now we have three DNS entries。

Each one has a unique IP and cannot。How are we going to do it， let's try using a ping with the Xbox。

Let's run it so we can see if that instance is running or not。

So that command is what you have there less M less。Sorry。

Busy box image to see if the command is being used。Ping is the Mongo instance 1 which is the pod。

 which is this here we have002， and we will use the P command to see。If it is working。

This is important so we can see whether or not our instance is responding here。Oh。

 it's working perfectly。Oh， are you answering Excel， and each one has a unique IP address。

If I'm going to call Ze， which is what we want to use， just wait a little bit and reconfigure。

Hear though。DeEC 242442，132， This one is the final 133， So， right。And I also have two。What's missing。

Wait a minute， run the same command， it only plays towards the end， which is number two， it's great。

 all three are running all three MongoDB instances。

 it's already running Now if you want to enter the MongoDB shell in that case。

 let's get into the main thing OK， so with the CTL， the exec command we can run Mongo。

Ours Rs can have a zero dash because it was our first dash。IT hitd two dashes in the wordmongo。

 which is our command for our terminal。If you had installed MongoDB directly on your Linux。

And that's it， the version that is correct， the shell of our Mongo DB。

 where is it connected to which instance？That in Mongo Ze。

 which was the first pod and right up to here。And we have Chao Chao Chao DBS show DBS here。Oops。

 we missed a semicolon in there so we could view our databases here。We don't have any database。Great。

 but it's here for us to see we don't have any volume either， then it won't be possible。

But it's working。Our shell， this is important for us to be able to leave now。

 what are we going to do？Let's go back to our shell and create a new MongoDB cluster。

Are you remembering again that this MongoDB cluster part is a MongoDB specific subject， OK。

 it's not about Kubernetes itself， but since we already have our shell and we already have our other instances？

Right， which would be our other pods。So here we can create this here as a MongoDB command。

 Are you remembering again， so I won't give much explanation。

 but it's basically like MongoDB you create big data， so。You create for many data。

 is it normal or normal， it is practically not mandatory that you create a MongoDB cluster。

 it is made for that， members let's add our member。So our main， our Master server is primary。

 let's say it will be our ID Ze。And let's add Mongo Db0， okay？He's going to be our main guy。

 he's going to appear here。If you run a command， it leaves the secondary and goes to the primary。

We already have our databases here， then we'll create our volumes right we have the admin and the local this is already。

 as I said and MongoDB OK， it's not Kubernetes itself。

 so we're already kind of delving into another subject， but just so you understand。

 I configured my server as primary and automatically I will。Create a cluster。

 but I don't have any member types。It is only a single instance。

 so we will add more and more Mongo DB servers， in this case， Mongo 011112。

 which is from the other pods that we created。So how does it work？



![](img/280144173fb213e6ba5b172342a5cf6f_17.png)

No Mongo Db for you to add how we created that service in our manifest。So we will use DNS。



![](img/280144173fb213e6ba5b172342a5cf6f_19.png)

It will use DNS and not the IP address， which will be easier， so put it here，L， write， let's add Rs。

 write Mongo that runs on instance 27017。Okay， and the two， which is our other post is three。

That we created。And that's it。Show show DBS。Our databases are here。Great。

 so it's already active and running， right？Now we did this manually。

We can find it automatically to create our Config map， so let's go from here。



![](img/280144173fb213e6ba5b172342a5cf6f_21.png)

Ours our instance， our Mongo Db。And let's create another manifest that will be a config map。

Let's create a MongoDB here， another manifest that will basically have our config map。

It will basically work with a we will run a shell command on it， which is the Shi of ours。Sll it。

 and then we are already entering the Shell script part。

It's another topic that we've already seen about Shell script。

 so here I'm going to copy the entire command。Summarizing this command for you。

 it will check our instances of our good。B， let me come up here， he will use the ping。

It will ping until the ping command。It will ping all of our instances， in that case it's possible。

 it will ping all the rotten objects in our MongoDB to see if they are active or not， if they are。

Working or not。That would basically be the logic。And then if I have any kind of problem。

 it shouldn't be some kind of configuration status。It will try to connect。In that world， in that。

 in that version， and he will wait for the connection。Let's use an if here。

 if that connection is not successful， the connection does not work， in short。

 if it is not satisfactory。Her status， she will wait a bit and will add our Mongo DB0 so we can use it。

He always is primary。And the members that we add as secondary are Mongo Db1 and 2。



![](img/280144173fb213e6ba5b172342a5cf6f_23.png)

Anyway， what we did here now。

![](img/280144173fb213e6ba5b172342a5cf6f_25.png)

From secondary to primary。If I have any kind of problem， it automatically fixes it so we can use it。

So we can initialize， that's fine。And here we have a sleep of 3，600。

You can change this here if you want。

![](img/280144173fb213e6ba5b172342a5cf6f_27.png)

So that's it， that's basically it。This here is a shell script。

Then you can insert Shell script inside our Kubernetes， I think it's one of the big advantages。

 because here you can do verification， you can do a lot of configuration on your servers。



![](img/280144173fb213e6ba5b172342a5cf6f_29.png)

Now let's save it here and let's create our config map。

So you shall apply F Mongo Config mapap and let's test it。

It won't change anything because we already created。In truth， so as a primary school。

 nothing will change because we have already done that。



![](img/280144173fb213e6ba5b172342a5cf6f_31.png)