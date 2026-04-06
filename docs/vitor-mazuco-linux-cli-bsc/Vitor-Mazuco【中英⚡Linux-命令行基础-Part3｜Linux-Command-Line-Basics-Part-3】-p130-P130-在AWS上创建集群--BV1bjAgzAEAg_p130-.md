# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p130-P130-在AWS上创建集群--BV1bjAgzAEAg_p130-

Hello to all students。Another class today here we will talk about RA AWS in a slightly more advanced way。

Until then， we only created a single instance on our AWS， our Amazon。

But in this class we are going to create a cluster， it can be understood as two or more hosts。

 and what are we going to do with them？Automatic creation。Some things we have to change。

Some things we have to change here in our file， others we have to remove。

 but it's not very difficult to create a cluster working with just a single instance is not cool because you might have some kind of problem。

Overload。You may also create some kind of backup problem as well。Anyway。

 so this thing about having just one host in real life is not cool。And we can create multiple hosts。

 multiple instances at once。In a very practical way。For distributing website load， for example。

 access sites， etc， we have OWz auto scaling。Group which is the ACG。

 it balances your access loads to our instances and then in the next class we。

We'll create a load balance so we can balance access from just one access point。

To R to our instances， here on R， on our cloud server。

So first thing is to change our name here from a WS to a WS launch configuration。



![](img/06b390541107287ecb29933e30a7f32c_1.png)

Here's a link for you。So it's important that you read the documentation that talks about this。

So it's important to read the documentation。How does it work。

 we have to change some things for example， it's not just for you anymore， this is no longer Amy。

 we have to change this now it's image ID。

![](img/06b390541107287ecb29933e30a7f32c_3.png)

![](img/06b390541107287ecb29933e30a7f32c_4.png)

This will change too。

![](img/06b390541107287ecb29933e30a7f32c_6.png)

And it's no longer VP security group like it is here。It will also change as well。

 security groups only。

![](img/06b390541107287ecb29933e30a7f32c_8.png)

Let me see if there's anything similar here Well it's not here， but that's okay。

And we also have to create our own cycle， our own life cycle。



![](img/06b390541107287ecb29933e30a7f32c_10.png)

We're going to show you how it works。So the first thing we're going to see here in our main file。

 let's change it here， okay？Here it will stay。The variabless part will remain the same。

 and the part of our provider and region 2。I saw that some regions have restrictions。

 to create less cluster， others more。So， in this case here in mind， I have a certain restriction。

 so I will not create many instances。I think at most three or four so we can work。Okay。

 so it won't be much， but if you want to test other places， you can do it here。The test。

 so that's our recommendation， let's go then change here to our Amy for I ID I Underline ID。

The code is the same okay， that remains VPS Security Group's ID。It's going to change， isn't it。

 but now it's security groups， let me copy it here to make it faster， no longer VPS security groups。

 the name remains the same。

![](img/06b390541107287ecb29933e30a7f32c_12.png)

Including the security group part。The entry and exit rules remain the same as well， okay。

 this doesn't change this， I'm not going to change it。



![](img/06b390541107287ecb29933e30a7f32c_14.png)

This is groups here successfully。Now we have to create our own ASG。Using our group here。

 so we're going to have to switch here to our AWS instance。

Let's change it to a WS launch Config configuration， and then our name will be here。

Now we have to change other things here too。Let me see here。The part here is right。

 then we will come back to create a cycle here。The tags will also have to be removed。As tags， remove。

Now let's create our own ASG， so there's going to be another part here that's going to be another block of code。

This ASG of Rs is where the configuration parts of our clusters will be configured。

How many will there basically be， so it depends on how much you want and how many we are going to use here。

Our Brazil configuration。Let me change it here to test the server， it won't be all wrong。

Change the correct name here。I'm just sending a name here。Test the server。Everything will be fine。

 so here is our high scalinging。These are our settings。Of host numbers。

So here you have the minimum number and the maximum number， the minimum is 2。

 so at least the standard is2。For initialization， but you can also put it to increase as well。

 I tried to put more than that， but my region didn't allow it。

Perhaps other AWS regions allow a higher value。So be careful about the right value。

And each one will have a terraform name。ExampSo that's why the tags here are no longer needed。

There will be our tag here， so it will be a reference to be able to use as a configuration name。Okay。

 so this is quite important， so that we can solve the ASG problem， which now？As a reference。

 we will have to configure a life cycle。A cycle of life， here in our terraform。

 we support several configurations that we can use。We can create it， we can update it。

 or we can delete it。

![](img/06b390541107287ecb29933e30a7f32c_16.png)

So a life cyclee condition is quite useful here is a link that shows how the syntax of our lifecycle cycle works。

What is RAWS lifecycle？It's quite big。Here we also put our tags if you want。



![](img/06b390541107287ecb29933e30a7f32c_18.png)

Okay， so our cycle is pretty important。

![](img/06b390541107287ecb29933e30a7f32c_20.png)

But let's start with our very simple one。An important part of our cycle。You have this written here。

 createate before destroy， if we set it to true， as it is here。In this example。

 our form will reverse the order in which it replaces our resources。So。

 first creating the replacement resource， including updating any references。For our old resource。

 and then it deletes the older resource。Okay， so this is the interesting part。

 so let's put it here in our AWS launch configuration。



![](img/06b390541107287ecb29933e30a7f32c_22.png)

Right down here， Removeve as tags tags no longer need to put our life cycle there is also another parameter to add。

Which is our subnet Is？So it's a parameter that shows our ASG， which subnets our instances will。

 will work on。We will see this later on regarding this subnet part as well。

 so let's actually create a subnet。So she goes to work in a data center， basically for this。

 but we need to create multiple subnets here to ensure that service can continue if we have any。

Kind of problem in some kind of data center yes， Oz。

 so we need to do this just but for that we need to put a syntax here。A data source we use as date。

So the data， which is basically this configuration， here the data。

And we have our provider tap type and name provider。

 the name of our cloud provider in this case in AWS。The type would be the data type。

We will use type VPC and the name is the name； the name itself says it is one and it is an ID。

 we can identify that we can use it throughout our terraform。

The configs are the settings we are going to use。There are several types of configurations；

 in this case here we will use it as a standard VPS configuration。Sorry， default true。Sure。

Then you can look there in your documentation to see how it works。So let's all stay a standard。

So the data sources are always as default here， so there's not much and there's not much to do here。

Let's use it as a standard， and we also have to use it as well， like our subnet as well。

 but we need to point it to the。RAWS VPC， right， would it be our headquarters？

So let's create another date and another date block here， the AWS SubNe defaultult。

We will also filter by our data default ID， which is this one。So with this， we can extract theIDS。

 our subnet from our AWS subnet and Tda。A ASG write so we can use these subnets in the middle of our argument。

So we will use it as a zone identifier。So let's go up here。We're not going down here。

 here is the launch configuration。😡，Let's configure our identification configuration zone here。

To mean。So here's Zone identifydent。To be able to identify here。So that's it， Okay guys。

 the configuration OK， okay， our VPC， our subnet configured here。Our cluster OK。

 here we are not going to change anything in the security group part， in the output。Let's remove it。

 right， because it doesn't make sense。😡，We now have a cluster， so it was replaced by ours here。

 which we're going to create several of them。So this is our setup。

So basically it will stay like this， so let's go up here to the leader here。

It doesn't change anything， it also doesn't change anything， which is the default port。

 our resource variable here in aWS launch configuration is like this。So not much will change。

But otherwise， we practically changed the name of ID security groups。

Our user data will remain the same， it won't change at all， okay， our user replace will be removed。

For our live cycle。Then it will be replaced correctly。So close here， So we have a WSVPC。

 so we have our AWS subnet， which are our subnets， our instances。

And then we have our AWS Auto scalinging group， which configures what host configurations we are going to。

Configure that's basically it， this is where we place our tags。We used to have tags here。

Now we remove it， we leave our tags here。You can leave it as identified。So this is important。

Our VPC zone so we can identify our subnet here。So we're going to have 2A4A of 2。

2 to4 instances here in RAWS。

![](img/06b390541107287ecb29933e30a7f32c_24.png)

And finally， our secret group will remain the same， so it's the same thing， I didn't change anything。

 I didn't change anything， so our file will look like this。



![](img/06b390541107287ecb29933e30a7f32c_26.png)

But we have a small problem， we will configure it and it will work。

 but we have a little problem which is the configuration of a load balance。

 because we are going to create several different IP addresses， because we will create several hosts。

 several instances， so each of them will have a different IP。

 but in real life we have to access through just one IP address or domain。

It is usually per domain and it balances our loads。From our instances。

 so we'll see that in the next class， okay， I won't leave it now so that this class doesn't become too too heavy。

So review here， I change the name to test serverver as well， so change it if you need to too。Okay。

 here to test the server this is important， okay， otherwise there may be a problem。

So here is our configuration， our default size， our data also configured。



![](img/06b390541107287ecb29933e30a7f32c_28.png)

Successfully。That's it， let's save here and now， let's test it。So let's go then。

 let me see if I'm in my folder with。Terrform。PWDLS。 All right， Now let's apply and see the creation。

Then terraform apply。We made great setups。Let me show you here before you say yes。

 so we made some big changes， as I said， there's a lot of stuff up here。So here the name change。

Like I said， let's give it the right name； we'd changed the name here。We added several things。

 new things， like our scaling group。So it's a new setup。

 so let's completely create our tags here for two， from two to4， and for four instances。

Let's create this little name here。Then we have our configuration side too， which is new。

Our security group remains， okay， so nothing has changed。Basically ours， our code is the same。

So let's make the change， our output， we remove。So we removed our code here because we won't have it anymore。

And let's go here and S so we can finish。Now let's make our creation。



![](img/06b390541107287ecb29933e30a7f32c_30.png)

Your problem here is creating the instance。

![](img/06b390541107287ecb29933e30a7f32c_32.png)

So I don't think it's four， I think it's three。Let me see if there will be a regional problem。

I think the servers in Sao Paulo are quite restrictive， I would change three to see if it works。

If you can change region。If you want， I don't know if a WS will restrict it that much。

Let's see if it works now， he will destroy those who have already created。

 let's see if he will create new ones here now。

![](img/06b390541107287ecb29933e30a7f32c_34.png)

So here we are destroying our instances， right， which were created later。Create them。



![](img/06b390541107287ecb29933e30a7f32c_36.png)

So guys， it's a small regional problem。I changed our file here。

I use the servers in the United States， because there are not as many restrictions as there are here in Sao Paulo。

 so I use the code and the S， and this one， I changed myself， which is 0。2204。Okay。

 that doesn't change I mean it doesn't change the operating system。

 it just changes the Amy code okay， I'll leave the correct code here for you to test。



![](img/06b390541107287ecb29933e30a7f32c_38.png)

So it's ESS East， a northern Virginia。Now that we have successfully created it。

 look here at our two hosts， our two instances。They were created。Our security group was also created。

 so far nothing new， network interfaces were also created here， look。All right， our subnet subnet。

2 IPV4 IPV4 addresses from here， public。And our upscaling has also been configured。Successfully。

Here the minimum and maximum capacity is4 from 2 to4， it's OK， it was just the region。

 the availability region that was causing a problem in Sao Paulo， I was unable to create it。

 then I changed it and it worked perfectly okay since I'm working with a free account。

 there are some annoying restrictions that we have to deal with。You have to follow here， okay。

So all that's missing is our load balance As I said， we created multiple instances。

 but we need to create a balancer， a single DNS for one access this is important okay。

 but let's leave it for the next class， but it was more， it worked perfectly， created successfully。

 I'll leave the code here for you correctly。

![](img/06b390541107287ecb29933e30a7f32c_40.png)

![](img/06b390541107287ecb29933e30a7f32c_41.png)

From our region So I'm using it here， Northern Virginia， it's good for you to change regions。



![](img/06b390541107287ecb29933e30a7f32c_43.png)

![](img/06b390541107287ecb29933e30a7f32c_44.png)

Learn how it works。So guys， that's it， it's working perfectly。



![](img/06b390541107287ecb29933e30a7f32c_46.png)

So let's move on to our next class and see you later。

