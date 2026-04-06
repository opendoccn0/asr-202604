# 【全集】印度理工学院-嵌入式C语言编程-中英字幕-1080P-p22-Lecture-22---无线通信--BV1soQoBwE2X_p22-

![](img/e663c2d17c49b6e4b44a2ea185560b79_0.png)

![](img/e663c2d17c49b6e4b44a2ea185560b79_1.png)

Let's now take a look at different forms of wireless communication。Now。

 the first question we might ask about wireless communication is。

Why do we need wireless communication and the answers to that sort of you know。

 revolve around the notions of mobility and portability？

What we mean by this is mobility basically means that you should be able to take a particular device and move around with it Portability is an extension of that it says you can actually take it and move it to a completely different place and have it work somewhere else they are related terms。

You may also find that you know， you want to establish a network over some kind of long range or a long distance or something that is completely ad hoc and temporary。

and in both these scenarios， it may turn out that actually putting wires across that distance or in such a manner is not feasible or。

Realistic。in which case， maybe if there is a means by which you can communicate wirelessly without needing physical virus。

 that opens up a very interesting mode of communication。😊，No。

There are many forms of wireless one of which would simply be you know standing somewhere and waving to another person in principle that's a form of wireless communication it's by line of sight right and the way that you are communicating is there is actually a visual signal which is using light frequencies right the light wavelengths in order to communicate information。

What we usually mean though when we talk about wireless communications in this context is that we are using radio frequency signals。

Radio frequency being a part of the overall electromagnetic spectrum light is also a part of the electromagnetic spectrum。

 so are x rays， so are you know gamma rays so are。Various kinds of radio waves all the way from am bands to FM and then the higher frequencies VhF。

 UHF and so on to the ranges where we are typically looking at things like in the。

Low gigahertz ranges of frequencies。Now。This electromagnetic spectrum is related to the fact that the spectrum is a measure of how the frequency is used right we are basically translating from the time domain into the frequency domain。

At some point， you would need to do a course in signal processing in order to fully grasp the。

You know， the meaning of those termss。But effectively what it means is that there is a way by which you can radiate energy。

In the form of these waves and that energy can then be picked up at a remote source and translated back into an electrical signal。

Now。There is a reason why 2。4 gigahtz and 5 gigahHtz are very common frequencies that you will encounter in many of the communication protocols that we have。

One of them is related to the fact that you know these wavelengths are now short enough that the kind of antennas you need in order to use them are on the scale of what portable devices look like。

 so they sort of match well with the kind of circuits and systems that you can build for portable devices the other is these are what are called unlicensed bands of the spectrum。

The spectrum use itself is high very tightly controlled at national and international levels because there are a number of defense and security related applications that revolve around the electromagnetic spectrum use right so these bands have been sort of let out as saying you know okay we give them out they are free for anybody to use and a lot of the communication signals have therefore evolved around those bands the flip side is a lot of。

Protocols have evolved around that， which also means there is a lot of interference in those bands。

So what I'm going to do at this point is just very high level sort of breeze through a few you know examples of different kinds of wireless communication systems。

Because once again the purpose over here is not really to deep dive into any one of them in terms of how they work。

 it is only to sort of know their different properties so that you can sort of have an idea of where one might be useful as opposed to another。

One thing to keep in mind is almost all of these have some notion of the networking protocols that we talked about earlier built into them。

 so there is some notion of addressing， and most of them have。

Compatibility at some level with the IP the internet protocol what I mean by that is the base wfi by itself only talks about how to transfer packets of information but it's possible to build an IP layer on top of that which means that in those packets you put in the IP address you put in the routing information and so on。

 and you can therefore use it to directly communicate with let's say anythernet device。So。

 that is the power of the interneting protocol the IP right which basically says that there could be one device which is on wfi。

 another one which is on ethernet but as long as both of them can encapsulate information into IP packets。

 they can communicate between each other and there can be just one device somewhere in the middle that。

Has a wireless interface on one side and a wired interface on the other side and can basically switch packets between the two sides。

And that basically is what a Wifi router looks like so wfi by itself it stands for wireless fidelity I am not entirely sure what that means but you know it。

😊，It's wireless radio communication， that's all。It is technical the technical term for it is what is called I3 822。

11 standard of which there are many。Sub divisions right variance 11 AC is probably the one that is probably the most common at this point in time if you were to go pick up a router and you know you are looking for a good。

Fast router and not very expensive with that you would probably get something in the 11 AC class at this point。

But each of these variants has different kinds of you know properties about the range of。

the range that it can cover and also the speed that it can achieve。

It works in a combination of the 2。4 gigahHtz and 5 gigahHtz RF or radio frequency bands。

 which are in turn divided into a number of channels。And there are many interesting properties。

 including the fact that these bands undergo attenuation， they cannot safely pass through walls。

or rather they can， but the signal strength on the other side of the wall will be much lower than what it was on the source side unlike light which simply cannot pass through a wall。

This。Frequencies can， but with severe attenation， they also get attenated by greenery。

 So the interesting thing is that if you actually have trees in your。

Path when you are trying to use this outdoors， you might find that it doesn't work as well as you would like。

Var one very important aspect of all of these things is。

Keep in mind that with any wireless communication， you are actually just radiating information and you don't have any way of knowing who or what is going to be listening in on that information。

So unless you take steps to encrypt。Or have some kind of security which basically sort of you know scrambles the information that you are sending with some key that's known only to you and to the recipient。

You are basically sort of broadcasting information for everyone to listen to。

So there are many different forms of security that are baked into the wfi standards and some things like WEP for example。

 are outdated at this point there you know deprecated saying that they are simply not secure enough for normal use and you shouldn't be using them。

 it is always good to be aware of those you know what the current sort of standards are。

It's a trade off between how complex it is to implement the security protocol versus how much security it gives you。

So WPA enterprise， for example， is。probablyb a much higher degree of security than even just WPA2。

 but on the other hand requires a lot more infrastructure in terms of the servers and so on to support it。

Wifi is typically used in many contexts， residential， commercial。

 and primary kinds of applications would be computers， smartphones and similar kinds of devices。

The range over which it works would be either inside a room or maybe at best inside a small building。

 it's not really meant for outdoor applications at all。Now。

 another example of wireless communication is Bluetooth。

 which once again you are most likely heard of in the context of something like maybe a Bluetooth headset。

 right？And that is one of the you know more common areas where it is actually used it was designed in fact for the pan。

 the personal area network so even though it has a technically has a range of up to 100 meters it is。

Best suited for really short range in the immediate neighborhood of what a single person is doing。

 and what that means is there are also variants called Bluetooth low energy that are designed explicitly for minimizing the power consumption and are very efficient you know because。

Keep in mind that unlike an electrical signal on a wire where you yes you have to change the voltage levels on a wire in the case of RF you actually have to radiate and that radiated power is sort of spreading out in all directions；

 only a very small part of it is reaching your destination。So。

 the amount of power that you are radiating versus the amount that is actually required for pickup at the other end can be orders of magnitude different。

 which in turn means that potentially your wireless communication can be power hungry and can be problematic for battery power devices。

啊。Now Bluetooth has its own forms of security it is primarily meant for the personal area so the most common form of security that you are likely to come across is the pairing right there will be a number that it shows on a screen and some other number and you have to sort of verify that they are the same。

And it's a trade off once again between convenience in terms of how you establish the security versus how strong of a security guarantee that you can provide。

The applications， as I said， the most common ones today are probably earphones and headsets and of course Bluetooth speakers。

 but also wear， watches， rings， various kinds of things that you know are doing medical monitoring and so on。

Yeah。ZigB is a standard which is not as popular or common as Bluetooth and Wifi。

 it is based on the IP standard822。15。4， it uses some kind of a mesh to aology where it can connect a large number of devices and has the potential for actually achieving low latency communication between those devices。

It' is primarily designed for low power and the main target application areas for Zig B are around the domain of home automation that is the one where it actually had the most success。

And also for certain things such as medical device data collection now。On a practical basis。

 if you are asked to design a new system， it would be a question of why do you want to use something like Zigb as opposed to something like you know wfi or Bluetooth。

 which wfi has significantly higher data rates。Bluueetooth has other kinds of advantages in terms of low power and so on。

 so is there really a need for another protocol that there are specific use cases where ZigB really shines and it's up to you to sort of you know figure out whether it makes sense for your application and see where it might fit。

Laura is。A slightly different thing。 I mean it's not trying to solve the same problem as let's say Wifi or Bluetooth。

 It is explicitly trying to target long range wireless communication right and by long range。

 we mean。Possibly even tens of kilometers right you can in relatively less populated or more importantly areas of less construction of buildings。

 you could probably even go for something like 15 to 20 kilometers or in urban areas with relatively more buildings it could still manage something like maybe 2 kilometers or even a bit more than that。

Its designed with the idea of being extremely low power in mind and it's ideal for battery operated devices。

 it uses some kind of a star of Star network which basically means you know you have in devices that are all communicating with one hub out here。

 which in turn sends its information somewhere else and you can see that there is you know a high levelvel star which in turn has smaller stars around it right。

呃。The point is that you know， you are sort of aggregating data at each of these points and then sending them to higher levels too。

Till you get to your final collection stage， now， this is just one of the possible network toppologies。

So what kind of applications can you think about you are looking at long distance。

 but the combination of long distance and low power typically means that your data rates are。

Not going to be anywhere close to what you would expect with， let's say Wifi。

Right so there could be agricultural applications， smart cities。

 basically sensors that are not generating huge volumes of data， but need to be sort of。

 you know operating。In remote places for long periods of time。

So Lora is one of those things which has its own sort of niche within which it fits and it makes perfect sense in those kind of applications。

And of course， there is also the GSM， the global system for mobile communication。

Which has basically evolved and today we are probably looking at what you know most likely you will be looking at 5 g。

 the fifth generation of GSM。It was designed， of course primarily for general human mobile communication。

 but was then also adapted for Io kind of applications。And in particular。

 the latest iteration 5G has something called the narrow band Io narrow band internet of things which is。

呃。Particular variant of the protocol that is well suited for communication with IoT devices。

There are a couple of nice aspects one is the fact that security is taken care of by a different means you don't have to sort of share a key between things there is a central notion of a Sim a subscriber identifier module which。

Basically is able to verify your identity to a central provider。

And it can cover wide ranges you can do possibly even kilometers。

 but it requires that infrastructure support， you can only sort of communicate when there is a tower within a reasonable range of where you are so you are unlikely to get like you know any kind of a signal maybe 5 kilometers or 10 kilometers away from a tower but if you do have the presence of towers you can just make use of that existing infrastructure and not have to put in any sort of hubs or repeaters of your own in order to get communication so if you want to deploy one sort of sensor or IoT device which is quite remote from everything else that you have but is within range of some cellular tower this would be a perfect way of solving that problem。



![](img/e663c2d17c49b6e4b44a2ea185560b79_3.png)

So to summarize， like let's quickly look at， you know。

 a few of the differences between wired and wireless protocols。

Wird protocols really shine when it comes to reliability you are basically talking about you know wires where you can physically inspect them and be sure that as long as the wire is in place and is not damaged you are going to get good communication they can also go to really high speeds security is sort of implicit because unless somebody has physical access to the wire they can't really tap what you are communication。

And。Although there is some notion of crosstalk in virus。

 you don't really have much of a notion of interference。On the other hand。

 they typically tend to cost more to actually lay wires right they are also relatively inflexible meaning that once you have mapped out and you know decided where your wires go。

Let's say you are suddenly asked to scale and you know。

 add more machines that becomes not so easy to do。It can also lead to clutter。

 which is just you know managing different wires all over the place and you also need power in order to run all the switches and routers that are present all over the system。

Wireless on the other hand， the biggest sort of plus point is just the convenience right and also the ease of setup nowadays at least you know its fairly easy to even connect to a new wireless network and so on。

They are scalable because you can sort of add repeaters or extenders in order to increase the range and its probably easier at least at an initial level to scale out to add more devices than with a wired network。

Very little clutter you don't actually have physical wires that you need to deal with and there are low power modes that can be used for even in battery operated devices。

Now on the flip side of that。Wireless is fundamentally a shared medium。

 meaning that everyone is broadcasting into the same space and unless you take specific care to you know channel。

 create channels and make sure that people don't interfere with each other too much。

 it can cause so much interference that communication starts to become really bad。

Security is a problem because it's a shared medium unless you explicitly take some steps to encrypt。

you simply are opening up your communication for everyone to observe。

Speed in order to get high speeds， you need to have like a large bandwidth which in turn opens you up to other problems of interference and so on。

 which are much less of a problem in the case of wired networks。

Reliability is also an issue something as simple as you know rain can mean that a wireless link that goes outdoor gets disrupted because water absorbs 2。

4 gigahHtz radiation right and therefore you sort of have a poor quality of connection。

And even though you know， the low power modes mean that you can run on battery。

 it now introduces a new dependency， you need that battery and it in turn。

The life of the battery becomes one of the concerns that you have to take into account while designing your system。

