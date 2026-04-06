# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p154-P154-在CentOS上配置防火墙与SELinux--BV1QMAgzBE2F_p154-

Hello， everybody。Well， one more class that we will work on in this class with the configuration of Firewall day and also with the。

S Linux， we didn't feel that in version 6， 7 or version 8， it's OK， no problem at all。

 so by default we disable this type of configuration in our MongoDB when we do it。The installation。

 but we will have to leave it activated and configured， especially when it is a database。

It is very important that it is properly configured， so first thing， assuming everything is disabled。

 just do a system enable failed on one。Start Firewall， let you configure it and get started。

You can even see if the application is enabled， give a system status firewall， give it too。

See if it is activated and running， everything is fine。

And now let's list all the firewall rules that are configured by default。



![](img/7b31ecef45377d7676fbce83ab86653d_1.png)

Then do a firewall CMD list all。You can see that by default it has only enabled the service for DHCP version 6 client Portin。

A porta do SSH， the rest is all blocked。You can see it。

 so by default it blocks everything and we release it as we want。Our set So how can we do it。

 let's first release the port of our MongoDB on R。We felt it would only be a single door in our database。

 so go to the firewall and type CMD Public Zone in port to Port TCP， which is our protocol。

Permanent the word success will appear here and give a firewall CMD and reload to reload the。

Rules and let's see here the CMD firewall to be able to list everything again。

Look here at the ports and protocol type。But it says like this awe。

 but I want to add other ports because I have other instances。

No problem you come here and change the rule For example， at 2000 and 0720TCP reloads again， OK。

 and says goodbye here， look。

![](img/7b31ecef45377d7676fbce83ab86653d_3.png)

All done， so you see these too， so we have two open ports for us to use in two instances。

 and our angels， all right， without any kind of secret， now that it is configured correctly。

 which is the least you should do on your as。Let's now configure elins on our system。

 so let's edit it again and vim therein。Linux E SE Linux config。

Let's enable it in force mode here so we can see it， so let's leave it configured， OK。

I'll save it here so press WQ save， press 1N6 to restart the settings so you can test it。

Really indeed So let's go back here to the configuration and now let's configure our SC Linux and add。

The permission rules for ES Linux not to download our MongoDB。

 so let's go here what interests us This is configured in an install set toolss troubleshooting to be able to install our client and our package。

These are our Sos configurations so we can deal with SE Linux and add the configurations。

Permissive of our programs of our system so that it does not make any type of blocking in。

That obviously works correctly our MongoDB database So doing our installation here。

 the relationship is in the configuration， which are several types of programs and packages so we can do the configuration Okay wait for it to install。

It might take a little while。But it is necessary。We install all of this so that we can have the correct SC Linux configuration。

It is our duty； SC Linux is a little complex， it's a little complicated。

 but it won't be difficult for you to understand。Like what you can do to release。

These rules in our Mongo Db all done， so the rule we are going to use is called seed Do you see here。

 that's what we're going to do here。

![](img/7b31ecef45377d7676fbce83ab86653d_5.png)

![](img/7b31ecef45377d7676fbce83ab86653d_6.png)

But if you configure all the SC Linux elements correctly， that's fine。



![](img/7b31ecef45377d7676fbce83ab86653d_8.png)

So we're going to add it。You can remove it too if you want， no problem。

 here you will make all the settings of callport， user protocolcol， login。



![](img/7b31ecef45377d7676fbce83ab86653d_10.png)

![](img/7b31ecef45377d7676fbce83ab86653d_11.png)

So in MongoDB specifically， how is that， what is the rule that matters in this。

 it's the Semiage port。O Mongo DBT LeP， the TCP protocol is port 27017 Come here and add。A。

 but I want another door， I want our Mongo Db to work with another instance， no problem。

 just repeat the command again and add another port here。From another instance and so on。

 come here and go to all instances of that， that， that server。Aren't they Sos？So that's it。

 that's it。That's all， that's enough， so Stoos has the firewall configured correctly。

The ports are only released， only what is necessary in Elin is also released correctly。



![](img/7b31ecef45377d7676fbce83ab86653d_13.png)

All right， guys， that's it， hugs to all。