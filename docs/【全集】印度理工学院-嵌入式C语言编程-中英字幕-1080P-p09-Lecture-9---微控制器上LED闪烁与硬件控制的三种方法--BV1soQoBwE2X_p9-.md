# 【全集】印度理工学院-嵌入式C语言编程-中英字幕-1080P-p09-Lecture-9---微控制器上LED闪烁与硬件控制的三种方法--BV1soQoBwE2X_p9-

![](img/900cafaf85a983ae03b0ede89b667256_0.png)

![](img/900cafaf85a983ae03b0ede89b667256_1.png)

Hello and welcome back to the lectures on Emage systems programming mostly in C and the reason I' am saying this is because as we move forward we will also be looking at some demonstrations of code where the language that is going to be used is not exactly pure C。

 or it is not pure C+ plus either it is sort of similar those of you who have worked with Arduino in similar platforms would know what the language looks like。

 it is a variant of C， but has certain differences that make it slightly different sufficiently different that it probably doesn't make sense to call it regular C。

But that doesn't matter for the most part I will be dropping back to C programming since after all thats the main area of what this course is about and as already mentioned the reason for doing that is because at each stage we want to sort of get as close as possible to the core of what the processor actually does so that we can understand what is happening in practice inside a processor。

So what we are going to look at in this set of lectures is a few。Slightly diverse set of topics。

 we are going to start off with more or less the equivalent of hellello world in terms of programming and the way that I am looking at this is three ways to make an LED blink and hopefully that will become clear as we look at what the demos actually are。

After that， there will be some discussion about general purpose IOos。

 which are one of the most versatile and common forms of interaction that we have。

When we use a microcontroller and use it to communicate with something that's in the outside world。诶。

Communication can happen in more sophisticated ways and the UR or the universal asynchronous receiver transmitter is the most fundamental form that is used for that so that we will also be doing a bit of a slightly deeper dive into the protocols and how that works as well。

And finally， I want to end with a word about data sheets and data sheets are。

General documents that describe electronic components and in particular for a person interested in the area of embedded systems knowing how to read a data sheet。

 what are the important parameters that you need to look for are there。

Is something very important obviously this is not going to be comprehensive and a complete read through of an entire data sheet。

 it's more to sort of give you the flavor of the kind of things you can find in a data sheet and how to go about getting useful information from it。

So I'm going to start by looking at some demonstrations of code and for this。

 the platform that I'm using is an online simulator called Walkwe。

Its free to sign up right you can all sign up for this and in fact there as far as the course is concerned。

 there are some assignments where we expect you to write some programs on the walkway platform。

However， it is subject to certain restrictions in order to get sort of priority access to the compilers and so on you need to have a paid account for the purpose of what we are doing or here we are primarily going to be using it as a simulator we do not expect you to have the complete access paid access at the moment at least we will be looking into ways by which this can be arranged in different ways as well so I'm currently logged into the walkwe platform and I'm looking at the projects that I have created I'm going to open three of them one by one。

Now， the platform that I' am using over here， as you can see from the name shown on the board。

 is the nucleio C031 c6。Now， what exactly does that mean？

There is a physical board created by ST microelectronics。 You can see the logo of S or here。

 they are a company who。Are very well known for creating arm based microcontrollers and their microcontrollers are very popular and widely used。

 The Nucle series is one particular series of boards that they have created which have a large degree of compatibility with the Arduwinino ecosystem。

In particular， those of you who have worked with Aldus might notice that there are these headers on the sides。

And the reason why those headers are set up the way they are is there is a way by which。

Boards that are designed for the Arduino can be made compatible and can be used with this particular board as well。

 pretty much just as a plug a drop in replacement。 Of course， the code changes。Now， once again。

 those of you who are used to the Arduino ecosystem and programming with the Arduino。

Might see that the left hand side shows you a code that pretty much looks like what an Arduino is right。

 what the kind of code that you would write on an Arduino。

What I plan to do over here now is to sort of show you this code。

And then also show you two other variants of the code that are in what we would call more regular C style。

And the purpose of these exercises is to sort of bring out very clearly to you what exactly happens when you write code in a certain way。

In later lectures， we will be sort of diving even deeper into what the code looks like。

 what is the executable that gets created， how it gets loaded into memory and executed and so on。

For now I am restricting myself to just a part of it where we sort of demonstrate how the code actually looks when it runs in different forms。

Al right， so we have a board over here and as you can see it is also connected up in a certain way right I have connected an extra peripheral in this case the peripheral is a LED a light emitting diode in this case a red light emitting diode。

😊，And what I have done is Ive actually connected it up such that two of the lines over here are basically connected to two pins that in turn are connected to the actual microcontroller that's present on this board so for those of you who may have this board and at the moment I am not requiring that any of you purchase this board it is a good useful starter board but it is not definitely not required as part of this course what we will be doing is running simulations over here in order to basically understand basic versions of the different variance of how the code works but we are looking into alternatives in terms of how you can get access to other boards where you can actually try out certain things。

So。If you do not have this board that' is perfectly fine right now we are just working with simulations at the moment you do not even need to make sure that you have a board as an at some point we will be giving certain recommendations in terms of what are possible boards that you can use。

But for the most part， the purpose of this course at least is to be neutral to the board that you choose。

As far as possible， I will try to be giving examples from different kinds of microcontrollers。

And the purpose of that is to sort of， you know， hopefully。

Make it clear to you that different microcontrollers from different vendors do have different properties。

 but at the core there are many different there are many aspects that remain the same。

Those underlying concepts are what we want to focus on as far as the course is concerned。

 so which board you use should not at the end of the day make too much of a difference to how you are able to program it。

Alright， so now lets try and understand what exactly is happening on this board。

 I have an LED and I have two connections out here。 you can see that one pin of the LED the a pin。

Is connected to this particular pin over here， which is marked as the nu colon D13 pin。

Now what exactly does D13 mean in this case， what it actually corresponds to is there is some pin physically present on this small black square。

 which is the actual microcontroller。Which has been wired on this printed circuit board to be connected up to this particular pin。

We call it D 13 because it is one of the digital。Iops that is available to us。Now。

 the next pin that you can see which in turn is connected to the C terminal of the LED。

 right the anode and cathode respectively， the C terminal basically goes to the ground pin。系い。Now。

 the。This the direction of this connection is actually important because LEDs do depend on the direction in which you give a voltage supply to it if you sort of reverse the connections unlike a regular light bulb an LED will not glow。

So in this case， anyway， what we have is the cathode is connected to the ground terminal。

And this ground terminal is as you would be familiar from the basic electronics course。

A sort of common reference that is used throughout the entire circuit。

So what you need to keep in mind is we have a microcontroller that microcontroller in turn gets a power supply the power is coming in from some other source right in this case it would most likely if you had the board in front of you it would most likely be coming in from the USB connector that is used in order to actually program the board。

That in turn goes through a regulator that generates a power supply that drives this now that is a voltage supply。

 but it also means that a certain amount of current is going to be drawn from that power supply。

That current goes through this。Microcontroller and can then be used in order to also。

Be given out through the various pins that are present over here。

 we will be talking more about that when we get to the section on GPIs。Now。In this case。

 what I have done is I have taken the LED and I have connected it to two of the pins over here。

And what I would like to do is that under certain circumstances。

 I should be able to basically turn the LED on。And then perhaps turn it off again。Now。

 if I just turn an LED on and that's all that happens。

 that's fine it's already a good sign of life that something in the system is working。

But it could also be just， you know that it happens by accident that somehow I manage to connect。

High voltage to the a terminal and the ground the C terminal is connected to ground and therefore the LED glows how do I make sure that this is actually happening because I have provided some kind of control through my microcontroller for doing that rather than just turning on the LED what we are going to do is to make it blink。

And we want to write a program that will make our microcontroller go through the process of turning the LED on。

 waiting for a certain amount of time， turning it off again and then repeating this process。Allright。

 so now let's look at the program that is required to do that。Okay。

 so the program by itself is extremely simple and those of you who have prior experience with the Arduino would。

Find it very familiar。Pretty much what we do is we start with a hash define。

Good familiar C code right hash defined as something we know from the C programming is basically a macro。

So what we are doing is that we are saying that whenever I use the。

String for the token LED in all caps， replace it with the token D13 D13。Now。

 this seems a little strange because D13 by itself is not a valid string because it is not within quotes。

 it is not a number because it starts with the letter D。

I have not defined it as a variable or anything else so far， so what exactly is this D13？

It turns out that D13 is one of the constants that is actually defined as part of the header files provided by。

Whoever has created the software programming setup for this particular board。So， this。When I say。

 you know， the software programming setup is usually referred to as an SDK。

 a software development kit。And pretty much all of these boards come with some version or the other of a software development kit。

If you do not have a software development kit it is actually not all that hard to develop one by yourself right all that you need to do pretty much is to find the right kind of definitions of the various parameters。

In this case， if you dig deeper into the header files。

 you will find that D13 actually corresponds at the end of the day to a number。

Now what is that number， it is the number of some register of some width offset within a particular register to which this particular pin is connected。

Right and by specifying this D13， we are actually able to。

Abstract away a lot of the details and say that if a particular signal is given。

 I need to go in there and set a particular bit in a register， which in turn will cause a particular。

bin。To go to the value。1。Logical value 1。So D13， where is it defined？

We don't know it is somewhere in the SDK that is provided for this particular platform。

 and that's about all that we need to know at the moment。Now。

 the way that Arduino code works is typically at the very least you have two functions。

 one is called setup。The other is called loop。And unlike a C program which needs to have a main function。

😊，In the case of Ardu you know， the setup and loop are the ones that are executed。

 what internally happens is there is a main function that first call setup。And then。

Actually runs a while loop， which calls loop repeatedly。

And all that this is doing is sort of abstracting that out for you。

You could pretty much take this code， add another main function down here， which first call setup。

 then puts a while one loop。And you would pretty much have a valid C program that could be compile。

But the whole sort of。benefit of the Arduino type of coding is that a lot of that boiler platelate code as we say。

 is taken away and you don't need to worry about it。Okay， so what does the setup in this case do？

There is a function call called pin mode and what it seems to do is to say that the LED pin which we have defined using this hash define out here。

Should be defined as an output once again what is output it is not a variable it is not a string because it is not within double quotes；

 it is once again a macro a parameter that was declared in some other header effect。Right。そう？

What we are doing is making extensive use of these hash defines to make our code more readable。

 it would have been perfectly possible also to just probably put a one over here to indicate that it is an output or a0 to indicate that it is an input or whatever is the convention that is actually being used。

But by putting output explicitly over here， we make it clear， we make it more readable。

Alright so the setup part of the function seems very simple and straightforward all that it says is the pin LED which we know is D13。

 which in turn corresponds to some pin offset inside a register somewhere needs to be set up as an output。

Okay， and what is the loop part of it， the loop part is similarly very simple all that it says is first call function called digital right。

To the。Pin LED and write the value high。Delay by 500 and what is as 500 implicitly the delay function assumes that its argument is an intesger number of milliseconds。

 so 500 is 500 milliseconds or half a second。Then digital right LED loop。Delay by another 500。

What happens is the loop is going to get executed endlessly without any halt。

And what you can see when that happens is that it basically will write high， wait for half a second。

 write low， wait for half a second and go back to the beginning and repeat this。

So lets compile and run this， I can just click the button in order to run it and as you can see in this case it was already pre compileiled。

😊，You can see that straight away， the LED starts blinking。And roughly。

 it should take about a one second time period， right？

why I am saying roughly is because this is a simulation。

 what is actually happening out here is that the behavior of the ST micro。Processor。

Is actually being simulated。Inside the system somewhere。

 most likely in JavaScript on your browser and as a result。

The speeds that it has over here may not match exactly with the kind of speeds that you expect to get from the system。

So what ends up happening as a result anyway in this case。

 you can see that this seems to be blinking with the time period of one second。Now， interestingly。

 you will also notice that there is yet another LED out here that is also blinking。

And it turns out that this pin。Wwhich is connected to D13 over here is also there is another wire running from this microcontroller to that particular pin out there。

Whi in turn makes the LED glow。So you can see that we have accomplished what we wanted。

 we have made an LED blink。 the code looks very straightforward。

 the connections are as simple as it can get， but that's because there is a lot of background work that has already been taken care of on the board itself in particular you have the microcontroller。

It has a power supply。😊，There is a clock that has been provided to it somehow and all of these connections with the pins have already been made on the PCB so that your life is easy all you need to do is plug in the LED and you are good to go。

So this was the first way by which we make the LED blink what I'm going to do next is to dive a little bit deeper into what the underlying sea code would look like。

Okay so this is the second way we are going to make the LED blink as you can see over here the circuit remains exactly the same right the same connections the board remains the same nothing has changed its just that up in the Arduino part or rather the code part of things what I have done is I went to the library manager。

I deleted the file called sketcht。o， and instead I created a new file which I named as main dot C。

Now why did I do this because I wanted to write it as C code which could then be used in order to compile and run on this processor？

Now let's look at the code itself。The first line that you can see is that there is a hash include STD in dotage now this is something which defines certain kinds of standard integers。

Some type definitions that allow us to more easily specify the type of integer or the type of number that I want to deal with。

What do I mean by that we already know that the word care in general refers to an 8 bit value in C short refers to a 16 bit and so on。

 but the point is those are not actually guaranteed right an int for example is only guaranteed to be at least 32 bits or something like that it could potentially also be a 64 bit in teacher。

Now we don't want that kind of confusion， so instead we use the standard integer header file and then we can use things as you can see over here on line 10 for example。

 where I define something as a U int 32 underscore T。

What does UN 32 underscore T mean it is explicitly referring to an unsigned 32 bit integer data type。

So this is guaranteed to be 32 bits and it is also guaranteed that it will be treated as an unsigned number。

What that means is that the arithmetic that is performed internally it wont。

Automatically interpret it as a negative number when it is not necessary right it basically treats it as an uns inte。

 If you do end up with negative numbers， then it will sort of wrap it around and make it a。

The equivalent positive value it does not actually change the way arithmetic is being performed internally it only changes the way the compiler interprets the numbers。

 so please keep that in mind。But the good thing is now we can be sure sure that this is going to be a 32 bit value。

And will never become 16 bit or 64 bit， even 20 years from now。

 maybe when compilers and processors themselves have changed。Okay。

 so as you can see over here there is one function called init GPIO well get to that later there is another function called toggle pin。

Once again， we' will talk about that a little later。And finally， there is main。

And we need to have main because this is a C program。In this case， we are not using the int。Ag C。

 caststar star RV。 and so on。 we can't really pass arguments into a。

Program like this because it's running directly on the hardware that we have over here。

And that is something that we will again be discussing in detail a little bit later。😊。

The way that the program runs on this is that there is actually no operating system as such that is there on your microcontroller what we have is that there is something that is being compiled into executable code and directly loaded into the memory of your microcontroller and it runs There is no operating system。

 there is no arguments there is no command line， nothing else can be done which is why we usually specify the type of main as as taking a void input it does not actually take input at all。

It returns an int but that's just once again convention what exactly can you do with the return value in a program like this that depends on what you are and it is ultimately up to the programmer because as I said there is no operating system that comes out of this。

So what does the int main itself do， It calls the function in a GPIO that seems sensible Basically there seems to be something which allows us to。

Initialize the general purpose input output pins okay so what exactly are GPIOs that something well be looking at later right now all that matters is we need to initialize them in some way。

We then。Call the function toggle pin。And as you can see this toggle pin seems to take a couple of arguments it basically says GPIO base GPIO a underscore base comma 5 right was this function strictly speaking required no because pretty much what we are doing after that is we have a while loop。

Where you can see that the first thing on line 33 that we have over here is a for loop that basically seems to just do nothing。

😊，All that it does is it says4 in is equal to 0 i less than 1 million in this case， i plus plus。

And it just。Does nothing inside it。So。What do you think such a piece of code would be used for？

If I have a for loop and it does nothing in it。What I can expect is actually being done is that there is a variable i that's being initialized。

I increment the value of i each time and I check it against this value 1 million to see whether I've completed my work。

So it is quite。Possible right depending on how the code gets generated because after all this is C code and what actually happens is that the compiler takes the C code and converts it into machine code。

It is likely that this line probably got converted into maybe three or four instructions that need to get run repeatedly one after the other。

And they will be run a million times so effectively what we are going to do in other words is take this code。

 run it a million times。And depending on the clock speed at which this system is running。

 which in this particular case is supposed to be 48 megahertz， right we could find that， you know。

 this entire thing。Takes somewhere on the order of maybe。A second or a fraction of a second。

 How much exactly will depend on multiple things。 It will depend on the exact clock that is being used to run this processor。

It will depend on how long each of these instructions takes in order to execute。

 and it will depend on what kind of compilation optimization has happened and how many instructions have actually got generated。

Now you are to be a little careful with code like this。

 what usually would happen in a good compiler and optimizing compiler is that the compiler would look at this code and straight away say hey。

 this code does nothing， let me just remove that for loop。And that's not what we want。

There are ways of forcing the compiler to retain a particular piece of code and make sure that it doesn't compile optimize it away in this case by default it does not do that simply because the normal compilation being used over here is not an optimizing compilation that's more of a coincidence than anything。

So all right the bottom line is that this particular line is basically introducing a delay of somewhere around one second Im saying somewhere around one second as opposed to the 500 milliseconds that we had in the case of the Arduino sketch because quite frankly I don't know exactly how long this is going to be like I said it depends on multiple factors such as the clock speed the number of instructions and so on。

All I want is there should be enough of a delay to make it visible on the screen。

And so pretty much what I did was some trial and error until I got a number that seemed reasonable。

And then I call it toggle pin。Unlike the previous case where I set it to high and then I set it to low and then I waited and so on。

 here I just called toggle。If it was0 earlier， make it one， if it was1 earlier， make it0， right。

 hopefully that should work。So let's see how exactly target pin could work， right？

And if we go to the function toggle pin， we see that。

The all the stuff that we talked about about memory mapping right in order to read from a particular register and bit manipulation bit masking in order to set or reset a particular bit。

It comes into play。So you can see that there are basically two lines of code inside that toggr pin function。

 the first one what it does is it says okay， this GPIO base seems to be an address。Right。

Now I am going to go further and add an offset of 0 x14 that is basically hexaimL 14 or decimL 20。

Right to this GPIO base。And read the value from that。Now。

 where did this GPIO base come from once again， that's one of the parameters that is actually。

Part of the definition of this board in this particular case I once again have a hash define right I have an Io port base so this is a base address which says 0 x5。

blah， blah， blah， which is basically some number in Hxa Sl。

And it is the base address of the IO ports。We have talked about it briefly during memory mapping。

 we will also talk about it a little bit more when we talk about GPIOs。

 but the bottom line is this is an address in the address space of the processor。

GPIO base is basically saying that within that IO port。The GPIOs， the general purpose Ios。

 are at an offset of well0。So I need not necessarily have used this；

 this is once again more for readability。So， what happens as a result is I have passed that GPIO base into the toggle pin。

Function。It takes the GPIO base and adds 0 x14 to it， which it turns out when I look through the。

Documentation for my processor。Actually gives me something called the output data register。

Which indicates the present state of each of these pins that are connected as GPIs。

So this entire thing this。Command is taking an address GPIO base plus 0 x14。Treating it as a pointer。

 in fact as a volatile 32 bit integer pointer。And then performing the star operation。

 which is a memory de referferencing。😊，It treats this as an address in other words。

 and tries to read from that address。And physically， what ends up happening is I get back a number。

A 32 bit number。Which in this case shows me the present state of the output data register。Okay。

 now I want to togg it， so what do I do I basically take that x。I。And it。With this value。

 one less than less than pin。So pin over here is another parameter that comes into me in this case pin had the value 5。

😊，Now， where did the number 5 come from once again from the data sheet of this particular processor。

 I happen to know that this pin D13 is considered as pin number5 on the GPIU sequence。So。

The instructions that have been given to me pretty much say that if I want to toggle that pin。

 what I need to do is take the old value of x。Find out。Whether it was one or not， right？

Left shift that by 16。And。Over here what we have is。If it was 1， I basically take the inverse of x。

Andd it with one less than less than pin and put that into the bottom 16 bit so I' am basically creating a 30 to bit number out here。

The first 16 bits come from here。The second 16 bits come from here。

And what is happening is if the pin was high to start with。

I am basically going to apply a reset operation that happens in the top 16 bits of the number that I am writing into that register。

If the pin was low to start with。I am going to write。呃。1 into the bottom。

16 bits at the fifth position。Wwhich will cost the bit to get set right now this seems like a very strange way of doing it。

 but it turns out that the arm processor actually has a register called the BSRR register。

Whose job is precisely to do this， it takes in a 16 bit value。Or are there 2。

 16 bit values set and reset？And decides whether it should set or reset the particular pin depending on the value that has been written into it。

Okay。So this requires a little bit of practice， it requires a little bit of understanding in order to you know get your head around this completely and to understand the process by which this works。

 but it is worth spending some time to get that right because this kind of bit manipulation is something fairly common。

Having said that later， we will look at a way by which we abstract the survey as well。So anyway。

 what did we do we created this complicated。😊，Number that we need to write and where do I write it into this BSRR register？

Whereas the BSRR register once again I do my memory map magic right I take the GPIO base and now add 0 x18 a different offset to it。

This gives me the offset of the BSRR。I treat that as a pointer。

I do a de referferencing of it so that I am now writing into a particular memory location and what do I write this value that I cook the over here？

😊，So， what this particular thing should do is line 21 would give me the old value in the output data register。

Line 23 will take that value。😊，Effectively cause me to invert it。And put that into the BSR register。

 causing that pin to get toggled。Okayケ。So， this is how the toggle pin works and therefore makes the LED blink and we can sort of let this run over there and you can see that yes。

 it pretty much blinks over here。It is running a little slower than what it was in the case of the Arduous type sketch。

 but that's because this number that I have over here for the delay is not exactly a half second delay。

Now there was one more function called init JPIO。And if you look closer into it。

 I'm not going to go into it in too much detail right now。

It does something similar to what you saw in top pin right it is basically saying that there is an LED port。

Which is once again some address that I need to configure in a certain way that has a certain address。

And what I am going to do is read some values from that address。

Create some kind of bit maskking in order to set some particular value over there and then write some value back into that address。

And it turns out that what Im actually doing over here， as we will see later。

 is I need to explicitly configure this particular pin。To work as an output。

If I don't configure it as an output， by default， all pins on the system are configured as inputs。

 which means that even if I try writing something in here。

 it will not make the LED blink because this part of the circuit will just be cut off from the rest of the outside world。

So unless I have this line over here where I explicitly set it to be an output。

It is not going to make the LED blink， but once I have done that yes I can see that you know the LED blinks the way that I expect。

So， this was sort of you know the view of the code that gets right into the details of how it works so basically what we said was if I want to toggle a particular pin I need to first read its value。

 I need to compute the new value and then write it out again into a register。

Before even doing that I need to initialize the GPIs once again I need to read the status of the LED port right which is once again some address that I need to pull out from my data sheets。

And I need to。Toggle a certain bit in there and then write that value back into the port in order to actually make it。

Output port。So this。Is。How microcontrollers were programmed several years ago。

 right and as you can see well。It's obviously much longer than the Arduino sketch。

It is fairly nontrivial to understand right you need to really get your head around all this toggling business and moving bits around and things of that sort。

 but it does allow you to very， very finely control exactly what is happening inside the processor。

So in that sense， this。😊，Part of it is the thing is one of the things that you need to understand as part of the course for the most part you need to be aware of what is happening inside a microcontroller as the different know instructions get executed。

How you exactly write the code？You could perfectly well use the Ardueno approach as long as you understand that it translates into a set of instructions like this。

Now this can still be abstracted out of a little bit better。

 which is the third version that Im going to show you。Thankk。

So this version of the code is pretty much what was created from the STM 32 Q by DE。

 the integrated development environment that is provided by ST micro in order to program their systems。

 their microcontroller boards。Well， yes and no， it was almost that it had to be modified in certain ways because there were certain header files that would not compile on the walkway platform。

 so I have sort of abstracted many of those things away。

But if you look at it now this looks a lot more like the C program that I showed you earlier than like the Arduino sketch。

 in fact you can see that the main function。Seems to have some similarities； it has an in GPIO。

There is a while1 loop， but if you notice you will find that Ive actually commented out the part where you know I run the for loop and then make the pin togg right instead I have basically given just some kind of there is some function out here called HL in it。

There is a clock config。And there is a in GPIU similar to what we called earlier。

And there is a toggle pin function that Im calling once right。

 but it actually looks as though I am not really repeatedly toggling the spin at all， right？😊。

It turns out that this is using some slightly more sophisticated ways of actually making the pin target grid。

 right？But there are a few important points that I want to draw your attention to here。

 one is this word HL right it stands for hardware abstraction layer。

And the HL is one of the it is a very powerful construct that we use while programming。

In order to simplify and to focus on what needs to be done rather than is how it is going to be done。

Rightい。What I mean by that is。The vendors， the makers of the STM 32 microcontroller can basically take care of the HL part of things。

 the hardware abstraction layer， they give us an abstraction which allows us to call functions like GPIO toggle pin。

And we can just say basically LED port where of course LED port has to be defined appropriately as maybe the GPIOA and LED pin is defined as GPIO pin 5 right all of these parameters are in turn defined either somewhere inside this header5 the STM32 c0xx underscore hL dot。

Or one of the files that it in turn includes。The good thing is。

Now I don't need to worry about what is the you know the fact that it was pin 5 in particular or you know what is the base address needed to be used for GPIOA and so on most of those parameters are already present in here。

 I can use some other defines and make use of those。Now。It also gives me， for example。

 my in GP also looks a little bit different right rather than directly trying to go in there。

 read a particular value， toggle it， set outputs and so on。

It allows me to create some kind of astruct called a GPIO config。

Where I can just specify that the mode should be set to output。The pull up。

 which well talk about later should be set to no pull which is the preferred way when you are using it as an output。

And there is also a speed parameter， right all this I did not even show you in the previous version of the code because I just let them be the defaults right which is okay in some simple cases but it is always better to specify them explicitly。

The speed can be set to something called a high frequency。

 which means that it allows the LED to toggle fast if necessary。

 right but the important part over here is that just by configuring all of these into one struct I can then call。

1。Function HL GIO in it。With this GPIO config， which allows me to set all of these parameters。

 it configures it as an output type with no polar preor and high frequency。Moode of toggling， right？

And with one function called。And what is even better is if I now wanted to take this code and switch it over to another microcontroller。

I could use pretty much the same kind of code right all that because none of this would change the config mode。

 the pull up the speed and so on would remain the same。Maybe the pin number that I need to。

Modify would change。But the rest of my code more less remains the same。

 That is the power of the hardware abstraction， right。

 It takes away the details of which pin how exactly to do the left shift， right shift。

 bit masking and so on and。Provides you with function calls that you can use in order to directly do initialization。

Toggling and so on。Okay there is the set bit over here which is required in order to basically activate the GPIO right。

 but once again that' is not important for this so you know Im just going to。

Brush it under the carpet for now right in general you will find that there is a lot of standardized boiler platelate code that you need to use for certain kinds of functionality。

Whi in a lot of cases are actually just given to you as templates or starting points by the vendor code。

 and then you need to figure out which ones of those you can remove or which ones are actually necessary for your code。

All right， so what the main function did was it did the hardware abstraction layer initialization。

It also did something called configuring the system clocks right and this function here is actually defined later。

It is something that we will understand better when we actually talk about the system clocks that are present on the STM32 for now you can just ignore it there is a reasonable amount of configuration that is actually required。

For using the STM 32 in a certain way。Interestingly enough in our previous E， we didn't do this。

And the reason why it still worked is because the system does come up with some reasonably OK default values which allow it to still run code。

Okay。Okay， so system clock config is once again a standard piece of code that's run in it GPIO allows you to initialize the GPIs。

And then you'll notice that this wild one loop is actually doing nothing。

So the how the toggling is actually happening over here is I have another function called the OSS tick handler。

Which is actually not called anywhere else if you notice。Right。

But what happens is this is something which is sort of part of the runtime that gets compiled along with the code that gets generated out here。

So anytime a program like this gets compiled， apart from the functions that you have written。

 there is something else called a C runtime that gets compiled。

While writing a program for a regular processor you would know that the basic C runtime contains functions like printf。

 scanf and so on so that you can actually interact with the outside world。In this case。

 there are things like OStic handler， which basically says there is a system tick or a clock tick that happens at a 1 millisecond interval。

So what this function does is every time that clock tick happens this function gets called。

What that in turn does is it then calls the particular function。

 checks whether it is model of 500 that is have 500 ticks passed since it was last called。And if so。

 it toggles the pain。And as you can see by running this， once again， we get that。Half a second on。

 half a second off kind of blinking behavior。Whi gives us the exact same behavior as what the Arduino sketch started out with。

In other words， if you really think about it， what is happening is the Arduino sketch that we started with pretty much gets translated into this much C code。

And this is what is directly going and manipulating the individual bits that are present inside the registers of the CPU。

So the bottom line was I wanted to show these three ways of making an LED blink just to sort of make it clear that。

There are different levels at which you can program a microcontroller。

But the most important part that we are going to be focusing on over here is understanding what is actually happening internally so that you can then make use of it for different purposes。



![](img/900cafaf85a983ae03b0ede89b667256_3.png)

![](img/900cafaf85a983ae03b0ede89b667256_4.png)