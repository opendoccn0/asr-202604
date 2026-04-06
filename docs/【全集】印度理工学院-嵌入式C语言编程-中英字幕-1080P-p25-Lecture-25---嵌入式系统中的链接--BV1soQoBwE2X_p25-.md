# 【全集】印度理工学院-嵌入式C语言编程-中英字幕-1080P-p25-Lecture-25---嵌入式系统中的链接--BV1soQoBwE2X_p25-

![](img/9694740cd2bc44b420481b31ba6cbbfe_0.png)

![](img/9694740cd2bc44b420481b31ba6cbbfe_1.png)

So， assuming that we have。Managed to compile our program。

What usually gets created is a set of what are called dot O or object files。

And putting them all together in such a way that we can actually run it on a processor involves something else called the linking process。

Now。When a program is written， right， or more importantly when a program actually executes in the memory of a processor。

It is occupying a large amount of memory within the overall memory that's available to the processor。

And what we have out here is a breakdown of the main parts of a program that we need to be interested in we need to know about in terms of how exactly a system works。

 right？And all of these terms that you see over here， there is something called the text。

 which is the actual code that needs to run on a processor， right？

RO data and data which are basically the variables that are being variables or in some cases constants read only data that are used or declared as part of the program。

The there is one section called BSS which basically stands for block started by symbol it is some historical artifact why exactly it's called that way。

 but the practical matter is that the BSS basically stands for all uninitialized variables。

 things that don't need to have a value actually in the program itself that tells you what to initialize them too。

 but space needs to be allocated for them before the program can actually run。

So what's actually happening is that even though we created some object code， some dot or code。

 a set of assembly language instructions right similar to what we already saw as an example， right？

That by itself is not sufficient for a program to run。

The very minimum that I need to do is take those instructions and copy them into the text part of。

Whatever memory has been allocated for my program to run。

So that I now know that these are these instructions are available starting at some particular place in memory。

But apart from that， I have certain variables， right？And if they are sort of dynamic variables。

 their function local variables， they need to go into certain parts of the memory。

 which Im going to call us the stack。If I am using function calls like malloc in order to dynamically allocate areass。

 they go into the so called heap。If there are other variables that I declare and immediately initialize them to a known value or maybe their global variables。

 they go into the data segment。If there are others that are declared but not initialized。

 they go into the BSS in other words， as you can see over here。

 there is a lot of data management that I need to do in order to actually run a program just the instructions alone are a small part of the overall program。

What has to happen is that I need to take this machine code that I generated。

 which is a set of instructions。And modify it in such a way that for example， you know， the branches。

 the function calls and so on。Are all modified slightly so that they actually refer to physical addresses that are present within the system。

And not just some logical addresses that I have in my program now， why is this needed。

 Because when I actually create a program， I do not know the actual physical addresses at which they are going to recite。

Or even。which particular member of the Arcortex family I may be running on because the instruction set by itself is usually sort of compatible with multiple different variants of the family。

 it's possible that I am not exactly running it on the same thing for which I compiled it to start off。

So given all of that background， it becomes clear that there are two things that we need to do。

 one is that at compilation time itself。I may need to sort of take multiple different。

Object files which contain different functions and put them together systematically to create a larger program。

And then at actual runtime， I may need to sort of make sure that I load them into memory in a proper way so that they can all。

Do their work。And the code can execute while making use of the data that is present in all the other different parts of the memory。

Now， in order to understand what exactly the linking process does。

 it's important to know that there are typically libraries。

That are present in every system and a library in the context of a programming system or a computer system is basically a collection of pre compileed code。

In the context of C right we have when we start writing a program we straight away assume that we can use functions like printf scanf putes and so on right while and4 of course are keywords of the language they are not function calls。

There is actually。The compiler takes care of generating code corresponding to while and4 and so on。

But printf is not a keyword， right it is something which is actually a separate function that has been defined somewhere。

And when you call Prif， you are actually performing a function call。

And what has to happen in that context is that。Program has to create space for a new function。

It has to basically set up the stack， set up the variables required by that function。

 the arguments of that function， and then it has to perform a branch to the place where the code corresponding to that function is。

Now， when we write a program， we don't write the entire machine code or even the instructions for how to actually implement print。

what ends up happening is that we just call printer and we assume that somebody has taken care of defining it for us that is part of the so called standard library。

Similarly， there may be certain other functions like sine。

 cosine network related functions and so on， which again we assume are available。

 but maybe sort of specialized things that are not part of the standard library standard C runtime。

And these kind of specialized instructions can also be included into our code。

 usually we need to provide some kind of extra flag or an option out there to link that code into our program。

So， what that means in other words is just the compilation step that we talked about which takes our code。

 what we wrote and converts it into object code， assembly language or object binaries right is only one small part of the process you then need to link that together with a whole bunch of other libraries out here。

And generate a larger。Binary code once again， right。

 but which contains a lot more detail than what you started。The idea over here of course。

 is for the most part， to reuse existing code。Each and every person who writes a program for a processor should not have to reinvent the wheel。

And rewrite， for example， how to create the printf function。or for that matter。

 even the sine of cosine functions and so on， it should be possible to reuse code that somebody else has already written and optimized for the system that you have。

So what the linking process does， it basically takes user code， which you have written。Library code。

 which。Could be， for example， sine cosine which you have linked in explicitly using the minus LM flag to include the math library。

And certain other libraries that are part of what' is called the OS runtime OS is the operating system right and it basically creates something called the runtime which is again a set of libraries a set of functions that have been precompiled and are ready for you to use。

What the linking process does is it takes all of these together。And creates a single。

Object or a binary image。which is something that the system that you are trying to use in order to run knows how to deal with。

 it knows what to do with this particular set of files right and how to actually load it into memory in such a way that it can now get executed as a program。

So in order to do this linking process we need to actually specify some information and what I'm going to do now is to show you something called a linker script right so this particular file that I have got open on the screen over here is something called a linker script right as you can see this is basically。



![](img/9694740cd2bc44b420481b31ba6cbbfe_3.png)

It is it was created for the STm 32。The cube ID that is used over there and it also gives you a little bit more information saying that it's a linker script for the third STm 32 c031。

Member of the family right now similar to what you have in C programs this thing and thing starting with a slash star and all of these lines after it until you end up with a star slash again is basically comments right so everything that you are seeing out here is basically a set of comments that are explaining what this script is about。

And。The good thing about it is it basically means that。

 you know all of this is primarily there for documentation it's telling you a little bit more about the copyright it tells you a bit more about。

What the context of this particular script is and so on， but what we are interested in， of course。

 is the actual script itself， right？And you can。This is not。

A language that is easy to understand like like C or other kinds of programming languages。

It is in fact not even a complete programming language， it is not meant for writing programs。

 right it is meant for specifying a memory layout。And why is it that you need to know about a linker script right because there are pieces of information out here that tell you a lot about how the memory inside the system is going to be used。

Right。And in certain cases， especially when you are dealing with highly resource constrained microprocessors or microcontrollers。

 this information becomes important， it sort of tells you whether or not your program can even fit within memory and if it does not fit within memory。

 what are the things you can do in order to change that and possibly make it fit。ok。

It specifyifies something called the entry point， which。

The entry point is basically telling you about what is the function that is present in your entire code。

To which the。System， whether it's the operating system or whether it is something else that is actually causing this program to get loaded and run in this on the actual processor needs to。

Initialize the program counter， okay。Reset handler in this context basically refers to a function。

Right。Who wrote this function， you could write it if necessary， but in general。

 this is something that is written as part of the run。

 which are a bunch of other functions that get added on to whatever code you write。And finally。

 an executable is created。So there is some function called a reset handler and what this says is that when you are actually going to be executing this program。

 reset handler is the point at which the system is supposed to start。

It has a few other pieces of information such as the you know the size of the stack what to do with the socalled heap and stack and so on for the most part again you don't really need to worry about these things。

 but there are interesting things which basically say that for example the minimum size of the heap and the minimum size of the stack are。

This much right so what is 0 x20 it iss a x additional number。

So0 x200 in this case probably is a value of around 512 bytes right all that it iss saying is the minimum heap size is 512 bytes。

This is really small， right I mean， typically when we do malllos for usually thousands of bytes。

 So if you have only no half a kilobyte of space， then you probably can't really allocate any significant amount of。

Dymic areas right， but keep in mind that this is just the minimum requirement all it says is that if you don't even have this much you are likely to run into problems when。

You actually try to execute the program， which means that the linker itself will sort of give up and。

Fail if you are trying to generate a program where there isn't even that much memory。Now。

 how could that happen well， because of the fact that the linker's job is also to take all the other code that you as well as the operating system runtime and so on are providing and to put them into the text part of your。

Memory layout。Create all the initialized data variables。

 uninitialized data variables and so on and set apart space for those and then finally say okay。

 this is where the heap is going to be and then the stack。

Right so these kind of minimum values are more sort of sanity check saying that if you don't even have this much。

 it's not going to run at all， right？And now here is the interesting part it basically tells you a little bit about the actual memory that is present inside the arm cortex。

 the STm 32 series。And these numbers are actually telling you something very specific it basically says that there is there are two types of memory。

 one of them is called the。😊，One part of memory is the Ram， which。

Is what we usually think of as the actual readr part of memory and as you can see over here it actually specifies that it is X R W。

 What does that mean it means that。Courode that the numbers that are present here can be treated as instructions and executed if necessary。

That is what the x stands for。The R means you can read it and W means you can also write it。

There is also another part of memory called flash， which is not meant to be written； it's only R and。

Okay。It also says what the origin addresses of those locations are right so for example。

 it says that by starting at this particular address， which is。Two followed by seven zeros of x。

You are basically going to be addressing the Ram。and if you remember our discussions of memory maps。

 basically what it says is that the Ram starts at this particular origin address and it has a length of 12 kilobytes or。

12 into 1024 addresses。Flash on the other hand has a different starting address right it is 8 followed by 6 zeros in this case and a length of 32 kilobytes。

So effectively what it says in other words is that when you are finally creating the program that is going to be run installed into the main memory。

 you need to take these numbers into account the flash needs to start from this place so your code should be written such that it actually starts from the beginning of flash and occupies a certain place in memory。

And then there would be something else which actually takes care of the fact that when you're running it。

 perhaps the variables that you need cannot be in flash because you can't write into them。

They need to actually be loaded into Ram。All of that is specified as part of this linker script that we have over here。

And that happens in the so called sections that we are seeing below right so what are these sections basically if we go down over here。

Let us ignore this part about IR vectors for now， but the first thing that you can see in this comment is that this is basically some startup code okay。

 it sort of tells you。How to actually initialize the processor。

 this is something which usually you as the inducer are unlikely to write unless you are actually designing a new processor or a new kind of system。

And this code basically needs to go and set in the flash memory。

And now we can see those words that we talked about earlier。

 the dot text right so the text is basically going to be where the program code goes and this goes into flash。

喂。😊，And there are a bunch of things which sort of talk about how the alignment should be and what are the other kinds of things to do over here for the most part。

 just ignore it， right？What is important is that it basically says there is such a section and that it goes into the flash memory。

系。After that， there is also the read only data， which once again also goes into the flash memory。

Right。There are a few other sections like pre initialized arrays and so on which we are going to sort of ignore for now there can be many different sections that you create as part of a linker script。

Right。And。What is interesting for us， though， is。That there is this part which says that there is a dot data right。

 which is another one of the sections that we talked about earlier。And that needs to go into Ram。

Right。😊，But it also starts off by being in flash so in other words it basically gets copied from the flash into the Ram right so there is to be something that needs to there has to be some initialization code that is going to take it from the flash where the initialization values are present。

And put it。Into some location in Ram。So what does this mean it means that the dot data will basically be assigned some kind of addresses which are in the RA area of manual。

So if you ever declare a pointer over there and you try to look at the value corresponding to a pointer that you have。

 you will find that it corresponds to the RA part of memory。And then once again。

 you have the uninitialized data which goes straight into Ram it does not have to even be in flash simply because there are no initialization values that you need to load all that it iss telling you is if there are variables that have been defined。

But not initialized， you have not specified what the value is going to be。

 they then need to have space set apart for them in the Ram。And that's all that you need to do。

 you don't need to actually initialize them to any known values。

 at least not as far as the linker is concerned。系。And then finally， you have the。

Heap and the stack which are also going to end up in the Ram right and what it does is it basically does uses as those values that you specified the minimum heap size and the minimum stack size。

In order to make sure that there is something out here that there is enough space for what。

YouFor at least creating。A minimuminimum sized heap as well as stack that the program can then use in order to execute。

so。Once again， what does this linker script do right if we go back and look at this diagram out here what it has specified for you is to say that this part of it the text should start from the beginning of flash in other words the address 8 followed by 6 zeros。

How much space should it occupy well that depends on how big your program is so the linker is going to take all the code from your program as well as all your other the see the runtime functions and so on like printf and various other things that you might be using right and put all of them together。

Into the flash part of memory。哎。Read only data can also go into flash this data which is initialized variables has to be in flash because I need to know what values to initialize them to。

 but at some point is going to get copied over into Ram。

The other parts of it such as the BSS and the heap and stack and so on go directly into Ram。

 the linker just needs to know that I need to create space for these right not necessarily to actually just run them from flash。

Okay， so。If you do encounter a linker script and at some point as you go through embedded systems development。

 it is very likely that you will need to sort of be able to interpret them and possibly modify them these are this is what is being done by the linker script right it sort of specifies the memory layout。

The actual program called the linker then goes ahead and takes all of this and creates a final executable file which satisfies all of these conditions。

As an example of that。

![](img/9694740cd2bc44b420481b31ba6cbbfe_5.png)

嗯。So， as an example of the final output that gets generated after linking process right what is usually generated is something called an e file e stands for the extensible linker format right so clearly it is the output of the linking process and what is done in this particular case is that we basically have taken the code that we wrote。

As well as a bunch of other。Functions right， and created a final executable。Now， in this case。

 the code that I'm going to show you the final executable for corresponds to the code that we used when we wrote the C program for the blinking LED。

系。The code itself， we can take a brief look at it。So， the code that we are looking at。

To see what the final L file looks like is the code that we use in order to make this LED blink right and as you would recall it basically consists of。

Two primary functions， there is something called the init GPIO。Right。

 whose job was to initialize certain GPIO variables and then there was another function called toggle pin right whose function is basically to toggle the pin connected to the LED。

The main function by itself basically calls in GPIO and then basically goes into a for loop where there is a delay。

Followed by toggling the pain。喂。Now。What I'm going to show you is what happens when this code is compiled and finally linked in order to create a target executable。



![](img/9694740cd2bc44b420481b31ba6cbbfe_7.png)

Right。So the first thing is the result of the compilation， right the command that I use over here is。

OBj dump right but you can see that the command that I'm actually typing is arm none EA B dash Oj dump now that's because the OBj dump command by default refers to what I am actually using on。

My system， which in this case happens to be an X86 based processor。

So I need to specify that I want an object dump program which can understand arm assembly language and can do an object dump for that don't worry too much about what the nun and the EABI stand for they are part or they basically refer to the fact that there is no operating system involved over here but what is important for us is that it is able to disassemble this minus D flag stands for disassemble。

An object file in this case， main。0。So， when I look at the result of disassembling in this way。

 what ends up happening is that I can see that you know it basically tells me that this is the disassembly of the dot text。

Part of this particular program， and in fact， it sort of breaks it up and says that there's a dot text dot in it GPIU。

Which has been given a label in a GPIO。And if you look it， you'll notice that， you know。

 it starts from address location number zero and gives you a bunch of instructions out here。Okay。

 it also tells you what those instructions are， there are some move instructions LSLs stands for a left shift。

LDR is to load something from load into register from memory。And is basically an and operation。

And if you look carefully through this， what you will。

Be able to do is that you can actually identify that this basically corresponds to the masking operations that we applied in the init GPPu that's where the and operation is coming in so if you look carefully you can find out exactly what it is that was being done in terms of the masking operation and how it is that we are able to select a specific bit and mask out。

Okay。Now。As you go further down， you will find that there is another section which is called the dot text do toggle pin。

The operations so there are similar， there is something which moves something into a register。

 there are some shifts and which is basically bit masking。There is a B， Is。

Assembly language instruction， which is basically a bit clear， which is used in order to clear or。

Set to0 a particular bit value right so rather than doing masking in this case。

 what it does is it explicitly just converts a particular bit value into 0。

Or it can use it in order to set something else to one。no。

One thing you should notice over here is look at the addresses that are there for to pin out here once again it starts from 0。

which doesn't seem quite right because after all， we already had another function called innate GPIO which also started from0。

 I can't have both functions starting from0。The and finally I find that I also have a dot text dot main which once again starts from0 right and has a bunch of instructions which if I look carefully at it I can sort of interpret that you know this is first calling any GPIO then it' is calling toggle pin then it' is running a for loop and once the for loop has completed right it is actually going to go ahead and call toggle pin again all in an endless loop。

Okay， but。And so it looks good basically you know， the code that I wrote seems to have got translated into a bunch of assembly language instructions that I can at least identify and you know。

 they sort of seem to make sense in terms of what I wanted to do。

The problem is all of them seem to be at address location number 0。Right。So what do I do about that。

 that's where the linker comes in。And what we can see is that it has actually created a final file called an ELF file。

And if I run the same command， which is the OBj dump。Directly on this file。

 which is called the ELF file out here。And let's take a look at the result。Now。

 suddenly it starts to look a little different。 One of the messages says disassembly of the section dot text。

 it no longer says dot text dot function name。 In other words。

 it has already created one dot text corresponding to the entire。嗯。Program that we want。

The other interesting thing is you will notice that the addresses are now looking a little different it starts from address 8。

Followed by all these zeros and then something c 0 Okay， why not from 80，0。

 because the first few instructions are used for certain other things in order to actually have some。

Some data corresponding to interrupts and various other things。啊。

But now the addresses actually seem to have got resolved and are no longer just sort of local to each individual function。

 but more importantly you can see that there are some functions here that I don。

Recall writing and it turns out that all of these functions are part of the runtime and are automatically included by the linker。

If you go through it， you will find that there are a whole lot of them right until I finally come to my in GPIO function。

Then I have my toggle pin function and you can see now that， you know。

 each one of these has got a very precise location in memory， right？

The main function also has its own address that has been assigned to it， right？And after that。

 suddenly I have a whole bunch of other functions again， some handlers。

 some other thing which is the Inc tick GPIO EXTI， there's something called system in it。

 all of these are actually functions。There were those functions defined as part of the C runtime。

And the linker automatically takes all of those functions as part of the runtime and combines them together into one final executable which is what you see over here。

 it knows the order in which to put put them together you can specify that order as if you are explicitly calling the linker except that usually we just call the Gcc compiler and one of the steps that it does is to also call the linker and tell it okay create the final ELF executable for me。

So what you can see over here is that now this seems to have a lot more detail it has in fact got everything right up to the point where there is the final the finish part of the code which tells it that you know this is also at some part of the flash memory。

And basically contains everything that is required for this program to run。Which means at this point。

 I should actually be able to take this L file and somehow load it into the memory。Of my system。

Jump to location 800 whatever it is， and from there onwards I should find that there are instructions that I can actually execute which will actually run my entire program for me。

ok。So the linking process in other words， has created something which。Can finally， sort of， you know。

Take。Be taken and put into the memory of the system。

And should hopefully run the way that we expect the program to。



![](img/9694740cd2bc44b420481b31ba6cbbfe_9.png)

Now。There is just one question that' is left as far as the linking process is concerned。

 we know that the linker can create an executable binary file which contains all the instructions that we need along with information about which addresses they need to be placed at。

But somebody or something still has to take those things and put them into the actual physical locations in memory and that is usually done by something called the loader right。

The command that is used in Linux systems， at least is usually something called Ld。

 which works as a combined linker plus loader， it creates the linked file for you。

But also at runtime， that is when the operating system actually invokes a program。

It also takes care of loading that program into memory。没。

When you have an operating system like Linux or Windows or Macs。

They take care of loading the program into memory。When I type in a command or I double click on a program。

 what's actually happening behind the scenes is the executable content。

 the L file corresponding to that program is first read from disk。

And some part of my operating system， which is。Related to the loader that I have。

Takes the different parts of that L file。And puts it into different parts and memory right so that I have allocated enough space for it and once I have done that that loader jumps to the first instruction present in that first memory location and says okay。

 now you take over。Okay at least this is the story at a sufficiently high level of abstraction there are details over there that you can only get into when you start to understand what operating systems do。

 but to a good first approximation this is actually what happens when you try to run a program。



![](img/9694740cd2bc44b420481b31ba6cbbfe_11.png)

![](img/9694740cd2bc44b420481b31ba6cbbfe_12.png)