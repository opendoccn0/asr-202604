# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p71-P71-创建PJSIP--BV1bjAgzAEAg_p71-

Hello everybody Well， one more class that we are going to do is a simple configuration for creating extensions。

So we will start with our PJSIP， which is actually a library that brings together the protocols。Sip。

 among other features。For example， a readymade structure with NAT and other types of standard protocols。

 such as。RTP among others， so it was a kind of library that was adopted by the asterisk community and by default。

 so。Since version 18 of asterisk， it is what will be replaced， what will be， what will replace。

For sip， it's purely sip。Until then， we only worked with the SP protocol。

But with the security settings， configurations， etc， which is very important。

The community has adopted this library。We can say that it is a free。

 open source library that can improve security and。Functionality of R。Our channels are our branches。

 so to speak。So， since version 18 it is， in quotes，  mandatoryatory。

 it is the right standard and the SIP protocol。Those S configuration files that we。

If you have worked with asterisk before， it is no longer being used。So there was this big change。

Since it was created。This is a big change that has been made。Using this type of protocol。

 I think it's a little more annoying to configure。But there are several types of files here that help with this。

Let's put it this way in the automatic notification modification。

 we have some scripts that help with the update， so to speak。😡。

But let's create our file from scratcht here， so the PJSI。In short， it is the SI protocol。

 but with a few other features a boost。Let's say to facilitate security， mainly。

But let's not just stick with PJSIP as the legacy mode。

 since many of my clients and students still use SIP， I will also create a class on purere SIP。

How can we configure pure sip extensions， but we have to make some configurations？

Before in our system is， but， but for now we will work with PJSIP， which is the future。

 it will be the future from now on， so it is important that we learn about it now。

So first thing we are going to create two types of branches， only two branches， well， very simple。

 extension 1001 and 1002。

![](img/c62eab77d3c013cf365c7f593cb79c0c_1.png)

So let's see here， then you can create your file through your terminal using the text editor。

I came right or any other text editor you want。Or you can use your eye。1。

Does an IDE help when creating our files？So make yourself comfortable the way you are going to make your creation。

The important thing is that you make the correct configuration。

So first thing we're going to do is go into the asterisk directory。

This is our directory that has all our configurations on our server。



![](img/c62eab77d3c013cf365c7f593cb79c0c_3.png)

Extension settings， extensionsion settings， which are our dialing Plans extensionsion settings。

Our trunks are a settings， in short， many other things settings of a voice。Male， anyway。

 many things are configured here。I'm going here to my file， even for an IDE to make it easier。

Let's see here ETEC asterisk， the same files。So how can we do it。

 I will create a backup file of my PJ zip。

![](img/c62eab77d3c013cf365c7f593cb79c0c_5.png)

The file we are going to configure is this one look。JC Conference OK。

 it's already created because we ran that Make samples command。😊，In the last creation class。

 then it already creates automatically， but we won't use it because it has too much information。

With many examples， anyway， so I'll leave it clean， then I'll leave it as backup。

 I'll move it to backup。I'm not going to delete it， because in the future we might need it。

 so I'm just going to do it。This command here looked。Give it a move MVPJSIP for BK point。

 it's a backup file， so to speak。And let's create from scratcht here。Then copy the file here。

 run the touch command。So here， let me go back here。



![](img/c62eab77d3c013cf365c7f593cb79c0c_7.png)

I will update here。Here， OK， I'll even open it here so you can see what the file looks like。



![](img/c62eab77d3c013cf365c7f593cb79c0c_9.png)

It's a big file， there are a lot of examples。Hell， but it might be confusing。If you don't have one。

If you have no previous experience。It's a lot， so， but it's interesting for you to read，No。

 I do not dismiss its importance。That's why I left it as a backup file。

 but let's create it here from scratch。

![](img/c62eab77d3c013cf365c7f593cb79c0c_11.png)

![](img/c62eab77d3c013cf365c7f593cb79c0c_12.png)

JS， hit's a clean file， nothing is right。That's it， let's make our creation。

So let's go through the basics through our header。So the first thing is to create our header and configuration。

 which are these four lines here。Here is our section in brackets。

You can see here where it indicates a section。So this is important， it has her name here。

 which is our type of transport。We call it here we don't call it transportation。

So this is the simplest header there is It is mandatory， here we have the type of transport。

 the type of protocol that we are going to work with。By default。

 asterisksteris works with the UDP Protocol in bind， that is， any IP address in IPV4。

We have another configuration with IPV6 that I will show you later。But for IPV4， it is like this。

 the bind is here。Furthermore， the default port that we work with in the SIP protocoltocol is port 5060。

But we can change that too， we'll show you。So these four lines here are the basics of the basics。

 of a configuration to be able to create the。Our branches。

Then we will start with the settings for our extension， so in brackets。

 enter the extension number here， extensiontension 1001。Close our brackets here。

So here we have our settings。We have a lot of settings that we can use， the basics， the basics。

 the very basics and configure， what is he， he is an endpoint。An endpoint can be an extension。

 a dialer， a telephone， a soft phone， and in short， an account in some。So。

 some type of endpoint that we use is the most used。Let's go our context。

 context equal to extensions here you can give any kind of name is this name。

Extensions is the name of our dialing plan that we will create in the next classes。

Then leave it like that Cont will be the name of the context， and we will show you our Joplin。

It doesn't exist anymore。Take your time for you later。Now let's configure our codex。

We saw in the Koc class by default， you enable all of them， yes， it is legal， this is important。

And enable only the codes you are going to work with on your system。

Prioritize only one or two codes at most on your system。Why does this avoid transcoding？

This may cause latency。Remember that the quality of your internet greatly influences your calls。

A stable connection is not necessarily， No， I don't need a lot of bandwidth， but it has to be stable。

 low latency and a quality connection。It is stable。So hello。

 nowadays it is the most used and you can use it without any problems。Here we have our AOR。

 which are our registered addresses。I think this is the big news about our PJSI。Because in the past。

 we created everything， or we would do all of our setup in just one session。

Now he's kind of distributed it to three。We have to create a session for our AOLRS and then one for our authentication。

This was created according to its creators to improve its flexibility。And to also make it safer。

So the focus was on flexibility and security。Although， in my opinion。

 the downside was having increased the number of lines we could create。

Single extension compared to S。So this is the most annoying part of PJSIP。But it's a matter of habit。

For those of you who are old school and have worked with asterisk。

 you will notice this big difference that I。Told him。So using the same number。Good practices indeed。

 the same number here as our authentication method， the Oth。Here we put the word good practices。

For you to be able to use the wordOth out is the name。

 the number of our extension 1001 Now we have to do what we have to do is create two other sections。

 one for us， the RS and for our mode。Authentication。Sure。So let's create our AOR here。

 so let's see here again。Here in brackets 1001 and let's put the AOR here。Ror。As I said。

 it is our registration address， that is， it is our full URL that we use。So if it's an endpoint。

 an extension， it doesn't need to be simpler。If it is a sip trunk。

 then it is a little different and we will show you。Further ahead， everything is fine。

 but by default， leave it that way。That's the maximum number of contacts it is one here is interesting。

 in other words， you cannot have more than one registration per account。

Then it comes to the security part， so security has already been increased。

 in this case there cannot be two records， just a single record。So that's interesting。

Now comes the authentication part， which I also consider to be the increased security part。

So by default， the same right name has to be here。So this alt 1001 is this alt 1001 here。

 this AOR 1001 is this one here， just so you know and get your bearings。This is important。So。

 the same name has to be there， it has to be or be exactly the same name here。So。

 like authentication。We have several types of authentication， but we will use the standard1。

 which is our pass， we have other types， but this is the default。Is it a password， it's our username。

 write username 1001， password 1001。So you can change it， here you can be free。

 choose a long password in short， with eight characters between capital letters。

Lowercase with special symbols and short special characters。

The accent is there in relation to the password。Then you can feel free to create a password according to the security standards you need。

Okay， so this one here， feel free。So folks， that's it。So we created our very simple header here。

The minimum you need to be able to function to register， please call our extension 1001。

We created it， then it grew to all of this here。We created three sections practically。

 to the principal or the alt。So that's what JS came for。That was a huge transformation。

We have several other types of configurations， okay， but I'm not going to tell you all here。

 because otherwise our class will be very long， so let's start with a basics。

 let's start with a simple， what is this？Now let's create another branch， extensionion 1002。

 so maybe that's why I told you to use an IDE， which will make it easier。

Then you come here and copy it to 1002。Only the extension number for 1002 changes here。

 but the rest is the same。So you can see here there you go， then you create as much as you want。

 there are 1002， 1003， 1004。 How long can the system hold out？So that's it。So let's see here。

 let's save it here， Dar file。

![](img/c62eab77d3c013cf365c7f593cb79c0c_14.png)

Save him， you can view it here in your terminal。😡，Give a CAATT here。

 the JCP look here at our little file。Do you see here？So that's it， he was。

 we have already programmed our two extensions， extensiontenion 1001 and extensiontension 1002 now。

 what do we have to do？We will have to download our phone software。



![](img/c62eab77d3c013cf365c7f593cb79c0c_16.png)

Are there any free headphone software， the best thing I think is the Zyper。Zippper。

 click there on your cell phone。Do you have an app？Okay， he's very good， it is crossplform。

 it's free， there is a paid version， okay， but it's not expensive Yeah， it's cross platform。Okay。

 you can use it for free。You just can't use just one account。But it is multiplatform。

 it runs on Windows， Mac， Linux， Android systems， tablets， etc。And it's not in your rice。

 in your iPhone， in your iPad。It is crossplform， okay， it works perfectly。Then you can use it。

 get it down there， do the installation there， you can have our dialer。



![](img/c62eab77d3c013cf365c7f593cb79c0c_18.png)

![](img/c62eab77d3c013cf365c7f593cb79c0c_19.png)

We won't make any calls for now。Let's just register our account and see if our records are actually working here。



![](img/c62eab77d3c013cf365c7f593cb79c0c_21.png)

So download it。It's low， download it， finally， install it on your system。



![](img/c62eab77d3c013cf365c7f593cb79c0c_23.png)

No， I'm not going to show it here， because then you should already know。



![](img/c62eab77d3c013cf365c7f593cb79c0c_25.png)

If you are using a cell phone， download it to your cell phone， it's in the official store。

 it's easily available on your cell phone。

![](img/c62eab77d3c013cf365c7f593cb79c0c_27.png)

You can download it OK， I' download it to your computer， tablet or notebook。Feel free。

The important thing is this branch you are going to make。

 the installation must be on the same network as your asterisk server， it's accessible。

Or on the same LAN network， or on a VPN， anyway， it has to be accessible。



![](img/c62eab77d3c013cf365c7f593cb79c0c_29.png)

So once that was done， we created our file。Let's go back to our asterisk CLI that doesn't know how to just run this command here。

 asteriskV。See ready。With the more V， plus the verbosity of your cl。Okay， that's important too。



![](img/c62eab77d3c013cf365c7f593cb79c0c_31.png)

Okay， so how does it work whenever you are going to make any type of change to your file。

 to your PJSIP， any change， whatever， you must vote on your CLI and run this command here the JCP reload right？



![](img/c62eab77d3c013cf365c7f593cb79c0c_33.png)

So again， every time you're going to make a change to your file， no matter how small。

Change a password， a number。You have to come back here in your CLI and give it a reload。

And that's it， you will get a message similar to the one I got。Okay。

 it will reload our files and that's it。Okay， we can visualize。There we have ours here。

But the main thing is our endpoints。Here is extensionsion 1001。And extension 1002。

And all of them are correctly configured authentication method。What about our AOR？

So it's changed a little bit with a little bit more confusion， even a little bit more information。

 but that's how it goes。Work from now on。And now let's open our Zyper， let's open it here。

 let me unzip my Zper， so do your installation right？From your Zyper， so here's the really cool part。

 let's make our registration of our dialer。To our server here。

So you come here and use this setting here。There's even an example of usage， so how does it work。

 we will put the number， the extension number at in the IP or DNS address here。

Host name of your server。So it's important that you already have knowledge of networks。

 knowledgege of Firewall， Nat server， all these things you already have to have a knowledge of everything of all this。

So 1001， our right extensionnet is our IP address of My Linux server。

You can run the host name command。In capital lettersters here， this is the IP address， IPV4 or IPV6。

 but you have not enabled IPV6 yet， so let's go to IPV4。It's like I said。

 you already have to be configured there on your network。So at our IP address 19216815。80。

And as I said， the default Sport is 5060。You don't need to put if the default port。

So let's put our password like this in 1001。Sure， the same password we configured。

Let's go back here to our CLI， so we can come back here and see our log。

It gives an extra login for our host name。Can you really give me a next， no problem？

Our outbound proxy is like a skip； this is optional。All done， the user will see what type。

 what type of protocol he uses。So as I said， by default， we use the UDP protocol。

So here is the UDP protocol next。And that's it here our protocol has already been registered。

 our extension has already been registered。Here is a green one and here is the most important one the 1001 Snow Recharge endpoint。

That is， it is registered。So look how cool， here's our internal IP address， external IP address。

And the door is a random door， so to speak。The AOR has also been registered 1001。Sure。

So everything is recorded correctly here。Let's view PJ Sip Show Endpoint here。

You can click as S in plural to show all。Look here。

 Extension 1001 has already been successfully registered， not in use。He's on standby， so to speak。

 he's not using it at the moment。And here we have our external IP address settings in the port it is using。

The 1001 is， you have now successfully registered。We also have our AOR。

You can filter the AOR which will show everything fine。Or filter by our extension number 1001。

There you will have more details and information。IP address Here is the extension that our UDP protocol is being used。

The expiration time to be able to force a new registration anyway， so here it is。

 look all our information。

![](img/c62eab77d3c013cf365c7f593cb79c0c_35.png)

So that's it， folks， so in case you want to change the default port。

 you don't want to work port 5060 and change port。You can come here and change it。

 but it changes the name of our transport； it won't give an error。😡，let's change to port 50-80。

Let's see here and change it。Change the name of the transport here。

 transport the DP and put05080 here， I think it's interesting that you change the default port for security reasons your internet attacks will decrease significantly from experience。

Own that I say， so I never work with standard ports。

IACSI Deult port RP Always use other types of ports， I think this is valid because it increases。

 it does not completely avoid， but it does increase your safety。



![](img/c62eab77d3c013cf365c7f593cb79c0c_37.png)

Mainly。So，50，80。Let's come here for a reload。Remember， we updated。Let's use our reload。

Let's change our door here， our 50， 80 gives two points， 50-80。A record is a record saved here。

All right。50，80。It's okay to leave just one door。

![](img/c62eab77d3c013cf365c7f593cb79c0c_39.png)

Don't keep pushing the door open all the time。So do you work default port or not？

So this is important， another safety tip for you。How are you， do this on extensiontension 1002。

 create another one。Use your cell phone Zper， it's easily available on your Android or iOS。

Or use another machine， another computer， whatever， feel free。

So you can create as much as you want and do the tests in the next class。

 in the next classes we will create our dialing plan and dial and see how it works。



![](img/c62eab77d3c013cf365c7f593cb79c0c_41.png)

So that's it and see you later。

![](img/c62eab77d3c013cf365c7f593cb79c0c_43.png)