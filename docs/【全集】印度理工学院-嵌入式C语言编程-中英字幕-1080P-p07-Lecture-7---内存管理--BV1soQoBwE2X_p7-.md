# 【全集】印度理工学院-嵌入式C语言编程-中英字幕-1080P-p07-Lecture-7---内存管理--BV1soQoBwE2X_p7-

![](img/065636bc5b05f1f79aaa2b02586f9ff7_0.png)

![](img/065636bc5b05f1f79aaa2b02586f9ff7_1.png)

So， one of the most important areas that we are going to encounter as we progress through learning how to code for emd systems is memory management right so in particular one of the things that we need to understand over here is what are the different types of memory that are even available in an em system and what are possible techniques that we can use in order to manage the memory。

So first is let's you know recap this picture that we already saw of what a processing system looks like you have this core processing system。

Which has in turn， an arithmetic and logic unit。A certain set of registers for temporary storage and some control unit that tells it what to do and usually what happens is this control unit in turn is getting instructions from somewhere。

And that's where the rest of the outside world comes into play。

Over there what we find is we have something called the main memory of the system。Where。

The instructions come from。As also， the data that is actually used for storing all the intermediate computations。

There is also something called the secondary memory。

 which is usually more a long term storage device， right， something which has a larger capacity。😊。

But is possibly slower。than the main memory right so we use it in order to store things that we call files or other kinds of data right but the main memory is the working memory of the system。

 the one where I can actually create variables， modify them， update them and so on。

You will also notice that there are input devices and output devices that look very similar at least in terms of where they are connected to main memory and that is intentional as we will see later。

It turns out that the same techniques that we use in order to communicate with main memory are also useful for communicating with devices that is the input and output devices。

So。Ultimately what we have is we have computation， which is the ALU plus the decoding logic。

 and we also have Io which is a bunch of peripherals and interaction with the outside world。And then。

 of course， we have our memory。😊，So the memory clearly plays a very important role in the functioning of any computational system。

 not just an embedded system， any computing system right。Among other things， you know。

 any temporary data variables and so on are stored in memory。The instruction code。

 the actual code that's running on the system also。Needs to be stored in the memory。

This includes things like an operating system if there is one and on top of that especially in the context of emd systems it turns out that configuration data which is often a much simplified version of what is required for actually booting a OS is also stored in some kinds of memory it might be something as simple as some identifier which tells this particular camera or this wfi chip what address it is supposed to announce to the outside world。

Okay。So， there are many different types of memory that we need to be aware of as we get into discussing different kinds of emant systems。

 so we are going to look at a few of those now right and the first term that you are likely to come across is something called RAM。

Ram stands for Rand access Memory。And what that means is that it is possible to access。

Any location in that memory at random right without necessarily going through it from the beginning。

And read it or write to it possibly in approximately constant time。Okay， so。

Take a moment to understand exactly what that means all that we are really talking about is I have a bag of words that are store storing data。

And I should be able to sort of address any one of them and pick an element out of it in more or less constant amount of time。

Typically RA is also what is called volatile， meaning that when we switch off the system。

 we lose the contents of RAM。Now， the interesting thing is Ram is one of these highly it is a term that has lost all its original meaning and has taken on meanings that were not intended at the beginning right for example。

Whether it's volatile or not has nothing to do with whether it is a random axis， right？

Whereas nowadays we pretty much think Ram it is voluntary you switch off the system is lose the data and Ram right that is typically the way we think about it。

But the important point is。We also think of Ram as sort of being the opposite of Ramm。

 which is read only memory， which is completely incorrect right there is no connection really between the two。

Ram could be read only。And a roM could be something which is not random axis；

 the important point is that the usual contrast of Ram is what is called serial axis or SM。

Which is not a term that you are likely to come across often。an example of that。

 the most common example was what is called a you know a tape drive。

 which it very unlikely that any of you have actually seen a tape drive for computer storage at least in action。

😊，Some of you may have come across a cassette tape which can actually be used for playing music if so you would know that you know in order to reach a particular song the only way keep sort of pressing the forward button until you reach the beginning of the song and hopefully stop at the right time you cannot just jump to the beginning of the song and start playing it as in when you would like。

呃。To some extent， a book is similar， although a book does have random access capabilities。

 I can jump to any page in the book at any point。But if I want to for example。

 read through the book I usually need some kind of indirect I need to probably read through each page by page so a book is in some sense closer to RA than to serial axis。

 but tapes are very definitely serial axis and those are the real contrast to RA。Nowadays， as I said。

 RamM pretty much just means the working memory of the system。

 right you use it to store the program run。Everything on the stack， the heap。

 the temporary variables， dynamically allocated variables， arrays， all of that goes into。

Anything that basically does not fit in registers。So for any computing system and also for embedded microcontroller based systems。

 the RamM is going to be a very important。Point of your design right you need to know how much RAM is available in the system because that tells you how much how much data you can actually store as your variables while you are actually performing computations。

Now roM， read only memory and another variant of rom called Eprom。

 the electrically raable programmable read only memory are things which are technically a variant of RamM but you don't really call them RAM。

 the important point is they are nonvolatile and what that means is even when the system is switched off and you remove power from it。

 they retain their value right。And they are essentially not programmable。

 meaning that they are sort of。Created with a certain content and that's it you cannot change them after that right E E pros are slightly programmable or limit programmable to a limited extent you can update them at an infrequent intervals。

But you know it's primarily used for sort of storing things like configuration information you might have come across this concept of a Mac address or the media access control address in a network device either network card or a wfi or Bluetooth right and this Mac address is usually something which is supposed to be unique to every network card and very often what is done is that's usually put in some kind of a rom kind of device。

Nowadays， it is made slightly programmable so you can sort of get around that you know one time creation。

 but at least conceptually it is supposed to be read only you do not modify it once it has been created。

So E proms especially are found typically。More often in slightly older kinds of microcontrollers。

Nowadays to a large extent what we find is this something else called flash right flash is probably the most common kind of non volatile memory that is available in microcontrollers。

And is used for storing fairly large amounts of data。It has high density。

 it can be used for large amounts of data， and it is not volatile。

What is the catch why can't I just use it instead of RA well it is not as fast as RA right I can use it to store data but it does take a significant amount of time to write data into flash memory and maybe not as much to read data back out but definitely more than the time required to read or write from the regular memory that is used as a RA。

Flash turns out to be highly programmable you can use a typical use at thousands or possibly even millions of right cycles and in most cases it has largely replaced the use of pros or programmable ros except in specific use cases that still exist so lots of things can be stored in the flash the program code configuration and so on。

 but it cannot be or rather typically not used for things that are changing at runtime so if I create a new array or a variable。

Im almost never going to directly write that into flash， right。

Probably only after I have sort of finalized what the value is。

 I might store it as a file into flash rather than just trying to write it as an addressable area in memory。

Now， there are other types of memory that you might come across in different kinds of microcontrollers。

 there are things called FM phoelectric RamM。Especially there are a series of microcontrollers from Texas Instruments in the MSP 430 series also。

They provide a nice form of unified memory that can store both the program code as well as non volatile data。

What I mean by nonvol data， for example is logging applications。

 let's say you are just collecting data from a sensor and you want to store it for a large period of time。

FEM actually allows you to store fairly large amounts of data like that and in a non volatileatile manner。

There are other newer technologies like face change memory and M magnetto resistive。

Rm right the problem is those are typically at least at present these are much more expensive than the flash and Ram combinations that we usually find in other microcontrollers。

And microcontrollers tend to be a very cost conscious market。

 so it's very difficult to really make significant changes easily in them。So。

 although you might find occasionally a microcontroller with different kinds of memory。

 the most common ones that you need to be aware of are how much is the RAM in the system。

 how much is the nonvolat storage which is usually flash。So， with。How data is stored out of the way。

 lets look at the actual problem of memory management by itself。

 so the first question what do we mean by memory management？

You have a lot of data that gets created during the running of the system right there might be temporary values。

 arrays。Sensor data that is getting picked up by sampling sensor or an HD converter。

Either you want to actually process it or perhaps you just want to buffer it and transmit it to some other。

Host。And the problem over here is the data is too big to fit within the registers of your CPU。

But at the same time you also want to be able to store it in a place where it can rapidly be updated。

 either processed or ready for transmission， so I don't want to put it into nonvol slow storage。

I want to keep it somewhere where it's readily accessible and I can just。😊，Use it whenever I need to。

So。Why do we need to do this memory management ultimately it comes down to we have a limited amount of storage available in any em system and we would like to make the best possible use of that right？

And here we have something to consider， which is that。The decision on how to store the data。

 where to store the data， what data to store。Can be done in two ways。

 either you do it at runtime as in when the program is running or you do it at compile time ahead of actually deploying the system。

And what are the sort of benefits and drawbacks of these approaches？

The first that we are going to consider is whats called static memory allocation。

Before the program runs。The allocation of memory， where data is stored。How it is stored。

 how how much space is allocated for storing the data， all of that is decided。Not by the compiler。

 but by the programmer and implemented by the compiler at compilation time。In other words。

 in the context of C in the context of C， basically what we are saying is we do not have malloc right you cannot just ask for a block of memory。

While running the system， you need to have allocated all of it as static arrays ahead of time before you actually deploy the system。

What that means is that。This kind of static allocation is going to remain in memory for the lifetime of execution of your system。

Because you have to create your arrays as soon as the program starts。😊。

And you are not allowed to create any new areass or variables because there is no means for creating new variables。

 except perhaps for function calls， which could be very small amounts of stack memory that you have。

So the advantage of static allocation is predictability all the memory that you need is just allocated at compile time and does not change at run time。

 right？😊，This in turn， leads to something where we don't have fragmentation now what is fragmentation we'll get to that in a moment。

 so just hold off。For understanding what fragmentation is until we look at that example， right but。

Not having fragmentation and presumably fragmentation is a bad thing otherwise I wouldn't be talking about it this way we will see why it is bad in a moment but the good thing about static allocation is。

😊，It avoids the problem of fragmentation， okay。It also means that you have lower overhead。

For example， I don't really need to check whether a particular index is inside or outside an array at runtime。

 I can do it at compilation time because I know the sizes of all my arrays at compilation time。

And I know exactly whether a particular index is going to land inside or outside a particular array。

Well， there can be dynamically computed indexes that you still need to do something about。

 but it solves many of the problems that you could potentially have over here。Now。

 what that all of this when we put it together， what it means is that in the context of embedded systems。

It gives you simplicity， which is a very valuable。You know benefit in the context of how you implement a system。

 you have fixed memory layout and addressing and access of memory is performed through very simple computations。

It's also reliable and why it is reliableless。😊，There is no possibility of a memory allocation failure if the system has started。

 it means it has already allocated all the memory that you need。

So at least if it is failing it is going to fail reliably if it couldn't allocate enough memory the system will never start。

 so you at least have a known failure mode。Especially in the context of things like medical and automotive where you have safety critical applications。

 this becomes important because it means that you are never going to end up in a scenario where at runtime you try to do something and it fails because you run out of memory。

It also helps with real time applications there is no runtime overhead for allocating memory right de fragmentation or fragmentation something that we be talking about again。

There is another concept called garbage collection which also comes into play when you are talking about memory allocators right or how you ask for memory at runtime。

Wwhich we will not really get into any details of over here but can play an important role in actually slowing systems down if you are not careful Java for example uses a concept of garbage collection in order to free up memory that is no longer being used so does Python so those languages automatically have potential problems in terms of you know the fact that the garbage collector may kick in and start to slow things down when you don't quite expect it。

There are ways of getting around it， but you have to get around it。

 you have to basically plan for that。What are the possible drawbacks of static memory allocation。

 it's relatively inflexible， everything that you want to allocate must be known at compil time。

And you could also end up wasting space， right you allocate an excess of data that is not really being used。

Scalability， especially things like dynamic data structures like trees and so on。

Can be used in order to handle certain kinds of data growth very efficiently。

 but you cant implement the at least they are not easy to implement using static allocation。

And it also potentially means that there is excess development complexity if you want to change the amount of data that your system can deal with。

 you might have to go around changing it in multiple places you can just change the size of an array and be done with it that could have multiple impacts in various parts of your code。

Al right， so static allocation looks， I mean so far we were looking at the benefits。

 but finally we did see some drawbacks， what is the alternative dynamic memory allocation。And。

As you have probably seen from the actual C programming course， right。

 Maoc and free dynamic memory allocation plays a very important role in actually having arrays and data structures defined at run time。

So you allocate memory at runtime and in the context of an emage system let's say you are trying to do data logging。

 collect data from a sensor， store it into a buffer and then finally send it out over a network or just take data from one side of a network interface buffer it and then send it out on another side right all of those are dynamic data you don't know how much data is there until it actually gets to you。

How it's implemented using。A bunch of keywords in or functions that are there in C， right。

 usually provided by the standard library。They provide pointers to you that are allocated at runing and are not known at compilation time。

And this basically gives you some freedom。 it also gives you。

Possible problems that you need to deal with。One of the important things is it requires a runtime allocator so there is some other function or some other code that is actually running each time you call malloc which decides okay where do I find the right chunk of memory that I can give to you as a point it is not just malloc every time you call it it just gives you a number and hopes that there is memory there it has to make sure there is actually free memory at that point。

So that's an allocator and how you use it。Starts to matter in terms of runtime behavior as well。

What are the advantages of dynamic allocation very simple you can adapt to the actual usage scenario right with a single code base I can actually target different microcontrollers which have different amounts of RA I don't need to say that here I am designing for something which has only one mete of Ram。

Let's say that later I change to a system which has four megabytes of Ramm， everything just works。

 I don't even need to recompile。Okay。It also can help when you are trying to deal with something called average case versus worst case scenario。

 because very often you might find that especially with buffers and so on。

 the average size of the buffer is actually pretty small because most packets that come into your system get processed very quickly and sent out。

It's very rarely that you start accumulating data， right maybe your the network processor downstream is not ready to receive data from you。

What do you do you could drop a packet right it is not critical you might be able to get away with something like this in which case you might actually be able to get away with designing for the average case rather than the worst case。

So， there are a number of advantages to dynamic allocation。😊，One of the biggest problems though。

 is whats called fragmentation， so what does fragmentation actually mean。

 let's look at an example to understand it right。Now this picture is basically showing you the total available memory to a processor right Im just drawing it like a big rectangle what it means is there are some addresses out here it would start from some address0 up to let's say some you know FffFF some large number out here right so all of these are assumedd to be addresses。

Convention once again to think of this as low addresses， high addresses。

 right there is big Indian little Indian， we don't care about all that right now。

 all that I care about is every single location over here has an address。

And if I wanted to get data from there， I would need to have a pointer that points to a location and then I can access it and pull data out。

And when I call a function like Maoc， what it is going to do is basically take a chunk of this memory。

 reserve it for me， and say heres a pointer to the start of this memory。Okay。So。

That' is basically what Maoc does， let's say I call the malloc function。

 it takes a chunk of memory that is available somewhere in the system and says okay， go ahead。

 you know use this memory。Now I call Maoc again two， three。

 four times right and each time it basically gives me the right sized chunk of memory for whatever I requested。

It is possible that not all the sizes are the same， so malloc 1 was pretty big，2 was not so big。

3 was actually pretty small by comparison4 again was pretty big okay。

All these depend on the sizes of some variables that I am trying to request Okay。

 so now I have done four malloc calls I have allocated most of the memory in my system。Now。

 let's say that I'm done with some of my work and I free。The unit 3。Effectively。

 what it means is this memory is now free， I don't need this chunk of data。

 I can do something else with it。Okay케。But now what happens is let's say I get a request once again for Malock file。

When I freed Maoc 3。I did not move Maoc4 up。I just left Maoc4 where it was because it' is already being used moving it around would require quite a lot of work okay so its usually not done by default。

But then what that means is when I request Maoc 5， it fails。

Because I don't have space to fit it here。And I don't have space to fit it here。

But if I had managed to move Maoc 4 up， that is that chunk of memory if I had managed to move it up。

 I do have enough space for five。Okay。This step over here， this is essentially called fragmentation。

😊，I have got my overall memory broken into parts where the total remaining memory is big enough for what I want。

 but there is no contiguous or consecutive set of address locations that is big enough for what I need。

This is a very real problem， every single computing system does face it at some level and usually in operating systems there is some part of the kernel that is handling this kind of fragmentation it actually takes care of free blocks and tries to rearrange them move data around and so on in order to prevent this problem from happening。

Right。So， fragmentation can be a very serious problem and it happens because of dynamic memory。

 all this happened only because I was trying to allocate memory at runtime。😊，So。

What happens as a result is I basically have unpredictable memory usage if I can， for example。

 you know， let's say that there was a loss in the network connection at one point。

 suddenly your packets start buffering on your device right and。You need to decide。

 am I going to throw it away or not？You could also have a scenario where there are memory leaks right if I mall and I dont free the data after some time。

It is even worse than dement or fragmentation because it means that I am just holding on memory that I am not using and somebody else who actually needs memory will not get memory when they request it。

听。So。If you do not do proper dynamic memory management。

 you can actually end up with runtime failures right failure to allocate memory can cause a system crash right and this can have very serious impacts on the overall behavior of the system。

And you also run into this problem of non determinism， which is that you could have a scenario where。

Because you need to def fragmentment the memory or you need to do some garbage collection or some other kind of memory management at runtime。

A particular operation that you thought should finish within。

 let's say a few microseconds might end up taking hundreds of microseconds because the。

Operating system or the runtime had to do something else before actually。

Answering the function that you called。Okay， so this can lead to non determinism which can have an impact on real time performance guarantees。

So， the overall recommendation in general is to always use static allocation for em systems wherever possible。

😊，Minimize the use of dynamic variables and structures。You could as and many systems do use this。

 have a scenario where。You break up your memory into two parts。

 one is the critical parts such as the operating system， the real time constraints and so on。

 and the non-critical parts which can be thought of as maybe network buffers。

 possibly data logging signal processing where in the worst case even if you do not have data for that。

 you just sort of drop it and say okay I lost some information but my system hasn't crashed。Right。So。

What are the different ways by which we can actually optimize the use of data right so far we have looked at memory management through static or dynamic allocation。

But we also want to look at optimizations。One of them for example would be use the arrays of the right size and accumulator as needed right an example of that is lets say that I have these values over here as all8 bit values。

I could have just declared them as an interior as well。

 and it would have functioned it would have done the right thing。

 but it would have used up much more space in memory than I actually need， right？

A similar kind of thing holds for let's say you have4 loops over here you can see that for example this loop over here uses an int 302t right now was that really required is it possible that the milliseconds value could go up to 4 into 10 power 9 which is the range of values for a U int 32t。

Pos right we can't really know ahead of time， but if you do know that maybe it can never be that big。

 you could have chosen a better data type which does not need that kind of size。Similarly。

 when I know， for example， that J can only go up to 1000 over here， do I really need it to be an int。

 could I have used UN in 16 instead， right possibly？

Here it is not so obvious which is the right one to use because like I said。

 it might also depend on what kind of registers are there in your system and unnecessarily imposing the wrong data type might actually end up hurting rather than helping。

So。Other optimizations that you could use right global variables like I said tend to go on the heap they are in some sense competing with any malloc kind of operations right they are there for the lifetime of the program there is no delocation global variables always exist so where possible always use local variables you allocate them on the stack and once the function is done it exit without having any further impact。

Static variables are a sort of， you know。😊，Compromise between global and local。

 they are similar to global in the sense that they also occupy space on the heap。

They areThey occupy space， which is also used by Maoc kind of operations。

And once you have called a function they pretty much remain over there right so it' is not as though you are actually getting away from the problems of global variables the one other issue that they do solve is that a static variable is only accessible inside the function that declares it right so at least in terms of compartmentalizing and making your code modelular they do help but from the point of view of the actual usage of memory statics and globals are very similar。

So one other thing that is often done in the context of programming is to use data packing。Right。

 especially in embedded systems， an example of that is let's say that you have RGB， red， green。

 blue data， which is being used for。The bits corresponding to， let's say a color you know。

 a VgaA display or something like that， right？16 bit RGB data actually has a or you can actually have 8 bit RGB data。

Or in this case， yeah， I think it's 16 bitta Gb data that we are talking about over here， right？

I have three numbers are G and B， and even though I have declared it or each of them to be8 bit values。

They actually need to get compacted into a single 16 bit value。

And what I can do is I can actually declare a UN 16t to hold the packedact data。

And by using some kind of you know manipulation of the bits， shifting them right， left and so on。

 I can get the correct set of bits that are required for red。

 green and blue and pack them into the correct locations。

right in a 16 bit value now obviously 8 plus 8 plus 8 is 24 whereas what I am getting out here in fact is only 16 there is some loss of information but that's part of the deal right 16 bit RGb does have the capability only of representing 16 bits worth of color。

this helps because it sort of makes more efficient use of the memory that is available to you rather than using 24 bits we actually use 16 bits and it turns out that that is good enough for a lot of the color perception that is required for us。

So optimizations like this can be useful and as you can see over here right it all involves taking data and shifting it around。

 moving it from you know moving the bits around so that they can be packed appropriately。

This is also something very common that we will see multiple times in the context of em systems。

Another optimization that you could use is some form of pooling of data right where essentially what we have is that you like I said you could have some static。

Arays that are declared upfront in order to use the for use by the operating system and libraries。

And another chunk of memory that is basically set apart as dynamic space。

And this is available as a pool that you can use for allocating buffers and so on。Possibly。

 even if there is a failure in your dynamic space， it is unlikely or rather it is not possible that it will affect your static allocation and therefore your operating system itself continues to run without problems。

Yeah。So to summarize， memory is one of the most important and limited resources in embedded systems。

There are different kinds of memory， the volatile， non volatile is probably the most important distinction that we need to keep in mind while deciding what to do with memory。

There are many different strategies and best practices for efficient use of the memory and understanding the difference between static and dynamic memory allocation is one of the key things that are required for。



![](img/065636bc5b05f1f79aaa2b02586f9ff7_3.png)

Actually implementing em systems。

![](img/065636bc5b05f1f79aaa2b02586f9ff7_5.png)