# 【全集】印度理工学院-嵌入式C语言编程-中英字幕-1080P-p10-Lecture-10---微控制器中的通用输入输出--BV1soQoBwE2X_p10-

![](img/6c750b0a619b02be5d6817a5677eb883_0.png)

![](img/6c750b0a619b02be5d6817a5677eb883_1.png)

We are now going to get a little bit deeper into the topic of general purpose input output in a microcontroller。

So in order to understand what GPIOs are let's think a little bit about the context within which a CPU works now in what follows I will be using a couple of terms sort of interchangeably throughout the rest of the sessions that wed be going through。

The CPU stands for the Central Processing Unit， and MCU stands for a microcontroller unit。

In a lot of cases， I'll be using the terms interchangeably。

And in a lot of cases that difference reality doesn't matter right so what you need to keep in mind is at the end of the day the CPU is the part that is actually running the instructions。

 the microcontroller unit possibly also has certain other peripherals and so on associated with it。

So when we talk about an actual physical system， it would probably be an MCU。

 but the core part that is actually doing the work is the CPU part of the MCU。You know。

 the words are being used sort of interchangeably in some cases， at least over here。Now。

 at its very core， what a CPU has is an ALU， an arithmetic and logic unit。

A certain set of registers that store data and some control logic that actually tells it how to behave。

😊，And how we decide how it behaves is based on， of course。

 instructions that are provided by storing somewhere in memory and then reading them out one by one and then passing them to the control to tell the CPU what to do。

Now， the registers are used for storing the data that is being used for internal computations。

 but as such this CPU doesnt have any notion of an outside world。

 it can only work with what are already there in its registers。

And based on whatever instructions it sees。So what we do is we basically supplement this with memory that allows us to store data。

 whatever doesnt fit in the registers can be stored here or whatever is required from somewhere else can be brought in from memory into registers。

How do we do that， we use what's called an address。

which is a set of wires that basically have maybe some number of pins depending on the number of memory locations out here。

 there will be some suitable number of pins that are given as address。

They basically constitute a number that tells us some。

Index into this particular set of locations from which I need to either read data or into which I need to write data。

First， let's look at how I write data into the outside world。Along with the address。

 I would give out another set of data， which I am calling the out over here。

And I would also give out one more signal， which is just one wire having a logical value 1。

 let's say。Which basically tells this memory block that I am trying to write something to it。

 so what does it do it basically takes the data on layout out。

It goes to the location marked by this address and changes the value。

Because the right enable is high to whatever was there in the out。So， we give it an address。

 we give it data and we set a control signal to enable writing into a particular memory location。😊。

The next thing we could do is we could read。😊，What if I give that same address corresponding to the same memory location out here and now I give some other signal which is。

Somehow indicating a read。What that memory should do is take the data from that particular location and give it to us on this set of wires called D in。

What can my CPU do with it， take those set of values and put them somewhere into a register out here and then continue processing。

In other words， the memory can basically give me back whatever data I had written into it at some previous point。

Or possibly that somebody else wrote in from this side。

I would be able to read that value back through the DN over here。

So far so good this is our interface with memory right。

 but that still only allows us to sort of read and write memory locations。

Now where this gets interesting is， of course we first need to think of the bus right the term bus is the set of wires that connects the CPU to memory。

And as you can see， there are two types of or two sort of functionalities associated with the bus。

 one is to carry just data。And the other is control which is either the write enable read enable type of signal or the address itself right the D out and DN I am logically treating as two separate sets of wires。

Occasionally， they might actually end up physically being the same wires。

 but logically they are two separate things so we keep them that way over here。

So the bus itself refers to。All of these signals in some sense。

 right which allows us to communicate with the memory。Now， here's the interesting thing。

I could just as well have taken out that word memory and replaced it with a mystery electronic circuit right and the CPU would not be able to tell the difference。

As long as it gives out an address， it gives out a control signal out here and it either allows it to write data or rather it just takes the data that it writes or it gives back data when requested。

There is no way that the CPU can actually physically tell that this is not a memory block。😊。

And is some other mystery circuit out here， right because there is an abstraction at this point。

Now why is that good news I why would I want to put in a mystery circuit over there。

 the point is that I could then replace this circuit with something that basically says okay if I write something over here。

I don't necessarily need to store it。I just need to know what to do with it。Okay and similarly。

 if the CPU asks me what was present at this particular memory location。

I can reply with anything I want and fool the CPU into thinking that this is actually something present in a memory location。

And the CPU is just going to go ahead and do its work。Okay。

 so this abstraction basically allows us to say that I now have a CPU， it has a bus。😊。

And it is talking to some set of addresses that's all that the CPU knows it can give out an address。

And it can either try to write something there or read something back from it。Right。Now。

That set of addresses is what we call the memory map of the system。

There will be some extra electronic circuitry out here。

 which is usually called the decoding circuitry。😊，And what this decoding circuitry does is it actually is just a sort of you know piece of digital circuitry。

You probably come across decoders and multiplexes in the digital systems course， right？

All that it does is you can then say， okay。Depending on a certain set of addresses。

 it will activate this memory block1。Which means that any rights will be sent into memory block 1。

Any read will come back from memory block1。If it' is from a different set of addresses。

 I will send it to memory block 2 instead。And if it' is yet another set of addresses。

 I will send it to some other circuit。Wch is actually performing something completely unrelated to memory。

 it is an Io， it is an input output kind of circuit。Okay。

So this abstraction basically allows us to sort of take a memory map which is just a set of addresses that we have and split it up and say part of those addresses correspond to one memory block。

 part of those correspond to another memory block， part of them may correspond to yet another memory block。

 and other parts correspond to let's say different IO blocks。So what is an Io block。

 it is some circuitry which is able to respond when it gets signals from a bus。

Either it takes the D out that is being sent in from that bus and does something with it。

 or if read enabled was active， it gives back data that needs to be sent back on DN。

As long as it behaves that way， the CPU cannot tell the difference between the co block and this memory block。

 it just treats both of them the same and the same instructions which are used to store data into memory。

Or to load data from memory can be used to communicate with this Io block。Now。

With that background right， we know that this is the picture that we used for our nuclearcle board right but in that board this small black square that you see in the middle is the actual microcontroller。

That's doing all the work that we want or rather that is running our programs。

So what does this microcontroller do， it has a number of pins associated with it。

 you can see that there are a bunch of pins out here marked power in fact， right。

which seem to show that yes there is a 3 v3 which actually stands for 3。3 volts。

 there is another 5 way which is 5 volts， there are two pins for ground GN which is ground is usually abbreavated as GND。

VN is probably a negative supply voltage for or Im not entirely sure what actually VN is。

 so we leave that aside for now。There is also an A VDD which is the analog VDD。

 which is used we'll talk about it a bit more when we get to A2D conversion analog traditional conversion there is yet another ground signal that you can see on this side but that's just for convenience right it's more so that you have a pin out here that you can use if necessary。

So you can see that these are all a set of power and ground signals that are present out here。

Then there are a few pins which are what are called the dedicated communication pins。 In this case。

 there are some pins out here that are not even routed to this part， but go directly。

 let's say to the。USB。Chhiip or something like that。

 which could be used as dedicated pins just for communication or maybe certain kinds of configuration。

But where things get interesting is the rest of these pins， right all this d7， d6 d 5 d4 and so on。

 all of them are in some sense what are called general purpose IO pins， input output pins。

Some of them have extra capabilities， they can also be treated as analog pins as you can see over here。

 right the a0 A182 and so on。Others can be are basically meant for use as digital pins。

 but you can also see that they seem to have multiple functionalities you can either treat it as SCLSDA which we will learn about later when we talk about the SPI protocol or they can be configured as D15 D14 which means that their general purpose are uses。

So what are these general purpose I use as we saw， they are some way by which I can communicate with the outside world。

 they basically allow me to have something。Coming out from my CPU。

which can go into some register out here that register is in turn physically connected to one of these pins。

 so if a bit in that register is set to one it would basically cause the corresponding pin to go。

To the high value voltage high voltage value， and if that be set to 0。

 it would make that corresponding pin go to the value ground。So GPIOs in that sensor versatile iops。

 they can be configured in different ways and they are used for multiple things interfacing primarily right and they can be used to interface with devices sensors a sensor could be something like you know a push button something as simple as a push button or it might be more complicated it might be a temperature sensor。

 a carbon dioxide sensor humidity various kinds of things of that sort。诶。

Although not all of them would be connected to GPs。

 you would probably need some other kind of protocol。

 but you could even potentially do it using GPs primarily they are used in order to detect。

Digital S is something a0 or a1。Right。They can also be used as actuators。

 which means that the value written into the GPIO as an output now could be used in order to。

 for example， turn on any leading with this example that we already saw。Now。

 the interesting thing and what makes them particularly versatile is this behavior is configurable you can in fact even。

Take a particular pin and change it from being an input to an output as part of the runtime of the system。

系。And as far as the CPU is concerned， the values that are there in the GP open pins are seen as bits。

In a register。And what is a register it basically is a corresponding a memory location an address from which I can read data and thereby find out what the values of different pins are。

Similarly， I can write to that address or register。

And that would cause certain changes in the actual physical voltages that are present on those pins。

So the programming interface is done through the register or the memory map。

 the physical interface is actually done through all the electronic circuitry that allows us to make all of these connections for us。

So there are a number of important things that you need to understand in the context of how GPIOs are actually used。

 right？And some of them are not purely about programming， they are about the underlying electronics。

 and this is something that often gets missed out when people who have approached microcontrollers purely from a programming point of view。

Face difficulties with regarding certain kinds of programming。

So it's important to sort of keep these different aspects of the microcontroller in mind as you build upon it。

Now， one of them is。When a GPIO is configured as an output what is actually happening is that the CPU is driving the pin what do I mean by driving it means that this particular thing is connected to a 1 or a0 depending on a value which is being sent from the CPU。

Now， driving actually means that this is actually connected to a high voltage supply or it is connected to ground。

which means that if this wire was also being pulled up to ground or down pulled up to VD or pulled down to ground by some other。

Circuit。That would be a problem， it would basically cause some kind of a short circuit which can potentially cause a high current to flow and potentially even burn a chip。

What is done in practice is I usually have some kind of a buffer circuit。

Wwhich makes sure that what is coming in on this side is then able to be driven out comfortably on the other side。

 so this buffer then takes over the responsibility of actually delivering current to this side。Okay。

 so that's the CPU driving a pin。On the input side， the external world is driving the pin。

 so this particular pin。Is assuming that there is data or there is a signal there is some voltage which is attached from here to this buffer and that buffer in turn is going to。

Control the voltage on this particular wire， the physical wire。Right。

And you need to be very careful with these buffers to make sure that you do not try to drive something from the CPU and from the outside world at the same time。

 especially if you try driving them to opposite values。

 let's say you take this up to VDD and the outside world is trying to drive it down to ground it basically means you are creating a short circuit。

A wire that's basically connecting up some high voltage to a low voltage。

A large amount of current will try to flow through the system most likely causing overheating and potentially damaging the circuit So this is something to be avoided。

 you don't want such a thing to happen。 you need to be very clear about which mode you are configuring your system in。

In particular， what it means is that if you have a CPU where you are connecting some outside circuit that' is trying to drive your system。

 right？And at the same time your CPU also tries to drive the system。

 that's when you can really get into trouble and create a short circuit。

So your modes have to be set correctly， you need to make sure that if something is connected to。

An external a sensor from which you are getting data。Your CPU should not also try to drive it。

Wwhichch is incidentally also why by default when the system turns on all pins are pretty much configured as inputs right so that way if you do happen to connect a sensor out here and it is trying to push current in here。

 that's fine the CPU will just try and you know take that current accept it it may not actually read it。

 but it at least gives you time to make sure that all of your connections have been done properly before you start configuring something as an output and trying to drive current out of it。

The mode selection can be done using。A value right which you can basically write into a particular address location or a register location right these are all called the registers of the CPU they are not the same as the registers used for computation。

They are actually registers used for setting various mode parameters。

And what this particular pin allows us to do is that we can isolate the driving circuit in order to prevent short circuits basically what we can do is we can make sure that at any point over here。

 either the CPU or the outside world are allowed to drive onto this particular signal and they are not going to cause a short circuit by both trying to drive a wire。

What that also means is that you should always be careful to explicitly configure pins as inputs or outputs before using them。

The normal default would be that it gets configured as an input that is just for safety if you want to actually make up in toggle or something layer you need to explicitly configure it as an output。

But be very careful that you only configure those pins as outputs that actually need values driven on them。

Because even by accident， if some other voltage tries to connect to a pin that has been configured as an output。

 you could potentially damage your microcontroller。Now， one other thing， which。

An aspect of these pins is that in some cases， you even have things that can sort of switch between analog and digital modes。

There are others where， you know， just the location of the pin pretty much decides whether it's analog or digital。

There are certain pins that could be configured to behave either as analog or digital now what does analog mean？

Analog basically refers to real world signals， those are actual voltages right which can take arbitrary values。

 for example， if I have a 3。3 volt supply。Pretty much any value between 0 and 3。

3 volts can come as a result of that supply。Right valuesal outside that range are not likely to normally happen unless there was some other kind of a temporary waveform that caused。

Rise in the voltage at some place。But values between 0 to 3。

3 volts are naturally present as part of the system itself。On the other hand。

 digital signals logically represent either a 0 or a 1。😊，Physically。

 the 0 would usually be the 0 volt or ground and 1 would usually be the VDD。Digital。Supply voltage。

 right？Now， what happens to a value like  two volts。

And the way that that is handled is digital pins or digital circuits usually have a notion of something called a threshold。

Where they decide that let's say it could be that something above 1。

65 volt which is half of the supply is going to be treated as a logical 1。

 anything below that would be treated as logical 0。

 The point is this is not guaranteed your threshold may not be 1。65 vol it could be 2 volts。

 it could be 3 vol right because logically the system is basically saying that if you have a one。

 it should actually be 3。3 vol。If it's something less than 3。3。

You need to figure out what your thresholds are and make sure that you know they are close enough so that it actually gets treated as a 1 or a0。

So， there is no guarantee of what exactly thresholds will be unless of course the data sheet specifies something specifically right and。

The bottom line is that digital signals have not expected to take on intermediate values for any prolonged period of time；

 they are expected to quickly settle to either ground or we as quickly as possible。

Now analog signals on the other hand are expected to be somewhere in the middle of that range and the way that we deal with them is we use something called analog to digital conversion。

which is usually present in most microcontrollers， not all of them are guaranteed to have envelopeed digital conversion capabilities。

 but most of them do have at least some basic capabilities。

What it allows us to do is to interface with sensors that basically give us an analog input。

And convert those into a set of numbers that can then be processed inside the CPU。

So we will talk more about analog signals later for now。

 just be aware that GPUs could potentially be analog as well。Now。

 there are a few other sort of careabouts， as they say， right for。The circuits， one of them is。

If I have a pin that is configured as an input。Right？

But I have not actually connected anything to it。😊，What voltage am I going to see over here？

And the bottom line is from an electrical point of view I cannot answer that question right I do not know what is connected at the input of this。

 I do not know whether it is 0， I do not know whether it is VDD。

 I do not know whether it is something in between。The point is that all that I can say is no current is flowing in here because there is no circuit this point has been left unconnected。

What we usually the term that we use for it is we say that it is a floating terminal。

And when there is a terminal that is floating like this in general。

 you cannot say what the voltage on it is going to be。In most cases。

 the reason why something is floating is because this particular input also has a high。

Input resistance or an input impedance， as we call it right the impedance also takes into account capac or inductive effects。

 so we usually refer to it as being a high impedance。

And normally what we say is that a floating state right a floating input is considered to be in a high impedance state。

Basically saying that no current can flow in here。But that also means that I do not know what exactly this voltage is going to be。

In some cases this may be al right and you know I can just deal with it and move on。

 but there may be cases where I don't want。This kind of floating。Dominance。So， instead。

 what I could do is I could basically take a resistor。😊，And connect it from this down to ground。

Okay케。Now， what that means is if I have now still left this unconnected。

 it doesn't matter the fact that there is a resistor row here means that this is going to get pulled down to ground because if this voltage was anything other than 0。

Current would flow through this resistor。Until such time as this voltage gets pulled all the way down to  zero and then current stops flowing。

Okay， so it sort of makes sure that this voltage over here is at a safe value a known value more than anything else I don't care whether it' is 0 or whether it' is VDD I just need it to be known I don't want it to be floating around randomly。

So， this is especially important in certain kinds of inputs where let's say I expect something to be connected here and I am sort of reading this input pin value。

Into my CPU as a GPIO assuming that it's connected and based on whether I see a 0 or a 1 I want to actually you know。

Do some kind of behavior。Right。😊，Now， if this was left floating。

 it is quite possible that for some unknown reason that voltage temporarily goes high causes this to become high and in turn triggers some internal functionality that I did not want。

By having a pull down resistor over here， it prevents this kind of false triggering。

 it ensures that unless there is actually an explicit connection out here。

This voltage cannot go high。Now what happens if there is an actual connection which is trying to pull this up to VDD。

 that is fine all that it means is some amount of current will also flow down through this path but this voltage can still be taken sufficiently high that it would be seen as a high voltage by this input。

Remember the thresholds can come into play over there。

 I dont need to pull this all the way up to VDD， I just need to pull it above the threshold so that this sees it as a high voltage。

I could alternately use something called a pull up preor and pull up resistors are basically things which by default。

 if there was no connection out here。Would。Pull this voltage up to VDD。

If there was a connection that tries to pull it down right then that also works what would happen in such a scenario is that I would then have some current flowing through this resistor and down to ground。

This voltage would end up being fairly close to ground。

Although there will be some voltage drop across this resistor and that's fine that's good enough for this input to see it as a low voltage and input 0。

Now， where this becomes particularly useful is there are certain kinds of chips， sensors and so on。

 which are called open brain。In order to really understand this。

 you need to go into how most transistors work， so Im going to sort of skip over that for the time being I dont want to get into the details there。

What is important to know is you can think of it as there is a switch out here。

When that switch is closed， it will definitely pull this voltage down to 0。

But when the switch is open。For whatever reason， right， maybe the sensor is inactive。

This switch is unable to pull this down。Right。What that means is this resistor will then take over and pull this voltage up to VDD。

 which is good thats all that we really need we have some way by which we can pull this up to VDD and whenever the sensor is actively pull it down to ground。

The interesting thing is you can do go one step further and you can connect yet another block like this。

And depending on which one of those。Is active， it can pull this down。To ground。

But if neither of them is active， automatically the result would be pulled up。😊，To VDD。

So this kind of open brain connection basically allows us to connect multiple such。

Devices in parallel at the same point。Effectively creating some kind of a short circuit because we have connected all of them together in the same point。

 but without the problems of a short circuit because that polar preor takes care of ensuring that only one of you know if none of them are active。

Only then it will pull this up to EDD。And at any other point in time。

 one of them would be able to pull the。Output down to 0。

So open drain connections are used in interfacing certain kinds of sensors and you will come across them at various points when you try to build embedded systems。

The other scenario where this becomes useful is something as simple as a push button。

What does a push button do it basically says if I press this button。

 it closes this contact and basically provides a path from this point to ground in other words it pulls this voltage down to 0。

What happens when I release the button， it breaks this connection， right？And at that point。

 I don't have normally if I did not have this pull up resistor， this voltage would then be floating。

But by pulling a。Putting a pull processoror out there。

 I implicitly manage to make sure that whenever the push button is off。

 automatically this gets pulled up to VDD。So it simplifies my circuitry in that sense。

Now keep in mind that if I did not have a resistor out here and just sort of connected this up as a wire。

 that's a problem because what would happen is when I then press this push button I would end up with a short circuit。

 so I do need to have a resistor and in fact even the choice of how big that resistor is is kind of important usually there are standard suggestions given by the data sheets or the manufacturers about how you can do this more importantly。

You can do this kind of pull up just through a configuration setting inside a microcontroller there are actually resistors present inside the chip that you can use as pull up resistors if required。

Now with all of this， what we have seen is that the way you program the GPIOS is by using something called the hardware abstraction layer。

 right we don't want to actually get into the nitty of setting bits in registers at each point。

That' is how it works at the end of the day， but you don't want to keep doing the bit manipulation code again and again。

Highly prone to errors， right？More importantly， the bit manipulation is MCU specific。

 its specific to the particular family and in fact a particular instance of the microcontroller unit that you are working with。

Right。嗯。There might be a microcontroller on which maybe the GPIO base address is different from a very similar other kind of microcontroller。

 or there might be one where a particular pin is actually connected on the sixth location rather than on the fifth location。

Okay。Now， what the hardware abstraction layer allows you to do is as we saw in the previous example。

 right you can just create functions such as HL。Doggr pin。

And that would be sufficient to go and figure out which pin at which address needs to be toggled and how to go about toggling it。

Now， if you came across， if you switched over from an arm microcontroller to a completely different family。

 let's say the ESP series。You probably will still have another HL toggle pin。Function。

Whi does not use the setory set registers used in arm but achieves the same functionality of toggling the pin。

So what that means is the code that you write in C now becomes portable。

 you can basically switch it over by just customizing a very limited set of files which provide the hardware abstraction layer for you。

So in a lot of the programming that we will be looking at。

 the hardware abstraction layer is something that we will either implicitly assume or we will need in order to do anything non trivialvial with it。

An example of the HL。Code is what we already looked at in the C code right you basically have astruct that allows you to define a GPIO。

You can specify things like the mode， pull up， pull down speed and the pin configuration。

 everything over here， and one function called HL JPIO in it will allow you to take care of the configuration details。

Without having to worry about how what parameter do I need to specify in order to make something pull up or an output versus an input or what do I do if I don't want either pull up or pull down resistor to be active because after all I am using this as an output output port。

Right。And various such parameters just get abstracted away using these kind of hash defines or functions and the level at which you can program reaches a higher degree of abstraction。

 which importantly makes it more portable。

![](img/6c750b0a619b02be5d6817a5677eb883_3.png)

![](img/6c750b0a619b02be5d6817a5677eb883_4.png)