# 【全集】印度理工学院-嵌入式C语言编程-中英字幕-1080P-p12-Lecture-12---串行通信---通用异步收发传输器--BV1soQoBwE2X_p12-

![](img/978a88196f811add8bba83b16c79a0d6_0.png)

![](img/978a88196f811add8bba83b16c79a0d6_1.png)

We are now going to look at a particular form of communication。In particular， what's called the U。

 right the universal asynchronous receiver transmitter。Now。

First we would like to understand what do we mean by communication and what is this requirement that we have over here right lets assume that we have two systems I'm going to call them two processor CPU1 and CPU 2。

And somehow I want to communicate some data between CPU 1 and CPU2， maybe I want to you know。

 I have measured some value maybe a temperature sensor over here and I want to send that information across to CPU 2 so that it can decide。

Whether to turn on a fan or you know， turn on a sprinkler or do some other kind of activity。

I could have done that on CPU1 itself， but maybe this is just a monitor and this is the actual central controller that takes care of things across a large number of devices maybe。

eitherither way， you can sort of imagine that the whole idea of transferring data between two systems could be useful。

Okay。闹。What we are looking for is what is the simplest way by which I can actually send some data across from CPU 1 to CPU 2 right so we would like to have something which is simple。

And。Here is where one new term comes in， which is what we call asynchronity right or an asynchronous communication。

Now the reason for using this term asynchronosis， one of the easiest ways for me to transfer data would be if I also had a signal over here called a clock signal。

And what would that clock do， it would basically just keep toggling at a certain rate。

And all that I need to do on the other side is every time the clock signal goes to either 0 or 1 I can basically specify that this is a 1 or a 0 and I would know on the other side that any time that I have some kind of a signal over here。

 I just need to look at this clock signal I need to look at the data and I can pick it up。

But what this means is I now have three wires over here， I have something to transmit the data。

 I have something to get the data back， I also need to send this clock。Right。

Now you might ask why do I need a clock after all if I know that this is running at 1 mehertz and this is running at 1 megahertz。

 then I don't really need to send a clock between the two of them。

The point is1 megahertz is not1 meherz everywhere right it is nominally 1 megaherz or we think it is 1 mehertz in practice it might be 1。

00001 meherz or maybe it might be 999。99 kiloherz that is enough for these two to end up misreading the data that is been sent from one to the other。

So rather than trying to sort of arrange for a common clock between these two。I would like to say。

 is there a way by which I can do this transfer asynchronously？That is I don't need a clock。

 I just have some way by which I can send data out here and the other side knows how to pick it up。

And it turns out people came up with a protocol for doing this， right？😊。

There are a couple of problems you need to solve here right I am going to first look only in one direction I want to go from CPU 1 to CPU2。

And I would like to do it just using one wire。Now straight away there is a problem there because one wire does not even form a closed circuit right in electronics you need a completed circuit for any change in voltages and so on to actually be visible at the other end right if I close a switch it closes a circuit and then makes a light bulb glow somewhere。

Right。So， what we are actually doing over here is we are going to implicitly assume that there is a second set of wires a second wire between these two which is just a common ground pin right so it doesn not have to this by itself does not。

Communicate any data， it just provides a common ground reference between both of these systems。

 but without that you can't really have this protocol working。

So now I am trying to send data from CPU 1 to CPU 2 right there are two problems that I need to solve1 is。

How does CPU2 even know when data has started coming in on this wire？

It has to be able to look at the voltage on that wire and sort of sense。

 whether it is this new data or is this just you know？

Nothing its not CPU 1 is not trying to send data right in particular。

 if I always held this voltage as one volt or Bdd。Am I supposed to interpret that as you know CPU1 is continuously trying to send me the data 1111 or is it just not sending anything？

On the other hand， if I always hold this at  zero ground。

 then is it sending the data 0000 or is it just not doing anything？

So there has to be some way to indicate when a communication starts。

And also what were actually the bits that need to be sent。So。

 the protocol that is used for this is something called a data frame is constructed right and the idea behind the data frame is。

We of course assume that we have a common ground reference signal between the two transmitter and the receiver。

And then we say that that other line， the transmit line。

 which is going from the transmitter to the receiver。

By default is going to be at this high voltage right。

 the default title state is going to be a high voltage or VDD on the line。Now。

 whenever CPU 1 wants to communicate， it does something。

 it basically pulls that line low for a certain amount of time。Okay。So that's called a start bit。

Immediately， CPU 2 has some circuitry internally which detects the start bit and then says， oops。

 okay， now I need to start looking at the data coming in here。Right。

CPU 2 also needs to know the bit duration that is how long is each bit supposed to be？Now。

 how do I get this information to CPU 2， I have to pre programgram it。

 I have to tell CPU1 and CPU 2 this is the speed at which you are going to program at which you are going to communicate。

So as long as they both agree on it ahead of time somehow by some other means CPU 2 knows that this is the duration of 1 bit。

So it sees this first duration of start。And says okay， this is not data。

 but it' is telling me that data is going to come up after this。

It then looks at the next bit out here and says， okay， now the voltage was high。It looks like a one。

It need not have gone high right if I wanted to transmit a 0 I could have just kept this as low voltage and CPU 2 would have picked it up correctly because it knows how wide the start is supposed to be。

😊，And after that， it would know that okay， it is still  zero， find the first bit was a 0。😊，Okay。

 but in this case， I am sending a 1，1，1， then I send a0， then again one， then0，0，1。8ight bits again。

 CPU 2 needs to know that I'm sending8 bits， okay？And finally， after all that。

 I need to make this bit high。오케이。Now， what if I didn't do that。

 I mean in this case it turns out that I was already at a high voltage， so you know good news。

 maybe I can straight away go into idle mode。But this is an extra level of protection that we put in and say look。

 you need to guarantee that after the 8 bits have been sent over here。

 the next bit is high just to indicate that yes， this actually went through properly。

When CPU 2 looks at this particular bit somewhere out here and if it sees that the voltage was 0。

It will actually thinks something went wrong and probably discard this entire transmission。Right。So。

 you pull it low for one bit duration to indicate the start of a transmission。

You then send8 or whatever number what I mean by that is it is not always restricted to only 8 bits。

8 is the most common， but potentially you could send 5 bits or6 or 7 bits。

 although those are also permitted and common in fact at least in older scenarios。And then。

You need to have at least one bit interval when it is high to indicate a stop bit。

 meaning that I cannot start transmitting another piece of data right away over here。

 I have to go high at least for one bit to indicate a stop。

And then maybe I could immediately go low to indicate the next start that works。

 but you need to have at least one bit when it is high to indicate the stop。Now。

 in between this last bit and the stop bit。There are what are called optional parybits。

 right which can be used in order to detect errors。A parity bit。

 the idea behind a parity bit is simple what it looks at is it says okay how many ones did I transmit over here1。

2，3，4，5 okay。😊，Now， if I want to indicate even parity。

 I am going to send one more one over here in between this last one and my stop bit so that the total number of ones becomes even。

But if this was， let' us say 11，0，0，10，01， then the total number of ones is already even。

Ill transmit a0 parity bit。Over here。Right。To indicate even parity。Od parity would be the opposite。

 I would try to make the total number of ones as odd。 Now， why am I doing this， It basically says。

 look， there is a chance that because of some noise or fluctuations in voltage or whatever。

 one of these bits ended up being seen wrong。That parity bit will help me to detect whether there was an error somewhere out here。

And if I see an error， what can I do about it， nothing much I just have to discard this entire byte this entire。

Piece of data。And maybe I can then， you know， send back information saying， hey。

 send that byte again or send that data again。But at least it allows me to make sure that you know。

 if there is a small error over here， I can pick it up and cancel it。Now。

 having said that in a lot of cases， we just skip it， we don't use parity。

We just sort of leave it aside and say， we I not going to bother about this。Now。

 the interesting thing is this data frame。Has allowed me to you know send data from CPU1 to CPU2 I have a protocol for how to start。

 I have a protocol for how to stop if necessary I have a protocol for how to provide a parity check and I have this protocol for how to provide the actual databases。

What I need at the other end is just this information about the big duration。And with that。

 I can basically make sure that I sample all of these bits and get them get the values with some reasonable degree of factories。

And。So the parameters that are required for this are usually specified something like this and this is probably the most common set of U parameters that you will come across it say something like 8 and1。

What does this 8 and 1 refer to in this case it means there are  eight datas。No parity bit。

And one stop it。Why did I not specify one start bit because one start bit is always guaranteed by the protocol。

 you don't have to specify it， there has to be one and only one start bit。

Number of stop bits on the other hand can be changed again why it is part of you know some extra resilience that they want to build into the protocol。

Again， the most common scenario is to have one stop bit and that's all。

And the next parameter that you need to specify is 9600 which is the number of bits per second。

 it is also called the board rate which actually means the symbol rate the rate at which symbols are changing on the wire so you might sometimes hear this referred to as 9600 bo what it actually means is 9600 bits per second because that is the number of symbols per second that is transmitted。

Whats the difference Well， there are other communication protocols where one board or one symbol can actually transmit more than。

One bit right that is not the case in serial communication。

 so in serial communication at least we usually just interchangeably use the terms board and bits per second the more accurate term is bits per second so it is usually preferable to stick to that。

Or rather that's the term that avoids confusion， it's not that it's more accurate。

 it just avoids any potential confusion later。So8 and 1 refers to eight bits， no parity。

 one stop bit， 9，600 bits per second。The receiver must know all of these parameters correctly。

Else it will decode the data wrong。How do you specify that those parameters that is outside the scope of the protocol you need some way of communicating it to the other end。

 like I said this is probably the most common， which means that a system could even start off by you know communicating at this speed and then they could sort of transfer information that says say lets switch to another higher speed now。

But that's again， outside the scope of what the protocol itself defines。

So you can see that the core idea over here was simplicity。

 right make the protocol as simple as possible。😊，But of course you have certain limitations。

 which is that you know the fact that the receiver must know the parameters and that they should be sufficiently robust so that if there is a difference in clocks between the transmitter and receiver。

 it should still be able to pick up most of the data correctly。Right。So。And more than that。

 there is overhead， right start bit stop bit both of those are not really communicating useful information。

So there are different modes in which you can basically use the U by the way this entire protocol is what is called the Ut universal asynchronous receiver transmitter I have talked about the transmitter and also what the receiver does right。

There is also a version called the USART， the universal synchronous asynchronous receiver transmitter。

 which has some extra logic in it to allow for some kind of synchronous transmission。

For the most part it is not very common， it is not the usual version of the protocol that is used right the U is what is commonly used because of its simplicity。

But what you actually have physically might be a US ART。

 which is sort of a superset of what the U can do and can still communicate with UarRT kind of peripherals。

What about the modes in which this can work you could have different modes of operation there are there is something called simplex which basically means I communicate only in one direction CPU1 to CPU 2 end of story。

There is also half duplex where I can go from CPU1 to CPU2。

I can also transmit data back from CPU 2 to CPU 1。But only one of them at a time。Right， now。

There can be scenarios where this is done， but what is also reasonably common is to have full duplex right and the reason why this works is because I have a separate。

Tx and a separate Rx line。All that is important over here is the Tx from one side must go to the Rx of the other and the Tx from the other side must come to the Rx of my first CPU or my first peripheral。

as long as that sort of connection is taken care of。

 both sides can actually communicate the transmit side and the receive side are more or less independent of each other。

😊，There are certain configuration parameters in particular the number of data bits the parity the data rate up to 115 kilobits per second is commonly supported；

 there are sort of custom protocols that can go even higher than that but。

As we'll see later right this is not really a protocol meant for high speed。

 so it is not typically used when you want to transfer large amounts of data at high speed。

So why do people use the U in the first place simplicity right it's a minimal amount of hardware you pretty much just need two wires if the ground is common right you need one wire if you are looking at simplex communication。

No clock synchronization is needed。 It's very versatile， very widely supported。

Because of the reasonably low speeds， it can even be emulated in software if needed。And there are。

 for example， you know， FPGA course that can be used in order to directly integrate this if you are creating your own custom logic or custom digital design on an FPGA platform。

It is also as you can imagine very low cost， it has been around for so long and is so simple that there are like readily available sort of core designs that can just be included into your design and integrated as part of your digital logic。

Now， obviously it does not come for free， right there are potential disadvantages。

One of the most important would be the fact that you know， it basically gives you lower data rates。

And why does that happen because the system is basically sensitive to moderate mismatches？

There is any difference in the border rate specified on the two sides you are pretty much off your losing all your data。

Right？呃。Another sort of you know aspect that comes in over here is that higher speeds actually lead to problems when you are transmitting over larger distances。

 it is difficult to actually have a signal。Of toggling at a high speed。

And also covering a large distance of wire， there are variants of this variants of the UarRT protocol that are sort of more robust and are meant for longer distances usually using higher voltages and so on。

 but the basic protocol by itself is not very well suited for this。

It doesn't have a shared clock which makes it much harder to maintain timing。

And if you have sort of drift between the clocks that are present on the two sides。

 you can end up with errors in communication。Normally a multimaster multi slave configuration is pretty much not possible using this design what do I mean by multimaster multi slave it is something like I have let' us say multiple different devices。

All of which are trying to communicate with each other this is what is called a point to point design。

Whereas。Shared bus would basically say， can I have something like this。

 you know this is sort of the intermediate point over here。And I would have。

The ability to communicate along any of these。Right so shared buses basically there is only one wire coming out of each of these whereas over here you can see that there are two wires coming out of each which means that there are。

😊，In。us1 output wires if I have N blocks。Each trying to communicate with all the other n minus1 elements。

So multima configurations are multimaster multi slave configurations are in general not possible right because it sort of requires the signal to be sent point to point in this case。

There is a significant amount of framing overhead the start bit and stop bit and it has only a very basic form of error detection with pretty much no error correction capabilities。

 it cant sort of even if it finds there in error all it can do is drop that byte and say send it it can't even say send it again somebody else some other part of the program has to somehow transmit data back saying hey send the data again I lost it。

There is a notion of something called signal integrity。

 which again is something which is not really in the scope of this course to consider。

 but is a very important aspect that as a system designer you need to be aware of。

What signal integrity says is that。How well does a digital signal or an analog signal that I have at a particular point travel across a wire。

 and how accurately can it be perceived at the other end， the receiving end。Right。

So signal integrity becomes an issue， especially with longer wires or with lower voltages。

Or a combination of the two。 right， And your arts are。Prone to you know。

 running into problems when signal integrity is an issue。

So it' is also potentially expensive in terms of CPU usage meaning that it does not have a very sort of standardized way of handling data without the CPU being involved the CPU has to be involved in each byte that is being transmitted and received there are some ways of know reducing slightly using interrupts。

 but it requires a fair amount of intervention from the CPU more than what certain other protocols can provide。

Now a common use of the UR protocol is to provide what is called a console interface right and this is again a term that you are likely to come across especially in terms of using embedded systems。

 the console is basically a text based interface that is used for primarily debugging monitoring configuration and control。

It's not the most common form of interface for the end user， it's more for the developers。

 the people who are trying to build and debugger system。

And because of the simplicity of the U protocol， very often the console interface is a serial port。

It is easy to implement， it requires minimal amounts of hardware and it provides real time interactive execution you can actually type in commands and debug the system。

😊，Using a very simple kind of a serial po。呃， hardwareway。Yeah。And finally。

 one very interesting aspect of this， especially when you use it like a console， is the printf。嗯。

Function that is present in。Languages like C， right？

How do I implement something like Prif now Prif has two parts to it one of them is actually taking care of the formatting of a string right which means that if I want a percentage D it should basically take the number and expand it out into a certain set of ASI characters that represent the number。

But the second part is actually taking those ASI characters and getting them displayed on a screen。

Now， an ASI character is an 8 bit value and U can send 8 bit values well yeah they can send bytes right。

 which means that they could potentially be used in order to send ASI codes。



![](img/978a88196f811add8bba83b16c79a0d6_3.png)

As a result， in a lot of console applications， the reason why the UR is used as console application is because the print statement。

 for example， can directly be used in order to just communicate with the UR。Right。

And actually the elegance of the way things are implemented is that you just have one function which is called underscore right？

Not the right function， but underscore right， which needs to be implemented as a function in C。

And as long as you write this function。😊，Prinnt F will automatically call underscore right to send the individual characters。

Which means that you know you have basically taken your hardware abstraction to a point where as long as you know how to perform underscore right。

You are able to send one byte at a time。And you pretty much have the full functionality of printf and similarly of Scf available to you。

