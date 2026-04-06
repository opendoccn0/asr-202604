# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p72-P72-创建SIP分机--BV1bjAgzAEAg_p72-

Hello， how are you？This time we are going to talk about the SP protocoltocol。

 which is the legacy system they have in asterisk。But I'm going to do this class just for educational purposes。

But it won't be used at least in other classes。It's more for you to know what it was like in the past。

For those of you who have already worked with networks， this was how we used to create our。

Extensions we edited the S file and everything was done there until the IP was obtained。Well。

 before we can do that， we need to disable the IP module and enable the module。Sip。

 otherwise there will be a conflict。So you have to do this in a file called modules so if you're going to work with both。

 there's no way around it。So I said， I'll just show you how it works。But it's legacy mode。

So I strongly suggest you to use only PJIP， because the future I don't know until how long。

That the community will maintain this type of configuration。

 or else it will be removed in the future。Well， so first thing， let's edit our modules file。

Let's go to the C asteriskster moduledus moduledules Conference directory。

Here we have the files for our modules。Here below we will go down； here is this file here， the load。

In other words， this is where our modules are that are loaded or not modules。

 these are external modules， internal modules， in short by default。Starting from version 18。

 it still comes as no load。So we need to enable it， S and disable PJSIP。If it won't cause a conflict。

 otherwise it will cause an error， so let's see here the word and load as load。

And disassemble all the PJSIP modules， which are many。I'll even show you here。

 I'll even copy it so is not to， so is not to， so is not to waste time。So here it is。

 then you have to disable all PJSIP modules， there are several。😡，That alone is enough。

Remembering for you， you will not。You can't work with both together。

 you either work with someone else or with someone else。

 but in my course classes here I will only work with PJ。Okay， you can stay updated here， let's save。

Save and know。So we have to restart the asterisk completely， let's do a CTL restart。Asster。

All done and let's see our modules here。Let's go to our asterisk CLI and you can see that the S is already here。

 the S command show Pis， which is our extensions。Okay。

 so our S module is already working here and the IP is out。

You do not need to change or delete anything in our PJSIP file You don't need to touch anything。

 you can leave it as it is once let's go to the asterisk directory asterisk if it is a CAD in JSF。

 you don't need to delete this file。You don't need to do anything with it。He is kept here。Normal。

 okay， it's just a question of the modules。Well， since we configure an extension in SP。

 it is simpler and not necessary than in PJSIP。It's much simpler。

Let's first move the file we have here to a backup file。

The same thing we did at PJSIP is the same thing。Gives an MV command。Recreate the empty file， touch。

 and let's create our file。

![](img/07977ddc945f3f8a8b8fe23d99f59429_1.png)

So I won't be too repetitive。I'm going to create it a little faster。

 because these are things we've already seen in the last class， I'm going to open my IDE here。

 my text editor to make it a little easier。

![](img/07977ddc945f3f8a8b8fe23d99f59429_3.png)

Et cea， asterisk Conference。Like I said， right guys， unfortunately or fortunate。

 this will be the future， we will no longer work with the SP file。So there will be no way。

Good for us to be able to create our header and sip here。That's the basics of the basics。

So here we have the general section of Destinny。In other words， it does not allow auto create guests。

 that is， it does not allow the auto creation of extensions；

 this is very important for autoreject security。Yeah， right。

For security also is that our UDP hubub bind ADR right， our IP address， and our context。

Standard branches You can set remembering custom contexts on each extension， Okay。

 this is the general， let's put it this way。Configure our extensions here。

 so let's configure extensionten 21 sorry。So this is it，  look， use semicos to use as comments。

2001 defaultult Use 2001 Security AsEA， Sure， so it would be the correct login and password for our Tap friendend Tap account。

We always use it as a friend because that's the extension that makes and receives calls。

That makes and receives calls if you want this extension to only make calls， use the wordP。

Change the friend to the peer。If you just want to receive calls， we use it as user。

That's the big difference here from one to the other。O host。

 what you can also set hostst IP if your client is on a local network LA is more secure。You said it。

 fix the IP address。Well， continuing here we have Nat， if you are on the same network。

 you do not need to use NaT， if you are on another network， an external network。

 then we have another configuration there we have other settings like TTF mode， automatic DTMF mode。

 Car invitevite No， among others。Others As our Regx for our extension here。

 2001 uses it is the same as PJSIP。Blocks all codes and allows only the codex you want。

Is GSM for example， it is the K Group and the pickup group。

 which are the groups for you to be able to transfer the call or， make the connection。

We will see that later， okay， but I don't think it's very complete because I'm not going to work with the chip much。

But just for you guys， for educational purposes， how does it work？

And I'm going to create branchnch 2002 here， that's two more， here we have the same thing。

The only thing that will change here is Nat's word。

 which is important for you to use when you are not using a remote extension。Another network。

 a 4G 5G3G network， in short， any other location that needs net for this。

 this is in relation to IPV4， so you have these kind of settings。Here are the codes we use。

We enable the group and the pickup group here。These here group group are groups。

Equal so these two extra here can receive and transfer。

To transfer is to receive the transfer of calls。We'll show you how it works right now。

So this is the basics of the basics there is a configuration for us to see。

 in case we want to configure a trunk extension。One extension， one sip trunk。

So how does it work here， it would be more or less this code here。

It would be our host from our provider， iss the guy the right peerer？He alone。

We only receive calls from him， sure。The login password Our context is that he will work there in our Joplin。

We'll see that later， about context， there is the host Security Port invite。

 which is the default qualify yes。The domain of that provider。O login， if you have the login。

 the codeX that it works correctly and other simpler settings here。

This is a way to configure and work with S。But like I said， we're not going to work with him。

We will focus on PJSIP to keep us updated。It's important for us to update， okay。

 there is even a script， a file that converts your SIP file to PJSIP。I haven't tested it。

 but it would be interesting to see if it works well or not。As there are many。

 depending again on each one， there may be many configurations， it may help or not。

So I suggest you do it and if you are right， you review the code right。It will be a bit of work。

 that's part of it， but that's how it works。So this here is the legacy module。

 that's how we use to work。

![](img/07977ddc945f3f8a8b8fe23d99f59429_5.png)

So you come here，Sa， let's go here Dar， our asterisk。It's the same thing， S reload。

 so we can see that we don't have a CIP here， this error will appear here， but that's not a problem。



![](img/07977ddc945f3f8a8b8fe23d99f59429_7.png)

Let's see here， Let's register our extensiontens Extension 2001。Let me open mine here。

HyperExtension 2001 the password is 1234561 not1 to5 sorry， let's see here so let's register it。



![](img/07977ddc945f3f8a8b8fe23d99f59429_9.png)

Let me change it here。It is no longer a 5080 and021001。



![](img/07977ddc945f3f8a8b8fe23d99f59429_11.png)

2001， let me open it here so you can see the 2001 message。It's like this one， two，3，4，5。

We can change it here。And save our configuration。Save record。There you go。

 it's green here and it appears as registered here。Okay， here goes the version here of our profile。

Let's see here the Seep show ship show pier in the plural， Pier with S。So far， the host IP address。

Among other things， if you want to see in detail the word Pierre 2001 has all。

 all the possible configurations that。We can do it。So we have all this here， look。

 we can use and work with the configuration here， look。You see all this here， look。So folks。

 that's it。In the next class， we will work with our dialing plans。

It's going to be a little different。We are not going to work with Zip but with JJ zipip so we will use it。

But if you insist on using zip， then feel free to work with it。But guys， that's it。

So just so we can see how zip works Remember doing the modules。

 so if you decide which protocol you are going to work with。

 whether it is with a chipHP or with the PJ library，Zip This is important for you to define。

 but I strongly recommend that you work only with PJZip because it's the future and we don't know if in the next versions。

 what will be eliminated once and for all。We won't even be able to download the zip。

So you can do all the configurations， your adaptations and your tests， so guys。

 that's it and see you later。

![](img/07977ddc945f3f8a8b8fe23d99f59429_13.png)