# 【全集】圣弗朗西斯泽维尔大学-计算机组成原理-中英字幕-1080P-p08-Lecture-8---可编程逻辑阵列与存储设计思路--BV1iNwQzZEff_p8-

Well， where we were last time， just to review。You， we did the decoders。

 and then we talked about the multiplexs and we talked about the D multis。



![](img/a235dbdc2cff307ea822f87825026adc_1.png)

And the D multix is kind of like a decoder。Except。Instead of just activating one of these things like on or off。

 it just it relays some input， whether it's on or off， that's the key difference。



![](img/a235dbdc2cff307ea822f87825026adc_3.png)

And then I finally， I was setting the programmable logic array in which neat about a programmable logic array。

 you can create any truth table。That's like coherent and you can make it if you follow the pattern of a programmable logic array。

 however， I will warn you it's like a very brute force strategy to create the logic where it might be a lot better or simpler to do it another way。

 but a programmable logic array is like a brute force strategy where you you're guaranteed to get whatever you want。

And they're handy， but there's always like engineering trade offs right where， okay。

 this brute4 strategy works and all， but it's at the cost of a lot more， you know so。Anyways。

 programmable logic arrays or general purpose， it's an idea of a design for implementing really any Boolean functionality we want。

 we can map any input to any desired output。They're effectively decoders。

Where the single decoded output signal may activate multiple final outputs。All right。

 they consist of two main parts， a collection of an gates。Called the and array。

 which acts as the decoder。Followed by a collection of or gates called an or array which activates an output when specific decod signals are high。

Okay。

![](img/a235dbdc2cff307ea822f87825026adc_5.png)

The number of n gates depends on the number of inputs。 So given n inputs。

 there will be a total of two to the n and gates， just like decoders。

 We really do have like one big decoder。All right， where。A signal will activate。

Whenever specific bit patterns arise。

![](img/a235dbdc2cff307ea822f87825026adc_7.png)

And then the number of or gates depends on the number of desired outputs。Imagine it's like， like。

 here's the idea。 Before I get to it， here's the general idea。 We have a decoder。

Let me get a better one。Okay， here's our decoder， okay？And we have， let's say， four outputs。Okay。

 so okay， let's create a truth table。A， B。All right， and we have four outputs。0，1，2，3。

 You can all see this pretty regionally。 well， yeah， hover it over there。 Can you see that cool。

So zero，0，01，1011。So let's say I want like the output to be like 1，1，0，0，0，1，0，1，0，0，0，1，0，1，0，0。

 that's what I want it to be。 Whenever the input is 0，0。 I want the outputs to be。Zero， one， two。

 three。Okay。呃。And then。So really what I have to now do is， okay。

 we've got the decoder part that will like activate one of these signals。

 and really the signal that we get is going to correspond to like the row。

And then we basically brute force will make those outputs high when we see that row。

That's what we're getting at here。 So how can I map this one signal to multiple outputs？ Well。

 that's easy。 I just， you know， I can branch。A signal。To four outputs， right，0，1，2，3。

 this is separated， right？Okay， great， so now I want， well， really， actually I only want01。

I want this to be mapped directly to those things。But then like， when I see this signal here。

 I want this one to be mapped here。 But， oh， oh， can we combine outputs like that。No。

 we use an or gate， so we would actually turn that into an or。Okay。

And we wanted to output to that one， too。 Okay， And then this one， we wanted to come up there。

 But again， we would have to combine those with an or。And then finally。

 this last one we want to go here and we combine that with an R。

Meaning all I really have to do is turn this into a fancy or gate。呃。Right。There as well。

You get the idea。 It's a decoder followed by well， combining whatever outputs we want for each。

You know， of the signals coming from the decoder。That's the idea。 It's a straightforward idea。

 but it's a very brute force idea。So here's an example where we only have three outputs。 Okay， great。

 we can do this。 It doesn't matter， three outputs。So if I want to make a PLA for this。



![](img/a235dbdc2cff307ea822f87825026adc_9.png)

Okay， what do we have here？Two PLAs。2 input PA with some output to make connection of inputs and outputs。

 Yeah， so this is showing like， okay， I've added the step of like， well。

 imagine I've created the decoder here。That's what this is。All right。

 so how do I then map this to that？ Well， that's pretty easy。 We just combine the ors。

That's the idea。So from the table， output put0 is high when the zero is， yeah， ya， whatever。

 So here's the idea。 Here's the programmable logic array for。That design， now you might be wondering。

Why am I showing these lines go on？😡，No real reason other than I think it helps with some visual clarity。

Because the point is that like these lines， like if they weren't there。

 it would be kind of hard to keep track of like， wait， where's going， where， where's going。

 when you see lines like this， it's kind of just showing you that。How do I explain it？

I find it's easier to follow the pattern of like what's happening here。😡。

This end gate outputs to this line。 And then everything that connects to this line is to that end gate。

 Like it's easier to follow it visually， I find。It's not to suggest that these go on forever。 No。

 I mean， they， they're not I mean， if they're used elsewhere， fine， but probably not。

 So it's not to suggest that they go on forever。 It's just there for the visual clarity。

Is that clear what I mean？I think it helps separate things。And you might say。

 why don't I have it here， well I think this one's a little bit more straightforward because this one gets a little kind of like crazy。

What do I want connected where well， it depends like that one one that one， that one， that one。

 you know it's all over the place。I could have more outputs。It's easy to add more outputs to this。

But that's the idea。 This part here， you should be able to recognize that's a decoder， right， 0，0。

01 or sorry，1，0。0，1。It depends on which way you think about it。That's the decoder part。

 And then the decoder goes into like this array of the ors。 That's the idea。And like I was saying。

 with this design， you can implement any truth table design you want， and this is big。All right。

Because this idea is going to come up。Several times。For the compute。

 the the computational system that we're going to design， the computer that we're going to design。

However。A programmable logic array is effectively。A dictionary。Okay。You map a unique input。

 the key to some desired output， whatever you want it to be。 It's like a lookup table。 Okay。

 we can think of programmable logical arrays like this。

 And we're going to think of these things like this because。This we can scale this forever。

But if I said make a seven input PLA with 20 outputs， do you want to make that？😡。

Do you want to start a put no， so we immediately go， okay， but let's just okay。

 here's another one right， as you can see like it's not complicated to make。😡。



![](img/a235dbdc2cff307ea822f87825026adc_11.png)

![](img/a235dbdc2cff307ea822f87825026adc_12.png)

But it's certainly a pain， right， You can look at this and be like， oh who。



![](img/a235dbdc2cff307ea822f87825026adc_14.png)

Now， by the way， you can actually within digital， you can actually。

I'm just showing you right now for the sake of it。 perfectect。 I have it open still。



![](img/a235dbdc2cff307ea822f87825026adc_16.png)

Alysis， synthesis， you can actually design a truth table and it'll generate it for you。

 which is pretty cool。

![](img/a235dbdc2cff307ea822f87825026adc_18.png)

But we're going to skip that step。So the point I'm making with this。😡。



![](img/a235dbdc2cff307ea822f87825026adc_20.png)

Right， like， look at this。 Look at this thing。 It's huge， right， And this is how many input，3 input。



![](img/a235dbdc2cff307ea822f87825026adc_22.png)

It's only three。And this grows exponentially， right， 4， 16，5，32。That's gonna get big， real fast。

 And our computational system is going， you know。It's going to get kind of big。So。



![](img/a235dbdc2cff307ea822f87825026adc_24.png)

If you want to start designing something like this。

 we like to abstract it out and be like it' it's a lookup table。 Alright， that's the idea。

 And we call them lookup tables or Luts。 Okay now there's no specific like symbol for this idea within like digital circuitry。

 And whenever you have like a component。

![](img/a235dbdc2cff307ea822f87825026adc_26.png)

Where like there's no specific symbol。 You just kind of like add it。

 maybe you label it like a box with a lot。 It's a lookup table。 Allright。

 you're gonna to see a lot of abstraction that looks just like a box。



![](img/a235dbdc2cff307ea822f87825026adc_28.png)

Like that。All right， so this lookup table， I can go and manipulate this lookup table to give me whatever I want。



![](img/a235dbdc2cff307ea822f87825026adc_30.png)

![](img/a235dbdc2cff307ea822f87825026adc_31.png)

Do I show you？Yeah。Let me make sure I didn't miss anything here。 Okay。

 maps the decod single through the overer gates， the basic design。 So this design。



![](img/a235dbdc2cff307ea822f87825026adc_33.png)

's again， I want to be clear if I were to tell you right now， if on a test。

 I said make a four input programmable logic array that does this。

 it should be easy for you to do it， the hardest part would just be making sure you're not making clerical errors。

😡，All right， because it's just a decoder。😡，Followed by Ya map each decoded signal to the output you want high and they might need to be connected through end gates to avoid short circuits。

😡。

![](img/a235dbdc2cff307ea822f87825026adc_35.png)

Okay， it's very simple but painful。 And that's why we say， okay， just a look up table。



![](img/a235dbdc2cff307ea822f87825026adc_37.png)

Okay， one may have realized it's very， it's like a map dictionary lookup table， in fact。

 within digital programmable logic array are called lookup tables， below is a figure， there we go。



![](img/a235dbdc2cff307ea822f87825026adc_39.png)

![](img/a235dbdc2cff307ea822f87825026adc_40.png)

Okay， lookup tables are an abstract idea and as such。

 the physical implementation is often not important。We know this functionality we want。

 So how does it Yeah， So in practice， these lookup tables could be programmable logic arrays constructed with ans。

 arrays and or arrays， or they could be implemented with a form of memory mapping。

We're going to learn about memory very soon。 but at the end of the day。Like Ram， if I say wrong。

 do you know what that means？😡，Really？You don't know。What does RA mean？

Please tell me more than one person knew that。Okay， good。But no one knows what wrong means。

Read only memory。 It's fine。 It's fine。 It's fine。 It's you shouldn't feel bad about yourself if you don't know。

 but maybe a little bit。いや。They don't remember CD Ro fair enough， right， you know what CD Roms are？

Some people actually said no， all right， you know， DVDs， what we have before those bad boys。W hears。

 please tell me you know what a DVD is Okay good just checking because it was like， okay。

 I guess blue razor though， right， but okay。ど大丈夫です。They are and they， you know。

 they're a niche technology because streaming became so big， right that you know。

 they kind of anyways， wrong， read only memory。 So random access memory。

We're going to talk about memory in more detail， but you can envision memory pretty as a nice analog as like a list。

All right think of a Python list。😡，All right， where you've got。

And we like to pretend it goes on forever， but it doesn't。But a list has indices， right？Okay。

And with random access memory， what I can say is I've got some data stored at index。

 but if it's memory， usually we would say like address， but you know index address。

 and we kind of we mix and match these words often I could say go to memory address 3 and put the number 14 in there All right。

😡，And go to memory address 1 and put the letter B in there。 Okay， cool， And then later I can be like。

 what did I put in memory address 3， you know， I can go investigate what's there。

And then I can modify what's there with random access memory。 It's nice。 It's volatile。

 It can change。 We're going to build Ram within digital。 It's going to be fine。😊，It's great。

There's also read only memory， which is a memory which you can write to。

 but it's not designed for frequent writes， it's designed for reads。😡，When you program it， obviously。

 you're writing to it， but it's not really designed to be changed once it's set。

 And what's nice about Rom， too is like on your computer with Ram， although you use something called。

DRA。Well， there's DRA， D I might be getting wrong， but this is not important。The Ram you have。

 like when you power off your computer， the information in Ram is no， it's gone。 right， That's fine。

 with rum， the idea is it's persistent。 Okay， but that really does depend on how things are implemented。

 We're not gonna get too， too， too much into it。 But the end of the day。

You can treat Rome as a lookup table。Address， value。Going to their input bit pattern is like。

The address and the output is what's stored at that address。

It's an abstract idea how it's implemented， whether it's a programmable logic array。

 read only memory， whatever， it's a lookup table。 it's a more abstract idea that is separate from its underlying implementation。

 All right，s that's the point I'm making here。😡，Any questions about that？All right。

So functional completeness。As seen with programmable logic arrays。

 any Boolean logic function can be implemented systematically。In other words。

 any function could be physically created with a configuration of an gates and or gates and knock gates。

 because the decoder has a series of knock gates too right inside of it。

So this means that the set and or not is functionally complete， you can do whatever you want。😡。

But as we have seen in the labs and in your assignment。

 raise your hand if you're not done the assignment。Wow。Halfway， okay。Digital card taste。man。

 I really made it way too easy for you。Don't worry。

 I won't make that mistake next time It depend your're hedging now， Okay All right， so whatever。

 although only other gates exist， they're not necessary。

 it's not necessary that we have exclusive or because we can make exclusive or with these gates。😡。

Who here made？Remember how I said a moment ago how。

These programmable logic arrays are like they're like brute force， though， right。

How many of you made your exclusive or with a programmable logic right？No， but you could。

So how did you？Point being like there might be other ways to go about doing it。So nevertheless。

 they may make configurations of circuit easier， so even though and or not are all you really need。

We might like a exclusive orgates because you know it's is easier to write an exclusive orgate。

 it's a more abstract idea。 However， review to Morgan's laws， these two things here。

 these show that with or and not，I can create the functionality of end。😡，Right why， well。

 look at this first one here， right？😡，If I not A。Or not B， I get not A and B， and if I not that。

 I get A and B， that's just A。Right， because I nodded a knot and that's you know。

So with only or and not， I can create and， and similarly， with only and and not， I can create or。

That's what I'm showing here。So here's like that， right？



![](img/a235dbdc2cff307ea822f87825026adc_42.png)

哥。

![](img/a235dbdc2cff307ea822f87825026adc_44.png)

However， as we have clearly seen from labs and the assignment。You can go even lower。

If we give ourselves only nor。Or。And。We can build everything。

So the minimal set to do everything in a computer。😡，Is Nant。Or nor， that's all you need。To me。

 I want to make sure you gain an appreciation。For that。

All you actually need is the fact that we have true and false。And A B。And let's do like no。Oh no。

 yeah。Let's do Nan， I like Nan better。That's all you need。 This， the fact that this maps to this。

 this maps to this， This maps to this， This maps to this。 That's all you actually need。

To make all of the computers that we ever use。It's wild。 That's it。 You need。Three things。A true。

 false state。A01， some binary state。And this operation， that's it。

 and I know we kind of joked about it before if you're like， well， man， that's really not an end。😡。

Forget the name。 I don't need to name this。I don't care what I call it。

 That's the mapping I care about with that mapping， I can do whatever I want。😡，In fact。

 because for engineering reasons， it's easier to fabricate one type of gateit。

That's what I literally do。I make a crap ton of na gates and configure them。

 And that's how these computers work。It's crazy。I don't know。 I hope you get what I mean。

That right there got us to the moon。All right。Anyways。

Any questions about any of that ran right there。I don't know， it wasn't very much， though。

I don't even know if it was that high。 Someone looked it up real quick。

 How much Ram was on the spaceship that went to the moon。It's all to me。

 that's where when you were working in such a limited。Constrained。4 kilobytes， you bys are bits。Okay。

 four kilobytes，我这个跑那吧。How much do you have on your computer？16 gigs at the least。It's a lot more。

 that's orders of magnitude more。But that's all you need。 right， It's crazy。It's always fun to me。

Working in suchtrain constrained spaces， like minimal Ram， minimal instruction set。

Because that's really like， it forces you to be creative。 That's really like you see like， like。

 like。Like a form of artistic expression for lack of a better term。What were you going to say？



![](img/a235dbdc2cff307ea822f87825026adc_46.png)

Yes。I mean。Depending on how you physically implemented it。

 if I've got like a series of gates on a breadboard。

 I can go and change out the gates if I really wanted。

 but programmable in the sense that like once I create it， like。

 I can program it and don't think programming as like typing code as like。

You could think of programming as like who knows but a never mind。Like I just I design it。

 I program this thesal array to do whatever I want， that's what it means。😡。

If I've like built this onto like an integrated circuit。Yeah。

 I'm probably not going to be able to go change it out very easily， right。

 but if I've got like a series of gates。On a breadboard， yeah， I can just swap them out。

 however I want。 Usually all you need to swap out is like this configuration because the decoder is the decoder。

Yeah。Other questions？

![](img/a235dbdc2cff307ea822f87825026adc_48.png)

All right， what have we got next？

![](img/a235dbdc2cff307ea822f87825026adc_50.png)

Memory， oh， speak of the devil。 Alright， so until now， all the circuits we've made。😊，There's no like。

Their functionality never depended on a state， Some information that existed from before， like no。

 no state。All right。There was no use of stored information， but obviously the computers we use。😡。

It's important to have information stored right like what was the result of the last operation I did or like what was that picture I had stored on my computer like you want to store data So yeah obviously so memory can be used to store data such as the value of a variable or some instructions like a program。

When you have RA on your computer， your RA， whenever you load up a program。

 your RA is filled with data。😡，And instructions。They share the same address space in the computer systems we use。

 you could design a computer system where they have separate address spaces。

 but we don't typically use those， and there's pros and cons， but anyways。😡，Instructions and data。😡。

Although really instructions。Just data， but we like to talk about these things as separate things。

 even though they really are， instructions are it's just data。😡，All right， bits， bytes and data。

All right。Before getting into the details of memory。

 I want to make sure we're clear on encoded and decod information。

 I've hit this point several times already this semester， we're to the end of the third week， right？

So part of， right， it's the third week， right。Yeah。嗯。

All values within a typical computer are encoded as some binary pattern， right？So if I have。0，1，1，0。

0，0，0，1。 What is that data， you don't really know， I mean， you know that like it's an encoding 0，1，1。

0，0，0，01 probably means something， and maybe it doesn't。But it probably means something。

 but what does it mean you don't know unless you are told how to decode it。😡。

So the binary pattern is an encoding that can have different meaning。

 depending on what it's encoding。 And literally， if you were to open up your computer and be like。

 what is this， that pattern， if you look at it in terms of like， what's its binary。

 Like what's its integer value。 Well， it's 97， B 10， It's 97， Great。

 but it could also mean lowercase A。The pattern for 97 and lowercase A it's exactly the same。0，1，1，0。

0， I can't see that。 0110，0，001 means 97， and it also means a。😡。

But I couldn't tell you what it really means unless I told you， what's the encoding？All right。

 to be very clear that's。What I mean here？So the binary patterns have different meaning。😡。

It could also encode the color blue。 It could also be a pattern to control circuitry within your CPU。

 to perform something like addition。You don't know。Until I tell you or until you know somehow。

 what is it encoding。The encoding and the decoding。Are separate things。

You need some function to map one to the other。Is that clear？😡，All right， no， okay。

 the word data is used to refer to。 So this is like traditionally speaking， I'm going to abuse this。

 Everybody does。 But if we want to be really pedantic， the word data。

Is used to refer to raw values and symbols that have no like intrinsic meaning。

 While the word information really does have a separate meaning。

 You might mean like data information。 What's the difference。 Well， here's the difference。

 Data is like the raw values， symbols， whatever， but information。

ItRefers to like the meaning of the data in some context。

 There actually is a difference in what these words mean。 Now。

 how many of you have been aware of this difference。One person that might be lying。

 you're just trying to impress me。You know， well， there you go two people in this room knew， wow。

 right， point being， how important is it that we differentiate here？In our lives。

 we've gotten this far。 It's not。 I' I'm going to mix this up。 We are all going to mix this up。

 But you know， it's important to be aware that these have these words have separate meaning for the sake of。

You know that has meaning for us here， right，0，1，0，0，1，1，1。 Oh， that means a， right。All right。

 for example， the number three alone is data， but the number three can be information if it's referring to some quantity of  duck swimming in a pool or something。

So 01，1，0，0001 is data， but what it means is information， okay。I'm going to mix this up。

 You're going to mix this up， whatever。 It's fine。 not too much of a big deal。 but， you know。

 there is a differentiation here。A single bit。Is the most basic unit of data in a typical。Computing。

In a typical computing system， I don't know what I mean there， but a typical computing apparently。

 is already discussed a bit is a single binary digit， okay。It can have one of two values， a 0 or a1。

 as opposed to a decimal digit， which can take on the value 0，1，2，3，4，5，6，7，8， or 9， So binary  one。

 that's a bit。A bit is represented within computers as a single signal。

These bit signals can take on two possible states， we often refer to this as zero。Or a one。

Really there are no zeros and ones in these computers that's either the signal is there or not on or off。

 high voltage low voltage， but we think of them as on or off this means that with one single bit。

 I can represent two unique values， we know that。I can have two unique states。

 I know especially because how I introduced binary， when I introduced binary。

 I introduced it such that we were referring to integers to numbers right So you're like， oh yeah。

 I could take on the value of zero or1 Yes。😡，But you're already like assigning。Meaning to the states。

Where really it's just。A pattern。 It's just one of two states。We like to assign the value， okay。

 it's off， so it's zero。😡。

![](img/a235dbdc2cff307ea822f87825026adc_52.png)

And then what there， here's another bit。Now it's  one， right， 0，1， the value 0 and the value one。

 great， but we've already assigned meaning。The fact that it's on or off doesn't necessarily mean it must be a0 or a1 in terms of like when I say mean the integer 0 or the integer 1。

 it's just two states。😡，Okay。哥。

![](img/a235dbdc2cff307ea822f87825026adc_54.png)

As more bits and signals get added， more possible combinations of states。

 more unique values can be created。

![](img/a235dbdc2cff307ea822f87825026adc_56.png)

So in like base2 with n bits， a total of2 to the n unique values can be represented。

 so with two bits I can have four states again， we can look at this be like， oh， that's0，1，2，3， yes。

😡。

![](img/a235dbdc2cff307ea822f87825026adc_58.png)

But I'm assigning the labels 0，1，2，3。 Really， it's just these four unique patterns that I presented in this order。

😡。

![](img/a235dbdc2cff307ea822f87825026adc_60.png)

All right。I'm emphasizing this to really hit home the differentiation between in encoding and meaning。

 the data versus information， they are separate。And having this in your mind is going to be very important as we go forward。

😡。

![](img/a235dbdc2cff307ea822f87825026adc_62.png)

Here's the four states， right？Off， off， off， on， on， off， on， on。Right， cool。Any questions so far？



![](img/a235dbdc2cff307ea822f87825026adc_64.png)

A bite。Is a group of eight bits。The reason why it's eight。Is。It's not arbitrary。

 but it's nearly arbitrary， and it's for historical reasons and practical reasons as well。

 We're not going to worry about covering why it's eight。But Ed is。 Allright。

 It has to do with like letters and the old computers that they designed。 And then they went with 8。

 And from that reason， were with 8。 I've probably said this to y all before。

 I always thought it would be really cool to have a course on， like。😊，The weird trivia of computers。

And like， why is a byte 8 bits， right， stuff like that， I always tell be kind of neat to learn why。

 but it's not important right now。

![](img/a235dbdc2cff307ea822f87825026adc_66.png)

Why is Vm ridiculous， well， there's a reason for that。And it has to do with the old keyboards。

 but whatever。All right， so here is a byte，  two to the eight，  five，8。



![](img/a235dbdc2cff307ea822f87825026adc_68.png)

Bits， I can represent two to the power of 8 unique things。 I can have two to the power 8。

 unique patterns。

![](img/a235dbdc2cff307ea822f87825026adc_70.png)

So that means a total of 256 unique values。 it could represent the numbers between0 and 255。

 or it could represent letters and other characters and whatnot cool， cool。So here's 011，00，001。



![](img/a235dbdc2cff307ea822f87825026adc_72.png)

0，1，1，0，0，0，0，1， assuming we go in that direction。All right。

And above is an example of a byte encoding some data。

 assuming the top signal is the least significant bit。 This pattern is 0，1，1，0，0，0，0，1。 Like I said。

 but it has no meaning without its context。 Really， that pattern is just some data。

 It's not really any information。 doesnn't tell us anything。



![](img/a235dbdc2cff307ea822f87825026adc_74.png)

When I say least significant bit， I mean this one。Most significant bit， I mean that one。

Seeme with like most significant digit， right。Of the number 752。

 which one of these numbers is the most significant。 Well， it's the 7。 That's， that's the big one。

 right。That's what I mean。

![](img/a235dbdc2cff307ea822f87825026adc_76.png)

Random access ran。Random access memory。Provides a way to store data for later use。

There are several different broad types of memory within a computer。

 and they all serve the same general purpose。For our course now。

 we're going to focus on two different types of memory， random access memory。

It stores data and instructions the computer is using and registers。

 that's like storing the data and instructions that like the CPU is actively like processing。

All right。For this topic， we're going to be talking a little bit about RA。😡。

So we know what a bite is。Now we're talking about RA， so how are these things related？Okay。Address。

 space and address ability。 I'm throwing like definitions at you。

 but I'm gonna to show you what they mean。 And I think it it's gonna be kind of easy to。

 to understand。 So in a typical computer， Ram stores data。

 the computer is lose is using along with instructions that the of the program being run。

And like I said， technically， instructions are data， but whatever。

So RA is commonly made up of a number of memory locations like I was talking about with a list。

 think of a list。That's really long where you can index these things。

 Each of these locations has a unique identifier with a memory address。 That's like the index。

The number of uniquely identifiable locations is referred to the address space。So if I had。

How can I word this？If I had。Two bits。To address。Memory， I can have a total of four memory addresses。

 that's the address space。Each memory location stores some amount of data or instruction。

 the same thing。😡，And the amount of data stored in each location is the memory's addressability。😡。

These things are separate， though， and it might be kind of hard to kind of wrap your head around it。

 but we'll see。So usually Ram is byte addressable in the computer systems that we use today。

Ram is typically byte addressable， meaning I have a unique identifier that can pinpoint every byte。

 every grouping of 8 bits。 Okay， that doesn't mean， like， for example。

 like if you're using computers， like if you're programming in Java。嗯。And you access an integer。

An integer might take up a few。 like if you're storing， someone do me a favor。 And like in Java。

 how many bytes is is an int。4， that's what I thought。32 bits 32 bit integers。

 meaning we can uniquely identify like 2 billion or so integers right or  four but whatever it is。

 two to the power of what's two to the power of 32 Someone typed that in real quick。

It's probably like 4 billion， right？4our billion and a half， something like that。4。

29 billion so that's why who here took 162 with me last semester？😡，You might not remember this。😡。

But wait，162 last year。 That's what I meant to say。 You might not remember this。

 But do you remember in the first assignment。How to store the population。We couldn't use integers。😡。

We had to use lungs。Double is floating point， double precision。 We had to use lungs。

 And the reason is because， well， we might have populations that are over。What 32 bits can represent？

Now we could have gotten around it on our current planet。

 in the current state of things by using an unsigned integer。

 but those don't exist in Java it's a whole thing， we're going to learn about that later。



![](img/a235dbdc2cff307ea822f87825026adc_78.png)

Point being whatever， whatever， whatever。 We have four bys。 Okay， so our Ram。

 your our computers are byte addressable。 Your computer has the ability to be like。D， like A， B，C， D。

 E， all of these things represent 1 by。 Okay， there's 8 zeros and ones in here。 Okay。

 some combination of them。Your computer has the ability to say like give me the one here。

 give me that one， it can。😡，Depending on the data。Your computer knows if I want to decode this。

 there's a little bit more going on。 It goes like， okay， well， an integer is actually4。

 So if I want the integer stored at index or at memoryage 0，0，1，1。It's actually like 1，2，3，4。

 It actually takes up this chunk。And in certain in if you were to play around with C plus plus。

 for example， you could and you start playing around with pointers。

If you add one to an integer point here， it actually adds 4。 I'm pretty sure that's how it works。

 And you'd be like， why is it adding 4， Well， it's actually adding like how much room， like how many。

 how much room you would have to go to get to the next integer。It's neat， right？Okay， cool。 So like。

 think if you had an integer array， an array of size 4 of  four integers。 Well， you would need like1。

2，3，4。 That's one integer，1，2，3，4。 That's another integer，1，2，3，4。 But at the end of the day。

 your computer is still by addressable。 Each one of these memory locations。😊，Stores。A bite。

And I can get it。😡，きちき。Yeah。All right， so the above figure provides a high level visualization of Ram。

 In this figure， there are 16 unique memory locations。 How do I know it's 16 while there's。



![](img/a235dbdc2cff307ea822f87825026adc_80.png)

Four bits。So with four bits， I can uniquely specify。16 things。

And we usually refer to these addresses based on their integer value。

 So address 0 through address 15， because 0，0，0，0 means 0 and 1，1，1，1 means 15。 And you're like。

 wait， he said 16，15。

![](img/a235dbdc2cff307ea822f87825026adc_82.png)

![](img/a235dbdc2cff307ea822f87825026adc_83.png)

And 0 is also a thing。 right， Don't forget about 0。



![](img/a235dbdc2cff307ea822f87825026adc_85.png)

1 through 15 and 0。In this figure， there are 16 unique locations。

 each memory address contains some data represented here as some character。Here'm ABC。

 it's just some arbitrary value。 It's not oh， the byte that represents the letter A， no。

 it's just whatever。

![](img/a235dbdc2cff307ea822f87825026adc_87.png)

I just picked a symbol。If one， for example， asked， what is stored at memory address 3。

 the answer would be D。😡，0，1，2，3， there we go， cool。If if you're like， yeah。

 this is just like a list， nailed it。 absolutelysolute， Good job。However， like memory addresses。

 the data being stored is some pattern of zeros and ones， cool。All right， any questions so far？



![](img/a235dbdc2cff307ea822f87825026adc_89.png)

Okay， so imagine。We're going to start with this ideal like what do we want。

 and then we're going to build it。😡。

![](img/a235dbdc2cff307ea822f87825026adc_91.png)

Okay， so let's try to like think， okay， how would we want to do this， Well。

 imagine I've got some magic。😊，Construction， some some magic。Way to store one bit。One bit memory。

 Okay I'm representing it as a box from digital。 All right。

 This box doesn't exist as as this within digital。 but let's pretend we have something like this。

 I can store one bit like that。

![](img/a235dbdc2cff307ea822f87825026adc_93.png)

So。If I want to store more than one bit， well， I can just get more of them， right if one is one bit。

😡，I can put four together and have four bits somehow。

 how we configure these things we'll figure out later， but the idea is if one can store one bit。

 four can store four bits。

![](img/a235dbdc2cff307ea822f87825026adc_95.png)

If one now wants the ability to store several groups of four bits， well。

 I could just stack those groupings of four bits。

![](img/a235dbdc2cff307ea822f87825026adc_97.png)

![](img/a235dbdc2cff307ea822f87825026adc_98.png)

If I say， give me this one， will I get these four bits。 If I say give me this one。

 I get these four bits， right。We could pretend maybe these are the like this is the address space。😡。

Okay？Do I want 0，0，0，1，1，0， or11？And the addressability here would be four bits， half a byte。😡。

Anyone know what the general word for a half a bitete is？A nibble， that's not a joke。

 that's what it is。

![](img/a235dbdc2cff307ea822f87825026adc_100.png)

Anyways。Well， because it's not a whole bite， it's a li。Right， anyways， come on。 That's funny。

 You're allowed to laugh at that。 So address space would be like， sorry， how much we have here。

 and address ability is， well， how much can I get out of here。

 This would be like half bite at4 bit addressable。😊， only four spaces， cool。



![](img/a235dbdc2cff307ea822f87825026adc_102.png)

So consider a4 by four block of Ram， Consider this。

4 bits per memory address and four memory addresses。 So how many bits。

Can I act like how many bits can I actually store here， well 16， right？😡。



![](img/a235dbdc2cff307ea822f87825026adc_104.png)

Four by four。

![](img/a235dbdc2cff307ea822f87825026adc_106.png)

1，2，3，4，5，6，7，8，9，10，12，3，4，15，16。 I can store 16 unique bits， which is neat。😊。



![](img/a235dbdc2cff307ea822f87825026adc_108.png)

For this Ram to be useful， though， we need a way to be able to put data into it and get data from it。

 So I need a way to be like， okay， go to this。😡，This row of four bits。



![](img/a235dbdc2cff307ea822f87825026adc_110.png)

And put information in it or retrieve information from it。 We need some way to be able to do that。

I would need two address lines to specify。hich twoWhich of the rows I have， right？😡，In fact。

Doesn't that sound kind of like a decoder？

![](img/a235dbdc2cff307ea822f87825026adc_112.png)

If I had two address lines， I could activate one。Of these four rows with a decoder， that's perfect。



![](img/a235dbdc2cff307ea822f87825026adc_114.png)

I would need four lines coming in。Right， so maybe it's actually more like a de multixture。

 If I've got signals come maybe not。 I don't know。 We'll figure out。

I'd have four lines coming in to be able to put data into RA。😡。

So I specify one of these rows with like a decoder or something。😡。



![](img/a235dbdc2cff307ea822f87825026adc_116.png)

But then I have lines going to each of these things to be able to like， well。

 what value do I want to store in each of these things？😡，So I would have four lines。Going to these。

 well， all of them really， and four lines coming out， right。

 because I want to be able to get data out as well。😡。



![](img/a235dbdc2cff307ea822f87825026adc_118.png)

![](img/a235dbdc2cff307ea822f87825026adc_119.png)

Four data lines required to input the data into the four things。

 and I'd have four lines coming out to get information out。😡，Now， fortunately。

 decoders the multiplexures， we already talked about decoders and multiplepleures。😡。

And so they provide a way for us to do exactly this。



![](img/a235dbdc2cff307ea822f87825026adc_121.png)

This is like some configuration we could have。I've got my decoder to activate one of these lines。😡。

RightNow you might be like， is it more important that like the decoder let's go， no。

 I'm just like showing you with some consistency。How like， okay， this would like activate。😡，This row。

 okay， the fact that the lines， oh， the fact that it's going to the second row， second。

 second input on this button， and that's not really actually important。

 I'm just showing how it's connected。And this would be the data lines。

 So maybe the data line could be trying to put the data in all of these rows。😡，For each bit along。

 but only the one that gets activated would actually read that data from that line。😡，Okay。

So let's say this row is giving me a one。😡，There's a one trying to be put into each of these boxes。

 but only the address line。That I care about would actually accept it。😡，Okay it's turning its ear on。



![](img/a235dbdc2cff307ea822f87825026adc_123.png)

And then similarly to output， they're all outputting。But this is a multiplexer。

 They're all outputting。 but which of these lines。Well， depending on the address line。

 which one do I actually want to output？😡。

![](img/a235dbdc2cff307ea822f87825026adc_125.png)

We'll start back up here on Tuesday， we'll start with this picture here， but this is the idea。



![](img/a235dbdc2cff307ea822f87825026adc_127.png)