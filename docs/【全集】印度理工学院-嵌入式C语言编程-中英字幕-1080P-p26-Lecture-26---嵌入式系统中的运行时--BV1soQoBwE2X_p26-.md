# 【全集】印度理工学院-嵌入式C语言编程-中英字幕-1080P-p26-Lecture-26---嵌入式系统中的运行时--BV1soQoBwE2X_p26-

![](img/a682868fb16bcefe6303eda2f790cb3d_0.png)

![](img/a682868fb16bcefe6303eda2f790cb3d_1.png)

But in order to actually get the details of what exactly is happening over there。

 we need to understand a little bit more about something called the runtime。

So what exactly is runtime or what exactly do we mean when we say that something is happening at runtime？

In order to understand this， one of the things that we need to see is what actually happens when a system boots up or when you switch on a microcontroller based system the first time right and the thing that we need to understand is there is actually something。

This is after all， an electrical or electronic component， right？

Which means that there is something called a system reset。

Which happens as soon as you power on the system。8。

And what this reset does it it actually explicitly at an electrical level。

In terms of voltages causes initialization of the registers。

What does it do it basically one of the most important registers that is present inside a microprocessor is something called the PC or the program counter。

And one of the main things that you need to do at reset or at power on is basically make sure that the program counter starts from a known value。

诶。The basic functioning of the CPU means that by default what happens is the program counter will automatically increment on every clock cycle unless。

The instruction that it has fetched。Is explicitly telling it to go somewhere else， in which case。

 there would be a branch。So as long as I manage to point my program counter at something that is a valid instruction to start with。

It means that my system can actually start executing instructions right from the beginning。

 literally from the point where you have switched on the system， it has got reset。

 the program counter has started off at the value0。 I remove my reset condition。

which is usually some particular pin held at a high voltage or low voltage once I remove that condition。

I should find that my program counter on every clock cycle automatically starts incrementing by whatever number is required to fetch the next instruction。

There is some automatically that address corresponding to that instruction goes out onto the address bus。

 the instruction comes back into the system and gets executed。Right。

So far so good what it tells you is that if I can make sure that at reset。

 my program counter is given a value which。When it goes out onto the bus should bring me back some instruction。

 it means I have got some level of control over how my system is going to operate。so。

What we do is that we basically at system start， we guarantee that there is a known starting address that is loaded into the program counter。

The simplest value is probably just have the value 0。

But certain CPUs don't use the value 0 as a default they use some other value but。

It doesn't matter as long as it is fixed。Now the interesting thing is。

 especially on microcontrollers， you might find that this starting address can actually be modified sometimes through jumper settings or pin settings that are actually connecting different voltages to a specific pin on the processor。

And just by choosing that， you can actually change。

Different ways in which a particular program is going to or a particular microcontroller is going to behave you could even change the source from which it actually tries to boot up。

Okay。Now， what does this booting process actually do， right？

All that we do is literally the first instruction in most cases。Is going to be。

Not anything complicated， just。Branch or jump。To another location in memory。

Where there are actual instructions on what to do。So let's take our simple example of the blinking LED。

At power on， what happens is that the program counter gets the value0。

And I now have a couple of options out there， all that I really need to do since we know that。

 you know， our flash memory in our system started at some address 800。

How did I get that address that's physically a property of the processor and the system that I have built or the arm processor itself。

 it tells you that flash is expected to be at this location and RamM is expected to start at this location。

So there's really nothing much you can do to change that。

Which means that the linker and loader have to basically use those addresses in order to get data into the system。

Now， once you have that， what you can do is that your instruction which starts off at address 0。

All that it needs to do is basically jump to the address 0，8。

 whatever it is that is the beginning of flash memory。And you are pretty much all set to go。

that instruction is basically。In most cases， we have something called a reset handler right it's a function that you can write which can be loaded into a specific area of memory and which basically tells you that on reset。

This is somehow the program that needs to get triggered and executed。

thereafter pretty much given the fact that you can branch to any other location in memory。

 I should be able to run any code that I want， right？Even if it is quoted from external storage。

Provided that I have ahead of time managed to put the code into those locations in memory。嗯。So。

In terms of， you know， let's say that you are using an Arduino based system or an STM 32 nuclear board。

When you actually download the hex file or the binary onto the system。

 that's literally what's happening right that download process is taking whatever。

Compiled code that you。Genrated and putting it into a set of memory locations。

And that which start from a known address usually that 800 depending on the kind of processor that you have right。

 of course that's for the SDm32 nucle series for ourdu you know it would be something else。

But all that needs to happen after that is you pretty much reset your processor。

And when the processor resets， it starts by executing an instruction which will usually tell it okay。

 jump to this particular memory location and start executing the instructions that are there。

And you are done， whatever you had compiled and linked and then loaded into memory will start to execute。

系。so。The interesting thing what you need to keep in mind over here is there are sort of two ways by which microcontrollers in particular can execute programs one of them。

The example demo that I showed with the LED blinking is what's called bare metal in bare metal mode。

 what we are doing is we directly load executable code into memory。

There is no runtime as such except for what you have already compiled into the L P。

There is no other program that is capable of loading your program in turn into memory。

Whatever you have written is directly what's running on the CPU right so this is usually referred to as bare metal。

系。The loading part over here is usually done through some kind of debug interfaces。

Do you need a USB cable or something of that sort in the case of the Arduino right which allows you to program the board that's literally what's happening out here it basically uses some kind of an interface to directly put the code that you have written into。

A part of the memory of the processor。Which will get activated as soon as you come out of reset。哎。

And mostly what this would do is basically put it into some kind of flash or other known start address so that。

As soon as the system basically resets and comes out of that。

 it's able to start executing instructions from there。诶。

The alternate and as you can imagine this is somewhat limited in scope you can have only one program changing it as difficult right you need to sort of make sure that you re the entire system and so on。

 so the alternative is usually to use something called an operating system。



![](img/a682868fb16bcefe6303eda2f790cb3d_3.png)

In an operating system， you simplify this， you basically say that yes。

 I still have to go through the same process。Because when I come out of reset。

All that I will do is jump to a particular location and start executing instructions there。

But you just make sure that the very first program that you run， which is usually called the kernel。

 right？Is going to do some interesting work for you， it doesn't do computation。

 it doesn't do any sophisticated communication， all that it does is it sets up everything else。

 it initializes subystems and peripherals。And then it goes into a mode where it can load other programs into memory and execute them。

So the operating system basically makes it possible by taking over as the first program that runs on your system。

It then takes over and says any other program that you need to execute。

 you don't need to put them again into flash and then you know reset your entire processor。

 I'll take care of loading them into some places in memory and jumping to the start so that you know they can run from their own。

So bare metal and operating systems are the two primary modes in which。

Either a microcontroller or a CPU based system can operate so far we have been looking primarily at bare metal systems。

 There will be context later where we will also look at the basics of operating systems and how they can be used。



![](img/a682868fb16bcefe6303eda2f790cb3d_5.png)