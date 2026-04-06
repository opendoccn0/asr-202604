# 【全集】圣弗朗西斯泽维尔大学-计算机组成原理-中英字幕-1080P-p07-Lecture-7---译码器与多路复用器--BV1iNwQzZEff_p7-

All right， here we go for real this time。

![](img/eccdee7fe53dd125c3d8e55b8494580f_1.png)

Is it clear how this first column ignore the other columns right now？



![](img/eccdee7fe53dd125c3d8e55b8494580f_3.png)

We're just talking about this column。It's not A and not B。 We get that， not A and not B。

 That's that whole column， okay。

![](img/eccdee7fe53dd125c3d8e55b8494580f_5.png)

Do I have that example， Okay， I don't。And this is what it would look like。

 This is what I'm using those little circle shorthand。

 I could also draw it with actual name and gate， like not Gs， part of me， but。



![](img/eccdee7fe53dd125c3d8e55b8494580f_7.png)

If I want the second column。😡，Well， that's not A and B。Right， think about that。 Not a。

That's one And B。 Well that'd be a1 and a0。 That's 0。1 and one， that's a one。 Hey， there we go。

And then 0，0， and 0。1 is0。Did somebody。No， you're not。Get it here。Close the door behind you。



![](img/eccdee7fe53dd125c3d8e55b8494580f_9.png)

So the next column is this。

![](img/eccdee7fe53dd125c3d8e55b8494580f_11.png)

In fact， whenever you want like a force a pattern， when you want to force a very specific pattern。

 we can make use of an gates。 So I'm going jump down to here。



![](img/eccdee7fe53dd125c3d8e55b8494580f_13.png)

![](img/eccdee7fe53dd125c3d8e55b8494580f_14.png)

This where we finished last time， right， this will only be true。

This will only because remember and typically。

![](img/eccdee7fe53dd125c3d8e55b8494580f_16.png)

Within。Only one combination of inputs will ever give you like a true。

 Every other combination gives you 0。

![](img/eccdee7fe53dd125c3d8e55b8494580f_18.png)

So ans are really great for when you want。A very specific pattern。Here the pattern would be 01。

01-0011。If that was the input pattern， we output a1， otherwise， it's a zero。😡。

So we're leveraging this fact。

![](img/eccdee7fe53dd125c3d8e55b8494580f_20.png)

And that's what we're doing here。I want to see a0， zero。I output this。 If I see a 0，1， I output that。

 If I see a 1，0， I output that one。 If I see a 1，1， I output that one。



![](img/eccdee7fe53dd125c3d8e55b8494580f_22.png)

If I see is like， if I see anyone's combination on any other gate， it won't produce anything。



![](img/eccdee7fe53dd125c3d8e55b8494580f_24.png)

I mean， here with two inputs， I could only have four possible combinations。

 and one of these four gates， only one will ever be active at a time because we've generated all permutations or combinations。

 whatever。

![](img/eccdee7fe53dd125c3d8e55b8494580f_26.png)

![](img/eccdee7fe53dd125c3d8e55b8494580f_27.png)

Clear。So that's what's going on here。

![](img/eccdee7fe53dd125c3d8e55b8494580f_29.png)

And remember， this was that decoder。 That was that thing where like， I'm controlling my sprinklers。

 right。

![](img/eccdee7fe53dd125c3d8e55b8494580f_31.png)

With two buttons， I can control a total of four。This design scales forever。😡。



![](img/eccdee7fe53dd125c3d8e55b8494580f_33.png)

We could make a  three bit decoder really easily。Following the same general pattern。



![](img/eccdee7fe53dd125c3d8e55b8494580f_35.png)

Any questions about the decoder？

![](img/eccdee7fe53dd125c3d8e55b8494580f_37.png)

![](img/eccdee7fe53dd125c3d8e55b8494580f_38.png)

啊。in general， and gates with various averted inputs are ideal for situations where a very specific input pattern is required。



![](img/eccdee7fe53dd125c3d8e55b8494580f_40.png)

And this is where we were going。 We talked about the decoder symbol。 It's that。

 what do we conclude it was It was a rhombus。

![](img/eccdee7fe53dd125c3d8e55b8494580f_42.png)

Trapazoid， fine。 Okay， its trapezoid。 This is the symbol。Right， this part specifically。It's a2 bit。

 meaning it would have a possible four outputs。But we noticed that there's only one input line。

 Remember， we talked about this at the end of last time。

 but we can do that with this splitter merger thing where you can effectively combine。

Multiple signals on a single line。

![](img/eccdee7fe53dd125c3d8e55b8494580f_44.png)

It's going to become very important once you start having bigger and bigger circuits。



![](img/eccdee7fe53dd125c3d8e55b8494580f_46.png)

Yeah。You don't。I don't know。 Digital make it mad if it's not connected to something。 Let's find out。

 Let's just find out for fun。

![](img/eccdee7fe53dd125c3d8e55b8494580f_48.png)

Oh， it been running all day？哦哦 어。What am I doing。Lodger。Okay， there's those。 Okay， gray and then。



![](img/eccdee7fe53dd125c3d8e55b8494580f_50.png)

Maybe I don't actually have a circuit for that。 So here we'll just do a new one。 Let's build it。



![](img/eccdee7fe53dd125c3d8e55b8494580f_52.png)

And because we might be doing a bunch of this today。

 I'm just going to do what I did yesterday and steal this mouse。Of course。

 I don't have enough USB ports。 Oh my goodness。Alright， I guess I'm not stealing this mouse， shootot。

Components。Under plexors， we have a decoder。Let's make it a two bit。So with two。

 we can have a maximum。Of four， but let's find out if digital requires us to have four in principle。

We don't need。4。We just need a。We can have that most for， right？But the question is。

 does digital require us to have four connections， and maybe it does。Let's find out。If it does。

 there is a way to make it not complain。We can actually do this， by the way。And then。



![](img/eccdee7fe53dd125c3d8e55b8494580f_54.png)

Roof databits。 Yeah， so we don't need the splitter。

 I can actually set this input to be multiple bits。



![](img/eccdee7fe53dd125c3d8e55b8494580f_56.png)

So， I say。And then I can be like， okay， I want it to be。Do， okay yeah。And then。3， cool。

So let's see what happens if we don't have one。

![](img/eccdee7fe53dd125c3d8e55b8494580f_58.png)

It's still happy there。 But what happens there。 Yeah， it's fine。 Okay， I guess in digital。

 we could ignore one。 If it wouldn't let us ignore， there is like， you can connect it to ground。

 You can connect it to this， like， not connected component。😊。



![](img/eccdee7fe53dd125c3d8e55b8494580f_60.png)

![](img/eccdee7fe53dd125c3d8e55b8494580f_61.png)

To mean like yes， shut up， you know， that type of thing。yeah。For the sake of。

Making it match what we had， let's use a， again， a splitter and a merger it looks like by default it wants to merge two4 bit lines into an  eight bit line。

 we want two1 bits into a2 bit。

![](img/eccdee7fe53dd125c3d8e55b8494580f_63.png)

And input。I'm going to make it a small shape。Zero， one。2。😔，W， oh， and wow。We can put that back。L。

It should be clear that。Although with the two bits。Like it should be clear that order matters， right？

01 gives us this and 10 gives us this。It could be the case where you can。Near this。我马是。Right。

 and then suddenly， you're like， okay，0，1。 you're like， what， that's not what。 Well， yeah。

 cause I've changed the order of the bits。 be mindful of the order of the bits here。

 this is the0 bit。 This is the first bit and so on and so on and so on。 So just be mindful of that。

 I can get you。

![](img/eccdee7fe53dd125c3d8e55b8494580f_65.png)

In fact， be mindful of like， okay， we have A and B。Right？And notice that， like in this example。

 this would actually be the zeroth bit。 and this would be the one bit。We we read it right to left。

Be aware of that。 I mean。Am I really， I mean， that's just by convention， right。

 It doesn't have to be， but。Be aware of what bits what。Okay。Questions or anything， concerns。

 comments。

![](img/eccdee7fe53dd125c3d8e55b8494580f_67.png)

Okay。This， though， like this is what we built。

![](img/eccdee7fe53dd125c3d8e55b8494580f_69.png)

This。And this， the same thing。Okay。

![](img/eccdee7fe53dd125c3d8e55b8494580f_71.png)

This is an example of a combinational logic where like， there's no like。



![](img/eccdee7fe53dd125c3d8e55b8494580f_73.png)

The output depends entirely on the input of this and no other like state or anything。



![](img/eccdee7fe53dd125c3d8e55b8494580f_75.png)

And。

![](img/eccdee7fe53dd125c3d8e55b8494580f_77.png)

Because this design pattern is so frequent。

![](img/eccdee7fe53dd125c3d8e55b8494580f_79.png)

We generalize it。With this symbol。

![](img/eccdee7fe53dd125c3d8e55b8494580f_81.png)

The point is， whenever you see this symbol like that right there， really。

 what I have is that an gate configuration。Okay。But this is an abstraction。

So we already now have another layer of abstraction。



![](img/eccdee7fe53dd125c3d8e55b8494580f_83.png)

Right， transistors to gates， to fancier gates， to things like this。



![](img/eccdee7fe53dd125c3d8e55b8494580f_85.png)

We're moving quickly。A lot of abstraction as we go。This one symbol means that series of an gates。



![](img/eccdee7fe53dd125c3d8e55b8494580f_87.png)

And this is just showing you the splitter merger。 Here's the merger。 Here's the splitter。

 and it's all the same component in digital。 It all just depends on how you configure figure how many inputs。

 how many outputs。

![](img/eccdee7fe53dd125c3d8e55b8494580f_89.png)

国。

![](img/eccdee7fe53dd125c3d8e55b8494580f_91.png)

Now， multiplexs， often called muxes。Some yeah， multiplexs。 they are used theres。

They're going to feel similar to a decoder because， you know， they they are。

 but they have a different utility。Mulipleexs are used to select one of many input signals。

 So a decoder。Basically， took like a。

![](img/eccdee7fe53dd125c3d8e55b8494580f_93.png)

We can think of it as like literally it took a binary number and selected that numbers like signal line。

 okay？

![](img/eccdee7fe53dd125c3d8e55b8494580f_95.png)

Okay， yeah。

![](img/eccdee7fe53dd125c3d8e55b8494580f_97.png)

So it took some input。And it turned one of these lines on。



![](img/eccdee7fe53dd125c3d8e55b8494580f_99.png)

A multiplexer is a little different。It selects one of many input signals to map to an output。

 So imagine I have a bunch of input signals。And I have one output， and I need to select， okay。

 which of these signals am I going to send on the line。



![](img/eccdee7fe53dd125c3d8e55b8494580f_101.png)

Okay， imagine I'm an old timely operator and someone wants to make a phone call， right。

 I've got like a billion phone lines。 And I want to connect these two。 Well， which， which of these。

 who's calling who， Okay， I take that signal connected。 They were being the multiplexer。😊。



![](img/eccdee7fe53dd125c3d8e55b8494580f_103.png)

![](img/eccdee7fe53dd125c3d8e55b8494580f_104.png)

So the input signal could be arbitrary， high or low。They only have a single input。



![](img/eccdee7fe53dd125c3d8e55b8494580f_106.png)

诶。And in addition to input signals， multi lectureures have a selector signal to control which input it's mapped to。



![](img/eccdee7fe53dd125c3d8e55b8494580f_108.png)

The below truth table demonstrates the desired functionality， okay。



![](img/eccdee7fe53dd125c3d8e55b8494580f_110.png)

This is where I have a 1 B selector。I have two input signals。 Okay， A And B。All right。

I have one output。But I also have this select。 I mean， so you can look at this and be like。

 so really， there's three inputs。 Yeah， but let's make sure we know what， you know。

 how we separate them like in our heads。2 input signals。Okay。This is the selector。

And this is what the output signal is gonna to be。

![](img/eccdee7fe53dd125c3d8e55b8494580f_112.png)

So， really。What I have here is， in fact， I may， do I have a simplified version。 I do， yes。



![](img/eccdee7fe53dd125c3d8e55b8494580f_114.png)

Let's go through this。 Then we're going to talk with a simplified version。0 is0。

 Both inputs are nothing， and I'm selecting 0。0 is going to be one of these two inputs， okay。

Let's see if we can find out。Here， okay， so I guess0 selects this column。Okay。The quietness。

 I can never tell， are you quiet because it makes perfect sense。

 or you quiet because it makes no sense at all。It's just a truth table。The answer to my question。

 are you quiet becauseuse it makes sense and quiet because it makes no sense was。

This is really what I mean， okay。I don't care if it's a zero or a1。I don't care if it's a 0 or a1。

 I just have some input signal。If I select0， I take the x。If I have one， I select the other one。

That's the idea of a multiplexer。

![](img/eccdee7fe53dd125c3d8e55b8494580f_116.png)

And we want this idea to be generalizable。

![](img/eccdee7fe53dd125c3d8e55b8494580f_118.png)

What if we had two selector bits and four inputs？ Well， yeah， with two selector bits。

 I can specify which of the four signals to pass on to the output。5，3， and 8， and so on and so on。

 and so on。

![](img/eccdee7fe53dd125c3d8e55b8494580f_120.png)

So yeah， here， the values of x and Y are not important。

 What is important is that the value of whatever it is。

 X or Y 0 or1 is mapped to the output based on the value of the signal。



![](img/eccdee7fe53dd125c3d8e55b8494580f_122.png)

呃。I think。 so like these two truth tables are communicating the same idea。

 but not only is this one smaller， I think it's also clearer， right。

 the intention of what is it doing is a little bit more clear。 This 1。

 I think it's easier to get lost in the zeros and ones。



![](img/eccdee7fe53dd125c3d8e55b8494580f_124.png)

![](img/eccdee7fe53dd125c3d8e55b8494580f_125.png)

You know， forest through the trees， so to speak。Below is an image of a twobit multixer， so。



![](img/eccdee7fe53dd125c3d8e55b8494580f_127.png)

We use it with。And gates。Right， so we use the and gates。Kind of as。In a similar way。To。



![](img/eccdee7fe53dd125c3d8e55b8494580f_129.png)

The decoder。Now， it might not be obvious because this is only a one bit selector。



![](img/eccdee7fe53dd125c3d8e55b8494580f_131.png)

Two inputs， right？But in general。If。We would have every combination。

In the same way that we had the decoder。Okay， every combination。

I think it's going to be easier if we jump to a。

![](img/eccdee7fe53dd125c3d8e55b8494580f_133.png)

This one， okay。So this is the same idea。

![](img/eccdee7fe53dd125c3d8e55b8494580f_135.png)

But it's a， it's a4 bit multi。 It has2，2 input bits，2 selector bits， okay。Consider that。



![](img/eccdee7fe53dd125c3d8e55b8494580f_137.png)

This pattern， the top two input signals。😡。

![](img/eccdee7fe53dd125c3d8e55b8494580f_139.png)

Okay， on everyone， based on my design， because I have the， like， the actual like signals。

Let me be clear with my words。These are the signals I want to select from the inputs。



![](img/eccdee7fe53dd125c3d8e55b8494580f_141.png)

The way I configured it already I always have the input being the bottom signal to the end gate。

But2 bit selectors。😡，The top two。It's the exact same pattern we're following with the decoder。0，0。

0 or0，0，1，0，0，1，1，1。But there's a third input。 Well， yes， the third input， it's a twoid selector。

 That means we have one more input， which is the actual signal that I might want to pass on。

If this is。

![](img/eccdee7fe53dd125c3d8e55b8494580f_143.png)

Let's imagine we had 0，0。 That means this end gate is like ready to turn on。



![](img/eccdee7fe53dd125c3d8e55b8494580f_145.png)

If this is a zero。We get zero。If this is a one， we get one。This won't be activated。

 This won't be activated。 This won't be activated because this is like active。

 These two signals are like， ready to go。So it's like， okay。

 I've got everything I need to output a one。 So if you give me a1， I output a 1。

 assuming like this is the input signal。If you give me a 1 I I output a1， if you don't。

 I lose output 0。

![](img/eccdee7fe53dd125c3d8e55b8494580f_147.png)

The selectors like get the end gates ready to go。And then whatever the signal is。

 the actual input signal。We'll get relayed。Like if you can think of it like that。So。

 this is basically。A decoder。我。And a fancy extra feature where it relays some input signal。

At least at this stage。 But what's going on here， Well， we'll talk about that one moment。

Do we have any questions？bove this， yes。こです。Well， the decoder。This could be a 0 or a 1。

 This could be a 0。 I know what this almost looks like。

 isnn't that just basically like a 3 bit decocode， but it's， it's not。

Because if it was a 3 B decoder， there'd be like 8 signals that I could select between。

 This only has one output signal。 Let's up with that and。Really， it's what's the function？

Based on this， let me try to come up with an analog。It really is like。

Consider that this might be going like。Like 0，1，0，1，1，01，0，0，0，1，1，1， right。

Don't think of it as like a static signal。 think of it as like。Like， a signal is coming through。

 Like maybe someone's talking。 And like， there's a signal line， okay。These say which？1。

Do I want to go to the output。If I select 0，0， okay， that one。

 this signal gets b out to here and just gets relayed out。

So that's kind of the idea where the selector， it's like， well。

 which of the four things do I want to water， Which signal。

 Which of the four things am I going set to hide。

![](img/eccdee7fe53dd125c3d8e55b8494580f_149.png)

This is which of the four things am I going to map the input signal。



![](img/eccdee7fe53dd125c3d8e55b8494580f_151.png)

To the out， to one output。 Yeah， thist exactly。Like a technical sort of like。But you can sort of say。

It's basically you're asking a kid， which flavored ice cream do they want if we're for a decoder versus only this kid gets ice cream。

 do you want ice cream yes or no？I'm trying to think。 So the first one is like。

 which of these four ice creams do you want they choosell whatever input they output is cream they want you choosing one kid ice cream but they get to pick what decide ift。

 ice cream。 Yeah， okay， I see what you mean。's think that。 of all things。😊。



![](img/eccdee7fe53dd125c3d8e55b8494580f_153.png)

But okay， if that helps you， great。😊。

![](img/eccdee7fe53dd125c3d8e55b8494580f_155.png)

It is weird because they do seem very similar and they are very similar。



![](img/eccdee7fe53dd125c3d8e55b8494580f_157.png)

![](img/eccdee7fe53dd125c3d8e55b8494580f_158.png)

But this one is。One of these is always high。No matter what， one of these is going to be high。

Based on what that input is。

![](img/eccdee7fe53dd125c3d8e55b8494580f_160.png)

Here， there's no guarantee what output is going to be。 There's only one output。 There's only。

 there's no guarantee what it's going to be。But I can tell you where that。

 where its output came from based on the selector。Happy sad questions。 Ask the questions now。



![](img/eccdee7fe53dd125c3d8e55b8494580f_162.png)

Now， you might be wondering what's going on here。Why do we have an origgate？First of all。

The or gate's purpose isn't so much right now。 This or gate isn't so much about doing an ore。

 We know that。At any time。At most， one of these signals is one， right？

What they might all be 0 if I select。This input signal， it could be a 1 or a0。

If I select this input signal via the selector bits。😡。



![](img/eccdee7fe53dd125c3d8e55b8494580f_164.png)

Right。If this is the signal that's selected。😡，This output is zero， this output is zero。

 this output is zero， no matter what， right， by nature of how these an gates work。😡。

If I select this gate， this signal to go through this gate， this gate must be0， this gate must be0。

 this gate must be 0。 regardless of what these are， these must be outputting 0。

 why must they be outputting 0， Because if this one selected， that means the input was 0，00，1。

 that's false10 or sorry。😡，0， hold on，0，0。0，1 is false，1，0 is false， and1，1。sorry，0，0 is false。

 Did that help or， I just make it more confusing because I said it wrong in the end。

 and I flipped it。

![](img/eccdee7fe53dd125c3d8e55b8494580f_166.png)

![](img/eccdee7fe53dd125c3d8e55b8494580f_167.png)

0， zero。This is like ready to be activated depending on this signal。Zero， not zero is one。

What's zero and one？Z， and then I don't care， right， it's already false。0， one， not zero， one。



![](img/eccdee7fe53dd125c3d8e55b8494580f_169.png)

And 0。So one in zero is false。And I don't care what that is，ca it's already set to output false。



![](img/eccdee7fe53dd125c3d8e55b8494580f_171.png)

And 0，0。 What 0 and 0。

![](img/eccdee7fe53dd125c3d8e55b8494580f_173.png)

0。And anything I don't care， it's zero。You look， you don't， I don't know how convinced you are。



![](img/eccdee7fe53dd125c3d8e55b8494580f_175.png)

W there。Because。Right now。 and then I'm like， oh， now someone else is calling that wants to connect to the line。

 So， okay， end your call。 now you get to talk to them。That's really it。

These are all going like zeros and one。 I I could have several of these in a row。 Like。

 there's a lot of things this could be doing。 The whole purpose of this is it's mapping some input to an output。

 one of several possible inputs to one output line。And we select which of the inputs gets mapped。

That's all it's doing。

![](img/eccdee7fe53dd125c3d8e55b8494580f_177.png)

There， too。Yes， but the function of these is different。These selector bits。

We'll pick which of these inputs。Value will be relayed。 The input value could be a 0。

 and it could be a 1， or it could be like 0，1，1，0，1，0，0，0，1。 Like， think of it over time， right。

 And then like， okay， that signal is done。 Time to change it to this input。 Okay， now。

 this value is getting matched the output。And then I go， okay。

 now I want 01s and then so on and so on and so on。So back to what we were going， if the input is 0。

0， this gate is set to 1，1， and whatever this is。But I know this is already going to be false， false。

 false。This might be a0。It might be a one。If it's a zero， what is zero or0 or 0 or0？0。

What is one or0 or0 or0，1？And that would follow for all other combinations。

The or is just effectively what it's doing is this。Okay， we've got our an gates， 0，0。Zero， nothing。

Nothing zero and then nothing， nothing。What I really want to do。Is this， right？Okay。I。

 maybe I should draw it better。There， that's really 1 I want to do。

Only one of them is going to be high。So if this is 0，0，0 and this is a 1， well。

 then this is like this line's really one。 And we whatever value was input here， Oh。

 I guess there should be like a third line here， right。哦。All these are the inputs and the selectors。

 whatever。We following。So really， if it's a1， whatever， this output puts one。

 If it's a 0 output put 0， I don't really care what these are。



![](img/eccdee7fe53dd125c3d8e55b8494580f_179.png)

If you try to do this in digital， it won't work for a very good reason。 You might be saying。



![](img/eccdee7fe53dd125c3d8e55b8494580f_181.png)

Yeah， but there's no signal on these lines。 And if this one has the signal， okay。

 then there's a signal on the line。 If it doesn't， then it's not。 But whatever it is。

 it's whatever this value is， is that's relayed。So just combine the wires， but that won't work。

Does anyone have any idea why it won't work。Shorts。It will create a short circuit。

 but can you be more specific。 It sounds like you might actually have， And you're like nodding， too。

It all comes down to the fact that a0 is not nothing。Remember， remember how on that an gate。

 we saw that weird great outwire？How there was like a bright green， a dark green。 And in the middle。

 there was like a gray wire。 What's that。 Well，0 means this is actually connected to ground。

 You not always。 It depends on the design of the circuit。

 It's whether they have like a common collector or not。 It's a whole thing。

But a 0 usually means this wire is connected to ground。 This wire is connected to ground。

 This wire is connected to ground。And if I output something here that think of it， that's actually。

 if I output a 1， that means I'm connecting it to high。



![](img/eccdee7fe53dd125c3d8e55b8494580f_183.png)

Now I'm connecting high directly to ground。 So whatever signals coming from here。

 actually just gets sunk right to ground。 And then whatever this is， it's never going to happen。

 It's connected to ground。

![](img/eccdee7fe53dd125c3d8e55b8494580f_185.png)

![](img/eccdee7fe53dd125c3d8e55b8494580f_186.png)

![](img/eccdee7fe53dd125c3d8e55b8494580f_187.png)

These output gates。Their output is actually from like， it's connecting it to。

 it's tying something to ground or not。

![](img/eccdee7fe53dd125c3d8e55b8494580f_189.png)

Really。So this would create an issue。 We would effectively be like， well， this gate says， okay。

 connect my output to high。Great， great。 We output put a signal。 And then， well。

 this one was connected to ground。 This ones connected to the ground。

 So this signal immediately gets sunk straight to ground。😊，ok。😊，Again， I can't tell。

I wish I could like， you should see your faces right now。 You're like。

Does that mean it makes sense to you， I don't know。

So it's connecting it straight to ground effectively。 And you can't do that。

 That ain't gonna to work。 So the trick is to do that。



![](img/eccdee7fe53dd125c3d8e55b8494580f_191.png)

Is to use or， because an or will do exactly that。 Itll It allows us to connect inputs。



![](img/eccdee7fe53dd125c3d8e55b8494580f_193.png)

Together。And pretend it's like O connecting it all to one wire。 So an or in this case。

 solves that problem。Cool， cool。

![](img/eccdee7fe53dd125c3d8e55b8494580f_195.png)

Realistically。I mean， with digital， it's made several。

 it's done like several things to kind of like ignore some of the real physical rush constraints。

 So there is an argument to like， well， why did they implement the end gate such that they have like a。



![](img/eccdee7fe53dd125c3d8e55b8494580f_197.png)

They are actually connected。Don't worry about it。 I don't know why。

 but it was designed in such a way where that property。



![](img/eccdee7fe53dd125c3d8e55b8494580f_199.png)

Happening there， there might be a very good reason。 I'm not sure。Long story short。

 using an orR that's a great way to connect several signals together without causing a short circuit。



![](img/eccdee7fe53dd125c3d8e55b8494580f_201.png)

Raise your hand if you kind of， if you saw that coming when I started explaining why it was gonna be a problem。

 that's impressive。 Well， well done。 Good for you。If it didn't， if you were like， no， news to me。

 that's what I expected。 I actually， I didn't expect anyone to kind of see where the issue would come from。

 But yeah， remember，0 is meaning it's actually a sunk signal。



![](img/eccdee7fe53dd125c3d8e55b8494580f_203.png)

There's a difference between， okay， you have a wire。You connect it to charge。

Are you connect it to0 to ground， or you do nothing。

And doing nothing is not the same as connecting it to ground。

 Connecting it to ground is not the same as doing nothing。Right， so。It's like， well。

 I'm not doing anything。 The output is 0。 You connected the output to ground。

 You are doing something。

![](img/eccdee7fe53dd125c3d8e55b8494580f_205.png)

Other questions about the decoder。 This right here is the explanation of why can't we do that， Well。

 because， yeah。

![](img/eccdee7fe53dd125c3d8e55b8494580f_207.png)

Yes。No， that would be。Imagine this is connected to。I'm trying to think of a real world example。

 I'm trying to connect it to ice cream。嗯。Why， why can't I think of it。9 in the morning。

 I can't think of an example， but I'm sure there's a billion examples that could be come up with。

 I just can't think of it right now。Imagine these are connected to。

People trying to make a phone call。 Okay， they，'s， they've got their phone。

 and the signal is in their phone line。 Okay， so ignore these inputs。

 These inputs are really there to show like， oh， whatever the signal is， okay。I'm the operator。



![](img/eccdee7fe53dd125c3d8e55b8494580f_209.png)

Okay， and there's only so many lines to connect。My town， it's， it's 1940。

 And there's one line connecting New Glasgow and Angansh。 I don't know， right。



![](img/eccdee7fe53dd125c3d8e55b8494580f_211.png)

And so and sos bribed me。 So I'm gonna connect their call， right， But they all want like， hey。

 I want to talk to whatever。 Well， Who am I actually gonna connect to that line。

 So me as the operator goes like， okay， I want。I want Bob to be able to call New Glasgow right now。

 So I， I connect， I say， okay， I want that to be。 Bob would be 1，0。 So I got 1，0。 Now Bob's input。

 now Bob's phone。Is connected to New Glasgow。That's the idea。



![](img/eccdee7fe53dd125c3d8e55b8494580f_213.png)

Where these inputs come from？And where these inputs come from， don't really matter。

But it's that these inputs are doing the selecting。



![](img/eccdee7fe53dd125c3d8e55b8494580f_215.png)

And this input。Is the signal that I want to select？Yeah。Yeah， that's a great way to think of it。

 I mean， in that case， it's more analog in the sense that like， well， okay， well， my selector isn't。

嗯。But yeah， let's draw it to like an analog comparison， right， My selector is like a dial。

 And I I'm tuning into a a specific frequency。Technically。

 I don't know how they break up the bands of the frequencies， right， But everyone's。

 every radio station has like a band of frequency band they can， they can go to。

And each of those frequency bands would be the input signal。This is my speaker。😡，Okay。

 and then me via the little dial。Can specify。Which， which one， I don't know what the bands are。

 but I know in my car， used to always go like buy。Pot2， right， so。Yeah， by  point to。

 however many units have hertz。Yeah。没有。Has anyone in here not using analog radio？Now， you all have。

 Okay， good， alright。

![](img/eccdee7fe53dd125c3d8e55b8494580f_217.png)

Alright， cool。Anyways， yeah， that's an interesting comparison。

 especially because it's not digital to analog。Digital means like everything's been made discrete。



![](img/eccdee7fe53dd125c3d8e55b8494580f_219.png)

Here， I can select four things， right。W well， because there's four combinations of these two things。

😡，Atalo， meaning like， wellow， we're now dealing like a continuous space。 We're like。

 what frequency is it。102。5。Or was it 102。51 that I hit102。05。 Like， what did I really right。

 You know， we could play that game forever。Anyways。

Analoggue means it's like analogous to reality where you've got like a continuous thing。

 Digital mean it's been like。

![](img/eccdee7fe53dd125c3d8e55b8494580f_221.png)

You know， Descratized。In a nice way， we like digital things。

 It's nicer and easier for us to wrap our head around。



![](img/eccdee7fe53dd125c3d8e55b8494580f_223.png)

Even though it can be lossy， right。Play floating point precision， right？You can't really get those。

Those， those numbers anyways， that was， that was a fun comparison。 Yeah， that was a good one。

Other questions about this？过。

![](img/eccdee7fe53dd125c3d8e55b8494580f_225.png)

u。And here's the multiplexer signal， our symbol。

![](img/eccdee7fe53dd125c3d8e55b8494580f_227.png)

Again， multiplexs are relatively common。 So here is a 2 bit selector for a four signal multiplexer。

Okay， this would be like the same implementation。

![](img/eccdee7fe53dd125c3d8e55b8494580f_229.png)

呃。This。2 selector bits，4 input signals，4 input signals，2 selector bits。



![](img/eccdee7fe53dd125c3d8e55b8494580f_231.png)

You're like， it's another one of those shapes。 Yes， but look at the direction is different。



![](img/eccdee7fe53dd125c3d8e55b8494580f_233.png)

![](img/eccdee7fe53dd125c3d8e55b8494580f_234.png)

That's， that's it。And if you're like， that's going to be confusing， yeah。



![](img/eccdee7fe53dd125c3d8e55b8494580f_236.png)

Especially because there's a D multiture， which is the same direction as the other one。

But you would have to。

![](img/eccdee7fe53dd125c3d8e55b8494580f_238.png)

What I mean is notice the shape of the multiplexer。 It's like this， right？



![](img/eccdee7fe53dd125c3d8e55b8494580f_240.png)

And the D multixer， which， by the way， does the inverse operation of a multiplexer。



![](img/eccdee7fe53dd125c3d8e55b8494580f_242.png)

Take one input signal and then select which of the output signals to map  to。Okay。

 and if you're like， wait， isn't that just a decoder， No。

 because the decoder was all one of these is always high where this just relays whatever the signal is。



![](img/eccdee7fe53dd125c3d8e55b8494580f_244.png)

Okay。

![](img/eccdee7fe53dd125c3d8e55b8494580f_246.png)

Yeah。But you'll notice that the D multi signal is like the opposite。 It's like that。



![](img/eccdee7fe53dd125c3d8e55b8494580f_248.png)

And then you're going to say， well， hold on。The decoder symbol was that you're right。



![](img/eccdee7fe53dd125c3d8e55b8494580f_250.png)

But a decoder doesn't have an input signal。 So， you know， you just kind of。



![](img/eccdee7fe53dd125c3d8e55b8494580f_252.png)

You figure it out。😡，Right。Right， if you're like， crap， don't worry， it's really not that bad。

 You'll figure it out。

![](img/eccdee7fe53dd125c3d8e55b8494580f_254.png)

![](img/eccdee7fe53dd125c3d8e55b8494580f_255.png)

What would the like？Like， what would a D multier look like， though， I wonder。

I don't think it's too bad。Well。Any ideas what the D multi would look like。

It's actually simpler than this， I think。Would it be。That's what it would be， but basically。

Connect all of these to the one input signal。And get rid of this part。That's it。Because remember。

 the or only serves to combine the signals。 We don't need an or to split the signals。

 We could just branch just like this。 We could branch signals out。 We're fine。But basically。

 pretend this is one input all connected。 That's the input signal。

 And then we're selecting which of the four。Cut this part off。 So we have four outputs。



![](img/eccdee7fe53dd125c3d8e55b8494580f_257.png)

We select which of the four are we going to map this to？That's how it would be。



![](img/eccdee7fe53dd125c3d8e55b8494580f_259.png)

Yeah， the multi signal， DmX。Theres another common tool。 It's the inverse of a multiplexer。

 And here's a multixer to a。

![](img/eccdee7fe53dd125c3d8e55b8494580f_261.png)

![](img/eccdee7fe53dd125c3d8e55b8494580f_262.png)

To a D multixor， right， prettyty cool， right， So this would be like the people in New Glasgow getting the phone call and they're like。

 well， who am I mapping the call to am。😊。

![](img/eccdee7fe53dd125c3d8e55b8494580f_264.png)

And here's okay， yeah， there we go， cool。This would be like the truth table for the D multiplexer。

And you're like， hey， that looks a lot like a decoder。 Yeah， it's just， again， it's。

 we relay whatever this is。 It might be a 0， and it might be a  one。



![](img/eccdee7fe53dd125c3d8e55b8494580f_266.png)

And like， that's why it's design。Is effectively。

![](img/eccdee7fe53dd125c3d8e55b8494580f_268.png)

Like a decoder。Fuo。We don't I wanted to do an activity today， but we don't。

 I don't think we really have time。 That would be mean。



![](img/eccdee7fe53dd125c3d8e55b8494580f_270.png)

嗯。

![](img/eccdee7fe53dd125c3d8e55b8494580f_272.png)

Any questions about？Anything so far before we get to the last thing。So a programmable logic array。



![](img/eccdee7fe53dd125c3d8e55b8494580f_274.png)

Is。A really， so program a lot you could。With a programmable logic array， we could implement any。

Buloleion。Like function we want。You can draw any truth table you want。 That's like， valid。

You can draw any truth table you want of inputs and outputs。😡。

And make it with a programmable logic array by following a very simple。Tedious but simple pattern。

So yeah， theyre a very general purpose design for implementing any Boolean logic function。

 It can map any input to any desired output。 You draw a however many input。However。

 many output truth table， you put in whatever zeros and ones you want。

 You can make it with a programmable logic array。 And they're called programmable logic arrays。

 because one。First of all， when we're programming it， we're not programming it with like code。

 We're programming it。 like we are designing it like we， we can， we can make it however we want。

 It's programmable。Logic， because we're doing logic， an array。

 because we have like an array of these gates that we follow this like simple pattern with。

So these are the， the great。You could do anything with this， but they are， they get large。

You can follow a pattern。And it's always going to work， but they grow really large。

 And with this comes a bit of a problem。You can do anything you want。

But there might be a better way to create the functionality you want。

And the programmable logic array is going to take a lot more gates。

 and it's gonna be a lot more complex than maybe an alternative implementation。

So there's always a bit of like an engineering trade off。But we'll pick up here on。Today's Thursday。

 tomorrow's fight， we lecture tomorrow， Yeah tomorrow。Cool， any last questions。All right。



![](img/eccdee7fe53dd125c3d8e55b8494580f_276.png)