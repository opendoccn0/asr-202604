# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p75-P75-创建基本拨号计划用于测试第二部分--BV1bjAgzAEAg_p75-

Hello to all students Now let's do the configuration。But first。

 let's make a backup of our existing file。So let's go to our asterisk directory there and etc。

 and let's move our MV Extens conference file。To a backup file backup point so as not to lose our file。

 and then we will recreate it from。A touch their extensions conference， right？Touch， missing here。

Recreate it， Well， let's see here。

![](img/0bd048652914db57cd6347bdc0d80714_1.png)

Now I am going to open clean file in my text editor。It's better for us to do our configuration here。

Shall we begin， let's start with ours with our global parameter。It will be empty anyway。

And by the fault in the general。So the globe is a global parameter， let's say。

 often used for macro purposes。We will see later how to use it in the general are some general patterns that you want。

Configure and do not need to configure in other sessions as well； that's only later。Well。

 let's start now for our context branches from where am I getting this？

This context branches you can create the context name， whatever you want， we took it from here， look。

Do you see here？So， the same name that has to be here in our context is ours。

 see here in our context， branches have exactly the same name here。Why this context here？Of course。

 this extension 1001 will be able to work。You will be able to dial how the dialing will be done。

 among other things。Anyway， it's his environment， and as I said。

 each branch can have its own context。In the context of the same name， it's more here。

There is no harm； it is in the middle and two in the context is also the most correct。

Let's leave everything standardized， then in brackets。

 you put the name of your context that you want， a name that is obviously easy for us to identify there。

Let's do it here， Let's start with our exton。It will change him a lot， okay。

 let's start with the simplest。The simplest dial plan to the most using macros。

 using regular expressions， among other things。So 1002， right， this is not our extension。

 this is our context number。Okay， the number can be named whatever you want， remembering this。

 starting with a certain one is where our priority and the dial function begins the function。

Write dialing between parentheses PJSIP。In the past， it was just sip。

The older ones will remember this。1002 Now yes， this is my branch， my branch。

 PJ SP right extension 1002， let's see here。

![](img/0bd048652914db57cd6347bdc0d80714_3.png)

Let's get into ours。In RPRPJ S。Here in capital letters。PJ Sb show endpoints Com。In the plural here。

Here 1002 right， so this is the PJSIP branch。

![](img/0bd048652914db57cd6347bdc0d80714_5.png)

So here it is， close the parentheses and that's it。So， as I said， when I dial here on my zipper。

 it comes here 1002。Here 1002， then it will fall into this extension of ours here。

 which consequently will dial extension 1002 OK， I won't dissect it now。Let's end it here；

 In conclusion， Exton puts an equal here。Here again， 1002， so we can identify number two。That is。

 it is a second order of。Schedule。That is， respond， let him have the opportunity to respond。

 answer and then when ours。Our branchOops Exton， when our extension ends at 1002。

Sorry for the 1002 extension。So we use the up function， which is so that when it hangs up here。

 it hangs up our call。So this is the basics of the basics。

 so the most basic thing we have to be able to create a context is here， saveve it， understand。

Save here。So let's go here to our CLI， so remember every time you make any changes。

 any changes to the extensions file， you come here in your CLI and write the command。



![](img/0bd048652914db57cd6347bdc0d80714_7.png)

Reload to apply the changes。And let's see the show here， the name of our context。

 plus our context that we created in pressentter。Look how cool the extra text is。

We have the number 1002 here， extensionten 1002 will give and will use the dial function。

Here the order order 1，2，3。It will stay for the J51002。1002。Okay， let's do the tests here now。

 so remember to have both extensions working。So remember to configure your extension。

Then configure it on your cell phone， it's okay to leave it on the same network as your server。

 so you don't have any problems。And here we go， now you can come here and you can dial 1002。

Give it a dial。What you're calling here is right。Then you can come here and you can attend if。

 if you want， come here。Answer and that's it。It's working。Let me use my system here。

I don't know if you can hear the echo now， so it's working。Let me come here， The connection is full。



![](img/0bd048652914db57cd6347bdc0d80714_9.png)

And be careful I hang up here。What is our biggest problem？From our Voip。

 it's the internet is the connection quality Po connection if you are going to use your cell phone connections must be at least 4G。

 is it okay， it already has very high latency， use the CodeX and LBC at least to be able to help。

Anyway， with any type of bad internet connection， the quality of the call becomes poor。

One may take a while to listen， latency also counts a lot。

So all of this counts a lot in the quality of your call。Okay， but so far it works。

 we made our first call on our extension。Okay， it worked here is the order for you to view。

First we call， then he says it's bad。Okay， it's playing when he answers。

 this message appears here from our RTP。Then it shows you here that our extension 1002 answered。

Then our communication is made here and when we hang up， it ends our call here。

So this is our dear message， we have to make it work， but let's come here。

 let's go back here to our context。😡。

![](img/0bd048652914db57cd6347bdc0d80714_11.png)

We have created a very simple context and it is already fully operational。

 the good thing is that it's not simple， you don't even need to configure these things in art。

PJSIP already configures， as I said， it combines SIP libraries with other types of libraries to make it easier too。

Time of communication via that so this part here is really cool well。

 continuing here we have other methods to configure this extension of ours。

 here we can use for example， where I copy here， so let me redo my line here。

So I have this line here that is exactly the same， but I don't need to put 10002 like this。

This way I can do what？Use our exton。So I can use it here。Oh， mine is two。Sure。En sure。

Then I put it here， put ours on。😡，It's the same here。Come here， put the in。Sure。

 the logic will be exactly the same， let's test it， let me erase this here， look。



![](img/0bd048652914db57cd6347bdc0d80714_13.png)

Turn off， save to your file。Come here， Where does it go， a reload and let's see the extra day here。

Same thing here。See， the system itself already defines the priorities here， the order of the number。

So this buys time。So if you have a lot of lines， this really comes in handy。



![](img/0bd048652914db57cd6347bdc0d80714_15.png)

Let's change this from here， Let's make it more interesting now， let's use CM So what can we do。

 take out these code blocks here， use the word 100， that is， the same as ours。

Our little arrow E removes the comma here。Then it will stay like this here， look。Then we come here。

 look how much more practical it is。Come here， save me。

 so look how we have several ways to do our dial plan here。We are not losing any functionality。

 we are just optimizing our code block， optimizing， here is our schedule and saving time。

So here it is， without giving the same thing。Extension 1002 N week is the same thing。

 or will he also follow our order correctly？

![](img/0bd048652914db57cd6347bdc0d80714_17.png)

All right， let's do a reload here。Japan reload Japan cry more。Same thing here。So nothing has changed。

You can make your connections normally and it will work。



![](img/0bd048652914db57cd6347bdc0d80714_19.png)

Now let's make it more interesting， let's go here， let's use our rex。So let's put an underscore here。

And here I'm going to put a capital X。So this is a way for us to be able to use regular expressions。

 which is highly recommended； come here， save， save your file。



![](img/0bd048652914db57cd6347bdc0d80714_21.png)

Come here， reload and put on one more show。It may seem a little strange。

 but extensionsion 1002 is still here。So here， since we put an X in the last place。

 then it goes on the branch 1000 to 1009。So 1002 is included。

 then we can make our connection without any worries。



![](img/0bd048652914db57cd6347bdc0d80714_23.png)

Let's go back again so we can visualize it。I think my other endpoint is not registered here；

 Let me go now。Let me call you back here。

![](img/0bd048652914db57cd6347bdc0d80714_25.png)

Now， yes， it's working。I'll call here， I perfectly meet the。Exactly， so we answered。I hung up。

It worked， sure， then the extension 1002 you can see here。

 the is in our context more than the branch。Then it goes to priority number one。

 which is the right dial。He goes for two， which is what， I want to turn it off， it goes on three。

Call the up function and turn it off。So this part of our configuration here is quite interesting。



![](img/0bd048652914db57cd6347bdc0d80714_27.png)

So once it's done successfully， we can make it more interesting， let's go back here at our file。

 let's take this 1002 here， because imagine， if you have 100 extensions in your configuration。

 you will have to create3， 100 of these here do not need to be created， USA a macro Xton。

Replaces 1002 here， put our dollar in brackets。Extton this is a macro from our asterisk that means what？

What you dial here？Exactly what do you dial if it falls under our rule。

 that's what will be dialed here。So if I put 1000 here， it will redirect to the extension。

BJs 1000 If it is 1001， it will redirect to the extension via PJSIP 1001 is exactly the same thing；

 we can make some arrangements， remove decimal places， add decimal places。

 but the basics of the basics， it's like this。

![](img/0bd048652914db57cd6347bdc0d80714_29.png)

So let's see here。Let me give you a reload every time wait and let's see here one more day。

Here is our exton。But it will still work。

![](img/0bd048652914db57cd6347bdc0d80714_31.png)

Let's see here， let me see if my Zapper is on。Are you aware， then I answer extensionten 1002？



![](img/0bd048652914db57cd6347bdc0d80714_33.png)

And that's it， a cat came in here quickly。So look how cool。So here's our ring。

 so extensionsion 1002 still works， another branch， but it doesn't exist， he will still accept。

 for example， let me take extensionion 1003 here。

![](img/0bd048652914db57cd6347bdc0d80714_35.png)

I don't have extensionsion 1003， but in our context it will accept it， extensiontension 1003。

 but I don't have it。

![](img/0bd048652914db57cd6347bdc0d80714_37.png)

I don't have this endpoint， it's already there。 He even gives this message here。

At Deves Point Studios， there is no such extension to dial。But in our context， it accepts 1003。Sure。

 so I dialed 1003， he apologized extensionten 1003， so whatever I dial here， it will dial here。

So it's a way for us to make our configuration easier here。Now， if you don't have any extensions。

 I don't have two extensions。Anyway， I can't afford to have two extensions。

I'm going to give you this little code block here， which is pretty cool。

I'll call extensiontension 2000。It will playHello World。

 which is an audio file that asterisk has inside it。And how does he say this wordHello world？

I find it very interesting， let me save it here。Let me enable my machine's audio here。



![](img/0bd048652914db57cd6347bdc0d80714_39.png)

Let's do a reload here。Let me give you some extensions here， Look， 2000 C。



![](img/0bd048652914db57cd6347bdc0d80714_41.png)

We created another one here， and we speak badly of 2000， then yes， it will work， 2000。Our context。

Let me enable the audio on my machine here so you can hear the message。Hello。

 World extensiontension 2000 extensiontension 2000。All done。

 if I can hear the message that played there， that's fine。



![](img/0bd048652914db57cd6347bdc0d80714_43.png)

We have many audios in English， It's in Portuguese， okay， I'll leave that for you later。

How does the installation work there？From audios， okay， but it's very simple， so it's working。

So guys that's it， you liked it， so we created a plan， a very simple and functional dialing plan。

 so if you have any questions or concerns， you can talk about them in our course。



![](img/0bd048652914db57cd6347bdc0d80714_45.png)

It's okay to hug everyone and see you later。