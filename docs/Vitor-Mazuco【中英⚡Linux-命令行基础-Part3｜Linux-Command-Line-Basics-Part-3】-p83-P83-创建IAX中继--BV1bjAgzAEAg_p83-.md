# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p83-P83-创建IAX中继--BV1bjAgzAEAg_p83-

Hello everybody How are you guys Well， one more important lesson here about our IAX protocol。

 which is a published open call。About the code that are RFC 5456。

You can search for your documentation there later， but the important thing is that it was created particularly for the purpose of interconnecting asterisk servers。

 so you have a large environment， you have an environment that needs to work with two， three or more。

Physically separate servers。You use this type of protocol to interconnect them so you can dial from one extension to another。

Using this type of protocol。And he is the ideal。It was created precisely for this。

 because it achieves bandwidth savings and resistance， to latency and everything， very interesting。

 so it is highly recommended， so in this class you will already work with it。

So here's a module so we can How does it work we have here two servers representing two asterisk servers。

 okay， so for you to be able to make the interconnection， we use a trunk。We call it trunk in the X2。

Okay， it's already installed by default， just configure our files there and use them。Ideally。

 each person， each place， should have a different branch。So for example。

 here this block has extension 2000， How is it here it's this other block of servers here have another type of animal。

 a 3000 branch， for example， if both have the same type of extension number。

 it is good to put a prefix before it， to be able to differentiate to not generate conflict in your stations in your servers。

Okay， that's also very important， put a prefix if you have。

 if you do not have the possibility to work with different extensions or use a prefix for a call to the other。

 okay， but the ideal is a direct branch。I think it's even more practical for a direct extension and it drops directly if it's not possible to use our prefix。

So first thing we are going to configure is that we have to have two asterisk servers。

 so you need to have two servers installed there with different IP addresses。



![](img/f1ca0b649f6733d0829028b58e0e8da0_1.png)

So here we have our asterisk server and asterisk 2。

Remembering that both parties must have excellent communication， a very good connection。

Does their quality affect when transitioning from one to another。

 a VPN is highly recommended for you to do this， so that's other classes。

But making a quality VPN with the interconnection of these two servers from these two networks is very important。

 so the quality of the connection effects， we will use an ideal protocol。

 but both must have a very good and stable connection to be able to work better， not only that。

 but like everything in this it has to have a very stable connection。

If you are on separate networks with a firewall with Nat， etc， use it， as I said。

 a VPN is the best scenario I can recommend for you。So here is our service。

 we will not configure our first configuration here， it's not difficult to do。

 but you need to pay attention， because if you get a setting wrong。Their interconnection cannot work。

So let's first edit our asterisk， right，R matrix is a tall matrix。

So that people can know how to differentiate， let's go into an asterisk directory。

The PWD here say you know where I am。Here we have those bunch of files。

Let's edit the EX conference file here， this one is here。😊，And here it already exists。

 let's back it up too。Come on， let's move， move and conference to a backup so we don't have to delete the file。

😡，We'll leave it there and create a new file here。Let's give the wine or give a touch there to be able to create the file and conference right。

Let's create it from scratch， it's very simple， it's not difficult。

 let's put our general header here first。It doesn't have many settings。

You just have to follow it really correctly， one is the most important， ourself， ourse kill。

If you need to authenticate， it will automatically cut it off。Then we will make our registration。

I think it's more important， I'll leave that for later。Well。

 let's now create our first connection to the asterisk Max。I'll call it a matrix。

That is where I am that I am right。Then I put our type friend configuration here。

I think it's cool because we usually work with two servers， one connects to the other。



![](img/f1ca0b649f6733d0829028b58e0e8da0_3.png)

One calls and the other receives。If you're going to work。

 I think it's a bit difficult to just receive calls。Then you configure it as PR user type。

Either you will only receive or you will only make calls。But if it's both， I use TapFriend。

 which I think is the most interesting。

![](img/f1ca0b649f6733d0829028b58e0e8da0_5.png)

Postpone No dynamic chau。If it is a fixed IP address， you can set a fixed IP address。

It's okay if it's a VPN As I said， it is highly recommended that you use trunk， and yes。

 it is a log to set up a password。Authentication will be by password。

And let's also use encryption as well， so I put a password here， one password， 1， two。

 three passwords， of course I say anyway， a password that you want， a long password。

 here is the desire you want to be created here。Our context。

 the additional context that will be worked on， that is， which context will fall？

When you make the connection with the context， it will be directed。

It is important that you know which one will be used。

You can use includelude to include other contexts， others， in short， other parts too。Okay。

 it's important for you to know which one will be worked on。😡，Moving on。

 here we have the encryption part。I also think it's interesting to leave it encrypted。

 it comes Read madeade， it's not a very strong photograph。Of course I went there。

 but it already helps， don't leave it on a simple plane， leave it， let's say。

 without any type of protection。Okay， but it's possible to break it if you are really going to use a good server。

 if you want to capture the communication it is possible， but as I said。

 using a VPN is highly recommended in these cases here。

It is a connection protection that blocks everyone and only allows the remote IP address that is going to be connected。

192815。81 What is our machine's IP address？Our host This is very good because it blocks all types of IP addresses。

 so you leave a lot of security， good for your server。This is the IP address of my Ma 2 in my branch。

 so to speak， here's the 81st。So it's another IP address。

This is very good because it blocks all kinds of other connections， because since it is a server。

 it does not。It's normal to change your IP address a lot， but to change it。

 you just have to come here and change it later。Okay。

 but it is fixed and so you have much more security Well， what now。

 let's do the registration part now。So let's put our record here。

Let's now register our remote server。It hasn't been created yet。

 but it's important that we put it here。😡，I called it the Matrix。Here I will call the branch。

 the password I will use the same password there。I'll show you soon， but the password is the same。

Add is his remote IP address， which is this one。A robotbo 192。

81 It is important because it leaves everything recorded， it registers that server in our asterisk。

 so if you come to work with more than one server，3，4，5。

 you just need to make all of his records and all of his authentication sessions。

So that alone is enough。Remembering that this IP address here is the IP address of my Ask2 branch here。

 which is the same here。So let's go then。Let's save let's go out Let's look here again at our asterisk2 remembering to have communication with him and let's do the same Okay。

 same thing we did with， we'll just change the word head office to branch and put the address My asterisks IP is a certain one that ends in 80。

I'll even show you the ending here。80 OK This is also very important。

 so let's do the same thing we did。Sometimes too， just pay attention when creating our file here。

I came on dayX， so it's pretty much the same thing。As I said before， there isn't much difference。

Allli was the Matri， here will be a branch with exactly the same name。

This name here branch has to be exactly the same name here。Exactly the same thing。

 in order to be able to register correctly。So here our filial asterisk is the same as this one。

How is it here？The password must also be the same， obviously you have to hit the context may be different。

Because it depends on the context that will fall on that other server。

 but since the name is also the same， there is no problem in this case。

 here is the IP address of my matrixtrix。After all 80 right， here it is 81， so here it is 80。

Let's make our registration here now。Make our registry configuration。So the same thing。

The matrix you see here is exactly the same name。This one is mine。

Sometimes the password is also the same and my IP address is 192815。80。

Of course it's the same as what's here， which is also the same thing。So that's it。

 so it's quite simple， you just need to pay a little attention so as not to do something wrong or get confused。

 save and everything comes out fine Let's go back here to our asterisk。Our headquarters is here。

Let's now configure our Joplin because we need to configure it to make a call from an extension。

To the other， do our redirection， correct。Let's see here extensions， let's edit our conference file。

Well， let's put it right below。Here so， as I said， my server here has 1000 extensions。

 right I have here in the。My server too has extension 3000 just to be able to differentiate。

 but if that's not possible， as I said， use a prefix for that。If it has the same extension number。

 then here I will put 3000 as my context。Which is mine These are the numbers of my extensions。

 my access to and my dial plan。I'm going to put this name here which is important for the debug module。

That's great， when the time comes， we will see exactly how ours will work。

How communication works in more detail is only for debug mode。So here's the context here。And here。

 Rs， our communication protocol IAX is named after in the asterisk matrixx。Why。

 because it is the name that it has on my machine and the access to the matrix in the other asterisk branch。

Cornerstone then。If you are going to use a prefix， you put the colon here。If it is two。

 if it has two prefix digits， you put the name here and increase the prefix number here。

If you have it， if it has a prefix， if not， you can put it directly。And that's it for the end。

 put in up here， so it doesn't blink all the time。So here's the deal。Ours is our trunk， it's here。

 You are now ready to configure it。It's the same thing that will be done on our asterisk too。

As here is branch3， there is 3000， so 3000 here， since it's 1000 here， I'll stay 1000。

Let's save here， save and exit。Here there are times when two will also do the same thing。

 I'm just going to change my name and my extension here。I have extensionion 3000。

My I or S has extension 3000， so as for extension 1000， I'm going to do the same thing。

 I'm just going to put my extension 1000 here。Just be careful not to create conflicts again and put the name here。

 which is what we did with ours。Context， which is the branch？

So it's an actress here and filial leaves。That's all Our trunk is X。

 it will now be ready to function。Now let's do the tests； Well， I have my zipper on extensions 1001。

And I also have another zipper here on my cell phone that is on extensionsion 3000。

So let's do a reload and an EIX reload。This is our command for our IAX， same thing IAX reload。Here。

 too。Hey， let's come here， Darar asterisk too。Same thing， let's go into our asterisk and IAX reload。

Then you will see that our registration will be completed， you can see here as Joplin reload。

So we can update our file。You can see here what has already been authenticated and registered， here。

 look is the message， this is important。It is authenticated and here is our context。

It has already been successfully registered here， let's see now it's the X2 ShowParl。This one here。

 the tabab key for auto complement， which is the matrix。I'm at the Matrix。Look how cool。

 here's the name。We do have a trunk。It is inenryed； this is also important here。

We also have our codeX here， what we can use is the order in which we use Codedak other。

We can change that， then we can use another type of codeak， for example， a 729。

So we can easily change that too， then you just need to define the type of codeak you want to be used here。

Okay， but who will decide the Koak will be your peer？Your IP or your IP。So guys， that's it。

So here it is， it's configured， it's registered successfully。It's registered here， okay， okay。

In two years too， it also shows the Little message2， which was successfully registered。Well， then。

 let's now do the test。So now it's just a matter of calling each other。

 and it will move from one server to another， so let's see here using more of my asterisk too。

PJ SP or SP show endpoints here extensionsion 3001。Sure， what am I registered for here？

So I'm going to call here on extensions 3001。On my asterisk2， remembering that I already have it。

 my context 3000。Here， 3000 will fall on IAX。This is also very important。

So now let's make our connection here。3001， 3001。It's blinking here， I'm here the volume。

Here's calling the ring。Here， look， it's also calling here too。I'll go here。

 now I will answer the call。Attend normally。The call left the microphone here。That's it， look。

 so it's working perfectly， the ring is blinking， I hang up here。



![](img/f1ca0b649f6733d0829028b58e0e8da0_7.png)

So we can see the messages。So look how cool we use our Kodak。

Here you have the codeak that he prefers to use， the time it is placed。Look here。

 we called Extension 3001。It came from our dial， as you can see here。

 we don't know which branch he came from， but he came from that branch。As you can see here，look。

 he came from the branch， it generates a random code to avoid conflict； he called the bike 3001。

Then he saw that he answered here，Look， extensionsion 3001 from the branch server here。

The message is a bit similar here， extensiontension 3000。

 extensiontension extensionsion 1001 made the connection here via IAX trunk。

He called extensiontension 3001。Quietly。Then it shows here that he is playing。

 it's really playing there。And someone answered。So look how cool。

 here and here it is also the same thing， now I am going to call now from my asterisk 2 to asterisk 1。

 it's the same thing， 1001 as my 3001。I'll come here and answer。Hello， hello。Normal。

 normal to turn off here。And that's it， here it is， my asterisk 1， two， called my asterisk 1。Here。

 buy the trunk。My J53000 is1。Trunk Brach 1001 here it is here on my asterisk1。

The message that came is from my trunk message and called extensiontension 1001。 That's it。

It worked perfectly， there's audio and everything， remembering that it is important to leave very good communication。

 I said again between the two asterisk servers。

![](img/f1ca0b649f6733d0829028b58e0e8da0_9.png)

To have very good communication， so that's it and see you later。

