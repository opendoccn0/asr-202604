# 【全集】印度理工学院-嵌入式C语言编程-中英字幕-1080P-p24-Lecture-24---嵌入式系统中的编译--BV1soQoBwE2X_p24-

![](img/634c045cc79e3a835735c162dc9d636d_0.png)

![](img/634c045cc79e3a835735c162dc9d636d_1.png)

Hello everybody， continuing on the topic of Em systems programming。In this set of lectures。

 in this set of videos， we are going to take a look a slightly deeper dive into what happens inside a computer when you actually compile and run a program。

So we are going to be looking at a few different aspects of the compilation process。

As you have know hopefully got the picture by now， the focus of this course is not so much on how to write a program。

 it is more to sort of understand what are the things that are happening behind the scenes and what is it that as an Em system designer you need to know about in order to actually make good use of the systems that you have。

And of course， the reason behind it is simply that it is beyond the scope of this course to really give you deep training on any one particular microcontroller or one particular way of writing software。

So the best that can be done instead is to hopefully tell you all the concepts and the underlying ideas that are present and hopefully give you a picture of how the things work。

So that when you are faced with a new microcontroller。

 you should be able to make use of it in the best possible way。All right， so with that background。

 the first thing we are going to do is we are going to look at the topic of compilation。

So what exactly do we mean by compiling？Hopefully， by this time。

 you have already got a fairly good intuitive picture of what it means to compile and run a program。

The practical process， what we do when we want to compile。

 let's say a C program is that we would actually have the program itself created using some kind of a text editor。

 hopefully some kind of a code editor， one which actually helps you with various things like syntax highlighting and indentation and formatting and so on so that your code becomes easy to read and understand。

And that is actually a very key part of what we expect from a high level language like C。

 the whole point of a high level language is that it is human readable。And not just that。

 it is also human right。Which is something that we don't normally think about， right。

 We just keep saying something is human readable。 But the point here is that a high level program is actually human writeable。

 It is meant to be written by humans。 This is not something usually that is created by a computer。

Now， what happens is that you write this out in a text editor， save it。

 and then you run some kind of。Commands or maybe press a few buttons if you have an IDE。

which compile the program what exactly does compilation do。

 it translates this program into some kind of an intermediate representation and this intermediate representation is readable to human beings but is most definitely not meant to be written or modified by human beings。

At a pinch perhaps you could go in there and you know modify the intermediate representation directly but that's not its primary purpose In fact assembly language would fall in this category there are of course in the past people extensively wrote assembly language programs that was primarily at a stage where the difference in quality or performance between the highleve languages and assembly programming were so stark that you couldn't afford to have the luxury of you know writing in a highle language and losing that much performance。

Nowadays that is not really the case， in most cases compiler technology has improved a lot and the overall performance of systems has also improved to the point where it is relatively rare for people to directly write assembly language。

 which is why I am going to claim that these intermediate representations are not directly meant to be written or modified by human beings。

Now， in most cases， what a compiler does is it doesn't directly generate assembly language。

 it generates something else called an intermediate representation。

And this intermediate representation in a lot of cases does resemble assembly language。

 it has the same kind of structure right I mean you are loading data into registers。

 you are performing arithmetic operations， you are storing data back， you are branching and so on。

 but it is usually meant for some kind of an abstract virtual machine rather than the specific processor that you are targeting。

So that's the sense in which I'm grouping assembly language and intermediate representations together。

It is open to argument there could be people who claim that you know assembly language is very different from intermediate representations。

 but at least at a sufficiently high level of granularity I' am grouping them together and claiming that these are not really their primary purpose is not to be。

Written by human beings， although human beings can in general read and understand what is going on。

And we will in fact， be looking at a few examples of this moving forward。

Now usually what happens at this intermediate representation level is that we want to improve the program in some way。

 right you have， let's say a few assembly language instructions or intermediate representation instructions that have been created by your first step of compilation。

And now you have the idea that perhaps this could be improved in some way。

 perhaps there was a way to restructure it， generate another set of instructions。

 some kind of improvement could have been done。And this process is typically an iterative process what I mean by that is you take whatever has been generated the first time around。

You apply some optimizations right and the result is once again some kind of intermediate representation so rather than saying that you know you could sort of say that yes you go through multiple steps over here the instead the alternative is you just iterate on this until you are satisfied with the quality of the intermediate representation that you have obtained。

So this is essentially a form of multipas optimization and it's something that all compilers in general do。

And once they have finished that， there is a last stage which is sometimes called code generation。

 sometimes called code lowering， because in some sense。

 you know you're going from a high level language to a low level language。

 typically the machine code。And so you sometimes call it lowering。

The interesting thing about lowering is you could also。Target different kinds of。

Processors or you could actually even lower directly into some kind of hardware， right？

And the whole point over here is this intermediate representation is still something abstract。

 it does not correspond to an actual instruction set on a physical processor；

 what is being done here is the actual code generation which will run on which is capable of running on a physical processor。

So at this point， what you have is final machine code， which is basically a set of binary numbers。

And at this point， it is most definitely not meant for humans to either read or write。

Although you could probably， you know， take a few steps and try and translate it into a form that could be read。

あ。😮，You could potentially even directly write machine code。

 nothing fundamentally stops you from doing it， its just that that's not its purpose。

So the whole process of compilation is starting from something that is human readable。😊。

And going all the way down to the machine code， which is capable of running on a physical processor。

There are several steps that are involveddo here and right in this。

Set of lectures we are not really going to look at the process of compilation that's the subject of entire courses semester long courses right。

 but there are a few terms that are common in this area and that are worth understanding so that you get a better picture of what a compiler does and how you should approach the problem of what a compiler is。

One of the things， the first step that usually happens is something called parsing。

 and this is related to the so called syntax of the program。

You are probably familiar with the idea that a program is either syntactically correct or incorrect。

And what the syntax check does is it tells you whether you have actually， you know， for example。

 forgotten to close a certain parenthesesis or close cur braces properly。

Or if you have not put in a semicolon where it expects a semicolon or the order in which you have a few。

Arithmetic operations does not translate into something that it can actually implement right all of those are so called syntactic checks they are literally checking whether the order in which you have the different words in your program makes sense。

It does not tell you anything about the correctness of the program。

 it does not tell you anything about what the program is supposed to do all that it says is okay。

 this is the first check which tells us that at least the computer is able to read this program。

Now what it does in the process of reading the program is something called parsing。

 and that basically means breaking the input program into tokens where a token could be a word like a for or if or while。

Or it could be an open bracket or open parenthsesis， close parenthsesis。

 it could be an operator like plus or equal to or various other things。

 or it could be the name of a variable or the name of a function。So all of these things。

 the keywords such as for if function calls， operations and so on。

 are split up into separate tokens during the passing stage。

After that comes the process of applying semantics or assigning meaning to what it is that you are actually trying to do and what this actually says is that you are。

In some sense。Taking something like a for。Keyword。And converting it into something which could potentially be。

A representation of how this is supposed to execute in practice and typically this is at the intermediate representation level。

 So a combination of parsing and semantic analysis are already going to give you something which is at an intermediate representation for example。

 by this point， it is able to say that a for loop probably requires you to initialize a counter。

There should be some operation out there that actually increments the counter value。

 there should be an operation that compares that counter value against the end condition of the for loop。

And there's going to be a branch statement that actually performs the repetition of the loop or exits the loop。

So this intermediate representation。Could directly be in the assembly language of a physical processor more commonly today at least it is in some kind of intermediate representation and there are many different intermediate representations the Gcc compiler the new compiler collection for example has one form of intermediate representation and there is another。

Whole family of compilers， which fall under the broad。Project heading of LLVM。

 the low level virtual machine。Which。Uses LLVM IR， the LLVM intermediate representation。

 and this has actually turned out to be a very powerful tool in the study and construction of new compilers。

So there are other intermediate representations， pretty much anyone who is creating a compiler would need some kind of intermediate representation。

And it's quite possible to build your own representation if required。Now。What's next。

 we have got an intermediatemitent representation， but as I said。

 what you need to do is to iterate on that IR to optimize。

And typically you have some kind of goals when youre optimizing your code。

 one of them could be that you want your code to run fast。

Another optimization directive could be that you want to sort of minimize the memory that is used by this particular program that is getting created right so that could be different goals it is not always obvious that you always want the program to run as fast as possible there may be scenarios where the speed is only secondary and you actually want it to fit within the constraints that you have。

Now， after all of that you have done a bunch of optimizations you are still at the intermediate representation level。

 but then you need to generate the output code and the generation stage pretty much takes care of。

Creating machine code。Which is the binary values corresponding to the various instructions that are actually going to run on the final physical processor。

So there are a few things that you need to understand in the context of。啊。How to write programs？

In this course， we are not going to be writing assembly language directly。

 but there are a few instances where you probably need to be able to read a little bit of assembly language and get the picture of what it's trying to do。

Well be looking at more examples of that， but at a broad level what I want to talk about is。

What is it that assembly language actually consists of， right？At a very sort of basic level。

 the kind of things that a computer can do， the CPU of the computer can do。

broroadly follows in three categories right you have the so called arithmetic and logic operations that's sort of the bread and butter of what a CPU is supposed to do right literally computers are very good at doing arithmetic very fast。

But in order to do anything useful， they need to work on data。

 how do we get that data using load and store instructions， right？

As we have seen in multiple contexts， you don't want the CPU to directly try and add to numbers that are sitting in some kind of external memory。

 it becomes very slow when you try to access huge amounts of external memory all at one shot。

So the typical way that this is done is that you bring data in from outside from external memory。

Into a bunch of local storage registers， perform operations out there and then push them back into the outside world。

So the load store takes care of that part of it and then of course you have something called control flow which is you are executing a set of instructions but depending on some conditions perhaps you want to go and execute another set of instructions。

 this is what an if condition is for example。Or you could have a while loop。

 which basically says repeat a whole bunch of instructions several times until you。Again。

 hit some condition。Or a for loop， which pretty much does the same thing。

 but is maybe a bit more systematic in the sense that you know it's exactly for a fixed number of iterations usually。

Now， these are the three。Most common classes of instructions that you're going to find in any processor pretty much。

But apart from that every processor will also have a few special instructions right there are things that are used in order to perform socalled atomic operations things where you want to perform a series of complicated steps but you don't want any other changes being made to the system that could affect any other part of it during that time。

 so you want to sort of lock the system down make sure that you are the only one who has control over it。

 perform some operations and then release that lock right。

There are specific techniques that are used for doing this。

It has been very extensively studied in the context of distributed systems， again。

 well out of scope of what we can do in this course for the most part。

But there are usually some kind of hardware support。

 some special instructions provided by the hardware that allow you to do such things。

There are also a few other things such as， for example， changing the state of the system。

 right changing the state of the processor。And this is a slightly more subtle topic it actually relates to what is called privileged versus unprivileged modes of operation。

 it is not something that we will be getting into at this point。

 but there are things where you can actually change the behavior of the processor itself for，future定。

There are instructions that allow you to synchronize various kinds of things。

 synchronize between memory and the processor， synchronize between multiple different processors that are sort of cooperatively running together and so on。

 right？Now， all of this is to a large extent covered in the context of the reference manual for the arm processors。

In this particular case， we will be looking at the arm processors specifically。

 but there would be similar documentation as well as details for any other processor or instruction set that you are likely to encounter。

And of course， the thing to keep in mind over there is that。For the most part。

 the exact instruction set that you are working with may not really matter there are some instruction sets that are better at doing certain tasks than others。

But at some fundamental level， they are all in some sense， equally capable。

That does not mean that you can just you know throw away an arm processor and replace it directly with something else。

 but at least in terms of understanding how they work。

 pretty much most of them have very similar kinds of characteristics。

There are also registers right and so far our understanding of registers has simply been these are temporary storage used by the CPU in order to hold values from external memory while you are performing computations。

But in a real CPU， or at least especially in microcontrollers。

 there are a number of so called control and status registers。

And what these control and status registers do is that they allow you actually to write values into them。

 which can modify the behavior of the processor itself or of the system。

Or you could check for certain status or attributes of the system。

By reading values from those registers。So I mentioned briefly about privilegeed and unprivileged modes of execution。

 you can change the mode of execution by writing something into a register， Similarlyly， you could。

 for example， read a status register which can even give you something like the identification of the particular processor you are running on。

So these registers are not the typical registers that are used for computations。

 they are meant more for interacting with the environment。

 and therefore they are either control or status types registers and accessing them is also an important part of how you actually build large systems。

So this document is a PDF document that is readily available from the armM website。

 it is the technical reference manual for the cortex M4 series。

 so technical reference manuals generally give you a lot of detail about how a processor or a family of processors work in this case that family is the cortex M4 series from arm。

no。Why did I pick this well pretty much just as an example。

 there is nothing particularly special about the cortex M4 except that we do use it in， for example。

 the STM 32 series。And there are。Features are here that are common to a lot of other processor as well。

 What we will be looking at is a few of the terms in this manual that you should probably familiarize that you should familiarize yourself with。

 We will also be looking at a very high level at instructions that at what instructions look like。

 Now you are not expected at least as far as this course is concerned to completely learn the instructions set by heart。

 but on the other hand， it there will be a good payoff in terms of learning to interpret or to read the manual and understand how various instructions work。

 and that is something that you should be able to do。Well be taking the cortex M4 as an example。

 but hopefully it sets you up in such a way that pretty much picking up any other manual and looking at the instructions there you should at least be able to get an idea of what those instructions do。

So in the context of this particular manual， of course there are a lot of details which talk about the processor。

 the features of the processor and so on which we will briefly look at。

 but the important and the most important part over here is the socalled programmers model and that is something that I'll be talking a little bit more about in a short while。

So let's first start by looking at the。Part about the processor itself。so。

The introductory chapter where we talk about the processor itself。

 it just basically describes a little bit about what the processor is。

 it says that it's a low gate count， low interrupt latency。

 something that we haven't discussed yet and low cost debug again something that we have not talked about so far。

It is sort of describing to you the capabilities of the processor and also the motivation behind building such a processor。

 clearly low power is a very major part of it， but also low gate count。

 what is gate count it refers to the digital logic gates that are actually used in order to build this processor and low gate count is basically a proxy for saying that this is a small chip。

And an inexpensive chip， right it translates into inexpensive and small。The low power is a。Also。

 partly a side effect of being a small processor， but very much there are other aspects as well that are that go into the design of the system that allow you to actually make it low power。

There are some details about the kind of features that it has。

 It basically has a processor core e vector interrupt controller again。

 something that we'll be looking at a little bit later。

 but not really right now and also high performance bus interfaces， debug solutions。

 optional memory protection a floating point unit right all of these are things which。

The main thing that you really need at any point is the processor code。

The vector interrupt controller， the interrupt controller in general。

 is something that plays an important part in。Interction with the outside world。

The bus interfaces again， are useful for connecting different kinds of peripherals。

 therefore interacting with the outside world。Debug is something which is exclusively for the developer。

 it is something that you as a designer or a developer for such systems will make use of。

 but the end user is unlikely to even see such a thing。

The memory Protection unit plays a major role in what kind of programs can run on such a system。

And floating point。Again， makes a difference in terms of what kind of numerical computations you can do on such processes。

This figure that's on the screen right now again from chapter 2 of this document actually is a very busy picture。

 but it also tells you a lot about how a processing system works right as opposed to just the CPU core。

What you can see is that this block out here marked as cortex M4 or cortex M4F processor core。

Is actually what we normally think of as the CPU。If you were just a CPU designer pretty much this might be the end of the story。

 right， you focus all your optimizations right here。

And as you can see in a microcontroller design on the other hand。

 there are so many other things that the processor relatively speaking plays a small role or a small part conceptually it's not necessarily in terms of area right so these blocks do not represent the actual area occupied on the silicon or how big or how complicated these systems are to design。

 It's just the number and connectivity of the different modules that are present inside。

So as you can see there are a whole bunch of other things there is an interrupt controller as we mentioned。

 there could be a memory protection unit， there could be a trace。

 which is basically some kind of you know the watch point and trace which is。

Helps a debugging right there are and then there is of course。

 this bus matrix whose job as you can probably make out by looking at this picture is basically to connect the。

Processor and the memory with everything else in the system， right？So this is a sort of。

Typical picture of what the internals of a microcontroller look like。

What is it that you actually need to know about it though in order to program it is a slightly different story。

Chapter 3 of this document basically talks about the so called programmers model。

 what are the parts about the programmers model that you need to know about。

 let's look a little bit more into it。There are a few things out here which talk about the modes of operation and execution and as you can imagine。

 as you can see over here， the first thing that it says is the processor supports two modes of operation thread mode and handler mode。

And。In this， it can run either privileged or unprivileged code。

 and then there is also handler mode in which all code is privileged。こ。

Privileged code usually means that it is capable of making certain modifications to control and status registers that are not normally permitted。

And the reason for not permitting them is simply to prevent certain kinds of bugs or problems or security issues from arising in the system。

You are probably already familiar with how。Whether it's you know a Windows laptop or a Mac or Linux。

 there would be some kind of an administrative user login or a password that is required in order to do certain kinds of tasks right and the whole idea there is that there are certain changes or certain。

Things that do。Should not be doing unless you explicitly want。

Now a processor by itself does not know what an operating system is right when you design the processor you don't care what operating system is going to run on it。

 or at least you don't know ahead of time what operating system is going to run on it。

So all that a processor knows is that there should be some way of separating out privileged and unpririvileged instructions and those are the different mode and those are sort of supported by the different modes of operation that are present there。

There are also different states in which the processor can operate and。

Rather than calling a thumb state， I would just call it normal execution right where it just takes instructions one after the other。

 interprets them and executes them， interprets meaning it decodes what the instructions are and executes them。

But there is also something else called a debug state which basically you can induce by causing the processor to halt in some way and then by if you have certain kinds of extra connectivity to the processor。

 you can do things like examining the internals of the processor。

 examining the state of the bus and also making it sort of step forward in instruction by instruction。

哎。Now， with all of that out of the way， the one thing that I would like to actually spend a little time over here talking about is the instruction set itself。

 right？And there are a few specific aspects， like I said。

 the goal over here is not to teach you assembly language。

 it is to show you the kind of instructions that are there。

 but also to talk about a couple of extra features that you probably need to keep in mind when you are reading through an instruction set or trying to understand what a processor can do。

So as you can imagine there are a bunch of different types of instructions and it also there is documentation over here which talks about certain things like you know the number of cycles okay and this number of cycles is actually an important thing to understand basically what it's telling you is that。

If you have a processor， let's say running at 1 megahertz。

And if every instruction took one cycle to execute。

Then you straight away can say that I can run1 million instructions per second。Okay。

 that sounds good。The problem is in order to get to that kind of performance。

 we usually have to do something called pipelining inside the processor Pilining is a fairly involved concept so Im not getting into the details out here。

But at a very crude level， what it does is that it breaks each instruction into different parts。

And while one part of the processor is performing one part of one instruction。

 another part of the processor is performing another part of another instruction right so it sort of allows more than one instruction to be active in different parts of the processor at the same time。

It's a good way of making sure that the hardware in the processor is being used efficiently。

 and it's also a good way of getting higher throughput。

 the rate at which instructions are being processed。Now everything sounds good so far。

 but the flip side is pipelining has a problem which is especially if you need to branch that is you need to go to a different instruction or if some of your instructions are more complicated than others。

 its possible that the whole pipeline sort of comes to a halt right and you need to sort of take multiple cycles in order to finish those instructions and then you need to figure out okay how do I get other instructions in place and start executing。

So for the most part again you don't need to worry too much about what a pipeline refill means or what a barrier operation means and so on at least not right away。

 but it's good to sort of be able to look at the data down here and say okay how many cycles does each instruction take？

So。At a very broad level， what are the kinds of instructions that the processor has？It has。

 for example， things like move operations right and when you see an operation like this pretty much what you can understand from it is。

If I say move read up to it or not not read， sorry move Rd where Rd basically stands for the destination register。

 it's a common convention right so it just basically says it's a destination register。

And what it says is move。Into Rd。Op to now what is up to it could be another register。

Or it could be something called an immediate opera which is basically part of your instruction or something similar along those lines and what it says is each and every one of these basically takes one instruction one clock cycle。

Now， a special case of that is moving something into the so called PC。The PC， as well see later。

 stands for something called the program counter。And the program counter keeps track of where to get the next instruction from。

Now， moving something into PC by itself takes only one cycle the problem is you have now jumped to a new location in the address space or the memory space of your system。

 which means that you need to start fetching new instructions from there。

And what that means is your pipeline is now empty and therefore needs to be refilled and therefore the move something into PC instruction doesn't just stop with one ci it actually requires more than that。

So this is at a very high level right the what is important is that， for example。

 you can also see that adding。Something to a number right and then storing the result into another register。

 this also typically takes one cycle。And in fact， even if we need to create an address out here which is used for example。

 for pointers， it can be done pretty much in one cycle。

So these are the kinds of things that you need to understand when you are reading through an instruction set。

In order to just basically understand what's going on in there， right？Add subtract， multiply， divide。

 saturate， compare， logical， All of these are the so called Alu operations， right so as you can see。

 this is a very large part of what a processor does an entire page。

Of instructions is just devoted to different kinds of arithmetic and logic instructions。

And another large part corresponds to load instructions right so you have different ways of loading it turns out that the move instruction that we talked about was just sort of moving data around in registers。

But actually loading data from memory into a register。

 there are a whole bunch of different instructions that are capable of doing that as well。

An interesting thing that you will see over here is that the number of cycles required for loading is actually more it two cycles。

It is typically not one cycle like it was for the arithmetic operations。

 and part of this is simply the fact that accessing data from outside external memory or even if it is sort of onship memory is a bit more complicated than just performing an operation between two numbers sitting in registers。

Now y2 again that depends on your architecture its by no means guaranteed that every processor you consider will actually take two cycles for a load operation it might take one cycle if you are lucky or it might take considerably more than two if it is sort of highly optimized for other kinds of purposes。

Similarly， store operations also in this case for the Cortex S4 are designed to basically take two  cycles typically。

And there are also some push and pop operations， which once again are sort of。

Related to load and store and the interesting thing is you can actually have a push and a register list which actually says okay push a whole bunch of registers one after the other。

and what that means is basically take the values in those registers and save all of them into different locations in memory and all that the reference manual says is okay。

 if you have NS such registers it will take well end cyclists to do those plus one cycle for the overall push operation itself。

And。Let's leave aside semaphos and state changes for now I briefly talked about these。

 these are the socalled special instructions that are useful in specific contexts。

 but since we haven't really discussed anything about that so far I'm going to leave that aside for now。

What you can do is look at branches right and there are various types of branches so there are conditional branches unconditional branches branch with link which basically what it says is you。

Brannch to a new location， start executing instructions。

 but while doing that also save where you came from right take the from address that you jump from and save it somewhere so that you have a way of getting back。

And this is typically how functions are called， for example， you jump to a new location。

 execute a few instructions， and then jump back to where you came from。

So the important point is what we are seeing over hear this。these kind of instructions。

 so for example， something which basically says LDRRD and so on is basically what's called an assembly language mnemonic。

MN， E， M O N IC。A mnemonic is just an easy way for humans to remember what this stands for right and keep in mind what I said about assembly language you could at a pinch write assembly language but that is not its primary purpose right it's meant more for people to read and understand。

If necessary。it is primarily used as some kind of an intermediate。

 but if at all you need to look at assembly language。

 you should sort of be able to read it and understand what' is going on。

 which is why these mnemonics exist。So that sort of wraps up the main thing that I wanted to say with regard to the reference manual itself。

I would encourage you to at least take a look at it and try and understand a little bit more about what the kind of instructions are and we will be looking a little bit into some of the instructions at least like I said we do not expect you to learn all of these things by heart but on the other hand when you look at for example a branch condition out here and you see and you are told that it's an unconditional branch it should be possible to understand what exactly that means it basically says that you have a certain set of operations that have been performed up to a certain instruction and a branch is basically going to go to a new address。

Pick up instructions at a present over there and start executing those instructions。

And understanding this helps us to understand the compilation process itself。

So let's look a little bit deeper into what happens when you actually compile a program。

So the process of compiling a program。Is usually executed by actually just calling a。Exec I mean。

 you know， you have some kind of a Gcc or some kind of compiler of that sort。

 you give it a program as input and say， okay， go ahead and compile this right。

I have shown an example out here of one snippet of code。

Basically what I've done is I've written C code out here。It's a very trivial kind of function。

 all that it does is。It runs a for loop， right 100 times。It doesn't do anything with it。

So pretty much all that it does is it initializes this counter out here。

It then keeps incrementing the counter until such time that I becomes 100。So effectively。

 what we could say is that each time I call this function， I should find that。

A counter gets initialized。 There is something to increment the counter。

 There is something to check the value of the counter。 And finally， if the counter is more than。

99 right I exit the function okay now where would we use something like this we would not normally use something like this it is not a very efficient way of writing any kind of code but on the other hand you have already seen this for example when we were looking at how to make the LED blink in a microcontroller we did have a for loop which did nothing right。

So let's see what happens when we compile this。As I said。

 the first thing that the compiler will do is basically parse this right so it sees， for example。

 the word wide and sees that yes， this is the beginning of a function。

 It then sees test4 and makes an entry somewhere that says okay。

 there's a function with the name test4 that's being created。

It sees the opening parenthesis and the closing parenthesis pretty much discards them。

 but it also makes a note that this function does not have arguments。

Then it sees the opening cali brackets。 Please note that at any point or here。

 if it saw something that。Did not make sense， let's say that it saw a closing curly brace over here。

it would straight away give up and say syntax errorrup。

 it's not even going to proceed and try and compile the rest of the program for you。

 but in this case syntactically we are okay。So it sees this curly brackets once again it doesn't generate any intermediate representation for that。

 but it knows that this is the body of the function。Now it see the for loop and like I said。

 what what needs to happen in a for loop initialize a variable。Increment the variable， compare it。

 and then eventually get out of the loop。Now， what you see on the right over here is an equivalentent assembly language that I generated for this by basically typing in a few commands。

Gcc。Minus C， which is basically the compilation option and just gave it a function。

or rather a text file containing this C code in。Okay， it's fine。

 it will compile it because the dash C option given to Gcc tells it just compile。

 don't try and create an executable。 So even though we don't have a main function anywhere in this。

 it will still compile and create。An output。Now there is another set of instructions called object D。

Whi basically allows you to disassemble。A program right and what this assembly does is it basically takes the instructions that have been created。

The object code。And converts it back into an assembly language format that humans can read。Okay。

And that's pretty much what we are seeing out here。

You can notice a few things one of them is the fact that you know it starts out with this thing out here which basically is a hexarsmal number right you can see that because it basically goes 048 so far so good but then the next one is C it's not gray right。

And each of these numbers is basically a。You know， it's basically going up by four and the reason for that is because each of these things that you see out here is actually a 32 bit instruction or a4 byte instruction。

And what it says is that this particular instruction。

 the very first one that we have this E52 db004 that is a number which actually corresponds to an instruction what is the instruction it turns out that this hexsimmal number。

Is the binary representation of this instruction push FP。

Okay what does push Fp do like I said in this case what it does is that it actually saves the value of some register right。

 you don't need to know exactly what that is or why it is trying to save it at the moment right although in some sense what it does is you know usually what you will find is that whenever there is a push there is also a corresponding pop somewhere is basically all that it does is it is saving one particular value。

And then restoring it when it exits the function。But what' is important is this was a 32 bit value。

And therefore， it took four bytes and therefore， this first in first memory location contains。

These four bytes or other one memory， it's not one memory location， the first four memory。

 first four bytes in memory。Correspond to this， they are usually treated as one memory location starting at zero。

Okay。The next address where another instruction is present is not one。

Because the first four bytes were used for storing one instruction。And。

The programmers's model that we are working with is such that every bitete in memory is given a unique address。

therefore， we need to go to byte address4 over here and that gives us the second instruction。

Which translates into this thing add。F， B， S B 0， okay。no。

There are a lot of instructions out here you will see that you know it has basically created a whole bunch of assembly language instructions just for this loop out here。

What Im going to do is to try and identify what is the sort of crucial path that we have out here right and if you look through it you can sort of make out that what' is actually happening is that on this line marked C。

There is a move R 3 comma 0。Okay， and that actually corresponds to int I equal to0。 In other words。

 what we treated as。this。Variable called I right is actually being stored in the register r3。

It actually does something more than that because I is declared as an integer。

 it says I need to have some place in memory where this particular I is being stored。Okay。

 what does it do， where does it store it， it basically creates a location。

In the stack corresponding to this particular function， right。

 which is at location Fp minus 8 Fp is a pointer， it's called the frame pointer。

Right Fp minus8 is an address， it's a location somewhere in memmal。It takes the value r3。

Which we have just initialized to0， therefore it takes the value0。

And it stores it into the address location Fb minus 8。Thereby saying that Fp minus 8。

 that particular address corresponds to this variable that in our C program we called I。After that。

 it basically sort of jumps ahead right it basically says okay， jump to this location March 24。

Right now， why does it do that because of what exactly is happening out here。

 which is on line 24 we can or rather this address 24， what we can see is。

It once again takes the value from Fp minus8。And loads it into R 3。Now， this looks strange， right。

 I mean， I just took R three and。Sted it somewhere and the very next instruction seems to be okay。

 load that back into r 3。Why is that because it's reading the value of I now？😊，Okay。

 and this is something common that you will find in computers。

The fact that for a human being you know storing something into a memory location and then saying okay now give me that value back doesn't really make sense we would just optimize it and hey why did you even do it there or just you know I already have the data here I don't need to read it back that's not how a computer proceeds at least to start with it's going to say okay store it now that is I let me get the value of I back into a register。

ok。So line 24， in other words， or address 24 loads the value of Ie back into r 3。

It compares r3 against the number 99 that you can see over here。Okay。

And then if it is less than or equal， that is the BLE branch if less than or equal right so if r 3 was less than or equal to 99。

 it jumps to location 18。Or address number 8。Okay， what happens in address 18？

It once again loads in the value of i into r 3。It adds one。And then stores that value back into。

The location F p minus8。Right now。Effectively， hopefully by now you can see what is happening out here。

 the primary sort of useful work is adding one out here comparing with 99 and branching if the condition has not been satisfied that has effectively implemented your for loop。

But there are also a bunch of other instructions， the storing and loading which sort of seems redundant。

But is required because I wanted I to be a variable with a name。and that's basically in other words。

 this code that you see over here is a direct， very literal translation of whatever you wrote out here。

Okay。Now， therefore， this set of instructions that you see is essentially implementing the for loop。

 there are some parts out here that are doing initialization。And then finally， after all of that。

 when this branch condition is not satisfied， it means the branch the for loop is over。

 its done with。I have a couple of no operations out here。Ignore it for now。

 it actually corresponds to you know， it most likely corresponds to something related to how the architecture itself works。

 but I don't。Kow exactly why that is their it could be related to something called delay slots that are present in the CPU architecture。

 or it could be just to pad out the memory into a different address。Right。

But at this point basically you are done your function is completed what it does is it sort of restores the value of the function pointer。

 the frame pointer which you had pushed to safety over here。And then does something called a Bx。

 which is an unconditional branch。To LR LR being something called the link register。

Which basically says that it assumes that this particular。Peace of code was called by someone else。

Using something called a branch and link instruction right and the branch and link instruction would basically have saved that particular source address where it came from。

And by doing this BxLr， you jump back to where you came from。Okay。So。If you find this complicated。

 it doesn't matter。You this course is not about teaching you assembly language or about compilers。

 but you should be able to read through a set of assembly instructions and at least sort of make out。

Which are the important and non important parts of the code that you are dealing with。Okay。

As you can see over here， you can sort of identify from this where exactly the for loop is happening this part corresponds to some initialization。

 this part is getting out of the function， but there is some part out here that actually corresponds to a for loop。

It is useful to know that because then you can actually sort of gauge by looking at each of the reference manual how many cycles do each of these steps take and that in turn will tell you okay if I run this 100 times how many cycles is the whole loop going to take if I ran at 1 million times how many cycles is it going to take and based on that I can sort of estimate exactly how long I need to how many。

Cyes I need or how many， you know， how many counts I need to wait in order to get a delay of。

 let's say， one second。Yeah。So the whole of compilation proceeds in the same way right there is no difference at all in any other kind of compilation step that you perform ultimately it comes down to taking the code that you have written and breaking it into a set of instructions like this。

no。Hopefully at this point， most at least some of you， right。

 hopefully most of you have also realized that this function by itself is technically doing nothing。

Of course， in our case， we found that it was useful because it actually gave us a delay。

But from a computational point of view， nothing is happening in here。

So if a compiler was only looking at correctness， right if I call this function。

 what result should I get？I can pretty much straight away look at it and say there is no point in calling this function。

 right？It's a void， therefore， there is no return type。There is nothing being computed in here。

 there is nothing being modified anywhere there is of course some intermediate variable that gets created。

 but then that variable goes away when I exit the function。so。As a human being。

 I would probably look at this function and say， you know。

 I should be able to get it the whole function。😊，And it turns out that compilers can also do that to some extent at least。

 not maybe as well as humans who understand what the code is doing would be able to do it。

 but compilers can apply a series of socalled optimizations。In which in this present case。

 the optimizations would finally be able to sort of cancel out most of these instructions and say none of these have an impact on the outside world。

 and therefore they could all just be removed。And that is precisely， in fact。

 what happens when we use something called a minus 03 flag。有。The compiler for optimization。

 right literally this entire piece of code when compiled using minus03 translates into this one instruction in assembly。

What does the instruction do， it basically says go back where you came from。

just branch back to where you came from， don't save anything， don't create a variable。

 don't do any counting， don't do any comparisons， just branch back to where you came from youre done。

Okay， and of course， in a real large program where it encounters something of this sort。

 the compiler would actually be able to identify that even this jumping here and then jumping back was unnecessary and actually eliminate those instructions as well。

好。So。This whole business of optimization is something that is very effectively used by compilers in order to eliminate unnecessary code。

We already saw an example of what the unnecessary code is。 Now。

 the important thing and why optimization is done is that it is always better and more useful to compute something at compile time。

That is when you are compiling the program rather than at run time when the program is actually running on a system now why is that because the assumption for many programs and especially for embedded systems。

Is that you compile。Once， or at least rarely。But you then run that program thousands or possibly millions of times。

So it's worth putting in a lot of extra effort at compilation time to try and optimize or to get rid of unnecessary code。

Wwhichch will pay off in the long run by making your program more compact， faster。

 whatever it is that you needed as your know target for optimization。闹。

There are some things for example we already saw this case where the unnecessary code was completely eliminated from the system。

 but there are other kinds of optimizations which could be IA dependent the IA stands for the instruction set architecture in our case it is the arm cortex M4 it has a particular architecture associated with it right there is a specific name given to that ISA。

And there are certain instructions that are present in the arm cortex M4 that would not， for example。

 be present in Nx 86， right the Intel processor that you may have in your laptop。系。诶。牛。In fact。

 something that' is present on an arm cortex M4， there may be instructions that are actually not present on an arm cortex M0。

 for example， which is also from arm but a different family。嗯。Now。

It is possible that there are certain instructions that you could use in one particular family that do not exist in another。

 and therefore these optimizations or the kinds of instructions that you use or here would now become IA dependent。

 It might be possible to replace some complicated set of instructions with a single instruction in another family。

There are other optimizations that are actually architecture dependent or hardware dependent they basically depend on the overall system that you are building not just on the processor that you have right this could for example be related to how much cache memory you have what your memory organization is what the different components are that are available to you and so on right。

The bottom line is optimization is something which is trying to get to you know some kind of code that has better qualities than what you started with。

It is optional as we saw the basic compilation without any flags to it actually just took the for loop and translated it point by point into a set of SmL language instructions。

Which on further investigation could have been completely eliminated。

Right so it is not guaranteed that you know the compiler is always going to do optimizations its first step is to take your code and at least see whether it makes sense whether it can create a set of instructions for this only then does it look at whether it can optimize it and get create a better set of instructions for it。

Typically， optimizations are multipa。 What multipas means is that you take a pass at the。You。

 you run through the code once that's called one pass through the code。

 and then you do this multiple times each time generating a new intermediate representation。

Optimizations are typically also multi objective right usually you may have one particular objective which is I want to run as fast as possible or I want this code to be as small as possible。

But in reality， very often we don't have like exactly one objective。

 we want a combination of both I want it to be as small as possible provided that it runs within this much time or I want it to be as fast as possible provided it fits within the memory that I have available to me。

So there are typically multiple objectives that you are trying to satisfy at the same time and optimization plays a crucial role in getting all of that done。

Now a word about so called cross compilation right and this is a scenario where you have a host。

 the host in the context of running a program is where you are actually running the program。

In present instance， I am actually running all of these programs on an Intel desktop。

 which means it's the86 architecture， which means that if I actually wanted to run a compiler。

 it would be something a set of machine instructions which can run on this Intel processor。

But the point is a compiler by itself is just taking a text file as input and generating a set of numbers as output。

 it doesn't really care about which processor it' is running on。

 which means that I could actually choose a different target。

And use my X86 processor in order to generate an output。

That will finally be able to run on a different type of processor。In other words。

 it's entirely possible to take an X86 to run a program on an  X86 processor that generates machine code that is meant to run on an arm process。

What this means is that different Ias in general are not a problem right all that you care about is the final code generation stage。

The intermediate representations might even remain the same through all of them。

 but at the final code generation stage you can say， ay， I want this to run on an arm processor。

Or I want it to run on Intel or I want to run on an arm cortex family as opposed to a arm 64 bit processor family right all of those changes can be made and the same program may depending on what options you have available to you be able to generate different kinds of outputs for you。

That is the process of cross compilation， and it's something that we do all the time。When we。

 for example， use the STM 32 Q by D or。If you use the Ardueno environment。

 right what you are actually doing is running a program on your PC or laptop or Mac or whatever it is。



![](img/634c045cc79e3a835735c162dc9d636d_3.png)

Whi is a certain processor and generating machine code that will run on the Arduino。

 which is a completely different processor architecture。

Cs compilation means that you don't need to actually run your compilation process or generate your program on the final system on which it's going to run。

 and it's a very powerful tool and an essential tool when you are developing for em systems especially。



![](img/634c045cc79e3a835735c162dc9d636d_5.png)