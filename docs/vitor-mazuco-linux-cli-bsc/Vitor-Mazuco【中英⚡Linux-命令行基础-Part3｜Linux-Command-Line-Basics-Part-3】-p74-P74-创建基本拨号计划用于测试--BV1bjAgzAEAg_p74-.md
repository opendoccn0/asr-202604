# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p74-P74-创建基本拨号计划用于测试--BV1bjAgzAEAg_p74-

Hello to all students Guys， Another lesson here， this time we are going to create our Joplin。

 which is our dial plan。I'll create the basics today。Let's work with the basics。

 creating configuration。So for those who don't know， Joplin is the dial plan。

They are basically all the main rules。Who cares about who， how it is， how is all this done？

It's in the file called Extenions Conferenceference So all this configured here in this file。

 we call it an English Joplin or and Portuguese Di Plan。And we have this kind of setup。Your syntax。

 how， how does it work， here we have the context in brackets。Always in brackets。

The name of your context。Then you need to create the name of your context。

 this context was configured in your PJSIP in your extensions。Okay。

 so the name has to be exactly the same。So the name that is there has to match exactly the same name that we have here in our plan。

Dialing Now at the end of this slide， we will create it and do a connection test here。

Remembering that if you are going to use PJ SP and have taken a S class， configure the modules。

 remember。If you go back to the modules as they were before。

 our SNo load module is to leave everything loaded。The PJSIP modules， just a warning for you。

 in case you forgot and restart your asterisk。A warning for you。Well。

 going back here we have our context and we use the word Estein， which would be our extension。

There we have an equal sign and a little sign。It's a greater than sign， a certain mathematical sign。

There we have our extension， which can be a number， our priority， so 12。

3456 this is the order and its application。You will do it， You will make one Are you going to dial。

 are you going to hang up， Are you going to do any other configurations that we have several here？

So a basic example is this one， the configuration one。You come here。

 put the name of our context as internal context， put ours here has an equal sign。It's a bigger sign。

 which is the name of our extension。2000， it will be good to work with numbers。2000 guys。

 this is the name of our extension； This doesn't mean we're going to dial 2000。That's another thing。

 so for example， here we have our Zyper。Let me set it up here， here you have your little keyboard。

So when you go to dial 2000。Here this 2000 has to match our file。Because when we make our dialing。

 it will try to search。And our dialing plan uses this numbering to see if it matches correctly。

But then， as I said， it doesn't mean he's going to stay on branchnch 2000。

 he can stay for something else。So here's the name of our extension。

Our priority is always to start with a certain one。

 because that's where it starts from top to bottom and we have the Our applications， our functions。

 the most common is to use the dial， just to be able to start the basic dial。

 that is the call function。We dial the function， then there is between and between。In parentheses。

 the name of our configuration， in the past， we used the word sip。Of course。

 that would be our type of communication channel。It could be the word sip as it used to be。

Today RJ SP can be an IACCS type communication， in short， the type of configuration you use comm。

Afternoon， anyway， the type of configuration you are going to use here， OK， here's Bara 2000。Now。

 this is our extension， our endpoint。Extension 2000 of our PJSIP configuration You can， for example。

 just for Curiosity's sake， leave here the extensionten 2004 an extensions here， or PJ SIP 2003。Then。

 so， for example， you come here on your keyboard， dialal 2000Oops， you come here， dialal 2004。2003。

 just for Curiosity's sake。Just so you can see how it works。As it is highly customizable， too， Well。

 we have another extension here， so follow the order， Extension must have the same number。

 number two。In the order。We have our basic function here too， since it is our app。

That is when one of the extensions disconnects。Disconnect our connection。

 it will call the function and the call is terminated。It is completed okay。

 here we have other types of configuration for us to understand。We have here the extensionsion 2000。

We have the extensiontenion 2001 Sure， we have the extension 2002， this is not a PJSIP in an IAX。

We will see later how to configure an IAX trunk type extension。Okay， it's something else。

 but just so you understand， we have several types of extensions and extensions。2000， 2001， 2002。

1 and2，1 and 2。But then the question remains， What if you have hundreds of extensions that you can dial。

 it is completely unfeasible for you to create an extension for each branch。

Here comes the programming part right， If you have already worked with a programming language。

 whatever it may be， you will have an easier time。😡，To understand。

 if you have never worked with programming language or never studied programming logic or something。

Of the type， it will get a little more confusing， but you can still understand it。So here we go。

We have the socal regular expressions that we have already seen in some other class of our expressions course。

Regulars here at asteriskster。It is very important and is widely used because it is through it that we can facilitate creation。

Of our dialing plans。When creating our schedules in order to save lines。That's the main thing。

 and by saving lines， we save time and in the future we save on maintenance。In other words。

 we only have advantages here， okay， you have to use it safely。

You can't leave your dial plan too open。It only has to be what is necessary to be able to make our dialing。

So here's the X on the disk。So when we use the letter X， it's all capitalized。

Equivalent to the digits 0 to9。When we use the letter Z， it is equivalent to the digits 1 to9。

Z is deleted，1 from 2 to 9， 1 and 0 are deleted point E from 0 to 9 so。

Inclusive and the exclamation point， right？It is exclusive， he deletes from zero to9， so for example。

 we have in square brackets。It is only valid for a single digit。

So we have here in brackets five or6 and seven。That is just a single digit。Just a single number。

 which could be the number 5-0607。All right， there we have it in brackets， a dash means a gap。

And it can be any type of number between2 to6， right， humm， not valid，7 is also not valid。

8 is also not valid and so on。Yes， then you can access it here in the documentation itself。

 it's important that you read it， there will be more details， more examples for us to see。

Continuing here and understanding a little about these unique expressions， we can do。

A much better creation here of our dial plans。A more succinct， more economical way， right。

 which will have the same result in the end。So for example， we have our context here。

 we call it external。Here is our extension。Whenever we work with regular expressions。

 we work with the underscore at the beginning。Always。

 this tells our asterisk system that we are working with regular expressions。So far。

 number two is right。Our extension name starts with the number two and we have 4 digits x。That is。

 coming back here， x is from 0 to9。In other words， translating here it would be that we are putting all the extensions with the number 2000。

It's four digits a 21，999。So we have 1，1100 sounds available。We use this type of configuration a lot。

 you will find it on the internet in other settings。We use this a lot。

 the X we use it a lot because it makes our day today lives much easier Sure so for example。

 you have a company with 500 extensions for， they all start from 20002001-200222003 Opto21500 so you create this kind of configuration this makes it easier with two lines you can already configure your entire dialing plan for all extensions that you have there in in your company in your place that you are managing。

This makes it much easier， it's time for maintenance， time for creation in short。

 so that makes it a lot easier。We also use the macro that instead of being able to create。

 for example， as it was here before。For example， extensions number 2000 will call our endpoint or PJSIP Extension 2000。

So， instead of you creating a 2001- 2001 and a 2002， we call it here。Estein is seeing that。

In other words， whatever the person dials here is where it will be connected here。

There is that logic there； So， for example， you come here and say to extensionion 2000。

 if I take it here， then you come here， says Re 2000。So with this type of configuration here。

 it will fall exactly on extensiontenion 2000。That's what we want。

 so it will do or redirect the redirection to the correct extension。That's how it works。

And we also have something new here， which is the letter N。So instead of you using。

 let's go back here and use the numbers 1 and 2，1， 2，3，4。5 and so on， We come here and use N2。

We also make it easier when it comes to scheduling， when it comes to creating our program。

So we have two examples here。1 is x。So we have here 1，000 extensions for you to be able to dial。

 right off the bat， with just two lines of。Schedule So if you create 2000。

 2000 types of extension configurations here， with two lines， we。Already kills that， so like I said。

 it saves a lot of time and maintenance and everything。We also have A end here。

 then you assume Wayne and put as many as you want， so here we have 112345，678。

So we have eight digits and it has to start with one from2 to9。So if you start with number one。

 it will be invalid。You won't fall for that， in our context， that's fine。

Then we continue and everything is fine。Here we have another type of rule that we can reuse in our dialing plan。

For example， we have many contexts， we can have as many contexts as you want in your file， Okay。

 how many your HD， how many， can your machine handle it？Well， we have three contexts here。

 one is an internal context， another is the local context， and another is the。D啲啲。

What does this mean， the name helps to contextualize what we want internally。

 which will be our internal extensions。These are our extensions within our company。

So that's how it works。Local， that is， I want to call a customer with a local number from the same location。

 from the same。DDD for example， DDD11 So you will call an extension in a phone， sorry。

 here in the same location。So here you have， in addition to having this type of dialing plan。

 Landline 12345。678 landline。You can enter nine digits for mobile phone and for internal numbers。

So you put the word includec， you putInlude here， and you put the name of another context here， or。

That is， this context here， in addition to including this type of extension。

 it will also include everything that。Is here， because we use the word includec，in is to include。

So we include everything we have here。And we also include it here。

 so if you point there to your endpoint， there to your pencil， your PJIP extension， the context。

Local， it will automatically pick up as well， in addition to these types of extensions。

He will pick up the extensions of our internal as well， so this also makes it easier to create。

 code and everything else。Okay， here we have our DVDD， which is another context。

There is a setting here。Let's translate it here， so for example， ourDDD so it starts with0。

 it must start with zero。It can be0 generating Opera 11 Opera 21 anyway， that's how it works。

 so we can dial ZZ。That is4 digits C。Going back to Z is from1 to9。There is no location with zero。

 it starts with 11， 11121， 3113。So no， no， no， start with zero。

 so it's a guarantee that you will dial correctly。So here we have the Ze operator。

It usually starts with 1221； finally， the operator number is the location number N。

That isN here again， if it's a cell phone， start with9， if it is a fixed number， but with two。

 with three， with7， etc。Then follow the instructions This is our dear full stop here， that is。

 the rest doesn't matter。Right。So let's go back here the rest and even there。

 any digit after that doesn't interest me。Then you can be free and at ease。So that would be our rule。

 and that would be our context。Here is one of the days。Then we dial。

We use our macro extension to make dialing easier。And our dotty plaque， if you have already used it。

 it has dotty plaques。No， I don't really recommend using it。Very bad， I've already tried to use it。

 it fails a lot， anyway， I prefer to use gateways。Anyway， it works much better。

 but here is also another type of configuration。Then there is our exton copy exactly the same。

 there is AN here， and it gives the famous up， so there are several types of configurations that we have here。

Continuing。Look here， a type of configuration that is also important for us to study。

The search priority differs from the order it was written， its extensions。So， for example。

 these three extensions here they are。They can dial the same extension， for example。

 Extension 2002100。Right， right， no， we are not using regular expressions here。

So it's an exact thing。So here it is， and here we have our extension。However， this extension here。

 which can also dial the AOR 2，100。Here we have an underline， 2003 number x from 0 to 9。

Here you can dial extensiontenion 2，100， so you can drop here。

But we also have another type of configuration， which is this one。

 What is underline n right n is from 2 to 9， sure。XX is a dotT that can also be used for extensionion 2。

100 and many other numbers。So how do we sometimes manage to meet this since it can generate conflict or some kind of？

Of duplication， it is the plan read in the following order。And more precisely， that is。

 from the most accurate， most specific to the most generic dialing plan possible。

So first he will answer the order。So if I come here and dial extensionsion 2，100， right。

 it will go right here， look。First of all， okay， then he can fall here。In our， in our other context。

Or he could fall here， look， in this third context of ours， but first， it will always fall here。

So you come here， is it a mother branch？Rranch 2001。Sure， 2101 It doesn't fall here anymore。

 where will it fall here， because there are two here， so it's more specific。And so it goes。

So that would be our configuration order。Here we have another type of configuration， here too。

 we'll see later。In other classes。Here we configure our type of options on a daily basis。

And it's the dialing function。We have many functions here。

 so this is a very extensive function that we have。But we have these optional ones here。

It is important that you read and study， because in the next class we will use some of them so we can see。

The most used， and these two here， what do they do， call transfer？"。

We can transfer one extension to another。It's also the recording too。

This is also when you want to record messages。Okay， this is also important to keep everything saved。

 everything well stored。We will see that later， how do you configure it？We also have S here。

 which we also use a lot。He hangs up the call after X2 So， when you dial。

 so you don't have to keep dialing forever， it's always good to put a timeline。

Right to be able to stop dialing after X seconds。For example。

 it will dial for one minute or 60 seconds， so you put here how many seconds it will dial S 100 seconds。

After 100 seconds it automatically hangs up the call so it doesn't keep calling forever。

 then we have others， for example， here the L function。

 which limits the call to X milliseconds and warns。It is not used much；

 we have the A for warning that plays some kind of message before。Sure。And we have our fake ring。

 which you will also see later。So here's the link， I'll tell you the link so you can see it for you to study。

And in the next class， we will move on to the practical part。All good， so。

 remembering that before we can do the configuration， we must configure two extensions already。



![](img/075182b50fd2db775b5f14cd773e92a2_1.png)

So， for example， you configured an extension in the last class。

 but I have already configured another one， this is on my cell phone。Then set up two extensions。

 it is important to have two extensions so we can dial and call each other。

We will make connections in the next classes， we will test how to configure it。Anyway。

 there was a call， so we are already taking part in the practical part。

So at least two branches use your Android or iOS mobile phone。

You can also use your computer as an extension。No problem。

I just need you to have two more working ones or two cell phones， three cell phones， anyway。

So a warning for you。So you can understand。And remembering you， we will only use PJS IP。

If you are using SIP， remember to edit it in your modules。So you can leave it a sip。

And you can remove these lines here。To PJSIP。Then， just reminding you that we will work with PJSIP and not with SIP。

And then restart your asterisk。If you are going to do it。

 if you are going to make changes to your modules， there is no problem。So guys。

 that's it I hope you enjoyed it if you have any questions or concerns。

 you can tell everyone about our course and see you later。



![](img/075182b50fd2db775b5f14cd773e92a2_3.png)

![](img/075182b50fd2db775b5f14cd773e92a2_4.png)