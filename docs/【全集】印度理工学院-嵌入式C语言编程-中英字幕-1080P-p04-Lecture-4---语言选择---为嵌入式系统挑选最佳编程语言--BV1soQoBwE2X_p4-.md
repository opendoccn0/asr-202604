# 【全集】印度理工学院-嵌入式C语言编程-中英字幕-1080P-p04-Lecture-4---语言选择---为嵌入式系统挑选最佳编程语言--BV1soQoBwE2X_p4-

![](img/3439752313c7d967c5f4c0d56af753bf_0.png)

![](img/3439752313c7d967c5f4c0d56af753bf_1.png)

Okay， so far we have talked about the internal aspects of microcontrolls and you know what kind of functionality they are capable of giving you。

And to some extent touched upon the choice of maybe how would I choose between different families and also sort of come to the decision that yes arm seems reasonable enough that we can learn how to program embedded systems using arm and hopefully those learning should apply to other processor as well and that is an important thing I want to stress upon this is not meant to say that arm is the only family that are that is worth using or that we are going to use。

 it is more meant as a vehicle for teaching some concepts of embedded programming which hopefully will you hold you in good stead for any other family as well。

Now， one other aspect that needs to be chosen over here is how do I program these systems。

 right what kind of programming language should I use in order to program an embedded system？Now。

 there are multiple different approaches to programming assembly language afford the most direct control of the system。

 it allows you to directly。Get to the as close to the hardware as possible and control every aspect of what the microcontroller can do。

There are various high level languages， cnc C++ being the most common。

 there is also a language called rust that I will briefly touch upon later。

Apart from that there are what are called visual programming languages。

 some of you may have already seen things like Lab view from national instruments or there is something called blockly that can be used in order to basically create a block based programming environment。

And there are other beginner friendly languages like the processing I， which is。

More or less what I do know is built on， which sort of abstracts a lot or looks similar to C or Java or CC++ Java。

 but is sufficiently abstract you know abstracts away most of the details and makes it easier for a beginner to get useful work done。

Now let's look at each of these in a little bit more detail to understand why we are finally looking at embedded C programming for this course。

 right？Assembly language is pretty much direct manipulation of the instruction code you are literally going in there and writing the assembly language instructions the problem is it requires detailed knowledge of your ISA。

Now， why is that a problem？Because it is fragile， it is very strongly dependent on the specific microcontroller that you choose。

If you have programmed at the assembly language level and lets say at some point you need to even consider a choice between of moving from arm to ESP 32。

 its flat out not possible right because you have to rewrite your code from scratch。

It would be like designing a completely new system。

And it just not going to be worth the effort unless there is a very specific reason why you had to do things only in assembly language。

 the effort involved would be very very significant。

assembly language also makes certain you know what we call structured programming difficult to do structured programming。

 as you may recall basically。Looks at how I can introduce structure into the programs that I write。

 what that means is can I use functions in order to encapsulate commonly called。

Routines of operations。Can I sort of bring all my branching？

Conditions into either a specific kind of an if which is a branching in a flow chart or into loops。

 right for loops while loops and so on， which have a very specific kind of repetitive nature。

So the ability to sort of break programs down in terms of blocks that can then be composed into larger programs is essentially one of the key aspects of what we call structured programming。

It is possible to do some kind of structured like programming in assembly language but it doesn't make it easy right so it is definitely not sort of meant for something like that。

Which is why people usually look at higher level languages， right， which give us access to functions。

 iterations and various kinds of data types and data structures that we can use to make our programming life easier。

Now。High level languages， right C and C++ are the ones that are sort of most popular。

 they are close to the hardware。As we will be seeing throughout this course。

 what I mean by close to the hardware is it's actually possible to write code which directly allows us to manipulate individual registers。

 bits， memory locations and so on， right？There are other languages rust that I mentioned earlier is possible。

 there is a variant of another language called Golanang which is a Google based language but which has variants that can be used for embedage systems。

 there is also something called micropyython right where it is a variant of Python that allows that actually runs with fairly limited memory requirements and could be used in the context of programming certain kinds of systems right。

These are relatively new languages in the embedded space and solve many of the memory safety problems memory related problems are one of the biggest sort of you know。

嗯。Proubble points as far as C programming is concerned right already from the C programming course you have probably seen the whole notion of the segmentation fall and you know how you can easily end up accessing data outside of the memory of your process and how that can cause your entire process to crash right？

These languages try and solve many of those things at the language level itself and prevent you from running into some issues at runtime。

Okay so there are obviously tradeoffs right in order to do that you either have to make the programming and debugging a bit more complicated right although arguably it is a good thing if it avoids bugs at runtime or they provide certain other kinds of runtime memory management which can be overhead which actually slows down your system in other ways。

So those are some aspects of high level languages。Now。

 what exactly do we mean by embedded programming right there are a number of patterns that are used in embedded programming and by pattern what I mean is a。

Common repeated way of writing certain kinds of code。

Wwhich you will encounter in embedded programming which are very rare or unlikely to happen in regular C code right these include things that require direct access to registers or memory。

 things like volatile variable declarations which you will almost never see in a regular program right。

A lot of interrupt related code， right？So what I have on this screen are a couple of different snippets of what a portion of embedded code could look like right and as you can see there are a whole bunch of hash defines out here。

And if you look at the hash defines， there are many things out here that don't look very appealing right there is the key word volatile。

Wwhich you would probably never have come across in a regular C program the UN 32t is probably the easiest thing to work with right all that it is saying is okay this is an unsigned 32 bit in teacher good so far so good but then we are directly actually giving it a hexymal 32 bit value。

Which presumably is the address of some location somewhere either of memory。

Or of a peripheral that's attached to this system。and not only that what we are going to do is the way that we configure Io port and input output port on the microcontroller would actually be things like this we would take。

This port F data， the direction register。And we would or a certain value into it right or 04 which basically means we are setting a particular bit somewhere in the middle of that register right it is a 3 of bit register but I want to set one of the bits to one。

To indicate that it is being enabled as an output signal。

then I have to enable it explicitly by writing that same by writing a similar value into another register or another address and then finally I can actually。

Jas的。Data on it or you know toggle the pin so that it goes high。

Right so all of this this is a pattern that is very common in embedded programming it is something where you are directly trying to access external memory location and make some changes to it which is very rare in a regular C program or in fact unlikely that you would ever come across it in some sense what we are doing over here is literally taking things that would be written in assembly language but then modifying them so that they are working at the。

C programming level。Right。anAnother piece of code would be where you would have something like an interrupt handler it's either a timer or an interrupt handler every time that this function gets called you need to go in there。

 you need to reset some values， you need to change the value of an output port perhaps maybe you know turn a LED on or off depending on the timer all of these would be done directly by accessing certain memory locations and changing their values so these are patterns of code that you would find commonly in embedded programming。

That you would not normally see in a higher level language， right？So C for embedded systems。

 really the power comes from the fact that it has this proximity to the hardware。

 it allows you to go very close to the hardware， it allows you to directly access memory locations。

 right？It also allows you to very easily write code for handling interrupt timers。

Interacting with peripherals and so on，The most important thing is it allows a certain degree of portability。

As you can see from this code over here， as long as I if I let's say want to switch from an arm to an ESP processor。

 as long as I can now change things around and say okay。

 the GPIs on the ESP correspond to a different set of memory locations。

I just need to have one place where I change my hash defines。

And the actual logic remains exactly the same as before。So。

 this portability is the key aspect of why we go to a higher level language instead of directly writing things in assembly。

Of course there is also another reason for using C which is just legacy right I mean there is a large amount of old code that has been written in C which is surviving to this day and people still use it and update it which means that you probably need to understand embedded C in order to make changes to any of that code right。

Now C plus plus as I said we will only be treating it as a kind of way of abstracting and generalizing the ideas of C right what we will do what c++ allows you to do is to encapsulate common functions into a notion of a class this is very similar to the idea of astruct in C right but astruct in C is used in order to encapsulate or collect。

Data that are related to each other into a single structure。

If I can also have functions associated with those data， then。At a very primitive level。

 this has now become a class。C++ of course does more than that it is not just a question of associating functions with inside astruct。

 it allows you to do things like declaring what are private versus public functions encapsulating them。

Preventing unnecessary access and thereby eliminating certain classes of bugs if possible right it also allows you to do what is called generic programming by having templates that allow you to handle you know 16 bit numbers。

302 bit numbers floating point numbers， all of those using a single。Sort of code base。Right。

For our purposes we will be using a very limited form of object oriented programming。

 mostly in the case where we will be directly calling library functions that already exist or looking at existing functions and seeing how to add basic functionality to them rather than coming up with completely new classes on our own that is of course you know coming up with the classes of how to use embedded system is important by itself but is not going to be the main focus of what we will be looking at in this course so for those of you who are not comfortable with C++ the amount of C++ that we will be using in the course will be fairly limited and we will be looking at those aspects as and when we get to them。

Now， at a very high level right， there are other languages that can be used。

 like I said processing and Arduino are very popular。

 especially among the hobby type of applications。Python has a very interesting。

You know background over here because it is useful in many other contexts is used for system level scripting for data science these days and if we can also use it for embedded programming that sounds like a great idea。

 but there are limitations one of the biggest being that。

You need some kind of an interpreter and the overhead of having that interpreter can be a problem。

 especially for resource controlled constrained systems。

What about visual programming La view from national instrumentnstrus is a very good example of this once again we will not be getting into any details on this there are。

Useful for non programmers， well or at least semi programmers。

 but people who don't want to get into the details of how to write C code probably。

They do impose certain kinds of limitations in the amount of control that you get over the code。

 but having said that you can build fairly powerful structures using these visual programming environments as well。

They are primarily useful when you already have blocks of code that have been developed and optimized and need to be sort of changed together into a sequence of activities one after the other。

There are the more traditional languages Java has its place in embedded systems programming。

One of the issues with it of course is that it typically requires the JVM。

 the Java virtual machine and the corresponding byte code which has overhead associated with it。

 but it has a large installed user base， meaning that there are a large number of people who know how to write Java and it's a wellknown language so it has found its applications in the context of emd systems as well。

Go， like I said， go L from Google is another language that is。

Its biggest selling pointers it's very easy to pick up it's a very simple language in some ways right it also provides a good degree of control because it has a notion of pointers and so on and can be used in order to directly access memory locations if needed but memory management is a bit more tightly controlled they use something called garbage collection which means that there is actually some process running in the background managing your memory for you which could potentially interfere with real time applications especially。

Rust sort of deserves a special mention over here。pririmarily because it looks very promising for the future。

 one of the biggest things it does is it addresses many of the memory safety features associated with c and C++ and there are things about the rust language which mean that。

Almost by construction， if you have written a piece of code in rust。

 then you can be fairly sure that certain classes of memory related bugs cannot even exist in that code。

Having said that and you can also get extremely high performance。

 you can get to the same level of performance as sea。

Having said that it is more complicated to write code in rust and there are certain sort of drawbacks potentially that come and there are scenarios especially in embedded coding where you have to give up on some of the embedded safety features or rather language safety features and use effectively unsafe aspects of the code which sort of negates its main selling point but it is sort of emerging as a very strong challenger to CN+ in some context at least so its something to keep an eye on but definitely not something that we will be looking at further in this course。

So， to summarize why the C programming language is a good trade off between practicality and ease of use right it has a large installed code base very well tested。

It also gives you very good control over how to access memory registers and you can pretty much look at the C code and see how it translates into assembly language directly right。

It is practical as I said and part of the reason for this is there are good industry standards that have been developed over the years that give you know good foundations on how to write code that is well structured。

 safe and。Is going to give you very good performance as well， right？

And part of the reason there is just inertia right people are especially people dealing with safety critical systems are very reluctant to try new languages。

 so even if a language sort of picks up popularity in one domain it will be many years before it really takes off in another domain。

And the final reason why you know， going with C is that the sheer volume of training material that is available in C is much larger than in pretty much any other language at this point。

Which means that community support getting access to other resources online especially will probably be much easier in C than in most other languages at this stage。

So these are the reasons why we have chosen C， but as I said。

 one of the things that you need to keep in mind as we go through this courses。

The focus of this course is not to try and train you in one particular processor or an architecture what it is doing is to try and keep。

The abstraction level at the point where you understand the concepts that are involved in embedded programming。

 and hopefully you should be able to translate them into any other embedded system or any other processor or ISA that you encounter as required。



![](img/3439752313c7d967c5f4c0d56af753bf_3.png)

![](img/3439752313c7d967c5f4c0d56af753bf_4.png)