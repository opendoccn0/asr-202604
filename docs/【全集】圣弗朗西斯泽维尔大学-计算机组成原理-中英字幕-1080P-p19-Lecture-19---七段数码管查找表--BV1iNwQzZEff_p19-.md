# 【全集】圣弗朗西斯泽维尔大学-计算机组成原理-中英字幕-1080P-p19-Lecture-19---七段数码管查找表--BV1iNwQzZEff_p19-

There we go。 Okay， so yeah， last time we took a step back from the computer。

And we're talking about these seven segment displays。And don't worry。

 we're going back to the computer because ultimately。

 we want to hook this into the computer to output some values that we have。

 And we were talking about the seven segment displays and how really we have these。

 each of these takes one B effectively。 but the the bit patterns are going to be there's a mismatch。

 right， Like the bit pattern to output the number one。Or zero， even， the bit pattern for0 is 0，0，1，1。

1，1，1，1， right？Just by the nature of how that seven segment display works。

 each input is either turning on or off a specific segment。And then we also saw how。

 is this really is why。 Oh， no， there we go。Then we also saw how， well， you know。

 if we have one byte words， like if we have a total of eight bits， we can represent up to 256 values。

0 through 255 or negative numbers as well with two's complement。So with that idea。

 we realized that we actually need three or four if we're dealing with the negative sign。

But we need three， seven segment displays， meaning we need to actually map every single one。

Of those 256 bit patterns。Two， how many bits was it for do we remember how many bits do we need for the  three。

7 segment displays？24 right，8，8，8， and then I was like， well。

 really it's 25 because we'll have that extra one for the negative sign。

 but we'll talk about that later。So an example， here's a3 bit or sorry， this would be 123。

 The bit pattern for 123 is。0，1，1，1，1，0，1，1， right， But that would have to map to。

I'm guessing an order， okay？0，0，0，0，0，1，1，0，0，1，0，1，1，0，1，1，0，1，0，0，1，1，1，1， of course， obviously。

 right， And I knew that just because I was saying 0，0，0，0，0，1，1，0，0，1，0，1， and so on。

 because remember， that was the order that we defined our bits where this was the most significant bit。

 and that was the least significant bit， we could have done it in reverse order doesn't really matter。

And then here I was showing like， wow。The fourth one for a little negative sign。

 we could do other things for like the negative sign。 What we could have said if we really wanted。

 if we were really worried about components， like if we were physically building this and the cost of another seven segment display was just too much。

 we could have done something Were like， well， the decimal could be on if it's negative or something like we could have done something else。

 But we're using a simulator。 Every components cheap， whatever。

 We could just do a little negative sign。 It's nice。 cool。

And we also actually have to answer the question if I have the number。3。I have four。

 seven segment displays。And I have the number three。No， yeah。Right there， three。Okay。

We have a decision to make。 Can anyone Does anyone see the decision we have to make here。Yeah。

We have a choice。 We don't have to do this， but you'll see shortly that this actually makes the design a little more systematic。

Really， we should probably say like。0，0，3 for 3， right， We will。

 We will pad it with leading zeroes for our three digits。All right。Now。

 we could use a programm bi logic array。 And as we discussed last time， Nope。

 we're not gonna do that。 It's too tedious。 It's too painful。 This is for4 Bs that control one。

 we would need like this would be。 What do we say。Two， four。

 it would be 16 times larger if it was 18 bits。Or sorry， if it was。If it was 8 bits。

 so yeah we're not going to do that， we'll use a lookup table。

 but there's a problem with the lookup table， like with the lookup table。

 I don't need to build the hardware， but what I do is I go to each like okay， this is zero，1，2，3，4。

8ight，9，10， 11， or， 8，9， ABC， and so on， right？We could think of these as each like a row。But。

 you know， it's set up in like a table， just each one。

 each one of these corresponds to when the input to the lookup table is， let's say 4。

 we go to this cell。 And that's the 25 B pattern we output here， you'll be like。

 but that's only 8 B to 4 bit2 hex。 I know。 But this is just for demonstration purposes。

 Okay so I would need to go in here and put the 25 B pattern for every number。

 the corresponding cells number。In there， if I were to go find 123， it would be whatever that was 0。

0，0，0，0，1，1，0， the 25 B pattern for that。Better than making a programmable logic array， maybe。

But kind of a paine in the butt。 So an alternative is， well we can actually load a hex file。

 A hex file is just a data file filled with hex numbers。

 It can actually be binary numbers if you prefix it， and it can be decimal to， I think， technically。

 but。Heck numbers。And annoyingly， the first line in the hex file has to say V2。0 Ra again。

 like I said last time I think we need to blame Intel for that， it's a hex file。

 it's just a text file， but instead of dot TxT， it says dot heX。😊，And in it。

 you'll have stuff like this， right？So what values are in there， 3， F， 6， 5， b， 4，6， or 4 f。

 which yada， yada， yada， right？There we go， so we can generate a hex file that looks like this。

 if we generated a hex file like this， we would add 256。

 well 257 rows each row corresponds to the input， like the row number。

 the line number starting at zero really。The input to the lookup table would be which line to go to？

😡，And the data at that would be the 25 bit pattern or like。let's just say 24 bits for simplicity， 1。

2，3，4，5，6， hex digit number。Cool， yeah， is that clear。 Now， okay， this is maybe kind of better。

 But are you really gonna go and write the number for each。 No， we're not gonna do that。 Instead。

 what we'll do is we are going。To。Programmatically。

We're going to write a program to generate this for us。So to make our lives a lot easier。

 we're going to write a simple little Python script to do it。Now， before we jump to that， though。

So treating the lookup table， by the way， yeah， just to remind you， the lookup table。

 is's just like a map。 It's like a dictionary。 Okay， input output。

 at map some input bit pattern to an output bit pattern。

 The number of bits on the input and the output do not need to match。

 The number of bits on the input is the number of unique identifiers we have。

 and the number of bits on the output is whatever the hell we want it to be。So， yeah。

 in the above example， the key3 maps to the value4 F。0，1，2，3。Right， cool。

We can import this hex file into digital， so if we go to okay， let's say component。

I think it's in logic。 Yeah， lookup tables。 they put it in logic， even though it's by the way。

 you may have thought to yourself， hey， this lookup table is kind of like。Ram or wrong。

 where it's like a memory address in the data。You're right。 It effectively is。 In fact， in practice。

 what people would do to create a lookup table like this is use a rom chip。 Now， you might be like。

 okay， Ro Ram。 I know they're both memory。 Ram is designed for act like it's designed for frequent access。

 read and writes。 Ro， It's the same idea。 You can do the same thing。

 but the hardware is designed not to have a lot of rights。

 There's something about the underlying hardware where the spirit of the idea is you don't do a lot of rights。

 You can write to Rom。😊，But you're kind of supposed to set it and forget it。

 So Ro is a perfect example of a lookup table。Now， why did we put the lookup table under here in digital。

 Why under like the the logic and or blah， bh， bla， bla， blah， bla， blah， I don't know for sure。

 But my guess is， remember when we learned about lookup tables。

 they're effectively a quick and dirty way of doing a programmable logic array。

 which is any logical function we really want to create。 So that's my guess。 I don't really know。😊。

If we right click on this data edit， you can go in here， edit the data in there。 If we go here。

 number of input bits。 What did I say was 8。 No， what did I say， What did I do wrong。啊。There。

 I said 28， whoop。Well。I guess it looks like it maxes out at 28。There， so now I go in here， edit。

 I can go and edit all these things。Right， obviously。

 I the number of data bits while there would be 25 because of that sign bit。诶吓。At it。

Like I was saying， though， we don't want to go do all this。

 What we could do is we could do file load， and then we can specify a hex file。

 which is just a text file。You could actually save it， so if I could hear it for fun。Let's do 44。

 great。And down here， we'll do 88。그어 응？2。Again， y is 88，58 because hex deimal。We could save this。

 save。 I'll just save it to。

![](img/18a59161f9f4fedcff4e977a2936a2a0_1.png)

My desktop。AD X。

![](img/18a59161f9f4fedcff4e977a2936a2a0_3.png)

My marker。I don't know why it's not letting recommending NoteepPa++， this is so annoying just once。

Whatever。There we gohu， I've never seen this before。85 times 0。 I wonder if it's saying， like。

I wonder if this is some interest。 I've never seen this before。

 I'm guessing because I have so many zeros。 I'm guessing this is like a shorthand for say。

I don't recommend doing this because I think it would mix you up quite a bit。

But 24 followed by 85 zeros， followed by 58。Yeah， I see your face going like， yeah。1 of all。

 I don't actually know that's what it's doing。 That's my guess。 I've never seen this before。

 but this would definitely spoil the hole like each each line， you know。

 and our line numbers are already off。 So anyways， long story short， you can save it like that。😊，啊。

And similarly， we can load things in。Now， you may notice， actually。So here's the general design。😡。

Okay， here's what I'm going to do。I've got my four， seven segment displays。

 each hooked up to the output of this， this is my lookup table， it has nine inputs。Hold that thought。

And it's just the data inputs， okay， least significant， least significant， most significant。

 most significant here we've got one，2，3，4。 These are just probes for testing purposes。

 We would not be including this in the actual computer we're doing。

 I've just got them there so we can observe the values on the signals to make sure everything's working correctly in the tests。

😊，By the way。And you'll also notice， okay， so this is outputting 25 bits。😡，A诶 a。One， all of these。

 everyone， except for this last signal here， which corresponds。

To that part of the seven segment display are hooked up to 0 because we never want anything else on。

 And this signal here， I know it might be confusing。

 but you'll notice it' they're not connected here。And then this will be controlled by whatever that 24th。

 25th bit is going to be， if it's zero， it's off， if it's on， and it's on。It's interesting。

 you'll notice I have to use a splitter in an interesting way here， I didn't need to use it this way。

 I just thought this was the way the cleanest way to create it。Take the 24 bits， 8881。

 I made a splitter that does 825 to 8881。The one goes down there and it's observed。

The least significant8 go here。 It gets split into the top four for here， the bottom4 for there。

 That's the design。Cool， cool， Happ sad。Awesome。😊，Now。I will go into more detail on this。

 but you'll notice that。I had it in eighth。Or a ninth。Input bit。Okay。Think about it like this。

 I'll give you the idea。Imagine we just have the eight bits。Okay。So I have0，0，0，0，0，0，0，0。

 That maps to 25 bits for0。Right。I see0，0，0，0，0，0，0，1。 that maps2。Right。And so on。0，0，0，0，0，0，1。

 zero， that map zero， zero。Two， right？Happy so far， yeah。Eventually I get down to1，1，1，1，1，1，1，1。

 and that maps to2。5。Five， right？Can you all see this decently yeah？I have 256 here。

But that's only 8 bits。 And I'm showing you， and by the way。

 pay special attention because what I'm about to do is a perhaps obvious trick。

But it's a trick nonetheless， and it's a very important trick we're going to make use of。

The problem I have is， well， I want to be able to do signed and unsigned integers。

 These are unsigned integers。0 through 2，5，5。 There's no negative numbers。 They're only positive。

 right。So what I could do is I could have。An eight bit input lookup table for the signedine integers。

And another eight but。Lookup table for the patterns for the。Wait。

 the unsigned and then the pattern for the signed right， And then I can use I a multixer to be like。

 well， depending on do I want to output a sign number or not， I could use I a multixer to select。

 Do I want the output from the unsigned or the signed， right， I could do that。😡。

Or I can just kind of cheese it by being like。That9 bit， and then 1，0，0，0，0，0，0，0，0。 That maps2。

 Well， that would be 0。Right？One， so this ninth bit is acting almost like a multiplexer selection bit。

Which block， like， look， obviously， with nine bits， I have 512 unique values。

But I'm treating it as a selector bit to be like this block of 256 or this block of 256。😡。

When it's 0， it's the 0 through 256。When it's one， it's 250， sorry0 through 255， when it's1。

 it's 256 to 511， I guess， right？But really it's the second batch。Of 0 through 255， or really。

0 through 1，27 and then。Negative 128 to negative 1。Right， so really。

 the second batch is actually broken up into like 128 numbers， followed by 128 numbers， right。

 the positive and then the negative chunk。 Yeah， what that mean is overlap。

What do you mean we treating unsigned as like positive？And if we're if we just a toggal sign。

 then we only add。We could， but that starts to create way more logic where we've already got the hardware。

 the hardware is cheap for us we're just going。The numbers through 0 through 128 here。

And the numbers 0 through 1，28 here， but preceded by one are going to be the exact same output bit patterns。

 You're right。 That's kind of like。Wow， we're wasting RA， but e。

 we'll just repeat them for the sake of ease。If it's not quite clear to you。

 wait for the script in how I'm generating the hex file。

 and I think it'll become a little bit more clear。But do we have any questions about this idea？

Even though this ninth bit。Is acting like a selector bit in a two input multiplexer？A2 to one out。

 two in， one out， multiplexer。We're just。Adding it to the lookup table。😡，但在。

And we save ourselves having to build a whole new multiplexer。

I think which is I think is pretty cool。 But this idea of like， oh， we need a selector bit。

 we could have two lookup tables in a multiplexer。😊，This idea actually comes up frequently。

 And we're going to be using this strategy several cases where different segments of the input of a lookup table。

 like maybe a way like X， X， Y， Y， Y， Y。Zed， Z。We have a an8 B input to a lookup table。

 but these2 Bs mean something。 And these four bits mean something entirely different。

 And these two Bs also mean something entirely different。 But altogether。

 it maps to one row in that lookup table。But like， their meaning is different。 Remember。

 it's all about that data encoding。 What does it mean， There're just zeros and ones。

 low voltages and high voltages。Okay。Last chance， any questions about any of this？Yes。😊。

They will be will be to his compliment， such that like row。呃。The row that corresponds to， like。1。1，0。

1， okay。0，1，1，1，1。 I would decode this as a twos complement number。 Like。

 what twos complement number is that。 I don't know if you can see it。So like1，2，3，4，5，6，7，8，9。 Yeah。

 so this here means the first， that ninth bit， that most significant9 bit really is that sign like selector。

 state bit or whatever we want to call it。And this right here，1，0，1，0，1，1，1。

1 in two's compliment means something。 I don't know， Offhand， right Now， if it was unsigned。

 it would mean a different thing。 And I know that because this most significant bit here。

 that eighth bit， well， depending on how you want to count it， but that bit。

 the most significant after the signed bit。Tlls me it's a negative number。

 So I know that the pattern， if it was signed versus unsigned， is different。In this unsigned chunk。

 I would map to what， what is the output， the 25 B output pattern for 24 bit output pattern。

 because I know I don't need that sign bit Like I know I don't need this one to be on if it's unsigned。

😡，m，That pattern， those three digits， like here， somebody look up。What is 1，0，1，0，1，1，1，1。

 and2's complement？Well， that's okay， it's easy。 Removemove the one。0， and that would be 0，1，0，1，0，0。

0，1。 so that would be。呃。1，2，4，8，16，64。70，81。81， that should be negative 81， I'm guessing。

But if it was signed， if it's unsigned， it's not。81s。128 plus。32 plus 8 plus 4 plus 2。

 whatever that is。 So the bit patterns for the7 segment displays are entirely different based on was it。

 Am I interpreting this bid pattern as。A signed or unsigned number。 I that more clear？Again。

 I think once we start generating the hex file with a script， it's going to be a little clearer。

 Maybe not， I don't know。 We'll find out。But let me know if it's unclear， ask now。

So that means everyone's happy。Okay。Alright， so the lookup table takes 8 input lines representing 8 B numbers。

 Add， the lookup table will have one additional input line to specify if a number is signed。

 The number is to complement。 Basically， when this is on， I need to input。

 interpret this as a signed to complement number。 when that's off。

 I I don't care about tos complement。 I interpret it as an unsigned number。呃。Thus。

 the lookup table has nine input signals。We map these input signals to the corresponding 7 segment display patterns for the output。

 For example， the number 1，0，1，0，1，0，1，0 would map to the pattern to display the decimal number 1，70。

 but the number 1，0，1，0，1，0，1，0 would map to the pattern for negative 86 if it was signed。😊，Right。

 so you're like， but the input are the same。 Well， to the lookup table。

 there would be a difference to the input。 There would be a0 preceding this。

 and there would be a one preceding this， meaning that's two different rows。

 And the patterns would map to the patterns that that make a1， a 7 and a0。

And this would map to a pattern that does a negative， a0 in8 and a6。

Since each digit uses8 bits for its display pattern， there are three digits。

 a total of 24 bits are needed， but there's the additional sign that we'll do the little negative sign。

 but we're only going to use one of those signals。 We don't need a whole8 bits。And then just say， oh。

 of these eight bits， they're all zero， but that one。

 now we'll just use them one bit that's either on or off。

noticeice in the design that only one line from Loo table is connected。 Yeah。

 specifically this one from the fruit to G， thus，25 output bits。 Is that clear why there's 25。Right？

What I was saying was I could， if I wanted， and I， I could output 8 bits for that fourth。1。

 and map each of those 8 bits to the8 input signal lines for that fourth digit that only only ever show。

Like， if this is it。That will only ever show this， which is this signal here。 I could connect like。

 I could output 8，16，20 over 32 B，8 for each of the four，7 segment displays。😊。

But this is there're always going to be0， except for this one。

 which may be a0 or it may be a one if it's signed or unsigned。So to save space。

 we'll just only care about the one。 All of these are connected to nothing to ground。

And this will be connected to the lookup table where we control on or off， on or off， on or off。Okay。

ThereSo let's create the seven segment display pattern now。I've created this script in such a way。

 not that you're going to be like。Here's the natural way I would think about it。

 I've kind of created this script to be like， here's a script to generate it。

And let's not think too too hard about it because I put there's you know。

I watched some videos on somebody building this that I put some thought into it。

 and I cleaned it up and made it this nice， clean way to do it。 So here we go。 Alright， so。😊。

What we're going to do is we're going to start with a couple of constants。

That correspond to the bit pattern for every one of these numbers。Okay。

 so I'm going to create a constant that is0。 This is Python， by the way。A constant called zero。

All right。And the bit pattern for a seven segment display to output 0 is this now。

I don't know if you know this about Python and Python， I could type the number。 What is this，1，2，3，4。

 so it's 16 plus 32。 No，15 plus8， wait， okay，1，2，4，8。1630， what's 32 plus？

What's 32 plus 16 plus 8 plus 4 plus2 plus1？Whatever that is， I can type a decimal number。

 Like as far as Python concerns， you're right。 It's one less than what this is。 So that'd be 63。

 perfect， perfect。 Good。 I was testing it。So zero， as far as Python's concerned。It's like， okay。

 I made a Python。 I made a constant called 0， and it's got the value 63 in it。

That's all Python cares about。 is it's an integer。 Python doesn't give a shit。

Python cares about the value。😡，Not the encoding， the value。😡，It knows what 63 is。

 It doesn't care if you're representing it in base 2， Hex 10， whatever it doesn't care。 It just。

 it's a 63， right？ Now， I， as the programmer。Look， it's a 7 segment display where each of the 8 Bs signals corresponds to something being on or off。

 So I'm representing it as the binary pattern for that 7 segment display。 So I could write 63 here。

But if you would come along， you'd be like 63， What the hells 63， right here you see， O， oh。

 it's a bit O， it's the bits matter。Okay， that's the idea。 So these are the patterns。

 the8 bit patterns for each of these digits。好。Cool。I also include their hes here because why not？

Don't ask me why I didn't include the decimal， though。

 because that also I guess would have made sense。Then I'm creating a list that just contains zero in the zero index。

 one in the one index， two in the two index， and so on。They go all the way tonight， cool？

Any questions about that？All right， now I'm going to warn you。

I'm about to make use of several bit wise binary operators。

These are all things I know you are familiar with。 and if you're not， you will be familiar with。

Half a second I thought into it。 but you probably don't do this stuff very often。You go back in time。

 not that long ago。 These times of operations happen all the time everywhere， right。

 This is like this how you did programming， right， You move bits around and crap， right， Well。

 we don't really do that anymore because for several layers of abstraction programming and Java。

 right， And， you know， Java compiles to Btecode， which runs on a virtual machine。

 which is written to run on your CPU， which is then has an instruction set that goes and controls all the hardware on the CPU。

 there are a lot of layers of abstraction between here and here。

We're learning about these layers of abstraction right now， though so remember that。So anyways。

 we're going to be using bitwise operators。So here， great。There is the digits。

 These are the bit patterns for each of the digits。 Now， that's great null。

 I can generate the bit patterns for all the numbers。😊，0 through9， but I need 0 through 255。

So how am I going to do it， Well， I got a nice， clean way to do it。It looks like this。

But before we jump to the code， let me explain the idea。To create the 25 B output patterns。

 we're going to use two bitwise operators。 One is called bit shifting。

 Raise your hand if you know what bit shifting is。Raise your hand if you don't。Okay。

 that doesn't make any sense to me because about one third of the class raised their hand for saying they knew what it was。

 And then no one raised their hand for saying they didn't know what it was。 So I don't understand。

 because they're embarrassed。 You should be a bit shift。 You don't be embarrassed。 No more。

 A bit shift is literally this simple there there。 I've got an example of right there。

The binary pattern， 01，01， this right here， this is the Python and， other languages use this。

 this is the operator for a left shift。😡，By4。So what do I do？I just move them over for。

Now you might say， but how do it， well， you add。Like these padded zeroes。That's all it is。

 If I had the pattern。0，0，0，1。 And I bit shifted it to the left 1， I would have the pattern。0，0，0，1。

0。 I'm including the leading0。 I guess I don't really need to， but I。So。Makes sense。

Basically move these to the left four， but you know every time you move and you' add to zero。

 so the places still exist。😡，If I move something to the left4。

 can anyone tell me what happens to the value， like the actual the integer value of what this is。

Divide by 16。Multiply by 16， yeah， you move it once， we double it。

Which you all learn from lab on Wednesday， getting angry about how stupidly simple you did a bit shift。

 You did a bit shift by one， which doubles。 But anyways。

 this is the same as like multiplying it by 16。By the way。That's a left bit shift。

 There's also something called a right bit shift。 Who wants to guess what the operator would be。

The other way， very good。 instead of less than less than it would be greater than greater than。

 which， you know， think of it as like the arrows。 Which way are we going， right。

 And you write bit shift。 Okay， you write bit shift， cool， awesome。😊。

The other thing we're to do is bit wise or。Right B wises or is just or on the bits。

So a bit wise or of these two values would be。You do each pair to generate one， so one or one is one。

 one or1 is1，0 or 1 is1，0 or 1 is 1，1 or0 is 1，1 or0 is 1，0 or0 is 0，0 or 0 or0。😡，Bit wiser。 Now。

 you might have never noticed this before， but you know， in Python。

 when you're writing your Boolean operators and you want to do or， you type or。😡，Right。

You want to do and you type and。 But in Java， we do like apro sand and pipes， right。

 You do that in Python  too， if you're doing the bitwise operators， right， See， it's the pipe。Right。

Meat right， cool。If you don't think that's cool， I don't know what's wrong with you。

So here's what we're going to do。All right， well。Okay， yeah， let's finish with this thought。 Too。

 Here's another trick that we're gonna use to generate our3。

 our  three digit 25 B 24 B sign unsigned into your patterns。 Okay。

 the reason I keep saying 24 for the unsigned is because that 25th bit really doesn't matter for us。

 right。So here's the other thing， which some of you。

 I can guarantee maybe half of the people in the room。

Have solved this problem on like Cadus or some other like。Chheeesy programming practice thing。

 It's a common problem。Given a number。Like one， two， three。Tell me each individual digit。Okay。

 I want the individual digits。 How do I do it。 Well， here's how we can do it， right。

 You take the number， you divide it by。In this case， I want to get the hundredth digigit。

I divide it by 100。So that divided by 100 is one。Now， actually， I want。呃。I what。Yes。

 you'll notice I do slash slash becauseteger I want proper division。

Not non Python being helpful division。 So one divided by 100 is one。

 How many 10s can I get it at one。Right？I take that value mod 10。 Therefore， the 100s place is 10。

 Now， you might say， well， that what didn't really feel necessary。

 It'll feel I just have that there for consistency。Okay。One，2，3 divided by 10。

 how many groups of 10 are there， well， there's 12 groups of 10。😡，Right。12， mod 10 gives me the two。

Therefore， the tens places too。And then finally， one，2，3 divided by one， not strictly necessary。

 but keeping it consistent in general， how many ones are there。

 well there's 123 mod 10 to only get that the last value out of it， we get the three。

 therefore the one's place is three。Here I'm not generalizing here。

 I'm just strictly doing it for three digit numbers because I know all my numbers are going to be at most three digits。

 so I don't need to be like I spent far too long making the script not crazy complex but unnecessarily complex to work with arbitrary length numbers and then I was like。

 screwed I'm making it so much more complicated than it needs to be for three digit numbers。

If this is unclear to you， you can figure it out later。

 but basically this math checks out okay if you follow these steps， you could get this place。

 this place and this place， like the individual values there。

 so if I have a way to tell me what the 100th digit is and I know what the 100th digit bit pattern is based on those constants。

And I have a way to get the1s digit and get its pattern， I know。And the ones digit and get it。

 I'm all set。But then again， at that stage。Like I just have three a bit patterns。

 I need to combine into one big thing。Where their place matters， but we know about bit shifts。

And we know about ours。I know。I want to be very clear about something， too。 O， I'll finish this。

 and then I'll come back to this clarity thing。So with this idea， take each eight bit。

Number obtain each plays the best explain with an example。 Consider the number 1，2，3。

 We have those patterns， right， I know I have a 1。 I know I have a2。 I know I have a three。

 These are the， the 3，8 B patterns。 Okay， but really， I want one big25 B pattern， right。

 where this is the most significant 8 B than this and then this。😊。

So shift the8 bits for the 100s over 16。S this over there， so we have 8 bits followed by 16 zeros。

Here I have eight， I guess， remember， there's an infinite number of leading zeros who cares。😡。

My bits I care about followed but well here， let me do it over here。😡。

I have that followed by eight zeros， and then this， which is there。

 right I shift it to the left zero。Right， so that's what I'm gonna do。ToTo get that。Co。

I just did bit shift， I bitshifted this 16， a0。You might say， why bid shift 0， fine， don't。 You just。

 we leave it alone， fine。Then all we do is just ore these together。Now you might say， okay。

 do we really need or because it's always zero or whatever。 Yeah， that's the value of or。 right。

 This is just a nice way to kind of smush them together。😡，Like it。Okay。This is a one look 0，0。 Oh。

 it's a one， right， Like I shouldn't have to explain this。 you get what I mean， right。

 We or it together there there I'm not， I don't， again。

 I'm just saying I don't give a shit about that 25th bit because it's not negative。

So here is some code。For I and range 0 to 256， which of course excludes 256。

I say give me the hundreds pattern， which is digits。That list。

Where each index in that list corresponds to the bit pattern for each index's value。😡。

And I do I divided by 100 mod 10， bit shift to the left 16。😡，I divided by 10。

 mod 10 bit shift to the8， I divided by 1 not necessary。

 mod 10 but shift to the left 0 not necessary， but it's there I included the divided by 1 and the 04 like consistency and clarity。

 right？😡，It's showing my intention。😡，bit shift to the left， zero， yeah。

 I'm bit shifting the necessary amount each time。 That's why I included that。Cool。

 so this loop right here， I will have a list of 256 values corresponding to the bit patterns for each of these things。

I don't know about you， but I think that's pretty cool， right？Now， listen。I。

Could have written this script。Probably a lot simpler。

 I could have probably done it with like just concatenating strings， a bit patterns。

 could I could have done it like that， right。But。I'm doing it this way specifically。

 So we're thinking about what the operations are and what we really need to get done。

 It's more close to like。The hardware。Concatenating strings， that's a fairly abstract thing。

 right here， bit shifting values。 Yeah， that's lower level。 Okay， so like。

 I'm intentionally doing things at a lower level。Where it might feel a little like。Contrived， but。

 it's very intentional。's just FY I。So for sine integers， well。We're gonna do the same idea。

 but we have to be， you know， keep in mind tos compliment， right， Okay， so we got the two fit。

 the first 2，56 and the next 2，56， which really is a group of 1 hundred28。

 followed by another group of128， right， The128 positive numbers followed by 128 negative numbers。

 right。Right， so the same idea is used for the sine integers。

 but follows the tube's complement pattern。 Okay， and we need that。That sign bit。

 So you'll notice here for I in range 0 through 1，28。 It's the exact same thing， okay。Yeah。Yeah。

But then here。I'm doing。Yeah。呃。From negative 1，28 to 0。 And you， if you're saying，a， whoa， whoa。

 why am I starting， Why not like。Negative 128， to remember the two's complement bit patterns follow。

 like if this was two's complement here。Like。0，0，0，0。0，1，1，1。 so what that's  seven。Remember that10。

0，0。Is negative 8。And 11，1，1 is。Negative 1， right， Remember that。

 That's how true's complement worked。 So that's why I'm starting at the most negative number working towards 0。

 But again， in that loop， go to 0， but don't include 0。 So really， this will go from negative 1。

28 to negative 1。It all checks out。So continue the same thing except this time also include。

That negation pattern。In the oars。And we move it to the left 24 bits。Go， so now I have。

The unsigned three digit pattern。And the sign through digit pattern。

I now need to write these to a hex file。And the order is just going to be because that leading sign signal。

 that like thing that's kind of acting like the multiplex or select signal。

The first 128 or 256 will be the unsigned， followed by the signed。哥。Cool。Okay， since they're two。

 Okay， the lookup table all signed。 Yeah， okay。Yeah， oh so， okay。

 this is me just going on about the sign signal。 right， I already talked about this。

 I could have two a bit ones and then have the multiplex for saying， well。

 which one do we want to output， What should I output the one coming from the unsigned or the one from the signed。

 depending on this signal， right， This is what we're achieving。But really we're just。You know。

 shoving it together。Right， we already talked about this。 This is the idea。 Okay yeah。

So notice like configuration， the meaning of the input signals differ。

 The first8 bit represents some binary number， and that ninth bit is not part of the binary number。

 but represents some like control signal。So the meaning of the inputs are different。

 That's what I was kind of getting up over there with the X， Y's and Zs， where yeah。

 it's all part of the input signal to the lookup table， but what it means is different。

So how do we save this to a hex file？Prazy， I mean， we got a lot of options in Python。

 but here's one。Create a file， dot hex， write。 We， we have to start with right， okay， V2， raw。

 whatever。 And then I'm just saying， okay， right lines， the hex pattern。 Now， by the way。

This is important。Python。If you say print an int。By default， it shows you a decimal int。

 but I don't want the decimal。 I want the hex patterns。

So I just say like hex of the integer and Python will like render it as the string。😡。

As if it was a hex encoding， by the way， same with bin， if you do bin of a number。

 it works the same way。 Do you believe me？Cool， if you don't， you can try it for yourself。

So I write all the lines from the unsigned patterns。And then all the lines from the sign patterns。

 they' stacked。We're done。Then all I have to do is right click that lookup table， data。

 load the hex file， and I'm all set。Pretty cool。And let's， let's。Dcard memory。Output。There right。

 so if we go here。Eit， these are all the patterns， right？They're all there。There is a。

Heex file here whereas it's probably on desktop。Here。😔，Site。Topics。Output。One of these is。A hackx。来。

Seven saving display look up， look at this time it wanted it in not++ there。They're all there。 Now。

 with the hex file， you don't need to proceed it with OX。You don't need to， but if you do。Great。

Personally， I like them to be there because it resolves ambiguity。 Now， if you see the number， like。

 if we go back here。😊，You look at this and you're like， yeah okay， there's no ambiguity。

 there's an F there， but what if if you only saw a six？Okay sure it's the value 6。

 But what if you saw like 66， right， Well， what does that mean， depends if it's X or not。

 If O X is there， it's pretty darn clear。 And by the way， in Python， when you say he。

 it will include the OX。So that's why it's there。 So it's better that way， in my opinion。

 So here they are。 and there should be 512 plus 1 plus 2，514 rows，513 low。5，12。No。

 that makes sense because the first row is V 2， right？ But it actually only goes from 0 to 5。 So。

 but we do include the 512。 Yeah， so that makes sense。 So really， it should be 0 to 5，11。

But we have another one because it starts counting at 1， not 0。 And then another one。

 because we have that V 2， V 2。0 space raw right， because of Intel。 I could be wrong。 I'm sorry。

 Intel， if you're watching， maybe it wasn't their fault。So there we go， and if we go here。Go here。

Okay， run， what number we want？Let's do this one。170， but。Boom， look at that。

 Now it's the signed version。But you may notice that if it's this。It doesn't matter because again。

It's fine。 How look at that int that nice， yeah。Any last questions？Pretty cool stuff， I'd say。

 So the next step of course is。We got to get this into。Our。Into the EAP system。 Yeah， all right。

 we'll pick up here Tuesday。

![](img/18a59161f9f4fedcff4e977a2936a2a0_5.png)