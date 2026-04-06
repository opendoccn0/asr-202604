# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p39-P39-安装与配置Apache--BV1bjAgzAEAg_p39-

Hello to all students This class that we will start the installation with is a brief configuration of our Apache in our system。

If you have already taken any of my other courses， you may have already done these procedures。

You may already have it working because Apache is used a lot in many other programs， but this。

Time we will go into detail on some files and some important features that I did not give。

Pay close attention， but why， let's go into detail about this program here。So let's get started。

Let's do the installation on Uuntu， they are a little different， only the name changes。

 it's Uuntu or Debian。Anyway， Apache too。Let's do the installation and with Sos you can use DNF。

Install HTTPD， Red Hat， fedora， and short， any equivalent distribution mandate。Okay。

 it's quick to install。It's done here the installation is very quick， as much as in Uuntu。

 it won't change at all， and now， in fact， we are already ready。

 theoretically we already have all the functionalities of the web browser， including。

 if you give it the。Your IP address， it will already be there working if it is IPV4。

 copy the IP address and paste it directly into your browser。



![](img/30855c8e2520cb3a18f69393b84abcea_1.png)

Mine is a 208-15。33。It will open a page。Example an index called Inex。

 which is this index HTML page that is there in the WWWH directory， which。

Is the default directory where all your website files are located？

And they generate this for you so you can test whether your Apache is actually working or not。

Correctly， then only you Just by installing it， it already makes some configurations and already makes some types of configurations here。

Defaults for settings。It's in the directory file itself。

 it already shows it to you here in Uuntu Debian， there in Apache2。



![](img/30855c8e2520cb3a18f69393b84abcea_3.png)

Just end here in IPV6， if it is IPV6， which is in my case， you have to copy your IPV6 address。

 he really is huge。Copy the entire thing before64 if it's an A4。If it really is， at least a 64。

 if not an even higher address。

![](img/30855c8e2520cb3a18f69393b84abcea_5.png)

Copy it and put it here in brackets and put your IP address 6。Then it will give the same result。



![](img/30855c8e2520cb3a18f69393b84abcea_7.png)

So for both IPV4 and IPV6， it is the same thing。And here on our Linux。

 where are the conversation files located in Apache 2？There are several types of settings here。

 some of which control the hosted websites。There are also many plugins here that you can configure there it is。

 we have numerous plugins， we'll see later， but the default directory there in the VarWWWHTML PWD here is in this directory where all the files are located。

That are read by the website， so， for example， a web developer comes here。

 he creates the entire website with all its settings。Pages in short。

 it can be any type of PHP page in Python。In Java， anyway， it comes here。

 creates and throws everything here in this HTML directory。Here it has an idea。

 it has some index HTML files。

![](img/30855c8e2520cb3a18f69393b84abcea_9.png)

This file here is this page here。

![](img/30855c8e2520cb3a18f69393b84abcea_11.png)

As I said before， if you want to edit it， it is even possible。Edit text here configuration。

 Test editit Test。Come here and save， in case you want to visualize。



![](img/30855c8e2520cb3a18f69393b84abcea_13.png)

And press enter， it won't change because we need to reload it。



![](img/30855c8e2520cb3a18f69393b84abcea_15.png)

Okay， so there we have another type of configuration that we will need later on， but。



![](img/30855c8e2520cb3a18f69393b84abcea_17.png)

Here saved， I edited the file here and it will change our configuration here right now。

 even though it has already changed， including。From my browser， it has changed here too。

 but inside it hasn't changed for now and perhaps most importantly， Apache。

 it supports our virtual host。That is， you can host many different types of websites on just a single Apache server。

So you don't necessarily need to have one。One server， one Linux is one server for each website。

It would be unfeasible in this case。The person can manage， manipulate， host and manage 10。

000 websites， she's not going to create 10，000 different Linuxes。

 so it becomes completely unfeasible， so many sites that host websites。

 they charge a very cheap price because they only use a single machine and inside there is There are several sites。

 thousands of sites， so this is the great thing about Apache。Then you can use a virtual host。

 since it is very scalable， it supports a lot of simultaneous connections， for example， if you have。

An Apache server with IP address， you can host two different websites to this website， for example。

And test two websites， for example， but you need to configure it in your Apache so that it stays there basically。

Here on the available sites， it should also be here。



![](img/30855c8e2520cb3a18f69393b84abcea_19.png)

But here in Linux Apache2 sites available are here we configure。We also have  O00 defaultult。

 which we can use to configure our virtual hosts。There is a website flow， we will see that later。

It seems to work， there you go， next time we will detail the virtual host part， how to configure it。

 how it works。The configuration， it's not difficult， it's quite easy。

 but it requires a little care in the networking part2。It's already there。

 we've also covered the part about networks， addresses， IP， and everything else。

 but basically how does it work， Let's go back here to Dar change。So a web developer。

 he creates a website and its related files， these files are uploaded there in the directory。

As I said in the Var WWW。HTM， Sure， give me a PWD here。So in this directory here。

 I already have an index file that I even edited， but nothing changed。Here comes the administrator。

 it creates a configuration file for the website， there on the available site。

 and then it enables and reloads Apache on a server。

There we have two types of people who can recharge， one is when you reload， when you give。

Just a reload and restart of Apache。They are different things。

 a reload is just a website update or restart。You will stop all your Apache and configure。

 restart again。So it's a deeper process， or one more process， let's say it will stop everything。

And it will restart in production， it is recommended that you only update the front end。



![](img/30855c8e2520cb3a18f69393b84abcea_21.png)

![](img/30855c8e2520cb3a18f69393b84abcea_22.png)

If it's just updating your website。It pays off， you just reload Apache to save time。Okay。

 we have another command， too。And if we want to configure。

 which is the command is a2 in sight or A2 says sight。I'll show you， so for example。

 we want a configuration file。Let's create a file for our website， for our example website。

Let's go to the Apache 2 site and we can see Apache 2 sites available。There's nothing here。

 just the default， SSL default。Let's create a new file。Conference for example。

 we are not going to create anything in it， just create a touch in the LS here we put a site that is the test site conference。

 that is all the main configurations of that。😡，My client's domain， for example， my test site。

Then I come here and if I want to reload， I want to reload because I made some modifications。

From that site， I updated the front end， anyway， I don't need to stop the entire Apache for the entire system for all sites。

 imagine Apache has 100 sites， for example。You won't stop all the sight at once。

You'll just want to stop your clients， for example。The specific client， which is the case here。

 is not the gift for two on the site。He has it here。It will enable this domain， a test domain。

And then what do you need to do？Give a reload to update the Apache files。Two， I have nothing。

 I'm just going to show you how it works。Then do a reload Apache 2。All done。

If you want to disable it， then you give the command and E2。From websites to websites are even name。

All right， here comes a reload again。What does this mean？When we do this whole process。

 we create a symbolic link on the sites available on the website。Unable which is enabled or disabled。

 let's see how it works。So I have here the file that is maintained。

 which is my client configuration file。Let's go to the directory。Let's see。Actually。

 the directory there on the En site， let's do an LS which is a directory and I'm on the available site。

I'll take a look at the enable sites； Let's take a look。We have nothing， we only have files。

 when using the default， it is a symbolic file， still OK， it may have。

 the coloring is also different here， so let's give it here。Let's run the same command again。

 E2 on site and we'll enable it enable site then it was enabled。Then he tells you to reload。

Let's reload part two and let's do an LS again on enable。Did you see the difference？

There wasn't before， look here at the command， before he didn't have it， now he does。

Again it's a symbolic link， a symbolic link is a link that you copy from one to another。

 Windows has this too， you can create a symbolic link that redirects there to the website or to the folder to the directory。

Specific here on the page， the same thing he automatically creates that symbolic。Okay。

 so when you run this， when you remove it， it uses the ones from sites。You are removing it。

So this is basically what works for you to be able to enable and update your Apache。

But you update Apache only on that domain， on that site。

The other Apache sites by themselves continue to run。

It will not end your processing for ease and production reasons。As I said before， it's fine So guys。

 this is just a brief introduction and more concepts like how Apache works anyway， aside from that。

 I think it's important next class we will continue talking about Apache and if you have any questions。

 you should ask them on the course forum。

![](img/30855c8e2520cb3a18f69393b84abcea_24.png)

Hugs to everyone。