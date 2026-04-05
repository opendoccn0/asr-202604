# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p40-P40-虚拟主机配置--BV1bjAgzAEAg_p40-

Hello to all the students in this class， I think we're going to learn how we can configure our virtual host here on our Linux Apache。

So it's very simple and basically we'll have to do some main configurations but。

The main file that is most interesting there in Apache is this file here。Apache 2 Conference。

 let's see。Take a look at it。It comes preconfigured by default。

 but there are a lot of resources here in settings， there are a lot of common here too， but the part。



![](img/44887a28188caa172e2e298543d89b08_1.png)

![](img/44887a28188caa172e2e298543d89b08_2.png)

That interests us here at the end， when it says files in virtual hosts， this line here is where。"。



![](img/44887a28188caa172e2e298543d89b08_4.png)

The configurationgu or preconfiguration of virtual hosts or virtual hosts is included in the site's directory。



![](img/44887a28188caa172e2e298543d89b08_6.png)

Enable and all files with the extensiontension Conference。So far， an asterisk。

So all files ending in conference。They will be read by Apache。They will be used by him Okay。

 so let's go here so we can see。

![](img/44887a28188caa172e2e298543d89b08_8.png)

If you only want to host a single website， you won't need to change anything。

But if you want to use more than one site， it is nothing more than a type of configuration。

Then you need to enable the setting。So here we go。Let's go into our website directory。

It is available here。Here we have our default 00 so we can configure it here。

The main thing here is our default 000 default file。

And basically it has a configuration file that controls the website that shows us the default。



![](img/44887a28188caa172e2e298543d89b08_10.png)

If we look here， the default is basically here。You can see that we have a preconfigured file。

 there are a lot of comments that I'm going to ignore because they're a bit distracting。

The main part is here， the virtual host asteriskis gaty and some other types of configurations。



![](img/44887a28188caa172e2e298543d89b08_12.png)

So as you can see， let's start here。We have virtual host Asus Kaie， that is。

 it is telling our Apache that it will listen。Through Port 80 is through the default port port 80 and all content requests are rude document。

Must be read here in our directory which is HTMLT。So this statement of ours。

 all requests that come into port 83 in the form， regardless。Of the requested IP address。

It will arrive on port 80 and or we have the admin who specifies the email address that is displayed on any。

Type of error message， but if you have any kind of problem， then this is our directory。

You can configure it later， no problem。This is configurable， but it's only by default。

And there are some other lines too to store our records， which is very important too。



![](img/44887a28188caa172e2e298543d89b08_14.png)

It's here at the end。

![](img/44887a28188caa172e2e298543d89b08_16.png)

Here we have two log files， one is a log file which is where we have the type of errors that if there are any。



![](img/44887a28188caa172e2e298543d89b08_18.png)

Errors when trying to access the site in short， any type of error that may be found on that site。

Specific。

![](img/44887a28188caa172e2e298543d89b08_20.png)

There is also a variable here， which is Apache log， which is a variable from the log。Okay。

 so a variable from the other file by default。

![](img/44887a28188caa172e2e298543d89b08_22.png)

And we also have the access log here， this is our Access log and all accesses。



![](img/44887a28188caa172e2e298543d89b08_24.png)

So all accesses were also recorded。Our configuration is here too。There is another example too。

 if you want， for example， to host another website on the same server， you can do the same。



![](img/44887a28188caa172e2e298543d89b08_26.png)

![](img/44887a28188caa172e2e298543d89b08_27.png)

Structure or create basically the same structure。So what happens in this case here。

 let's get out of here。We have our test。He has already created it， but he has nothing。

 so let's come here and do a test； he has nothing， he is empty。Let suppose， for example。

 we want to create one more， a website and another website using the same Apache。

So the structure would be basically the same as the other file， just a little different。

But the log is for us to understand。So here we have our root document files， that is。

 this is where it will read。The website will no longer be the HTML1， we have the server admin。

 which is the same email address， right？If it is configured to change all notifications and the most interesting part is this one。

Which is the IP address， in other words， I am not listening to all connections arriving on port 80。

 but rather， I am specifically looking for incoming traffic， then you can configure networks。

 which goes to IP address in 92，8-15，104 and on port 80。So we've already specified this case here。

Assuming your Linux Sky machine contains more than one IP address。Okay， so this is our setup。Okay。

 so the rest remains basically the same。The root document that is。

 is where our website files will be read。All those folders， files， images， etc。

 will be stored in our directory here。So it's a specific directory for each site。

And the loggged files both for an access， can also be created here。Everything here is the log error。

You can set it for a specific domain to keep everything organized and accesses too。

So this would basically be our virtual host。Another change would also be interesting if you want to insert the name of the site instead of basically using。

An IP address such as if you only want to use a single IP address， you don't want it to be changed。

An IP address， and yes， you can configure several other virtual ones by name。

 so it is common for us to use this on virtual private servers called VPS。If you search on Google。

 there are several types of services that can。Provide you with a VPS at a very affordable price。

Basically， how does it work， you will have a unique IP address assigned to you by your VPS provider。

So for our virtual faces they are based by name and not by IP address。

So you save a lot of structure for that。So basically， how does it work。

 let me create our code here so we can understand。I'm going to create it in the same place。

 but it will be the00 virtualr host's address so we can configure it here。So how does it work。

 what would a virtual host look like， would it be basically called virtual hostst port 80？😡。

We have the name of the website here， so the domain on our website will have this document of ours。

 our document。Root and the other site， the test two sites are different sites， different domains。

 so let's focus。In different directories， so we will have different readings。

 so for each host a server corresponds to the root document in this case here。Okay。

 so you can list as many virtual faces as you want， as many as your server machine has。

HD RA CPU in short， the limit is your structure。If you are using domain names with virtual faces。

 this will only work if you set up a network。So that the domain name referenced in our file resolves to the IP address of your。

Taw Ser but this depends a lot on your setup。There are several ways to do this。

In our DNS server point the name to an IP address。That is， you share the IP address。

If you are using a website， for example， you will most likely have several other IP addresses on your website。

 Just change here， create the virtual host and change its location here。

So that's basically how it works； the configuration part is the DNS configuration part。

 the DNS server part is other classes。And other stuff， but that's how it works。

To configure Apache with virtual servers， that's fine， so guys， that's it。

 let's continue with our next class， our Linux course。



![](img/44887a28188caa172e2e298543d89b08_29.png)