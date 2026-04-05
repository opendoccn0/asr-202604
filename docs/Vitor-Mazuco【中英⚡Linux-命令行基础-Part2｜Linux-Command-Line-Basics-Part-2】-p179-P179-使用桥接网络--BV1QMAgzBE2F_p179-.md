# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p179-P179-使用桥接网络--BV1QMAgzBE2F_p179-

Hello to all students。 How are you all？Well， in this class。

 we will start with the configurations about networks in Docker and for us to start。

We basically need to see our docker。It is based on the bridge， that it is， the bridge that Linux has。

So if you go into heaven on your machine from your Linux。

 writeite IP space by Space S U you can see that a network interface called Docker Zero was created here。

This is standard for all Linux systems and we even have a new unique Mac address Mac address。

Mac address Uni IP address here 1721701。Okay， it doesn't pick up IPV6 by default。

 it works by default， only IPV4。But we can also， obviously enable this type of configuration。

To be able to verify if we really have a bridge network of this type in our Docker。

 we can list all of them by writing a Docker network LS command。

So we have all of our network interfaces here。This is in Docker， so here's your ID。And your name。

 so they all have a different idea。The first one is usually always called by the bridge。

 as you can see， and we also have other types of hosts as well， like hosts and Nn。

 which are other types of configurations also。We also have some other types of configurations that we then enter into the Docker swarm part。

We will see that there are other types of hosts， other types of networks。

This global scope is already a host cluster configuration that sometimes only happens later on。

But let's basically look at how it works。Our Bridget has a pretty illegal command。

 which is like the poker network Inspecor Bridget is a bit。

Large we have several and several interesting pieces of information， such as the name itself。

 the ID of that one。Our that network， the date， date， time it was created。

 the scope it covers the driver。If it has been enabled to use IPV6 generally。She is not enabled。

And we have a block here， right， which is the IP， which is the configuration node with its subnet values it is Oh gateway。

 then you can visualize here we have our IP address for our network。Which is 1172700。And our get。

 which is always the same for this network， which is 17201， so our get or。That is。

 this is where our internet root is pointed。Where to For example， you will want to access update。

 for example， a machine， when we update， for example， our cat， he is always this one on our machine。

So it is always assigned and it always starts with address too。So like 001 and the cat O02。

So the first machine usually starts with 721702 up， though， 254， if I'm not mistaken here。

On our machine， Well， and here we have a way of how it works。As how does our network work？

Just for you here， I left an image here with all the details of how she works are。



![](img/c1201c11d9f94e505d8caa3d9d32d6e2_1.png)

Doctor。😡，So as you can see， we have here our image， our real Ma。



![](img/c1201c11d9f94e505d8caa3d9d32d6e2_3.png)

What would our Linux H0 be for， for for me， it would be equivalent to my NP03？



![](img/c1201c11d9f94e505d8caa3d9d32d6e2_5.png)

Just so you can understand a little better that there is a November 2010 here in my case。

 which is a 98。

![](img/c1201c11d9f94e505d8caa3d9d32d6e2_7.png)

0ero，20。

![](img/c1201c11d9f94e505d8caa3d9d32d6e2_9.png)

So here is my IP address， anyway， my host address of my real machine。We have a routing here。

 this within Linux that allows us to create an interface that is that of Docker。



![](img/c1201c11d9f94e505d8caa3d9d32d6e2_11.png)

Which is a set 21701 In my case it is definitely a set 21701 Okay。

 so on Linux Bridge I can do this from here。

![](img/c1201c11d9f94e505d8caa3d9d32d6e2_13.png)

This is my Docker interface In other words， it is the gateway of my container。

 which already starts with IP address 02 onwards。Of course。

 you can change this subnet I don't want to use a set 217， I want to another one， you can use it。

 but by default it uses this type of naming through a virtual ethernet called。The that。Okay。

 that too， we'll also see how this works。Ah， all outbound traffic is allowed。So by default。

 all outgoing traffic， i。e。 from our container to our network。It is completely free。

 but the entrance is completely blocked。Basically， how a firewall works on our network。

Here we also have another image with a little more detail to find out how it works here。

Our interface。So here we have our other image， so here we have our containers。Okay。

 it would be 1728702 our container a container 2 would be 1721703。You have to remove this here。

 it can create another IP address。Our Docker would be here 2001， which would be the Docker interface。

Would this interface be here and here we have our0， which is the machine with my real IP。

 which in this case is my IP 03。

![](img/c1201c11d9f94e505d8caa3d9d32d6e2_15.png)

![](img/c1201c11d9f94e505d8caa3d9d32d6e2_16.png)

There's this IP address here that's basically how it works Ours is our Docker， it's our interface。

So how can we create a bridge， a custom bridge network？



![](img/c1201c11d9f94e505d8caa3d9d32d6e2_18.png)

By default， everything that is created already sees everything working。

 but we can customize this Well， let's create a new network here and we can change this information。

Then， Docker Network createate， Let's create a new bridge type network with the name simpleimple that。

The name can be whatever you want Okay， you don't necessarily have to write the name in English or the name I'm writing here is just。

For you to know。Now you can inspect this type of network。This kind of interface here。

So run a Docker network network pipe grip so we can filter the subnet so we can see our network。

The network of 6218 was created， as we already had Network 17。

 so by default it has already been created， then another subnet was created， so network 18。

 if it were another network， it would be a network of 192021 and so on。



![](img/c1201c11d9f94e505d8caa3d9d32d6e2_20.png)

![](img/c1201c11d9f94e505d8caa3d9d32d6e2_21.png)

So that would be our network。But you can change， for example， I don't want to use a 7218。

 I want to create， for example， a 1001 network， for example 16 anyway。

 so you can come here and create this network of ours here， for example， that we can create。So。

 for example。The network 1001010 plus 10100。With another， another name。

So ours here is simple net and we created another network interface here， another network， a network。

Call from this Ne test with this IP address。Here it is， so you can do that too。

 no problem at all now if you want to create a container and have it run， for example。

 on another network， then。You can come here， Let's create our container run。

Let's call it C1 so we can create it。Let's run it in an alpine， and let's call it being one here。

All done， and if you want to inspect it， open another one， another terminal。

Remembering that it is in line with our Docker。Open another terminal here。

And let's run the Docker Command Docker container spec C1C1。

Remembering that this is the name we created here， our Docker。So we have a lot of information here。

If I go up here， there is a lot of information， but the part that interests this is the network part。

Network settings， which are the network settings。It does not have IPV6， as I said。

 IPV6 is not enabled by default， but we can enable IP mode later。Which is the arpant as well？

It doesn't work， but we can also enable it。But what matters here is the IP address。

 which is 100217-02 we also have here， including our CAD 172001。Sorry， it's my gateway here。

 not my me， my cat and 01 IP address 02 prefix 16 right。

 which is the same subnet for 16 and if I had IPV6 here my IP would also be configured。

And my IPV6 Global IPV6 address is a prefix。64， usually this setting here too。

We also have a Mac address too， which is our Mac address on our machine。

So you can see 00242AC here and so on。This Mac address of my machine。So if we want， for example。

 if you want to go back here to see one and view the address。His IPADRIP， so you can view it。

 so look here at number 14。There is usually a very high numbering， a high random prayer。

Here is my Mac address IP address Here it is 172711。

172-1702 OK I'm going to put the number 1201 here as routing。So this here is my IP address。

 my machine。If we want， for example， to view our interface， the interface is change。

You can use the command IP@ DDR show at H0。It's basically the same information here。So， if you want。

 for example， to create a route to root between containers， what？It's very interesting。

 let's come here and open another terminal， let's use another Linux terminal here。

And create another container。So let's run our Docker container Run name C2 for example。

 let's come here and see how it is。How is RRC2 information？Let's run our Docker so we can see。

And let's just view the network settings with its IP address， let's filter it， right？

So he has an address of 172703， but mine is 702， that is， on the same network。

 so we have two containers connected on the same network。Theoretically。

 the two of them should communicate， right？So on the same network， then the two should communicate。

You can view it in Docker network under Speck Bridge and view it here or here。😡。



![](img/c1201c11d9f94e505d8caa3d9d32d6e2_23.png)

Right at the end， there is a section of containers。



![](img/c1201c11d9f94e505d8caa3d9d32d6e2_25.png)

If you're looking here， we have RC2 and RC1 here。One has an IP address of 172703 and the other has an IP address of 172702。

 in other words， we have two containers here， one named C2， the other named C1 with both addresses。

IP on the same network we don't have IPV6 enabled here， but we can enable it；

 later we have two containers here and the two can communicate。But let's create another network here。

Another container。Let's use， for example， in case we want to use another network。

So it would basically be like this， the container name， let's call it C3。

And what is the network that we are going to create。

 want to test TechNet remember that we created the address 100 at the beginning？Something。

And we're going to use our alpine anyway。Let's create here。

And let's create our C4 with the same technet network。All done。If we want to run， let's go to C3。

Let's enter our C3 machine and enter its key there， let's ping C4， which is on the network。

So it has to work correctly。It's working fine。Remembering that it is on the network 10103。

 so if you post it here on ORCID 010，101 is my Docker address。From mine， from my main container。

So Rs my C3， it pings on C4 and C3 pings on C42。Okay， you can drip here too。If you want to。

 you can drip it and it will work， it will be successful。And if you also want to test on C2。

 which is another network， no， it won't work because C2。

Is on another network and you are on another network。It won't work。

 because they are on different networks， in other words， there is a layer of insulation。

If you are not on the same network， you will not ping our machine。Here is our Docker。And finally。

 you can try deleting Let me leave here with an S here in case we want to eliminate our network。

 for example。A network that we are using， for example， the Docker NetworkEm Command。

You won't be able to remove it because we have some endpoints， that is， we have some active machines。

Then you have to remove all of them。All of them that belong。Then we can remove both the test。

 TechNe and the other。Simple test or simpleim net too。So guys， that's it。



![](img/c1201c11d9f94e505d8caa3d9d32d6e2_27.png)

This is how we can work with Docker。Very simple。

![](img/c1201c11d9f94e505d8caa3d9d32d6e2_29.png)

Basically Docker works with another network， when we create our machine here on top。

 on our real machine， that's fine。So we're going to have more classes about networks， about Docker。

It's just the beginning， but it's already very clear。

 so you can ask any questions or doubts on our course forum， Hus to everyone。



![](img/c1201c11d9f94e505d8caa3d9d32d6e2_31.png)