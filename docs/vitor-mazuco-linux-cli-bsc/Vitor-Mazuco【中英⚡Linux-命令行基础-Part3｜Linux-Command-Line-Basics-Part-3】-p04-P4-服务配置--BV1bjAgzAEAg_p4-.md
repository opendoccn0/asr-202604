# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p04-P4-服务配置--BV1bjAgzAEAg_p4-

Hello to all students。Well， in this last， here we will learn one about services。

We will introduce the services in our posts。So， basically services， it's a way for you to abstract。

 that is， you expose an application running within a set。Of pots and a network service。So。

 just like our Kubernetes， it is highly scalable and easy to modify。

 this changes the number of pots in your base load， so with this。

 you don't need to modify your application to use the engine。

We can use our own services for our own type of service， edit our IP addresses。

Configure our DNS name servers。We can also do load balancing between them； that is。

 it helps to find which processes are waiting for the data， as well as their address and2。

Which services will be used？So our service， our service and our service is the fastest way for us to be able to edit everything。

This without having to directly change our posts。So how can we do it， let's get started。

 it basically has the same logic for our deployment， or by the pod。

We can create a file with the kind part that differs here with our services tag。Then you can do it。

 and what is recommended is to do， obviously， because then we can have our file and in it。

Make the configurations that we have already made throughout the previous classes。But in this class。

 I'm going to do it a little differently to change things up a bit here。To avoid the same thing。

 I'm going to create a pod using the command itself。

And then leave it exposed and create a service according to our pot。



![](img/7ba04eaf7a86a4c3ca3a2d5e7e8089bc_1.png)

According to our application that we created。So let's see here， open our Linux terminal here。

And in it， we will run the command that。Okay， it's CTL run。

So we can create our post here and give it whatever name you want。In my case。

 I go to the product Pro package。Then you set your image， I'll set the minimum。

It's really minimalist， the bare minimum needed for what image？The image that is already using space。

Configure default port 8080。And our lips that we saw in previous classes。

 remember our lips that are our tags。I will use the same thing COaque version。Simple thing， really。

There is even a dock for this。

![](img/7ba04eaf7a86a4c3ca3a2d5e7e8089bc_3.png)

So if you want to visualize， we have this type of documentation here that shows all the。

Commands and options so you can create。Remembering that obviously the most important part is that you create a file and in it you create。

But remember that all the settings are here， then read the documentation section so you can see some of them。

Some options may change。So it's always good to look at the official documentation regarding this。



![](img/7ba04eaf7a86a4c3ca3a2d5e7e8089bc_5.png)

So let's go back here and create our CTL Club。And let's leave it exposed。

 so how can we create a service， just create the command you expose。



![](img/7ba04eaf7a86a4c3ca3a2d5e7e8089bc_7.png)

This command of ours is here。It exposes a service as it exposes。R our post as a service。

So this is the logic of our command。So when you configure a file， you can configure a file。

Do you remember this， remembering that using F is to configure some options as well and or configure it in your own pod in a way？

Directly what is it， what are we going to do， here are some several examples here。

It is always important to have you view the documentation for this。

And here is the Se section that we are going to use。



![](img/7ba04eaf7a86a4c3ca3a2d5e7e8089bc_9.png)

Well， coming back here that。Let's also configure our size， which is what we created。

 and the name of our package is Alpaca Prod。Just that that's enough already。Press enter， all done。

 it is exposed。Now， what does this mean？Let's do a CTL， get services like this so we can see it。

You can see that we have already created a service in a jar。Look here。

 our selector has also been created and configured， so here we created a very simple plot。

Very minimalist， almost no configuration， just the basics。The interesting part is our service；

 we left the use of the exposure command and configured a service according to our blog。

So we have an IP cluster here， this cluster IP is provided by our Kubernetes automatically。

 so it is created in a。Automatic this IP address here， the type is an IP cluster。

 so it's something that's already automated。All for him， you can change this later， okay， no problem。

And our virtual IP， our external IP configured in the next classes is here， let's leave it for。After。

 but the important part here is that we can see。How our service works。

We can create a service if you want。

![](img/7ba04eaf7a86a4c3ca3a2d5e7e8089bc_11.png)

In the next classes we will also create a beautiful file， which is ideal right， that is。

 you create a file same and in it you configure all the settings to later edit， save， etc。



![](img/7ba04eaf7a86a4c3ca3a2d5e7e8089bc_13.png)

These are good practices， but to change it a little bit， as I said， to create a service。

 so with this we can also edit our service。How would it look if you just saw the file here？

Edit and put our pot here so we can create it。You can see that a file was created automatically。

So since we didn't create a file， Kubernetes itself created it automatically。

But it's an automatic file。So you don't have control over many things， like ourse and ID。

Some container policies。Log files So we kind of created it for you。

 that's why it's not ideal for you to do this， because later to modify this， you may have too。

A problem， but just so you know， it is also possible to automatically create this method and edit it later。

So here's our pencil， we created that。At the time of our configuration。

 then it will obviously respect this， here is our client， he can。

 so there is also the pair services and with that we can change the configuration here。

So for example， you can come here version Let's leave one for two。Okay。

 it will open your text editor through the defaultult terminal。In this case， I'm using vim。

All save and all' exit。All done if you have any kind of invalid configuration。

 it warns you here it is and shows that it is invalid。But as I said。

 this type of command here is only ideal for a few configurations。Quick settings even。

 but the ideal is to always change it through the file through your ID。

 as we have already shown in previous classes。And we can also view more details about our services；

 it is also important。So how do we use CTL describe？The problem is that the name service。

 which is our service， is the name of our service that we created。

 we created a product plate with the same name as our pot。



![](img/7ba04eaf7a86a4c3ca3a2d5e7e8089bc_15.png)

So here we have some various information， some many others not filled in；

 obviously we created at least one， we did minimalism。



![](img/7ba04eaf7a86a4c3ca3a2d5e7e8089bc_17.png)

The lips we saw in the last class have a default namespace， our name， which was automatically。

Cluster and it was also created automatically， we have our IP addresses。If it's a cluster。

 there will obviously be more than one， then it will show you all the IP addresses。

 remembering that these are virtual IPs All right， that's our setup。Only later。

 regarding this type of subject， we are only in the introductory part of services。

We have a tablet at our door。Some events， if any， remember we saw some events， if you have it。

 we will show it here， and why not edit this one？This is our service， Can we edit our size。

 why not edit our service， only you come here to change the De to edit。Let me clean up here then。

CTL editit Services shut down Prod。He will edit too。

It is a file created automatically by the system itself。So it's all filled in here。

And you can change it too。We have many configurations ready here。

So you can come here and edit1 to two if you want one to two。Simple Ed and edit。Any， any very。

 very abrupt configuration may result in an error。But basically the basics。Quick edits。

 you come here and edit peacefully。And to delete2 To delete。

 you can come here that CTL uses the deletete command。

Deleted the services can no longer view them even in white。You can see it was removed， right？

Is it to delete our pod？We were also able to delete it as well。Our pot has been successfully tested。

Well guys， this is just a simple way for us to know how to create the pod and create the servers through。

Of the pod automatically buy it， without having to create a file。

 but remembering that obviously the best practices for you to create a file。

 you can then create a file， right， with the website's default。



![](img/7ba04eaf7a86a4c3ca3a2d5e7e8089bc_19.png)

Everything is fine， according to the settings you want， okay。

 that's obvious this is very important for you to know。

So that you have complete control over what will be used in that type of service。IP address settings。

 load balance ports， etc， so obviously it is always important to create a file。

 as it says in the documentation itself， here in our Kubernetes。So guys。

 this is just an introductory class about services， what it is capable of doing or what it is for。

There are several other types of configurations here。

So here we have the part of balancing in short of services。So this type of subject is quite complex。

 we'll talk again， obviously， and that's it， so if you have any questions just ask you can do it on our course forum。

😡。

![](img/7ba04eaf7a86a4c3ca3a2d5e7e8089bc_21.png)

Hugs to everyone。