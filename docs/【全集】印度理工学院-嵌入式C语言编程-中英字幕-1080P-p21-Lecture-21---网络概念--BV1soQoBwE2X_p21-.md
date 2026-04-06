# 【全集】印度理工学院-嵌入式C语言编程-中英字幕-1080P-p21-Lecture-21---网络概念--BV1soQoBwE2X_p21-

![](img/07ce77311fc81e6f3c17ec81231c0f48_0.png)

![](img/07ce77311fc81e6f3c17ec81231c0f48_1.png)

So far we have been looking at various kinds of communication systems in the context of embedded platforms。

 but there is a point at which certain ideas of networking need to come in and you need to be aware of certain basic concepts from networking in order to understand how communications can be scaled beyond the basic communication protocols that we have looked at so far。

Now the first question that we would ask is why do we even need to bother right and the bottom line is that as you start increasing the number of devices between which you want to communicate and you want to share data between a large number of such devices。

 you run into problems of scaling。The sheer numbers start to become a problem and the distances over which you want to communicate start to become a problem。

And it turns out that the simple protocols we have where we sort of assume the existence of wires that are directly connecting between different peripherals。

 the fact we assume that they are you know compatible voltages。

 we assume that it is possible to actually share a common ground between the different devices。

 all of those start to break or become more problematic， the larger your system becomes。

And it turns out that if you cannot sort of guarantee such a thing that you are having common ground that you can you know have this kind of toggling of the voltages and so on。

 then you really need to rethink the entire approach by which you transfer data between devices。

So a couple of definitions， the first is what do we mean by a network in the first place？

Or here we just mean a collection of interconnected devices that can communicate so they are connected together。

 how are they connected through some physical means。

And that connection is for the purpose of communication。

And a protocol is the set of rules that governs the format and transmission of data between these connected devices so with this sort of background in mind we are going to take a little bit of a journey into some concepts of networking mode here。

One thing I want to emphasize。The computer networks is typically the subject of a one semester course。

What I am trying to do over here is to sort of talk about it in。

10 to 20 minutes right or less than that right so obviously I'm not going to do it any kind of justice in terms of detail。

What I do want to try and pick out is。At least introduce some of the terminology that will allow you to understand when there is a discussion of certain kinds of networking concepts。

 but this is by no means a substitute for actually going deeper into the area of computer networks and trying to learn more about it the amount of networking。

Information that you get from this video or these lectures is not going to be enough to actually implement a computer network at best it will help you to understand the different components and what they are doing over there。

 but how they work， how they should be designed， how they should be used is well beyond the scope of what can be covered here。

So with that in mind， please again understand that the terms I' am bringing in over here are primarily for the purpose of a broad understanding。

So some of the terms things that you need to know， right， which are common words。

 theres a land and the land stands for a local area network。

It' is typically a small area either inside a house or maybe inside a building potentially you know inside a college campus which is no longer really a small area right it could be like a few square kilometers for example but。

That's still a small enough area that you could have you know compatible wiring and every other thing that is there across that entire range of buildings that are there inside a campus。

 so we still tend to call that a land。A van on the other hand is a wide area network。

 so it's a one a WAN as opposed to a van which is a vaguery and doesn't really have a place in computer networks as such。

So a wide area network is at the scale of a city or a state or a country or。

The entire world or possibly even including， you know， satellites and so on。

 right going out of the world。But normally what we mean is typically something which is on a significantly larger scale than a land。

 so anything the moment you hit something like a city scale you are already calling it a1。In general。

 what we mean is it's something that is no longer guaranteed to have the same consistent style or type of devices across the entire network。

 and you may have to have more sophisticated inter networking communication protocols to deal with those aspects。

And then there is something called the pan， the personal area network。

 which is typically of a very limited range right and is usually in fact。

 this is a relatively new terminology but is used to indicate the。

Set of devices that are connected involving a single person。

And it turns out that in today's day and age， there are quite a few because you might， for example。

 have a laptop， you might have a tablet， you might have a phone， a smartwatch。

There are rings that are coming in which are also connected right so just around the body of a single person you can end up suddenly with sufficient number of electronic items。

 all of which need to talk to each other that you suddenly have a personal network。Now。

The given all of these large scale networks， there are a few things that we need to understand in terms of the topology and the term topology of course is a mathematical term which refers to the overall connectivity of things。

But over here what we are primarily interested in is the form of connectivity or the shape of connectivity if you want to call it that right so I'm going to look at a couple of examples right and the first and foremost is actually just the general idea that if I have in different devices right。

And they all want to communicate with each other what is the simplest way to do this well possibly just create point to point links。

take wires， maybe a2 wire connection， it could be SPI， it could be I2C。

 it could be U something of that sort and just connect every pair of such devices。

which means that as long as I have let's say four SPI links going out of this or maybe before you are Txr Xs going out of this one。

 I could actually connect to four different devices out here。

 similarly this one could connect to four different devices right and the bottom line is I am able to initiate a communication directly from any device to any other device over here。

I have a dedicated link， a set of wires that can be used to communicate。No。

This is what this is a form of whats called a mesh network right this is not the only type of mesh network tube this is a fully connected mesh network that can be mesh networks that are not fully connected but still provide a large degree of connectivity。

Now， the biggest problem。Which is obvious right here is that if I have n nodes in such a system。

I need on the order of n squared。Connections or links and as you can imagine as n increases。

 this scales very poorly。U to five or so you know you are fine but let's say that you have gone to 10 devices you are already talking about 100 links if you're talking about 100 devices it's like 10000 links that you need to have on the order of that right so it's not physically possible to actually have that many links and ensure that they are working correctly and you know that they are wired properly they all don't have any issues with signal integrity and so on right so。

Meeasures don't scale as well as we would like for large scale networks。

The another alternative could be whats called a star network right where we say that you know the number of connections now is just proportional to the number of devices that are there on the network but。

There is one magic device out here which is very heavily connected。

 it basically is connected to pretty much everyone else。😊。

And this would usually be either the central hub or a router or a switch there are multiple names that could be given depending on how you are building it。

And what happens is if I want to communicate， let's say between this device and this device。

 I cant do it directly， I have to send messages through the hub。

To get there which may be acceptable the problem of course is it gives you more latency the time taken for a message to get through through this intermediate hop is obviously more than if a hire direct connection between the two。

On the other hand it scales much better right the number of links that I have is now actually proportional to the number of devices that I have。

 but I do have this problem of this being a bottleneck and also being a single point of failure if for whatever reason the central hub fails the entire network is gone。

A generalralization of this idea is whats called a shared bus right where we have some kind of a shared medium of communication which could be a wire。

 a set of wires， it could be something like what's there in Iqua C right just an SDA and aL line with pull up resistors and a lot of devices hanging off of that and in fact that is exactly what a shared bus protocol looks like。

Acept that over here。We take the take it to a slightly higher level of sophistication right we actually can we are not just looking at pull up resistor in order to indicate whether the bus is active or not that doesnt scale beyond you know a small range as what is used I2C。

We are looking at things which can go to sort of hundreds of meters if not more。

 and at that point each of these devices could in turn be a computer and know the kind of speeds that you are looking at could be something significantly higher you actually want to communicate at hundreds or thousands of megabits per second。

Now this scales the best because after all you can have you know stretch this out and have multiple devices connected here。

 you also have interesting properties such as you know even if this wire gets cut somewhere the bus gets cut somewhere there are you know local connections that still exist。

So you。arere able to sort of avoid these problems of single point of failure and so on。

 and there are ways by which this can then be sort of you know sort of stretched out and scaled in a more systematic manner。

So， these are some of the well known topologies that exist for networks there are others what is important is that you understand what we mean when we talk about the term topology in the context of a network。

Now， what are some of the concerns that come up when you're you know talking about the idea of large scale networks？

One of the most important is whats called the scalability， how well can I increase the number。

 how easily can I increase the number of devices that is present on this network？

And a related issue is the latency， it shouldn't be that as the number of devices increases the time required for transferring data from one to another just sort of goes up dramatically it should still be possible to have fairly quick communication between devices。

And a couple of other things that come up are you know， for example。

 something called resilience right， to something like a single component failure as I already mentioned in the start topology that single the hub component if it fails。

 the entire network fails。or link failure right if there is one particular link in a start aology that fails that's actually not too bad because all that it means is that particular device is not able to communicate。

In a mesh network interestingly enough even if a single link fails I can actually still get data to that particular device because there are other ways by which I can pass the information through so there are different properties of each of these topologies that give different kinds of resilience to different kinds of faults。

And then you also have the notion of efficiency of the。Medium of use or usage of the medium。

 right the medium is the actual underlying physical medium that is used for the transfer of data。

And we would like to use it efficiently， meaning that I don't want to be wasting the resource while it is there。

 I want to if it's there if I've already put down a wire。

Can I sort of keep it continuously active and if I do want to use it。

 is there something that's you know preventing me from using it all the time？

So such concerns are also part of the process of designing a network protocol。Now。

 there are a few things that come up in the context of how we actually transmit data。

 one is the medium itself。And at a very high level， you can classify this into two types。

 wired medium and wireless medium。So far everything we have looked at is a wired medium right so the U SI I2 C1 wire。

 all of those are wired media。But there are wireless media that you are no doubt familiar with at the very least you would have heard the terms wfi and Bluetooth right and of course 4G or 5G or whichever is the communication that is there on your phone。

Now， by or less we will get to later， but clearly there is a very significant difference in qualitatively between these two。

Now there are modes of transmission which we have already discussed at one point。

 the simplex transmission basically means it is only in one direction， theres a master。

 there is a slave， the master can talk to the slave and that's it。

 you know there is no return data coming back。Now that's very rare that's only when you just want to send commands and so on。

 you could also have half duplex， for example， like an I2c where at any given point in time only one of the devices is capable of you know pulling that SDA line。

 which means that it can only go the either。The data is going from master to slave or from slave back to master and not both at the same time。

Or you could have full duplex which can potentially transfer data in both directions at the same time and thats obviously the best use but typically requires extra overhead so even in something like a U you need separate Txr Xs for having data going in both directions at the same time。

Now， one other aspect which sort of， you know， is a key concept in the area of networks is the idea of what kind of connection is being made。

 right？And there are basically two types over here。

 there's something called the circuit switched connection。Which if you think about it。

 it's like when you make a telephone call to somebody。Strictly speaking。

 your underlying model of the system is that you have a dedicated connection to that person。

There is a circuit switch which directly says that anytime I speak。

My voice is going directly to that person， but that's actually only an illusion it's not。That。

 you know， every bit that you create over here is directly going through to them。

But on the other hand， with something like a U where there is a physical wire between two points。

 you actually have a circuit switch connection。😊，Or rather it's not even a switch connection。

 it is a established or dedicated circuit。😊，The switched connection comes from the fact that it may be possible to take a certain set of wires and change them may be connected from one device to another。

But as long as I have a permanent way by which， you know。

 the set of wireers is physically sort of switched between two different points。

 I can call it a circuit switched connection。It's basically a dedicated link。

The alternative is what we call a packet switched connection and the idea behind packet switching is one of the core concepts that allowed networks to develop the way they have up to today。

 which is that you break the data that you want。Rather than trying to send it all across a dedicated link。

 you somehow break it up into small packets and then send them out and hopefully they receive they are received and you know can be reconstructed at the other end。

Right there are a few different。h term termsms that again， you know。

 come in over here that you need to be that you may encounter。

 you don't need to know each and every one of these things。

You have many different types of devices that are part of a network。

 there are things called terminal equipment which is typically endrs。It could be a computer。

 it could be a phone， it could be a watch right there are access points which would typically be a wfi router or something else that allows you to connect to the network right and which in turn is also connected onto the network。

There are switches that in a lot of cases you may not even get to see unlike a wfi router which is a form of switch right there are other network level switches that you probably don't even get to see on a regular basis that actually take care of collecting data from multiple sources and then forwarding them to an upstream that actually handles switching them in the correct way。

And then the routers。A Wiifi router is a very sort of simple example of a router。

These provide advanced connectivity and allow you to sort of link large different networks together。

So all of this is sort of just you know in terms of terminology。😊。

There are other things that you will。Probably come across when you read about networks。In particular。

 there is something called the OSI， the open systemss Interconnect。

 which has defined what's called the OSI 7 layer model of networking。牛。In a lot of cases， yes。

 there is a place where you know the OSI 7 layer model has some utility in terms of you know understanding how a network works。

 but for a lot of practical scenarios you can get by without needing to go into the seven layer model at all。

 right？some of the terms that you will encounter and that you may sort of need to have at least a high level understanding of。

 what does it mean by physical layer？What is this thing called the Mac layer and what is the network layer。

 but beyond that you really don't need to worry too much about the different layers of the protocol。

Okay。So。As I said， packet switching is one of the core ideas that made networking。You know。

 feasible and useful， right？And the idea behind packet switching is just this， let's say that I have。

To transfer some amount of data between two devices， A and B。

One possibility is that I have a dedicated connection between them and that connection has to handle all the data that is being transferred right。

If I have a physical link， that is if I have a pair of wires。

 let's say that connects between these two。That physical link is occupied for the entire duration of the transmission。

 it has to be available if something goes wrong and the link breaks that it I have lost the connection between these two。

Right？Now， another way of doing this is to take the same amount of data and to say I'm going to break it up into a number of different packets。

 I'll call them p1 p2 p3，4。And maybe I don't even have a direct physical wire between A and B。

But a knows how to talk to C and a knows how to talk to D and what it does is it just takes these packets and send some of them to C。

 some of them to D。But with the information in each packet saying my final destination is B。

So by doing this， what ends up happening is C gets this packet p1。

It sees that the final destination is B， it knows how to talk to B， it sends it across。It gets p3。

 it also sends p3 across。P2 goes to D， which again forwards it to be p4 goes to d and again that also forwards it to be。

Now B could get these packets pretty much in any order right it might get first p1， then p2， then p3。

 then p4 in which case great， you got it in exactly the order that you wanted。

Or it might be that these links were very fast and it got P1 and P3 first。

And after some time it got P2 and p4， but as long as I have some information about you know。

 what is the order in which to reconstruct them， I can put it back into the correct order。

Worst case scenario， I might even find that， you know， while sending p1 p3 maybe p1 got。

Corrupted some bit went wrong， so I had to resend P1 again after that， which means that finally at B。

 I ended up getting in the order p3 and then P1。But even that doesn't matter because I know how to reconstruct it right so this three assembly of packets at the destination means that I have now suddenly taken this large amount of data broken it up into small manageable chunks。

And I have got a tremendous amount of resilience in my system because I can basically send it across multiple different links。

 even if one of them fails， it doesn't matter my packets will still find their way through to the final destination。

I can use multiple paths I am resilient to link failures。

The important thing is I need some kind of an addressing mechanism。

Unlike in a Ut where I know that when I toggle the Tx pin， it is going to this particular target。Now。

 each packet， P1， p3， p2 p4 needs to carry along with it the information that it is meant to go to B。

So B need some kind of an address or a name or some way of identifying it。

Wwhich allows the overall network， things like C and D and so on to say okay。

 you know a packet has come to me but it is not meant for me， the destination is somewhere else。

 but I know how to send it in that direction， let me forward it。That is the process of routing。

which basically says that each of these intermediate steps。

 c and D and so on can look at the address and say okay I received this packet but it wasn't meant for me but I know how to send it on its way；

 let me send it forward to the next path even if I don't know how to make it reach B directly I know how to send it to someone else who can eventually get it to B。

And that is a tremendously interesting concept， which allows。

Very large and very reliable and resilient networks to be built。Okay。Now。

 a very basic example of this is something called ethernet which is actually almost at the physical layer right it provides some kind of physical layer description in terms of how the connectivity is to be handled。

 but ethernet actually，😊，Sort of plays its main part in something called the Mac clear。

 the medium access control， right the primary sort of。

role that it plays in terms of how are these different devices supposed to access this shared medium？

Right。Now， what happens in the case of Ethernet is that each and every device that you have over here is given an address which is a 48 bit value。

Okay。And in principle， at least， this ethernet address is supposed to be globally unique。

 meaning that there are no two devices in the world that have the same ethernet address。

Now that is in principle and the reason I say that is because although the original idea behind Ethernet was that literally at the time of manufacture。

People the manufacturer would put in an ethernet ID and nobody would ever be able to change that in practice nowadays it' is actually possible to change the ethernet ID because it is usually stored in some kind of flash memory that can be updated if necessary right now how does ethernet there are 48 bits which roughly translates into around 10 to the power of 14 addresses or so。

Wwhich is quite a lot， but at the same time given the rate at which you know devices are being added onto the internet of things。

It still means that you might run out of addresses at some point， right？

Unlike so at least at this point in time we are still fairly safe it is possible at least theoretically to assign a different ethernet address to every single device that has been created。

Now， what that means is when I create such a network like this and I create all of these devices that are connecting to that network。

I need to have some way by which I can find the address of my destination。

I can't sort of store the address of every possible destination， there are too many of them。

Lets say that I am in a building and I know that there are 100 other computers in the building。

 it may be possible to actually store the ethernet address of every one of those and that's pretty much how the original ethernets worked。

诶。But there are alternatives， which is that if D1 doesn't know exactly the address of D2。

 it only knows some other way by which you know to get to it it has a name or something associated with it。

 it can broadcast a message onto the bus which everyone else D2 D3 and others will read。

But only D2 is going to respond to it by saying hey。

 I think that's meant for me because you seem to have my name somewhere over there now the process by which this happens that D1 finds out D2's address and so on is slightly more complicated there are things called the address resolution protocol and so on which handle that again we will not get into those details you don't need to know how that works。

What is important is at this point to understand that you know the ethernet Mac address is supposed to be a globally unique identifier。

And。At least in principle， you can use that directly to send something from one place to another。系い。

So Ethernet by its very nature is well suited for land size communication networks。

 meaning that within a building perfect， even on campus because you know it can go up to hundreds of around 100 meters or so in length is designed for that kind of distance from an electrical view。

 electrical point of view， what I mean is the voltages and the type of wiring are designed such that they will actually go reliably over those distances。

And you can actually hit tremendously high speeds now ethernet is defined up even you know more than 100 gigab per second ethernet exists now in practice you probably have one gigab per second and this is common right one gigab per second ethernet inside a building is fairly common at this point in time。

诶。And at those speeds， you can probably go to several tens of meters at least。

 so definitely connect between rooms in a building at those speeds。

Now Ethernet is fine as long as you are inside a building or maybe even inside one campus。

 maybe a college campus or a community with many houses in it and so on right but there could be other kinds of networks maybe there is yet another campus where the connections between these are not through Ethernet maybe for all you know this is a full network consisting of SPI communication protocols right we don't know we don't care。

The point is I would like to have some way by which I can communicate between all such different blocks and thats where the。

Concept of internet networking comes into play。What inter networking says is I need some way by which an ethernet over here and an ethernet over here and some other network over here can all communicate with each other。

It is literally， I mean， you know， it may need to sort of communicate between ethernet and non ethernet protocols because。

Ethernet is just one of the。Mechanisms I can use in order to communicate between devices right but what I'm saying is I would like to be able to communicate。

Across such networks， and I would also like to go to longer distances。

It is literally something called an inter network communication protocol， which。

We know as the internet right so what we usually call the internet actually refers to this inter networking protocol。

 which allows us to communicate between different kinds of networks right。It uses。

An addressing mechanism。Very superficially similar to what Ethernet uses。

 but you know similar kind of concepts you still have the idea of an address you need to have you need to identify the address and based on the address the routing or forwarding will be done。

But the actual underlying mechanisms are different。

And the best part about it is that from the beginning it was designed to adapt to different kinds of end networks。

 so it really doesn't care what kind of networking you use between the different devices over here as long as finally either they or at least one of them。

Whi basically act as your end router is capable of talking the internet protocol。

And translating between the data that comes in here and what is happening here and the data from here and what needs to go out over here。

Okay。So the term IP is something that again you will you know commonly come across。

 it stands for the internet protocol and is used in order to connect different networks together。

And IP address basically refers to。That number or some set of bits that is used in order to identify end devices。

 right？The most common version of it that we use even today is what is called IPV4。

 the fourth version of the IP protocol， the internet protocol。IPV6 is。Very common again these days。

 especially， you know， some of the mobile communication platforms have。

Ped a very important role in popularizing them end campus networks and on the home Wifi routers we still tend to talk about the IPV4 addresses。

 but for the most part IPV6 has a number of superior characteristics。

 it is a bit harder to sort of understand and implement which is why it has not sort of become mainstream completely。

 although just the fact that you know it is deployed on such a large scale means that it is by no means a sort of niche application。

Like I said， I am not getting into the details of how either IPV 4 or IPV6 work the only point that I want to make over here is。

Especially when you use something like a Wifi router。

 you would have come across addresses that look like this， right 192。168 and so on。

And the reason why these exist is that the IPV4 addresses。Are only 32 bits。

 they are not 48 bits like Ethernet， they are only 32 bits。

Wwhich translates into around 10 to the power of  nine addresses now there are already you know more than 10 to the power of  nine human beings in the world right and there are almost certainly more than 10 to the power of  nine electronic devices that need to communicate right what that means is the idea that I can now assign a unique address to each device is no longer possible with IPV4。

And therefore， what ends up happening is that pretty much every home Wifi router。

 what it does is it hides the。Devices behind it。And it has just one address that is visible to the outside world。

And it translates the addresses of all the others in such a way that the outside world doesn't really know that it' is talking to five different devices inside it just thinks there is one router out here。

Now this net or network address translation happens at multiple levels。

It is not the most scalable or you know friendly way of creating a network。

 but it works and therefore it is still very popular。诶。

Now all that is more from the point of view that you know these are just something that you might come across when actually dealing with numbers the important point is when you see an IP address like this this is what is called the dotted quad notation it's basically 48 bit numbers that are being specified out here right so the important thing you need to understand is。

Each of these numbers is a number between 0 to 255 you cannot have a number over here which is more than 255 that's meaningless it's supposed to be an 8 bit number it's also just an unsigned 8 bit number so it's a number between 0 to 255 and there are four such numbers which basically adds up to a total of 32 bits。

That is just a notation that makes it easy for human beings to understand a 32 bit number that' is the important point to keep in mind over here。

Now， IP by itself， you know， like I said， it already has a notion of addressing。

How it works is that there are a whole lot of complex routing protocols that are able to pick up those addresses and translate them into information that is used in order to actually route packets。

Again， well out of the scope of what we can cover in this course。

A few more bits of terminology right a large part of this entire section is just boiling down to you know a bunch of terms that you need to at least be aware of。

 you need not sort of learn them by heart but knowing what they refer to will help you to understand。

Many other things in context。DHCp stands for something called a dynamic host configuration protocol where this comes into place。

 let's say you have a new device that is connecting to a network。

 There is some system or mechanism or there that allows。

The a server somewhere on that network to automatically configure this new device with an address and tell it something about what the network looks like。

IP is the term used for the internet protocol and this is basically going to describe the underlying structure of the packets and the addressing that is used for your communication。

TCP stands for something called transmission control protocol；

 its a reliable end to end mode of transmission。Possibly with high latency， right？

And UDP stands for the user Data G protocol， right which is lightweight。

 meaning that you just transfer data without any guarantees of actually getting through to the other end。

Now， why do you need to know these two terms because in the context of Io or？

Internet of Things with applications。You will find that， you know。

 people talk about UDP being better than Tcp simply because of the fact that it has less overhead。

But。TCP being more reliable than UDP because it guarantees the delivery of packets at the other end。

Beyond that， how do they actually work at this point we are not going to get into it just the sort of high level takeaway is the fact that this is reliable transmission。

 this is lightweight and probably faster。So to summarize， you know。

 networks are basically by themselves a very vast area of applied research。

There are a few concepts that an embedded designer should be aware of。

 the most important being the fact that there is a notion of packet switching right and that that uses the concept of addressing in order to actually communicate packets。

There is a physical layer which is the actual underlying electrical circuitry which transfers data versus the network layer which handles things like the abstractions。

 the addresses， the switching， routing and various other things that actually get packets from one place to another。

There are a bunch of different physical layer or。Medium access layer protocols such as ethernet。

 Wifi， Bluetooth， again， terms that you would have heard of。Versus IP。

 which is used for the internet internet networking that is connecting different protocols together。

系。And finally， there is also， you know， the TCP and UDP。

A terms that as an embedded designer you may come across。

 the main takeaway is that these are the lowest level internet protocols on top of which many higher level protocols including HTTP。

 FTP and so on are built which allow you to actually transfer data in a systematic manner。



![](img/07ce77311fc81e6f3c17ec81231c0f48_3.png)

![](img/07ce77311fc81e6f3c17ec81231c0f48_4.png)