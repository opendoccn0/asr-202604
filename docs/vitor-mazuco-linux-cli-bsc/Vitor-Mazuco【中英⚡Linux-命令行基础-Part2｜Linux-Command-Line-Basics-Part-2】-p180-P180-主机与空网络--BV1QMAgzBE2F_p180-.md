# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p180-P180-主机与空网络--BV1QMAgzBE2F_p180-

Hello to all students Well， in the room we are going to start。

How can we run Docker without any kind of boundary connected to our network and our host？Okay。

 that's possible， especially if it's in environments that require more security in environments that。

You don't want it to be connected to the internet。So to start。

 let's simply connect the Docker to our network。So guys。

 how do we use it so we can remember our container here runermidor？

The name of our of our network networked is the name of our image。

Let's use it again and let's get into her line。Then you can visualize， we have it here。

 you can give Sweden some space， I'm using the same IP address here as my Linux 1 In this case。

 if you want to view in more detail， you provide an IP address to be able to view it。

Both IPV4 and IPV6。So it's even ours。IPV4 as well as IPV6 IP6， we can also view our root in IPV6。

 so sometimes we need to run some。Type of application service that does not need any type of internet connection。

 so obviously it is highly recommended to connect it to a network that does not have any kind of。

Settings How do we do this in Docker， we call it network none or none none。Which is none？

What would it look like， it would look like this Docker containerer network。😡。

Then you use the name none， so you use the same ones here， the same images， it's the same shell。

 so up to this point， nothing will change， press enter and it will run normally。

But if you go to view your network， there is nothing。I only have a loop back network here。

 which is an internal interface network that really has to be there。

 but it does not have any valid network。In fact， if you want to view the same command。

 it will not give you an NP0 error。S3 and it won't give an error either。

Quietly either for IPV4 or IPV6。Okay， so it will give an error， you can see that nothing was shown。

 so this is how we can run our container here without any type of network。And if we want。

 for example， to run a container， create a namespace for an existing network。

So if you want to do that， our Docker。We have to define， for example。

 an endpoint that connects the namespace to a network。Local real， so how do we do this？

Let's do another example here， so we can， for example。

 run multiple containers in a single network namespace， so what do we have to do， create a bridge。

 create a new bridge network here。Docker Networked Bridge Drive Bridge TechNe。

 which is a new network and run right after。There is a docker on that network。

So the name of the example is Web network TechNe， which is this one here， this network is here。

We will use an alpine to make the configuration easier， and then we will run another container。

And attach it to our network that we created the web network。What is Technet？

So what would any container look like here？Let's roll now。Let's actually study network container web。

And let's get here。So you can see that we physically define our network here。

 and that basically tells our Docker that。A new container it must use the same network namespace as our container called Web。

So let's use the same namespace as the web container we created previously， which would be TechNet。

Right， so to prove this， we can use our W gett command， which is part of our body。To our EngineX。

 so you can view the Alje here less than local host。



![](img/f277651186f3cbdded3e0d50a9f67c94_1.png)

Here。😡，We managed to get that initial image of Hendrickx， which is basically a test。



![](img/f277651186f3cbdded3e0d50a9f67c94_3.png)

Proof that our web server is actually running。So just so you can visualize that this is how it works when you want to index a network。

To another existing network， to another existing Docker。So guys， that's it， so I hope you enjoyed it。

If you have any questions， ask them in our course and let's go to our next class。



![](img/f277651186f3cbdded3e0d50a9f67c94_5.png)