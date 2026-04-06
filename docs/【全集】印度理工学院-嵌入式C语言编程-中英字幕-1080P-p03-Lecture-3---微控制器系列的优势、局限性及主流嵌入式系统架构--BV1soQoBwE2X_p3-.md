# 【全集】印度理工学院-嵌入式C语言编程-中英字幕-1080P-p03-Lecture-3---微控制器系列的优势、局限性及主流嵌入式系统架构--BV1soQoBwE2X_p3-

![](img/266af622e3548dc48cfeb4deab5a042d_0.png)

![](img/266af622e3548dc48cfeb4deab5a042d_1.png)

Alright， so let's look at the different kinds of microcontroller families and what I mean over here is there are many different vendors who sell microcontrollers。

We need to be aware of the different options that are available to us so that we can make an informed decision on which one to finally go with what I am going to do over here is present a very high level overview of the different kinds of capabilities of some of the better known ones it is by no means exhaustive right and if a particular microcontroller is left out of this that does not mean I think it is unimportant it just means that I have just picked a few specific representative examples out here。

There might be some microcontroller that you have come across or have used or can see used in a different context。

 which is of course， you know， potentially also a very useful and important microcontroller。

What I' am trying to do over here is to give a flavor for why they exist in the first place and what are the ways in which we can sort of compare and understand their capabilities。

The first thing we need to understand， of course， is what do we mean by an microcontroller family。

 right？And。To understand that there is this term called the instruction set that we need to think about right once again。

Going back to the course on programming in C。How does a processor actually understand or execute instructions right and there we saw that there is this core part of the processor。

Which can do three kinds of things， one is it can perform arithmetic and logic operations。

Or it can load or store data from an external memory into its local storage。

 which we usually call registers。And the third is it can perform something called control flow that is it can。

Perform these operations， whether they are logical。

 arithmetic or memory related operations in sequence one after the other。

But that sequence can also be changed at runtime by doing something called a branch or a jump instruction。

 right？So those who have the core instructions that actually affect how the processor itself works。

And the set of instructions that a particular processor is capable of understanding constitute what is called its ISA or instruction set architecture。

So the ISA is this specific set of instructions used by a given processor。没有。

Now in principle all ISAs are equivalent almost what I mean by that is there can be certain restrictions based on how much memory a particular ISA can access and so on which might put limits on whether you can actually perform exactly the same kind of computations on one ISA as on another。

But。Removing once we take that out of the picture， in principle， at least computationally。

 they are all equivalent。Having said that many ISAs have certain kinds of instructions that are heavily tuned for certain types of operations in particular there are。

Specific IAs that have very well tuned loop instructions things which can actually sort of possibly you know decrement counter。

 check whether it is zero and perform a branch all in a single instruction。

That's very effective for implementing things like for loops。And on top of that。

 there are a few other aspects of computer architecture that come into play things like you know。

 is it a risk machine a reduced instruction set computer， is it stack based， is it accumulator based？

And each of these kinds of architectures needs different kinds of optimizations。

Now for the most part we are not really interested in most of those right what we care about is okay if there is a specific functionality that is provided by an ISA that is useful for our application。

 we need to be able to understand it and use it appropriately。So with that in mind。

 what I'm going to do very briefly over here is just talk about a few of the more popular families of microcontrollers。

One of them is called the AVR series right it is essentially from the company atm which was later acquired by microcrochip and it's been around since 1996 or so nearly 30 years at this point。

Flash based， the good thing about being flash based is that you know you can actually upgrade the firmware or change the firmware without having to actually have a complicated programmer。

And especially in the context of you know what the state of the art was in 1996。

 this was an interesting improvement， right。It started out as what's called an 8 bit processor。

An 8 bit processor versus a 16 bit processor versus a 32 bit processor。

 this is again something that we touched upon during the C programming。Primarily。

 it sort of relates to how big of an address space you can。Adds， right？

It also affects how big the numbers are that you can store inside your registers。

And the8 bit once again， whether it is 8 bit， 32 bit and so on could refer to multiple things。

Commonly one of the things that it refers to is the registers that are actually present inside the system。

You might have an 8 bit register but also have something like a 16 bit accumulator for performing certain kinds of computations and so on the point is at a rough cut what you can say is if you see that something is an 8 bit processor。

It is typically going to have access to a limited amount of memory and is also primarily used for not very computationally intensive applications because even multiplying two large integers is going to require a lot of back and forth from memory in order to do it on a system like this。

Now that's where it started from， but that's not where it ended。

 you also have like you know variants of this that are capable of addressing a significant reasonable amount of memory and also of performing decent amount of computation。

And of course， the most popular and well known of these is the Arduino， right？

It has effectively been credited with the socal democratization of MCU coding right what that means is that it brought it to the point where MC's microcontrollers were accessible to everyone。

诶。There were cheap microcontrollers before the Arduino and people did use them。

 but even to just get to the point where you were able to write a program and get it running on a microcontroller required a significant amount of you know dedication in the sense that you needed to be willing to sit down。

 understand a lot about the electronics behind it put it on a breadboard。

 figure out how to program it， lots of things like that whereas the Arduino literally said hey。

 you know plug it into a USB port。Here is the ID for programming it。

 even the language is a simplified version of C， so go ahead just write your code and see what happens right。

It has been used in a number of other areas consumer electronics wearables。

 it is especially popular in the context of art and educational programming。So the AVR series。

 in know other words is one family of microcontrollers that has been used in many of these contexts。

The pick is another。Very。Old and popular series of microcontrollers， right it's almost as old as me。

 which probably tells you that I am old at this point。

It was started by the company Microchip Technology in 1976。

As you can see this is one that almost entirely had the EE Pro， the electrically erasable prom。

 and in fact you might see pictures of these where you actually have this sort of a glass window that is visible out here and literally this glass window was not just there for show that was the window through which UV arrays would be sort of shown down on the microcontroller in order to reset it and erase it for the next round of programming。

Once again a very popular architecture， there are newer variants which are 32 bit architectures which are based on the MIPS ISA so as you can see right this actually technically is not just one ISA it is the pick ISA for the older versions and also has a different ISA for newer ones。

ItIts ISA， the instruction set is actually very well suited to the use of lookup tables。

 which constitute a very interesting way of programming， especially in Em systems。

It is very popular with hobbyists but or rather was very popular with hobbyists possibly still is。

 but to a large extent has been displaced by the Arduino in terms of just the ease of use because typically you need somewhat complicated debugging equipment to。

Understand well， possibly now it has been improved， but at least in the early 200s。

 this was the kind of equipment that you needed in order to debug code on a pick system。So。Moving on。

 the MSP 430 series from Texas Instruments。Again， been around since 1992 been quite a while。

 so as you can see most of these families have been around for at least like three decades at this point。

 right two to three decades at this point。One of the focus areas of the MSP series has been ultra low power applications and it's kind of interesting what they look at as providing a mechanism where you literally have 0。

1 microamps of current draw if all that you are interested in is just keeping the contents of memory safe。

Right。Normally what happens is when you switch off the system the contents of memory just leak away completely to0。

 what this is saying is you can put it into a low power standby mode where the memory is retained where it consumes only around 0。

1 microamps，100 nanoamps of current。There is also another mode of 0。

7 micrograms or so where it can actually work with a real time clock at a very slow speed。Now。

 interestingly， a single coin cell， the kind that is shown over here。

 has like a few milliampre hours of capacity。A few milli per hours doesn't sound like a lot。

 It's probably around 100 mill hours or so your phone battery is probably on the region of around like。

Maybe 3 to 4000 or maybe a bit more right a single coin cell is probably somewhere in the region of around 100 milli hours the point is with that 100 milliamp hours something like this can possibly even exist in that state without losing the contents of its memory for something on the order of years。

Now， in practice， of course other things happen such as the fact that there will be some internal leakage which will cause the current to actually drain away a bit faster。

 but these coin cells are also designed with very good internal resistance characteristics which means that they don't easily leak。

Right。So this was one area where especially the ultra low power applications is a place where the MSP series is quite well known and known to do well。

 they have their launchpad kits targeted especially at university programs and they are like very easy to use USB powered debug systems where you can literally just have a small device。

 plug it into a USB port， you can program it， you can debug it lots of support in terms of what can be done with that。

Nowadays， of course， many of you have probably heard of this series called the ESP right it used to be the ESP 8 to66 and now the ESP 32 series。

 this is a Shanghai based company they have again。Best known for coming out with extremely low cost and very high levels of integration on the devices that they sell。

 you can actually get one of these node MC units， probably for。Around  three to 400 rupees， right？诶。

On top of that， they also typically integrate quite a few peripherals including things like Bluetooth and Wifi。

 which means that you can literally take one of these devices and create a internet connected device at one shot right by just connecting a few other sensors and actuators to wait if you want。

They use a different ISA， something called the Extensza ISA。

 which was proprietary ISA currently owned by the company cadence， right？

And they are best known for having these ultra low cost boards。So the question basically comes， okay。

 which one of these microcontroller families should we use and which one are we going to use in this course？

And well， it's a highly competitive market， right？😊，If you look at it。

 even though I said for example that the MSP has like extremely lost and bypowered the ESP has like very good connectivity options you will go back and you can probably find some member of each of the other families that has similar kinds of behaviors right so it's not an easy thing to differentiate between them。

One aspect which is actually very important in choosing this is infrastructure and what I mean by that is the fact that for example。

 the Arduino ID is so popular。Means that there are a large number of people who have access to it。

 that means that there is a good amount of support available for such systems。

 it makes it easy to code right。And the more popular a system is。

 the more popular it becomes right more people know about it。

 more people get attracted to the system， it just popularity begets popularity and it grows that way。

So which one of these four are we going to use， well， none of them。

 we are actually going with the arm processor。Okay。So what is M？And in some sense。

 arm is what you would sometimes call the 800 kiloborilla sitting in the room or here right in raw numbers in terms of the number of processes that have been shipped and are actually used in practice。

 it completely dwarfs anything else that is there。So what is right a little bit of the history of it it started off as a company called Acon riskk machine。

 so this was in the early 80s。B， the British Brocasting Corporation actually had been given the mandate to popularized computers among the British public and one of the things that they did was they actually came out with a set of with some microcontroller microcomputer specifications right there was something called the BBC micro and another similar thing called Econ Electron。

And Econ was a company that basically was able， you know， they had a full blown system。

 it looked like a large portable keyboard。And it did not have a display you needed to connect it to a t in order to actually see the output。

 but it was a fairly powerful processing system。Now they used a Motorola chip at the time。

 but as the company grew and adapted， they found that， you know。

 designing their own chip kind of made sense。They started out as this thing called the Econ riskk machine。

 risk， by the way， was a specific philosophy or an approach to how to design computer processes which came out in the early 80s based on research from University of California。

 Berkeley and Stanford University。And。It has had some very significant changes in what could be done with regard to or rather how you could build fast processors at the time。

So it was an interesting idea well implemented。At some point they changed the name away from iconcon and went to advanced risk machine。

 which eventually just became arm right so arm at this point。

You don't usually hear it referred to as advanced risk machine。

 it just basically stands for arm by itself。Now。The raw numbers， right this， the fact that。

Probably something like， you know， 20 to 30 or I mean， at this point。

 I think you probably have more than 1 thousand0 arm processor have been。

Deployed have been produced for each human being that exists on the earth。

 right it's probably close to that number at this point。

And the reason for this is because arm processors get used in all kinds of places where you wouldn't even expect a processor to be。

 including things like USB cables or USB power adapters right just the cable over there has some kind of negotiation to decide at what speed it can communicate and that's handled by putting a processor in there with its own embedded formula。

Rightい。Why did this happen because ArM took a very interesting IP based model towards their sales。

 they don't actually manufacture chips of their own。

What they do instead is they design the processors and they sell licenses so they do not arm by itself does not build a chip。

What they do is they design the。诶接。to the great level of detail to the point where it can actually be confidently expected to run on silicon。

 but then only sell that designs to other companies who are then responsible for actually integrating it onto silicon and then producing the chips。

Now what exactly does gate level register transfer level and so on mean things that you probably have you may have come across in the digital systems course and at some point if you go deeper into digital design you will come across these concepts in a lot more detail for now it doesn't really matter what is important is that these are being sold as intellectual property or IP and not exactly chips by themselves。

And what has happened is arm therefore has sold licenses to Apple。

And their chips are therefore used in every single iPhone and every single and all the new M series MacBooks or the Iac and so on。

To qualcomm， which means that a very， very large number of smartphones today therefore use processor automatically。

NVDdia right although NVDdia makes graphics processing units they also integrate tightly with arm in a number of contexts。

 there are companies like Ampire whose job is to build high performance arm based computing systems。

 all of them basically take the basic core or the architecture definition in some sense and build their own chips around it。

There are different variants like I said arm typically doesn' not have a 8 bit or 16 bit variant。

 you either have 32 bit which was very popular and there are still a very large number of 32 bit arm processor in fact in this course we will be using one of these for most of our designs。

And there are 64 bit variants that are typically used more in the context of microprocessor type applications where you need a larger memory axis and possibly more computing。

Yes。So within there is a series of processor architectures that are called the cortex series。

 which are variants of the 32 bit architecture。A is called the application series and you have probably seen things like you know the some Samsung phone has an a53 cortex core or something like that right and what that basically means is it is an arm core。

In the a series， it is most likely going to be a 64 bit variant because the a series are more focused on full blown operating systems and running on laptops or phones and so on。

 right？And they are meant for applications， so they have access to large amounts of memory。

 they can perform computations fairly fast they will usually have floating point computation support and so on。

Then you have R which is the real time， which is less common you are unlikely to encounter it on a regular basis because these are used more in real time embedded applications。

 especially things like you the failafe applications， traction control， braking systems and so on。

 where you have hard real time constraints on how fast a system needs to respond。Now。

 what is it about the processor that makes all of this possible they have very tightly coupled memory。

 fault tolerance， possibly error correction， things that are designed just for the purpose of making sure that things cannot go wrong。

What happens in that case？For having all of these features you usually have to sacrifice some silicon area which would otherwise have been applied to making it run faster or to have more peripheral interfaces that is the tradeoff as far as the R series is concerned。

And finally， you have the M series， which sort of stands for a microcontroller series。Many of them。

ha little or no memory management capabilities right and are mostly meant to be used in standalone mode now having said that there are certain kinds of operating systems that can run on this and possibly some variants of the MC series that could run an operating system as well but are primarily targeted at low power emd applications。

In some sense， this part is going to be the focus of this course right this is where we are going to be spending most of our time。

So what are the features of the arm cortex M？It's mostly licensed as synthesizable very log code。

 very log is a language used for actually describing circuits at the level of the direct gates that are used in order to build them up but it is customizable which means that people can add extra features to it before they finally put it onto silicon。

It has many useful features from the point of view of a microcontroller it can handle a large number of interrupts；

 it has a so called Harvard architecture。Wwhich I am not really going to get into detail on this。

 it is a nice feature to have the bottom line as far as we are concerned this the instructions and data can effectively be thought of as being in different areas of memory right and what that means is that in the same clock cycle you can access an instruction as well as fetch data。

Which is useful to sort of improve the efficiency with which you are performing computations。

It has limited pipelining capabilities for those of you who have read anything about microprocessor architectures。

 you would know that pipelining is something that's used in order to get really high performance。

 high clock speeds， but that's not the main goal over here。

Many of the M series have limited math support， they may not even support floating point computations。

 only integer arithmetic， right？But typically， they also have very good low power modes and the ability to switch between different modes of operation。

Now， the ISA that is used by the MV7 are the variants thereof。

Is ISA of the acortx M is based on something called arm V7 architecture。But。

As far as this course is concerned， we are not really going to be looking into the assembly language at all。

Except perhaps to show a few examples of what assembly language looks like or what might get generated by the compiler or how we might be able to do a specific task directly by going down to the instruction level right those will be relatively rare almost all the coding that we will be doing in this course will be in C or C++。

Once again， if you are not familiar with c plus plus it doesn't matter we are primarily going to be looking at C and c plus plus will only be treated as a sort of。

minorinor extension the whatever parts of C+ we need will be things that we will be touching upon in this course itself。

In particular， you don't need to thoroughly understand all aspects of C++ in order to understand what we will be doing in this course。

So。Quickly looking at you know， the capabilities of processing capability of what a microprocessor can do right a microprocessor in general。

One of the things that we would like is to have a high processing speed， right？Generally speaking。

 there are no fixed lower limits on how slowly you can operate a processor you can probably go down to。

Klowhertz or even hertz if necessary， just apply a clock at a very low frequency and yes the system will still work in principlely。

 right except that there might be some scenarios where perhaps data leaks out but usually not even that' is not going to happen in most modern processes。

Now， having said that， there are certain things like the MSP 430 that are specifically designed for low power。

 they have a very low leakage design。And there are also there are other things that are capable of fairly high speed and that becomes useful for things like real time control response okay。

Now microprocessor and other feature of microprocessors would be things like can I get a 32 bit versus a 64 bit architecture and this primarily relates to how much memory I can access right and the fact that I have larger registers means that I can perform。

Math computations a bit more easily。The flip side is it usually also means that it consumes more power because there are more bits inside the processor that are switching at any given point in time。

And。The alternativen is to have 8 or 16 bit microcontrollers。The problem is， they have very limited。

Computational capability and also very limited access to memory and storage。

The good part is they can be small and consume relatively lower amounts of power。

So all of these are some of the capabilities that we would like to see in a microprocessor。Now。

Talking specifically about power consumption。The operating power of a micro microcontroller or a microprocessor is primarily determined by。

The frequency at which it's operating。But also the capabilities in the sense that if are if the processor is larger and occupies more area or has more gates。

 presumably there are more moving parts， more not literally moving parts because inside the electronics things arent really moving。

 but what I mean is more gates that are switching from0 to 1 and 1 to 0。

All those switching activities consume energy right so ideally we want to operate at the lowest possible operating frequency。

 but also that means less computation is possible。The other thing that we would like from the point of view of power consumption is can I put my microprocessor to sleep right can it sleep for long durations and how quickly can it wake up after that and respond to something？

And you know， you very often have targets of months or years on button cell batteries forgetting that you need to have standby currents in the sub microcroamp range。

The MSP 430 series as I already mentioned is particularly good at this but it is not the only one there are others also that have very low power capabilities or low power modes that can run for very long durations with simple coin cells。

Another aspect that we would be interested in as far as microprocessors are concerned is can a microprocessor handle multiple tasks simultaneously。

 this generally requires more memory。And it also you know。

 means that it can can it handle multiple peripherals and control all in a single chip。Right。

The cortex M series is again good from that point of view。

 it can handle a relatively large number of interrupts and it's a 32 bit processor。

 which means that the amount of memory that it can handle and also switching between the control of such things。

Is also。Well。Bill， know it can be handled well within these processors。

So all of these were features of a microprocessor。Why are we interested in it because we want to sort of see how should I choose a given microprocessor or a given microcontroller for the task at hand？

Right。One other non technical or semi technical aspect to it is the ecosystem。

 as I mentioned already， right？Traditional coding and debugging requires some kind of an ID the integrated development environment there is a lot of nontrial terminology associated with it right different kinds of runtime configurations the build configurations the compilation process the debugger the standalone modes there is a lot of terminology which can be very offputting into someone who doesn't get want to get deep into this kind of technical aspect what Ardu know did was abstracted all of that out to the point where you don't need to worry about it you just plug it into USB write a program and put it onto the Arduino and it works right and that actually made a big difference。

Now that was also copied by a lot of or rather the ID at least was adopted by multiple others。

 including something called Embed， which was a set of libraries for arm processors。

 the ESP32 has their own IDs that provide a lot of such facilities and so on。Right。

But having said all of that， the knowledge of how to do detailed debugging enables a lot more detailed control over what you can do with a processor and how to control exactly what going how it's going to behave。

Right。So。Why are we talking about all of this？Want to answer the question。

 how should I choose the microcontroller to work with？

and traditionally at least people would probably say if you want some kind of a device with a lot of connectivity。

 wifi， Bluetooth and so on， probably ESP 32 is the way to go。If you are interested in you know。

 some kind of educational coding or hobby or art related work， I do you know has a better。Ecosystem。

 more libraries that support this kind of usage。Pick has a traditional you know stronghold in the area of industrial automation。

 MSP 430 for low power。And arm in general for you know， scalable high performance。

 pretty much a catch all kind of scenario， right？Now， heres the problem。

Most of these processes have some kind of overlapping features so even though I say MSP 430 is particularly low power there are probably scenarios where I could get a similar kind of behavior using one of the other processor as well similarly ESP 32 has connectivity well there are variants of arm that have Bluetooth and Wi-fi also built into them so its no longer cut and dry saying that hey this is how you choose so what is important and hopefully will be you possible for you by the end of this course is you understand the capabilities of processor you should be able to look at a processor understand what it can do。

And then based on what you require for your application。

 do you really need Bluetooth or wfi for your application if not then choose one which doesn't have that because it will consume less power will probably last longer on battery right maybe you are not talking about a battery operated application but you want something which can perform computations fast maybe some kind of a more powerful arm processor is the way to go。

So those are the kinds of decisions that you need to be able to make based on the application that you are actually seeing。

Ultimately， like I said， the ecosystem plays an important role。Especially。

vissible in the context of something like Arwin know right what we will be doing is looking at a couple of different ways by which we can write code for an arm series of processors and you know there is enough support for it that you can build on top of that and actually use this in a larger scale。



![](img/266af622e3548dc48cfeb4deab5a042d_3.png)