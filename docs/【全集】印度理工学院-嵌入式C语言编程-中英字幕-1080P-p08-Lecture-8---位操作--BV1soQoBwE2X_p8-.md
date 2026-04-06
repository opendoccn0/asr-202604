# 【全集】印度理工学院-嵌入式C语言编程-中英字幕-1080P-p08-Lecture-8---位操作--BV1soQoBwE2X_p8-

![](img/e69ee8d08cf954df2b97498c842d6e91_0.png)

![](img/e69ee8d08cf954df2b97498c842d6e91_1.png)

So far we have been talking about how memory gets allocated and the different factors that we need to keep in mind while looking at how to manage memory。

 but a very important part of what we do in a lot of embedded programming is whats called bit manipulation this is important from the point of view of the fact that embedded systems are often directly controlling different kinds of hardware。

And there is also a concept of something called an atomic operation that we need to keep in mind when we are actually trying to modify bits in various locations either in memory or in IO peripherals。

So。Why do we need to manipulate bits right bit manipulation is something which in a regular course in C you might come across at some point but is not going to be one of the main focus areas it is not a terribly important thing right yes you are mostly dealing with numbers but you are probably thinking in terms of vintagetegers of floating point numbers and directly manipulating the bits in memory is not a very common occurrence in regular C code。

Embitd systems， on the other hand。Rely on this accessivity。

And part of the reason for that is we are directly trying to control hardware units and literally a single bit。

😊，Either in a register inside a CPU or mapped onto the peripheral memory of a CPU can actually act as a switch or a control signal that can enable or disable different kinds of logic。

Right。Now。That's fine it basically what we are trying to say in other words is that em systems need to directly be able to set or clear different single individual wires right the problem is that inside a CPU。

I'm usually dealing with words that are either 8 bits or 16 bit or 32 bits。

 they are fixed by the design of the CPU and don't make it particularly easy to either set or clear individual bits inside that 16 bit chunk。

Okay。So。What usually happens is very often we end up having what are called status registers。

 for example， where multiple different bits are grouped together and you need to read through the data sheet and find out okay you know if this bit is set it means something if this other bit is set it means something else。

 if a third bit is set it means something else。If I modify one of the bits over here it will turn on some feature row there。

 if I modify another bit it will turn on or turn off some other feature somewhere else so we group them together in some way that is convenient for us。

But。The point is that actually manipulating individual bits is there then not very trivial or easy。

There are standard sort of template codes that we use in order to actually do this and we are going to look at a few examples of that。

The simplest and most straightforward example is lets say that we have an8 bit word out here right so B7 to b0 is an8 bit word it has b7 b6 up to b0。

And this is stored， let's say， somewhere inside。AMe location。Of some embed system。

 or it could actually even be directly inside or register inside the CPU。

Or it could also correspond to a register or a memory location。

 which is actually a sort of pseudo memory location。 It actually corresponds to。An input output port。

 something which is actually connected to a set of wires outside。

How that gets implemented is actually part of how digital logic implements the interfacing between a CPU and the outside world。

 it is not something we can go into detail in this course。

But is relatively straightforward and easy to understand once you understand the fundamentals of how the digital logic works and is well worth understanding。

 even if you are primarily looking at it from the software point of view。Okay。

 so we will not get into the details of how it is implemented what matters is it is possible that this 8 bit register actually corresponds to a memory location。

Or a memory address， which is not a physical memory location。

 but actually corresponds to some external port or a peripheral that we want to modify。Anyway。

 the point is initially， let' us assume that this value 1101。

0011 is the binary value stored in this8 bit register。

And what I want to do is to change the value of b3 from 0 to 1。Yeah。

And I want to do this completely using。C。Now， what we do in that case is I first need to get the old value which was there in this8 bit register。

I am then going to set this bit to one。And store the new data。Back into the register。Okay。

 how does that look in a language like C， I first need to create something called a bit mask。So。

 this concept of a bit mask is very important， it is something that will keep coming out repeatedly when we are doing this bit manipulation。

😊，In this context， the bitmask basically says it is。The number one。

Left shifted so this less than less than is a left shift operation right by the bit position where bit position in this case would be 3 because I want to set the bit 3。

If I set bit position to 0， it would basically be  one left shift by 0。

 which would basically result in a 1 over here， it wouldn't shift at all。

1 left shifted by one would come here， one left shifted by two would come here and so on right so one left shifted by3 in this case will have。

Three zeros after the one。오케이？Now， what I do is I first take the old value of data。

I read it right so anything which is on the right hand side of this equals sign。

 it means I have to first read this value possibly into some temporary storage register。

Then I take this bit mask， one left shift by  three。And I apply this operation。

 which is the or operation， the logical or operation。

What does our operation do one or with  one is 1， one or with  one is 10 or with 0 is 0。

But here0 oddd with 1， right corresponding to this becomes 1。

All the others remain the same one odd with 10 with01 odd with 11 odd with 1 so sorry let me just rephrase that last part what we are doing here is we first read in the value of data。

We get this。Eightbit。Number 1101，0011， we have got it into some internal register， let's say。

And now I take my bit mask， which is this value of all zeros and 10，0，0 okay。Now。

 if I take a bit twice or of the operations， what I get is one or with 0。The result comes out as one。

This one is odd with the second0。The 0 is oddd with a third 0， so one ord with0 gives me1。

0 ord with0 gives me 0。 That's what comes into this place。

 but in this location B3 alone0 is oddd with 1。And what comes out is a1 node here。

So I'm starting out with this。I or it with this and I get this as the result。

This is an example of bit manipulation where we are setting an individual bit inside a particular value。

Okay。What are the other things that we can do we can clear a bit right so clearing a bit。

 lets take the example of bit 4。Okay케ー。Let's say that I want to clear it that is I wanted to change from 1 to0 while all the other bits remain exactly the same as before none of them should change。

😊，Okay。How do I make sure that a bit does not change in value well。

 the easy way to do it would be to say。If it was a1， I need it to remain as a one。If it was a0。

 I need it to remain as a0。Okay， so what we do is we sort of create an inverted bit mask right where I say that I will first take my one left shift to the position where I want to make the change。

So left shift by four in this case。And then I negate it or I take the complement of whatever I have got here wherever I have zeros I replace them with ones and wherever I have once I replace them with zero so I end up getting this sequence of bits。

😊，Now， let's see what happens if I do this， I take b0。And I and itideoological and operation。

I end it with the one。So one ended with one will give me a one。

The second one ended with one will also give me a one。This zero。Anded with a 1 will give me a 0。

It does not change the value。Okay， what does change is that when there was a one over here？

It will force it to a0。Now you might be wondering okay。

 why did I have to do all of this right Could't I have just audit or done something else not quite because you want to make sure that all of these the places where the bitm is。

1。Are left unchanged。😡，Whereas this one is forced to 0。

 the only way to force the output of a end gate to 0 is that your second input actually has to be0。

So we force whatever the value of b4 was whether it was 0 or whether it was 1 it gets forced to 0 at the end；

 that is what we mean by clearing a bit， even if it was0 to start with it would end up being 0 at the end。

Okay。Now， we could go further and say， I will toggle a bit， what does toggling mean？If it was a0。

 I wanted to convert to a 1。But if it was a 1， I wanted to convert to a 0。Okay。

 now how do I do that the same story we create a bit mask。Sorry， this should actually be corrected。

This bit mask is not quite right。It should be。One in location number， Okay， location here。Yeah。

 this is what the bitmask should look like right there' is a one and then two zeros after that。

Allright， so once we have that， I can now do an XR operation， an exclusiveor。😊。

How does exort work a one exhor with a 0？Gives me the same one itself。

A0 exhor with a0 gives me back0。But if I had a0 over here and I exhort it with  one， I'll get a 1。

But if b5 had the value 1。And I exhor it with one。One exhord with  one will give me a0。Okay。So。

 all of this obviously assumes that you are familiar with the basics of Boolean logic right which you should be at this point but obviously it is not doing anything very complicated。

 this is not some you know sophisticated application of the laws of Boolean logic it is just a very simple kind of computation where I use or in order to set a value to one。

I use and in order to force a value to 0 when I want to。

 I use x or to switch the value if it was a 0， make it 1 if it was a 1， make it 0。

So all of these can be used to directly manipulate individual bits in a system。Now。

 one other thing that is very useful。And does not actually involve changing the value of a bit is just to check if a particular bit is set or not。

What does that mean， lets say that I have managed to read this back from some kind of a status register。

But I dont really care about the values of bits 10，47，2 and so on；

 I only care about bit 6 I want to know whether it was set or not。

How do I check that similar to how we did with the first case right we create a bit mask right once again this thing should be。

Yeah。The bit masks should have a one at the position that we are interested in checking。

And what we do is。We now have a bitmask which looks like this01 and all zeros。

I want to use this bit mask to get rid of every bit other than the one that I'm interested in。So。

 what should I do， I end it with the data that I am trying to compare against okay that guarantees that anything corresponding to these zeros gets pushed to  zero。

But if there was a one in bit position number 6， that would survive into my final result。

 but if it was 0， it would remain a 0。So， what do I do， I basically check， I take the data。

 I end it with my bit mask and check if the result is 0。If it's 0。

 it meant that the bit in position number6 was actually0。If it is not 0。

 it means that the result I got is this01 something。

 I don't care what the result is all that I care is that it is not 0。Okay， so in this way。

 I can also check a particular bit and find out whether it has been set or not。😊。

Examples of where this gets used in practice， one of them is for example to turn LEDs on or off right so for example I could have something where I say I have a particular memory location。

And this use of the word volatile is something that we will you know be using quite a lot in emirage systems。

 it basically says I can use a pointer in order to directly update a particular memory location。

And by using this thing， this particular notation， which is star ODR。

Or equal to that is star OR is equal to star OR or with one less than less than LED pin。

 it allows us to set the bit corresponding to the LED。

The other one is and equal to which allows us to clear the bit so I can turn an individual LED on or off。

By directly manipulating a particular bit within a given register。Similarly。

 I could use it to check whether a particular button has been pressed I read from a register that has。

32 bits。I pull out one of those bits by doing this ending with the one less and less than button pin。

And check whether the result is。True or not， that is it 0 or not， if it is non0。

 I return the value 1 and if it is0， I return the value 0。

Now one thing that you might notice over here is that there is a possibility of something called a race condition right it is not an obvious thing to keep in mind unless you are already familiar with the concept of you know multi multi。

Processing or things where there are multiple writers to a particular。Pin or a particular value。Now。

 basically what I'm trying to say over here is lets say that I have a register with which I am reading in a sum value data。

 right？At this point in time， there is some instruction that reads the value from data and puts it into some temporary register inside the CPU。

Then there is something else which actually creates this bitm or it updates that register。

And then there would be a store operation which actually rotate it back into the location where it was。

The point is there are a finite number of clock cycles between the time that I read the data and that I am writing the new value back out。

During this time， it is possible， especially when you are interfacing with the outside world where other things could be connected to the pins that you are looking at that something else has actually changed the value of data。

And the bit that you thought was not set has actually been set to some other value。

Especially lets say that if you are trying to toggle it， for example。

 you might find that you were toggling it under the assumption that it was 0。

 but it turns out that it had actually changed to one in the meantime。

 there could be scenarios where something of that sort could happen which。

It depends entirely on what kind of hardware you are creating。

 but it can lead to problems if you are not careful with it。

So this requires what is called an atomic operation。

 an atomic operation allows you to do something called a read。Followed by modify and write。

 that is I read the value of data。I modify it and I write it back。

As one unitary operation which does not allow any other changes to data in between。Okay。

Now it's not possible to do this directly in software。

 you need some kind of support from the hardware to guarantee that nothing can change the data in between your reading。

 modifying and writing。So there is hardware support required on the CPU side。

 but this is a common enough requirement in many scenarios that most CPUs provide some way by which you can do these kind of atomic operations。

It turns out that in the context of the arm cortex processor。

 which we will sort of be relying on for most of this course。

There is something specific called big banding， right？

What bit banding does is it basically allows us to take one single address in the original memory。

And it gives us 32 addresses in the bitbanded memory corresponding to one address out here。

One address in the original memory usually corresponds to a 32 bit word。

What we say here is every one of the bits inside that word now has a unique address associated with it。

Now obviously it is not possible to do this for all the memory that you have available to you so what arm processors do is they take a specific 1 mebyte area of memory and say that within this one mebyte area every address every bit。

Of location has a unique address associated with it， which for example。

 allows you to do things like this， which is that I can probably define a macro。

Which allows me to take the position of an individual bit。

Take the address that I am trying to write into so in other words if I have a particular address a memory location and a bit within that memory location that I want to set it will allow me to do one particular right operation directly into that。

Right？And。I can。Directly update an individual bit inside a 32 bit value。

This is something which is specific to arm cortex processors it is one of the things which they added simply because it is useful enough in practice that it actually makes certain kinds of code simpler to do and it also guarantees that this is going to be an atomic operation。

はい。So direct bit manipulation can be done that way you can literally do the set pin for example would become as simple as just writing into pin number 5 of an address or clearing would basically say just set the value of a pin to0 and you are done。

 you don't need to create a bit mask， you don't need to sort of make sure you don't modify the other bits of the system and so on。

 it just does exactly what is required of you。So， the advantages of bitbanding obviously it iss atomic。

 it helps with certain kinds of real time operations right it avoids race conditions。

 race conditions are things where two possible pieces of hardware might be trying to modify the same thing at the same time。

It also helps a lot with code clarity， helps to make your code readable and easier to understand。

So to summarize， bit manipulation is an essential part of most programs written for embedded systems。

It helps when we are trying to interact with peripheral devices。

 right especially when we are trying to control different kinds of hardware。

 maybe we are trying to enable a particular hardware or we want to receive inputs from hardware we want to check if a particular bit has been set to one or not。

There are standard templates， in other words， the code format that you use the idea of bit masks and using it to modify a single bit within a multi bit register are fairly standardized。

One possible difference is the bitbanding operations in arm processes which actually make life even easier but are restricted to those processes and you know can be used only in that context。

 but this whole idea of bit manipulation is something that becomes very important in a lot of embedded programming that well be looking at as we move forward。

Al right， so so far we have been looking at different uses of memory and the kinds of memory manipulation techniques。

 allocation and so on that we would look at， lets now look at the use of pointers in embedded programming and some of the best practices that are recommended in terms of how we use pointers。

So what is a pointer in C it is a variable that stores the address of another variable。

 this definition is something that you should really internalize completely。

 try to understand it very clearly right a pointer is literally just a variable that stores the address of another variable。

That's pretty much all there is to it， it points to a location in memory。

And it allows you indirect access to a variable。Okay。

And the point to keep in mind is that variables in C are just locations to store data。

Anything that is none。Trivial well。Trivial is probably not the right word to use， but。

Of a size that is greater than something that can fit directly inside a register necessarily has to go into memory。

Wwhichch means that it occupies a certain location in memory。

 which in turn means that it has an address associated with it；

 the only things that do not have addresses are things that are directly in the registers of the CPU。

And even。Technically， they do have an address which is which register they are in。

 but that's not part of the address space of the system。Now。

 the point about the use of pointers comes into the fact that I can now directly use the address of a variable in memory to directly manipulate it without even knowing the name of the variable or knowing anything else about it。

Indirect access to a variable becomes possible。Now summarizing the syntax。

 right we are already familiar with this， you can declare a pointer to an integer by just basically saying int star PTR。

I can take once I have declared inte PTR， the compiler knows that PTR is used to hold pointers to integers。

And if my variable x had previously been declared as an ink。

I can get its address and put it into PDF。And the compiler would know that it needs to find out that x is a particular variable stored somewhere in memory。

 it has an address， take that address and store it into P。Once I have done that。

 I can actually do things like star PTR equals 42 and what that means is it would then go look up that location and memory corresponding to the address in PTR。

And change its value to 42。Which means that the next time I try using the variable x。

 I would get the value 42 because that is what I have indirectly updated out there。Now。

 where do we use this pretty much for any kinds of arrays and array manipulation？

Dynamic memory allocation， the whole idea of malloc revolves around the idea that。

Gives you a chunk of memory， but how does it do that it just gives you a pointer to the beginning of that memory and then it's up to you how you use it right。

There are certain kinds of data structures like linked lists。

 trees and so on that rely on the use of pointers for implementing them。

 but those are not things that we regularly run into in embedded programming at least so we will not be looking into those much for now。

With this context， the idea of a memory map which I have already mentioned a few times before is something that I want to emphasize and has to be made very clear it is something which you will be coming across a lot in the Em systems course right？

What a memory map means is this。On a 32 bit architecture。

 meaning that the registers inside your CPU are capable of holding 32 bits。

Every pointer is going to be a 32 bit number。So， if I assume that my pointers are 32 bits wide。

 what that in turn means is that it is capable of representing up to 2 to the power of 32 different addresses。

 which is roughly around 4 into 10 power 9。Okay。Now。

 the normal convention is that one address corresponds to one byte。

 although we usually have word addressable so one address would。Be used in order to load in 4 bytes。

 but then we usually increment the address by4 so the convention in most systems is that one address corresponds to one byte。

Now，4 into 10 power 9 is 4 gigabytes， right， but the actual memory in most systems。

 especially emage systems， could be significantly less。Let's consider a relatively large em system。

 even something like a raspberry pi， right， which would typically have something like 512 megabytes of memory。

Okay。What that means is I have a physical memory。😊。

Which corresponds to some number of addresses out here。But the remaining4 into 10 power 9 minus。

5 into 10 power8 right the 3。5 into 10 power9。Addresses that we have。Are basically unused。Okay， now。

Some of you may have used raspberry pies with more than 4Gb of memory for example those usually use a arm processor that is not 32 bit or has some kind of extensions that allow it to work beyond 32 bits for the address alone right so in order to address anything beyond 4Gb technically 2Gb you need to have some kind of address extensions that allow you to use wider addresses。

 something beyond the 32 bit range。For em systems that is rare。

 especially in the arm cortex series we pretty much just have 32 bit registers 32 bit addresses what that means is if I have a certain amount of physical memory there is also a large amount of address space。

That is unused， okay？And as indicated over here， basically what it means is let's say that I。

Try to read or write from this location in memory。There is no physical memory there。😊。

And if I'm lucky， I will just get back N response。In practice。

 most likely the operating system will catch that as an error and maybe give you something like a segmentation fault saying that you tried to access something which does not exist or is completely outside the memory range of the system。

It should actually trigger some kind of access violation or an exception in the system。

But the interesting thing is why should I waste those addresses right maybe I can have something where I have a small piece of digital logic。

Which is attached to my computer to the same address bus that is used to communicate with memory。

And what this does is it basically looks for addresses in this range。

And if it finds that your CPU is trying to create an address in this range。

 it will basically go wake up this peripheral， wake up this。

A colloquial way of putting it that's not exactly what's happening， it's enabling it。

And this peripheral is then responsible for answering any request that comes in there。😊，So。

 for example， if I try to read from this address， this peripheral can decide what data to give back。

😊，If I try to write to this address， this peripheral will get data and can then decide what to do with it。

😊，This is a very powerful idea what it allows us to do is create digital logic for each of these so called peripherals。

 it could be a keyboard， it could be a mouse， it could be an LED， it could be a a video screen。

A touch screen right with anything pretty much that we use in order to interact or that a computer needs a CPU needs to interact with in the outside world can be given addresses。

And if those addresses are used in order to write too， then the data goes into that peripheral。

 if I try reading from it， the data comes out of that peripheral and into the CPU。Okay。So。

 all of this is implemented using digital logic， the CPU cannot distinguish whether a response to a read request came from memory or from a peripheral。

That is by design， the CPU actually does not know the difference。And as far as code is concerned。

 all it means is I can now use pointers to either point to physical locations in memory。

Or to one of these peripherals that I have created and given some addresses to。

Who decides the addresses the person building the computer or designing the system？

So if you are building your own em system， there will be some way by which you can actually get some degree of control over the addresses that are assigned for these different parts。

As an example， lets say that I have some address out here。

 it probably corresponds to this area of physical memory and if I declare this in pointer and then write this value。

 it will actually write the value of 42 somewhere into this physical memory。😊，On the other hand。

 if I say take the address 0， which looks like it is a low address。

 it probably corresponds to something in the region of peripheral 3。If I try writing a value there。

 it goes to this peripheral 3。And that will basically see a one on one of the wires connected to it。

 and it has to decide what to do with it。One of the simpler things it could do might be turn on an LED or maybe turn on a fan or activ a relay or something else of that sort could be used。

So， these are extremely common scenarios in Em systems。

 we usually have peripherals that are mapped to an address or an address range。

An example of that could be you have a sensor register right which is basically given an address。

 as I said， this choice of address could be by the system designer。

And once the person has decided that all I need to do is read from that location。😊，And it will take。

Whatever came out of that peripheral and put it into this variable that Im calling sensor data out here。

I can then use it for my computation。And just， you know。

 I don't even need to know that this actually came from an external source。

The key thing over there is this volatile word that we used while declaring the pointer right you would notice that this has been declared as a volatile。

Youin8 star。What does that mean volatile explicitly marks a pointer as says do not optimize or cache cache means to store the value that is actually coming from that particular pointer。

When I declare a pointer to be volatile， it says that every time I try reading from it。

 I need to actually put the address out on the bus。

 see what data comes back from the peripheral and give that。Do not try to optimize this and say， hey。

 this data is already sitting in the cache here， go ahead and take it。

So that volatile keyword is important， the compiler will not silently remove it。

Because if you think about it， if I wrote a code like this， right， toggle L。

If you actually look at this code， it is a wide return type， it does not return a value。

It only takes one input， which is。32 bit unsigned integer。If this was a regular C program。

 I would probably say， hey， wait a minute。This is a function which takes one input does not return a value。

Its doing something out here， but as far as I can tell that you know。

 doesn't really have any impact because it is storing some value into a memory location。

Why can't I just optimize this away？And say， you know， I don't even need to have this code。

But that would completely defeat the purpose of the memory map of the hardware peripheral。

Which is why the volatile keyword once we have it when we declare a register like this tells the compiler do not optimize anything containing this make sure that there is an actual。

😊，Load or store。Instruction that gets generated and will actually get executed when we try and access this。

So pointers are used in embedded systems in many contexts。

 the most obvious and common one is going to be for interfacing with peripheral devices right examples would be something that like you know reading from an analog to a digital converter and so on。

 things that well be seeing more of later。But also perhaps for creating you buffers that are used for communicating with things like UARTs or the SI communication peripherals and so on。

 and potentially also for higher speed peripherals like video memory network buffers and so on。

There are many issues that come up in the context of the safety of using pointers right we have things called dangling pointers。

 we have something called dangling pointers a dangling pointer will just hold a value it is keep in mind that a pointer just holds a value it is not checked for validity。

And it might end up pointing to a location that has been freed or gone out of scope。

You could also have uninitialized pointers， these are sometimes called wild pointers and the main problem there is that we are trying to use something before allocation。

 we have not yet allocated the memory for it， but we are trying to use it。

Nll pointers and random pointers are possible， you can end up with issues of that sort。

So pretty much coming to the end we have so what are the kinds of best practices that we can use in the context of pointers。

 right？Remember to explicitly initialize the compiler very often doesn't do things like that automatically for you。

 right？Any time that you use a pointer， check the validity。

 make sure it is not null because if you try to de referenceence or star of a PTR where pR is equal to 0。

 you are basically trying to access。Well， location number zero， right？

Now you could say maybe that's actually a valid location， but please don't write code like that。

 the general assumption is that the address0 is not supposed to be used。Again， best practices。

 whenever you use Maoc， make sure it is combined with a free to release the memory once it is done。

You can also let the compiler know that modifications through a pointer are not expected by using。

Const qualifiers， right？And。Needless to say， using point or arithmetic right is something that is possible。

 sometimes even encouraged in the context of C but should be used with extreme caution。

 you really need to know exactly what it is that you are doing in these contexts。

So to summarize memory map is an essential part of embedded programming right pointers can be used to manipulate peripheral devices directly。

They are immensely powerful， they are also immensely dangerous。

 so you can do good things as well as run into trouble when you use them。

There are many pitfalls and traps that you could run into when you try to use such systems and。

Careful use of best practices is absolutely essential to avoid problems of this sort。

There are tools right once again this is something that I keep stressing multiple times the focus of this course is not to teach you all possible tools right at best we will be mentioning a few of them in passing。

 but when you are actually working to develop code for a specific microcontroller。

Its a good idea to learn all the tools that come with that microcontroller and that can be used over there in order to improve the performance or the quality of the code that you have。

系。Very often compilers also come with memory sanitization tools and so on which will allow you to detect and avoid such errors as early as possible。

 so learning how to use those tools is something that as a sort of practicing embedded software engineer you definitely should be doing。



![](img/e69ee8d08cf954df2b97498c842d6e91_3.png)

![](img/e69ee8d08cf954df2b97498c842d6e91_4.png)