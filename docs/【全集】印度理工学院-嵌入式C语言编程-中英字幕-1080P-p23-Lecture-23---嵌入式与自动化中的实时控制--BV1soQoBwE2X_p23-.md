# 【全集】印度理工学院-嵌入式C语言编程-中英字幕-1080P-p23-Lecture-23---嵌入式与自动化中的实时控制--BV1soQoBwE2X_p23-

![](img/538f47bb71111eb492ef58a50bc80c7d_0.png)

![](img/538f47bb71111eb492ef58a50bc80c7d_1.png)

So we have looked at many different kinds of network。archrchitectures， network protocols and so on。

 right and the physical layer things like SI the wired a little bit about what wireless protocols look like。

There is also something called a field bus protocols。

 right a family of protocols that are sometimes referred to as field bus protocols。

And the idea behind this is we want to have a network system for real time distributed control right what does that mean real time basically means that there has to be some kind of guarantee in terms of the response that you get from the system。

Distributed means that you have many devices spread out over a large area， possibly。

And you want to be able to control， meaning that either receive data or transmit data to those things in a reliable and robust manner。

Now， the biggest problem you realize once you put these constraints is that none of the protocols we discussed so far。

 Ethernet Wifi and so on， the shared bus protocols。Guarantee any kind of determinism in the response。

At some level they are shared buses they do have the properties that you know there is a possibility that something goes you know two devices collide in terms of you know when they are trying to communicate with each other and as a result they need to sort of back off they cannot guarantee that a packet is delivered within a fixed amount of time right there are many。

Possible problems。That by design。Those particular protocols have not tried to provide such guarantees。

Right。然后。What you want to do with such a network system。

 you ultimately want to connect a bunch of sensors。

 actuators and controllers because that is what a embedded network system looks like or a networked embedded system looks like right？

Soう。What is it that you would like to have you want to have something which can basically provide you with reduced wiring complexity increased data rates and at the same time you also want to have minimal inulation costs。

While not having the problems associated with something like ethernet and Wifi。

 which is primarily related to this fact that they do not guarantee a deterministic response。Okay。

 so the idea of a field bus is that it is something which actually gets deployed in a field。😊。

Field not necessarily in a farm the field basically means the actual field of activity right so it could be a factory floor it could be an automobile the insides of an automobile it could be some kind of large scale it could actually be a smart agriculture solution right but typically it is more of a sort of restricted domain where you have some amount of control over your system and you want reliable deterministic communication。

So the key characteristics that we want from such systems are。Deterministic， right。

 it should be consistent and predictable。It should also be real time and once again， like I said。

 real time does not necessarily mean fast， it only means within whatever time constraint has been set for it。

And it has to be robust， it should not sort of be， you know prone to errors due to just electromagnetic interference or noise or2。

Link failures that can happen once in a while so the bottom line is this is sort of telling you that you know there are some issues maybe we might have to do a combination of looking at the physical layer which is should I use something like SPI or I toC in order to do the communication and then add on some extra you know features to it so that which allow addressing and scaling to larger number of systems because that was the thing that was missing from the simple serial protocols。

So we want a combination of the flexibility of internet networking or large scale networking protocols and the reliability of the simple serial protocols。

That is where the field bus come field buses come in right one example well just be taking a look at two examples out here one example is whats called can the controller area network right and it was originally introduced by Bosch electronics in the context of automotive systems but nowadays it is also commonly used in you know including things like factory floors and so on。

There is， of course， automobile Can， which is the controller area network inside cars。

This is typically a multimaster message oriented。Protocol right what it says is there there is the ability for multiple nodes each node can send and receive。

 but in general the protocol does not say that they can do this simultaneously right。

The sort of idea behind it at least at the medium access level is that you use something called CSMAC CDD。

 which is carrier sense multiple access which basically says your physical layer。

 how you are actually communicating on the physical layer has to use some kind of a mechanism whereby it checks whether somebody else is already trying to communicate。

If it notices somebody else is communicating， that's called a collision。

And if nobody else is communicating， you try communicating。

 but it's also possible that as and when you start somebody else also starts both people start talking at the same time or both pieces of electronics start toggling the wire at the same time。

In which case， both of them probably have to sort of back off right and say， okay， fine， you know。

 maybe。So， one example of a field bus protocol is the controller area network that was originally introduced by Bosch in the context of automotive。

 it is a multimaster message oriented protocol where you can have multiple nodes each one of which can send and receive although not simultaneously。

It basically uses the idea of carrier sense multiple access。

 what this means is that each of these devices sort of senses the medium of communication。

To check whether there is some kind of an electronic carrier wave you know which indicates that you know somebody else is already communicating if so。

 it detects this as a collision and does not proceed。If there is nobody else communicating。

 then this particular device can try to communicate。

There is also a notion of message priorities that can be used in order to sort of break deadlocks between different nodes that are trying to communicate。

Now all of this right which is similar to how ethernet works。

 however this one basically targets a speed of up to 1 megabit per second。

 not hundreds of megabits per second and over short distances up to 40 meters but it also has certain characteristics such as error detection and fault confinement if there is a fault identified in a particular area then that can be isolated without bringing the rest of the network down。

It is primarily used in the context of automotive such as engine functions， air conditioning。

 safety applications and so on， but has now also spread into the context of industrial control。

As you can imagine the main things we are looking for are especially in you know automotive the communications has to be reliable。

 you cannot afford to lose a packet or lose information right and it has to be real time you if something like you know。

Apply the brakes because you are you have sensed something like an impending collision that has to happen within literally milliseconds。

 you cannot sort of have some kind of arbitrary delay before responding to a message like that。

Another example is what is called the mod bus originally introduced by a company called Moicon in 1979。

 this is a master slave。Kind of set up where the master initiates transactions。

 it can have different physical layers Rs 485 Rs 232 and so on are common ones。

 it sort of builds on different kinds of underlying protocols right the interesting thing about it is at the end of the day it basically。

Provides you with an open vendor neutral specification。

And is commonly used in a lot of industrial environments。

 especially in the context of things like building management and automation。

 where you have different sensors and control systems for maybe the heating ventilation and air conditioning or security systems that are present inside buildings。

So to summarize field bus is sort of a class of protocols where the physical layer may not be directly specified。

 examples would be high speed can， fault tolerant can and so on。

But the important properties are that they are deterministic， reliable and robust。

And the primary area where they sort of find application is in embedded systems where particularly you are looking at some kind of control embedded control right you have a bunch of sensors based on the readings from which you need to control certain actuators or other settings。



![](img/538f47bb71111eb492ef58a50bc80c7d_3.png)

So fieldbu protocols are in that sense， somewhat distinct from the regular networking protocols。

And are specifically most commonly found only in the context of embedded applications。

