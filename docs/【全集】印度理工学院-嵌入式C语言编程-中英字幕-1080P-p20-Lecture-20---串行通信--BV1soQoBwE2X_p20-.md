# 【全集】印度理工学院-嵌入式C语言编程-中英字幕-1080P-p20-Lecture-20---串行通信--BV1soQoBwE2X_p20-

![](img/df44f9dcb0ce3266cef6c86352cd27a0_0.png)

![](img/df44f9dcb0ce3266cef6c86352cd27a0_1.png)

So once we have recognized the problems with parallel communication systems。

 it sort of the obvious answer is would serial communication protocols solve those problems？

And obviously they solve some of the problems of parallel communication systems and introduce other problems of their own。

 but overall the tendency over the years has been to sort of gravitate more towards the serial protocols and what we are going to do is look at a few instances of those。

Now， why are we even thinking about serial protocols in the first place because of the problems that we already mentioned right I mean serial protocols fundamentally mean fewer wires than parallel protocols。

 which means simpler connections and lower costs， it is probably easier to deploy serial protocols。

You also do not have as many cross stock or timing skill issues Now。

 possibly I should be careful with this word no over here because there is still a concept of。

Crossta that can happen between a communication wire and something that is completely unrelated to it and there can be issues with regard to timing maybe not exactly sw but synchronization for example is definitely a problem right I need to be able to recover the clock at the other end。

Having said that， once people started working on serial protocols。

 it turns out that humans are fairly good at finding solutions to problems。

And there are excellent synchronization and timing and clock recovery algorithms and techniques。

 circuit level techniques that have been developed over the years that make it possible to actually take these kind of serial communication protocols and operate them at really high speeds。

In general， what it means is because of their simplicity simplicity。

 fewer wires and overall know less complexity in the design。

 they are more scalable and flexible than parallel protocols now。

There are a few terms over here that are extremely common。

Probably the one that most of you have heard most often will be USB。But there are others such as SPI。

 Iqua C and so on， especially in the context of emirage systems。Now。

 USB is something that I' will only be mentioning in passing。

 I'm not going to get into the details of how it works。

 although it is a very important aspect of communications。

The other protocols will look a little bit more into some of the aspects of how they work just to sort of understand the constraints that you have to deal with when dealing with serial communication protocols。

Now， the first serial communication protocol is something that we have already looked at before it is the UART。

 the universal asynchronous receiver transmitter。And as we already saw the way that it works is its you can think of it as almost a single wire plus ground of course right so what happens over there is you have this single wire whose job is basically to stay high until such time as you are ready to start transmitting right so there is a start。

Pattern that has to come out over there and after that you can basically transfer bits any way you want for a certain duration after which you have maybe a pary bit but at least definitely one or more stop bits。

And we have already looked at this protocol， one of the main things that is required over here is that both the sender and the receiver。

Pre agree on the speed at which the communication is going to happen。

 So the important point over here is I don't have a separate clock signal。

And neither do I do clock recovery， so I am not trying to transmit this fast enough that you know somehow I can recover the clock at the other end by counting the number of transitions over time。

All I am saying is both sides have to sort of agree that this is the speed nominally at which I am working。

 and there will be some tolerance that is given。When I say 9，600 bits per second。

 maybe I can go plus minus some small percentage over there。

And both transmitter and receiver will still be able to talk to each other。

So as long as you fall within those tolerances， you can manage a serial communication without having a separate clock signal and without needing to recover the clock from the signal that's been transmitted。

So it's very simple to implement。You need a Tx and an Rx now if you only want to transmit in one direction all you need is a tx of one side connected to the Rx of the other side and of course you need ground so you could argue that this is almost a one wire protocol there is another actual protocol thats called one wire but this is technically as close as you can get to that of course if you want bidirectional communication then you need two wires Tx Rx and then the opposite side Tx to Rx。

It's asynchronous in the sense that there is no clock that is explicitly transferred over here。

And as we have already seen， the speed as well as the range are limited， right？

The best scenario is something like 100 kilobits per second or so there may be customized protocols where you may also be able to go to higher speeds using a similar kind of behavior。

 but it's not really designed for that。Now， one other thing which I had not talked about much while actually talking about the implementation of U art is that in practice this actually revolves around something called。

アレ。232 protocol， right which is the actual physical layer standard which tells you the kind of voltages and the properties of the wires that need to be used in order to perform the communication。

What R 232 does is it also specifies what kind of voltage levels are needed and very often you might need to use something called level converters。

Meaning that your microcontroller by itself may be working at let's say 1。2 or 1。8 volts。

 whereas the Rs232 standard requires you to operate at higher voltages。

The actual original r 232 is something like 12 volts or so。

 whereas nowadays there are variants of it that work at smaller voltages， but still not at the 1。21。

8 that we normally think of。But this is a very adaptable protocol people have got variants of it that work at different voltages。

 different speeds， they may not be completely compliant in terms of the voltages and so on。

 but they are still using the same basic idea to perform communication。

The biggest thing is it's ubiquitous it's basically found almost everywhere and it's the most common and the most likely to be found on a new device that you come across so knowing how the U works is very likely going to give you some utility in terms of getting a new system up and running。

Now that's all I'm going to say about the UR what we are going to do is look a little bit more into a few other protocols over here。

 one of them is called the serial peripheral interface or SPI。Now first things first。

 what is it right， it's a synchronous。Serial short distance communication protocol and its very common especially for interfacing with sensors its used for SD cards。

 the secure digital cards where you can for example store data and it's also used in the context of things like LCD displays in order to transfer the data to them now this should sort of tell you that you know it presumably is a higher speed protocol than something like Rs232 because the amount of data that an LCD display or an SD card needs。

Is going to be very difficult to sort of you know。Transfer a useful amount of data at the rate of kilowabits per second。

And sure enough， this can actually go to more it can go in the order of 10 to 100 megabits per second in a lot of cases。

Now it has a few features that make it useful， one of them is that it's full duplex duplex once again refers to the fact that you can communicate in both directions。

It has a master slave architecture with slave select lines。

 which well look at a little bit more detail in a moment。

And it uses this for serial transfer of data。So， let's try and understand a little bit of the structure in a bit more detail right what we have is typically something like this there is a master device and a slave device。

And these are the sort of signals that need to be transferred between the two one of them is called the mosi or master out slave in it is used in order to write data from the master to the slave。

There is also a signal called Meso， which is master in Slaveout。And this is used， for example。

 when I want to， let' us say， read data from a sensor。

I have to figure out some way by which I give it a command and then I can read data back using the misso line。

Now， for both of these， one of the things that is done is there is an explicit signal called the clock。

Whose job is to synchronize the data transfer so this is what we mean by saying that this is a synchronous protocol right it unlike the UART where we sort of both sides need to predeterm that this is the speed at which we are working and that we just sort of sample it at specific intervals。

In the case of SPI， the clock is explicitly transferred from the master。

 so the master is in charge of the clock。and it can in fact by sort of controlling the clock it can determine the rate at which the slave response the slave is supposed to use this clock internally for all its flip flops and various other things that are involved with the communication so here is the point I mean the slave might be something that is actually working at its own speed it might have its own clock signal and so on by which it does certain computations。

But when the communication part kicks in， it has to use this clock which is being sent to it by the master to actually transfer the data。

As long as that is satisfied， this clock can basically be driven up to fairly high speeds。

On the order of 100 megabits per second in order to transfer data。Now。

 the last signal over here is the SS orRCS， the slave select or the chip select。

Which is used in order to actually activate this sleeve。

And this signal is what makes it possible too。Connect with multiple different slave peripherals from a single master。

Now， as I said earlier， the whole point of the term master road here is that it initiates all communications and that's the key sort of。

Operal point that you need to remember over here。So the way that it works in general is you start off with。

By first pulling the SS signal low， meaning that by default over here， the SS signal is kept high。

This whether a signal is active high or active low is the property of the electronics with which it is built right and its。

To a large extent a question of convention， although there might be some electrical reasons also why you prefer active high overactive low in certain cases。

But as far as this is concerned， it is pretty much convention。

 all that it says is when the signal is high。😊，I consider that。

This slave is not active and it should not be trying to communicate。

 it should neither be reading data that it's seeing on Mosi and nor should it be responding with any data on miso。

On the other hand， any time that I pull this SS signal low。

That's effectively an enable signal for the circuitry that' is happening over here。

You can think of it as a wake up call for this device。

 which basically says from now onwards any transitions on SC should be seen as either sending your data or requesting data。

Okay， so， how does that work you basically pull the SS low to activate this this particular slave device or this chip。

And then you start pulsing the S clock， right？Now， what does that mean。

 it basically means that every time that there is a transition on the S clock signal。

 it there is some data transfer happening。It could be on the way it happens by default is every time that there is an S clock transfer to start with since the master is initiating the transfer。

The slave has to look at the Mosi signal。And it sort of reads what is coming in over there and usually that will be some set of translations corresponding to some number of bits。

whichch finally tell you a command or a request， some byte， some code that the slave receives。

 which tells it maybe it could be something like， okay， give me the current temperature。

At that point the slave goes into the mode where it is going to respond and what it does is it starts activating the meso signal again how should it do it it has to wait for the S clock to transition on each transition of the S clock it sends one data back one bit of data back。

So clearly， if I want to transmit 8 bits of data， I need eight transmissions on the or eight transitions on the S clock signal。

And if I had a command of 8 bits followed by data going back of 8 bits。

 it means a total of 16 bits to be transferred， which means basically 16 transitions on this S clock。

Now， what that also means is that the S clock signal I could think of it two ways。

 one is I turn it on and start toggling only when I actually want to communicate。

The other thing that I could do is I have S clock toggling anyway。

 but I activate the slave only when I actually want to transfer data。

So both of these can be used in order to determine when exactly that it has been transferred now as you can imagine。

4 signals。Yes， that is much more than the two signals that you needed for Rs 232 or for the U。

But on the other hand， it is giving you a lot of flexibility you can sort of control how you send the data and most importantly because of the fact that there is a clock over here。

 you can also go up to significantly higher speeds。Now。

 this same thing can also be done in order to communicate with multiple slave devices over here what I am assuming is that this device on the left is a single master and as you can see there are a few signals coming out of this there is an s clock signal that comes out over here and is shared to all the slave devices。

There is a mossi signal， which is also sort of just commonly connected to all of them。Right？

And sorry this should be measso。That is it's the master enslave out。

And what happens in the meso signal over here is that I'm actually taking multiple。😊。

Mios from each of the slave peripherals and I'm just connecting them to a single peripheral over here。

Now it is easy for me to draw that what does it mean to do such a thing electrically。

 it means that I am actually shorting three pins together right this is the these are all output pins coming from all of these。

And if I want to sh all of them together probably the one realistic way of doing it would be to say that these are probably working in something like an open rain connection format。

 what does open rain do it basically means that none of these are going to actually be pulling this signal down by default and there will be some kind of a pull up resistor over here which ensures that if none of them are driving the bus this just gets pulled up。

To one。On the other hand， if one of them is actually active。And only one of them is active。

 it can drive this wire， meaning that it can pull it down to ground or it can leave it high and that is the voltage that will actually be sensed over here。

Right。That means it requires coordination between the devices； there has to be some way by which。

The designer ensures that only one of these devices is going to try driving with meo signal at any given point in time。

Usually the simplest way to do that is you have the slave select signals which are you know separate for each one of them。

Only one of them gets activated so SPI gives you a fairly simple way of dealing with this as long as you turn off the slave select signals for all the slaves that should not be driving your misso signal only one of them has the capability to drive it you do not have a problem of contention or short circuits and this direct connection of multiple slaves to this master can be done fairly easily。

So。One problem with that approach of course， is the fact that you are taking some kind of a shared wire connecting it all over the place and you have to have slave select signals that are sent out to each and every one of the devices。

Now this is probably okay if you have maybe three or four such devices the moment you try connecting to hundreds of sensors。

 this can become a problem。Right now do you have a scenario with hundreds of sensors you could even for something as simple as home automation you might have temperature sensors in each room maybe more than one of them you could have light sensors。

 you could have humidity sensors and the moment you start adding all of those together you can get into the high tens if not possibly even hundreds in a building so it is possible to have scenarios with large numbers of peripheral devices and at that point SI starts showing signs of problems。

Another way by which this could be handled this， you basically have a single select signal that is sent out to all your devices。

And what you do is build something called a daisy chain。And in the daisy chain， what we do is。

The mosi signal from the master is sent out to the meo of the first slave。

That in turn sends its mosi signal out or yeah its mosi signal out， right？To another slave。

And that in turn， goes backward over here and so on， right？So。

 each device basically has some kind of way by which it can continue to send information out right and what happens is that the signal that is sent over here effectively gets just bypassed through into the next device。

 bypass through into the next device and so on until it comes back all the way to the master。Now。

 what that means is that your wiring is now slightly simpler。

 you basically have a chain of devices right and this is usually called a Daisy chain。But。

Now how do we actually communicate when the master sends out a signal over here which of these slaves is supposed to respond to it and there you need some kind of convention you need some way by which all the devices are each device sort of receives data but is going to consume the data。

Only when it knows that it is meant for this， one way of doing it would be that each device sort of has the convention that the first set of information sent from the master is meant for that device。

 it does not send it further down the chain。But once it has finished getting a command and has got all its configuration。

 it then starts sending the data further down the chain。

 it then does not consume any of the data it then just sort of flick a switch and sends data which is coming here back onto the next output。

Now。Obviously this works it reduces the number of wires。

 but does introduce complexity in terms of the master and the slaves sort of having to manage when they retain data。

 when they forward data and how overall the communication is done。So。

 there are a number of advantages to SI， the fact that there are no start and stop bits。

 no addressing as such that is required， as I said high data rates you can go to 10 to 100 mebits per second。

And because of the fact that you have the mosi and missopins。

 you can actually have simultaneous send and receive potentially。

Now there are obviously disadvantages， one is the fact that it is four wires。

 but more importantly when you actually start scaling。

 that is when you start connecting a large number of devices。

That select signal is required for each individual slave device there is no acknowledgement。

By which you know I can communicate back to the master that I received the command。

 I have to send back a complete， you know， I have to go into sort of a send mode and send back information all the way to the master。

There is also no simple error checking or parity check。

 unlike even something as simple as the UarRT right？And on top of all that。

 this entire protocol is sort of built around the idea that there is a single master on the bus。

So SPI has its place， the biggest reason for using it would be those high data rates。

 and as long as you have a limited number of such peripherals that only require you a few I mean select lines between them。

Now。I square C is yet another serial protocol right and it is called the interintegrated circuit。

 there are multiple different ways in which you might see it written one would be I square C another one is I2C or even just IIC because after all it stands for Inter integratedtegrated circuit。

Now this has a few properties that differentiate from SPI， it is multimaster capable。

And it can have multiple slaves。😊，It uses an explicit addressing mechanism in order to make sure that multiple slaves can be connected without requiring too many pins。

It is a two wire protocol， it does not have as many pins as you know the something like SPI and does not have the scalability problem of you know requiring more select lines。

The speeds are lower right the typical standard speed is 100 kilob per second which is of course significantly better than the UART right there are some slightly higher speeds defined which can go all the way up to about 5 megabits per second or so。

 but not really a very high speed protocol you are not really looking even at 100 mebits per second over here it is significantly lower than that。

So how does it work？From an electrical standpoint， you basically have two lines there is something called SDA。

 the serial data， and there is SCL which is the serial clock。

And of course there is ground right never forget the fact that there is always the ground signal you are electronics engineers right you are looking at electronics engineering over here and not just the programming aspect so you need to be aware of the fact that there is ground and not just that。

These signals also have pull up resistors。So， these pull up resistors are actually part of the standard。

 they do need to be there and in fact even the magnitude of the resistors is usually specified as part of the standard。

What that means in turn is the default state of these signals is high。Both SDA and SL。

When nothing is driving them by default， they are being pulled up to Vtd， right？

The positive supply voltage。This can act in what's called multimaster mode。

 which means that any of these devices could potentially initiate a transfer。诶。Now。

 typically that's not you't look at it as any one of these devices being a master。

You need to have you could have multiple masters that are connected over here。

 but then the slaves all have to have some way by which they can be addressed。

So something that a master may potentially also behave in the slave mode。

 but there has to be some clear way by which you can actually specify the slaves and that well get to in a moment which is the addressing。

Now the interesting thing is these SDA and SCL lines also allow you to do something called flow control because of the fact that everything around this all this data transfer is based on whether SDA is high when SCL is low or high and so on。

 I can actually do something like pulling SCL signal low and just holding it for a certain amount of time。

To basically prevent anyone else from using the bus。

And maybe you know buying more time for myself to perform some computation before I transfer more data。

 so things of that sort fall under what is called flow control it allows me to sort of control the amount of or the type of information flowing on this bus。

So how does it work？😮，Once again， masters always initiate the transfer and the way that this is done is I wait and check that the SL line is high。

If I am a master connected to this bus right as I said there can be multiple masters。

 the first thing I need to check is is the SL line currently high。And if it is。

 it means nobody else is using the bus and at that point in time what I can do is I can transition SDA loop。

And that basically acts as something called a start bit right so similar to the U except that I am explicitly also making use of the fact that there is this SEL out here right so I first transition SDA and then I start transitioning SCL。

Now， both are in my control at this point because no one else was driving the bus。So。

 what do I do I may basically pull SD low and after that I start the first low transition on SCL right and thereafter what I can do is I am basically going to treat SL like a clock signal。

With the key thing being that from this point onwards， every time that SL is low。

I can make the SDA line either high or low so that at the next point the SL becomes high。

 the slave device will actually pick up that value as either a 1 or a 0。

As long as I make these transitions while SEL is slow at the point where SEL is low。

 it means I'm actually transferring valid data。And what happens is similar to U art。

 this also has some kind of a frame structure。I have a start signal。

I have an address that is sent out now this address is typically 7 bits in some cases it can be 10 bits right but in the common thing where you have  seven bits for the address it means basically that you can have less than or equal to 128 different combinations of that。

And it turns out that the protocol actually allows you to have up to a total of 112 actual receivers。

If you go into 10 bit more then you can have up to 108 receivers on a single shared bus with just you know these two wires and the pull press turns on。

 but this is not very common I you run into other scalability issues when you are dealing with such a large number of devices。

But either way， so the address assume that its seven bits is first sent out by the master。

And immediately after that， it sends out one bit， which is either a 0 or a 1 to indicate that I want to read data from the slave or I want to write data into the slave。

After all of this， I basically wait for one clock cycle or one tick of this SCL。

Where the slave is allowed to indicate to me that yes， it received the data correctly。

 which is an act。😊，Or anack which is basically saying something went wrong。

 I did not get a valid address out here。Okay。But after that。

 I can then move into the data mode right where I basically either transfer data into the slave and then wait for an acknowledgement from this。

 or I can basically receive data from this slave if I was in read mode。And then I as the master。

 will send back the acknowledgement saying yes， received or not received。

So the bottom line is in this way you can sort of create a longish frame sequence。

 the end of that frame corresponds to the fact that I basically pull SL high at some point and while SEL is high I make sure that SDA undergo a transition from 0 to 1。

And that sort of indicates a stop， it basically says this is the end of a frame。

Note that all other transitions on SA are supposed to happen when SCL is low this start and the stop are the only things that happen when SCL is high so as long as I sort of run it effectively like this it means that I have this frame structure。

I can use the address in order to communicate with one of the peripherals。

I can also use some kind of acknowledgement in order to indicate errors in communication。

 which is primarily going to be you know， maybe bit level errors or something of that sort back to the master。

And I can do both reading as well as writing。Of data。So a fairly versatile protocol， right and。😊。

It has several advantages， the primary one being of course it' is too wire even when you want to scale it out to larger number of devices。

 you can have multiple masters and sleeves。It has this property of acknowledgeknowments or negative acknowledgeknowledments which allow you to sort of do some kind of error detection at least there' is no parity。

 but at least this allows you to say that here something went wrong。

It's well supported and it iss well standardized and it has a addressing protocol that is sort of well standardized at this point so it can be very easily sort of you know incorporated into an embedded application。

And not just I2C， but also things like SI and U and so on。

Can be used in a context which is sometimes called the bit banging protocol and bit banging basically says literally that you don't actually have an I2C peripheral or a I2C interface on your microcontroller。

But you are able to emulate its behavior just through software by writing a for loop or something of a sort which basically does all of these transitions for you right basically set a value to one for the SL then maybe pull it low at that time pull the SDL low。

 do all of that and thereby transfer data。Now I to CS。

Not very difficult to do this U is also fairly straightforward because there are relatively low speeds compared to the speeds at which microcontrollers operate SI is not so easy to do in bit banging mode。

 but the important point over here is many of these serial protocols are so simple。

That in the worst case that you don't actually have hardware for supporting it。

 you could actually just emulate it through software。Now does IOC have disadvantages， yes， it does。

 its data rate is generally lower than what you can get with SPI。

 although it is greater than what you can get with U art。Now。

 once again it has the concept of data frames with start signals， rewrite， acknowledgement and so on。

 all of which constitutes overhead。And the hardware in general is more complex than SI although。

It's a similar complexity to the U， but not really。

 you know the U is arguably even simpler to implement， right？

And in general it is a half duplex mode of communication you don't have two separate wires you are in that sense actually could be full duplex because it has separate Txr Xs which can be used in order to communicate in both directions at the same time。

 whereas this one is clearly half duplex once one master starts communicating the others just have to sort of wait and the slave has to wait for its turn before it responds。

There are a few other protocols， one of them in particular is what is called the one wire protocol。

 it is similar to I square C。Well， first thing you notice when you dig deeper into it is that it' is actually a two wire。

 so it's sort of ironic that you know the one wire protocol is actually a two wire protocol。

And it's not just that it also has an implicit ground so you should probably be calling it a3 wire protocol。

 but you know， for whatever reason they decided that one wire sounded like a nice name for the。

So anyway， it has the addressing。And you know， the idea of a single mass it has it uses some kind of addressing similar to what is there in I square sea。

Unlike I square C， which can have multiple masters， it has a single master。It has a lower data rate。

 but a longer range。Now， one of the most attractive aspects of this particular thing is that it is actually designed for you know for a scenario where just the fact that your SDA line is high。

 for example， right？Can actually be used in order to charge a capacitor on the device that you are trying to communicate with。

And just the charge on that capacitor can be used in order to power the communication aspect of it and it actually specifies what kind of capacitor to use that can be used in order to store sufficient charge for it to be usable。

Now this is a very interesting usage scenario because there can be systems where you almost create a thing like a maybe a key tag or a button or something of that sort which does not have a battery inside it。

But just by touching it。The process of touching it provides enough voltage onto it that it charges up this capacitor and allows certain communication with this device to occur so its a nice sort of use of the electrical properties that you have over there and it basically uses power only when active by doing this it is used primarily for very low data rates and for devices which are mostly passive and only need to be monitored once in a while。

There are a few others right such as the i square S， the inter IC sound。

 there is i3 C which is an improved i square C right and it's an upgraded version of I I2 C。诶。

And there are things called intership USB， all of these as you can see over here are meant for just communication between devices。

 it is not really a separate peripheral that plugs in。

 but these are just for communication between devices that are probably on the same board。

The point being that you know there are several different standards each one has its own pros and cons now which one should you use to a large extent what ends up happening is that people sort of gravitate towards the ones that are already known to work well。

Even if they have drawbacks that are well known right so you might find that maybe there are scenarios where something is not really the best suited for the application that you have in mind。

 but it's good enough and therefore you just go with it because then the software support。

 the hardware support all of that becomes a lot easier to get。Now。

A word about USB right which is the so in some sense the ultimate serial bus it actually stands for universal serial bus。

As I mean it's almost certain that some at some point you have used a USB device。

 the very least would be that you have a USB based charger for your phone。

 but you also use USB in order to communicate you might have used USB based penrives you might be using something in order to transfer data into or out of your phone right you might have an external hard disk switches on USB as you know in such a scenario what happens is you just basically have a common connector。

And once you plug it in it is pretty much self configuring right so there is something that we the host。

Is able to communicate with whatever it is that be that' is being plugged into the device and perform a lot of negotiation in terms of you know what kind of device is this。

 what kind of power does it need， does it need to be charged or is it going to provide power or is it in turn you know something which is just an independent unit which is only there for communication。

What kind of speed does it want to communicate at right all kinds of things can be negotiated at the USB level so it's a very sophisticated protocol right includes things like hot swapping where you can basically just plug in and pull it out at any point without damaging the electrical system and with you know the latest connectors like the USBC it's even better because you don't even unlike the older USBA connectors where you sort of had to try one then you know flip it around you keep sort of experimenting until you get the direction right USBC can just be plugged in whichever way you like and it just works。

Well it works as long as it works， there can be things that go wrong in particular the more you use USB you will find out that there are issues related to you know the kind of cables that you use。

 the kind of resistors that are used in those cables there are a number of sort of you know the fine print or the details that can trip you up when you are actually trying to build systems with that。

 but the very fact that it has been developed is a tremendous advancement over where things were earlier。



![](img/df44f9dcb0ce3266cef6c86352cd27a0_3.png)

And the speeds are fantastic you can get up to 40 gigabits per second， which is。

A very high speed by any standards right with the latest you before you can even connect like high performance graphics cards directly into this and perform all the computation on those cards and get the data back as you need。

No。The flip side of course is significantly more complex than any of the other serial protocols that we have discussed so far and usually what ends up happening is rather and this is something that you pretty much cannot do bit banging for right you need to have custom Is in fact probably a full microcontroller whose only job is negotiating the protocol and you know deciding on what kind of communication needs to be established。

So， USB is something that I just want to mention in passing。

 it is not something that we will be discussing but does occur quite a lot in embedded systems and is something that you need to be able to you know read about and implement if required。



![](img/df44f9dcb0ce3266cef6c86352cd27a0_5.png)