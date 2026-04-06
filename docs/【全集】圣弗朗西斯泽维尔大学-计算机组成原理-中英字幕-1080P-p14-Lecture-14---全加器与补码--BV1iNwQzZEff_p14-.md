# 【全集】圣弗朗西斯泽维尔大学-计算机组成原理-中英字幕-1080P-p14-Lecture-14---全加器与补码--BV1iNwQzZEff_p14-

嗯嗯。All right， last time this is about where we left off， right， we were talking about full ladders。

Right， yeah。I can't remember what I did yesterday anymore。So there was the idea of the full ladder。

 And we did take our time to talk about like， well， when you look at these two tables。

The sum bit is just an even odd count。 if it's an even number of ones。On the input， the sum is0。

 if it's an odd number， it's one。 So all the times there's two， you can see we have a 0 or0。

 there's a0 and3 or1， we see a one in the sum bit。And then。The and。Or sorry， the and spoiler。

 The carry out was， first of all， obviously， too， remember the fact that we have a carry in here。

And here it's if。If this is on and this is on or this is on and this is on or if this is on and this is on or。

All three， I guess， right？ThatSo。That's what we've broken them down to。

 But we were able to simplify them a little bit more by saying， well， okay。

 if A And B are both one or if the sum of A And B is one and C And is one。

 which is just a handy way of kind of combining。So we simplified the circuit a little bit。

 we could have had a little bit more long form by include all the ans and oring them together。

 but whatever。What's nice about this design， first of all， unlike the half ater。

Which has no carry in。What's nice about this design is it scales forever， right， This of course。

 will only add two， one bit numbers together， but we have the ability to have a carry in and it produces a carry out。

Meaning all we have to do is chain the carry out into the carry in。Of any subsequent。Full ladder。

All right， so this design here， we see 0，1，2，3 in a carryout。

 This will add two four bit numbers together。But also notice that there is a carry to this whole design。

Which means like， I mean， this， the whole idea of the scaling is like。

 I can chain these whole four adders together。And create like an apepi adder or whatever。

 whatever whatever。 Like the， the idea is I could just change these on forever。

 And we have a nice way to be like， well， was there a carry in or not into this whole sequence。

That carryion will be a handy little feature that we have later， but right now you might think like。

 okay， whatever， I'm adding two four bit numbers together and I've got this first carry in doesn't really serve much of a purpose。

 but yeah， as it stands， it doesn't really， but you know it exists。

What I mean is assuming I've got like integers， right。

 we're not talking about floating point numbers and we're only dealing with like positive integers or something。

If I have。Like。0。Nice。Let's try。011，0，0011 or something， right？

Like whenever you're adding numbers together， the， the least significant bit。

 there's no carry in to that bit。 I mean， there's no decimals here to carry into， right， Meaning。

 like， well， what's the perp， Like considering all the carries are like here， right。

They may or may not exist， right， so that's one。Z， there's a carry。Zero， what， right？But this one。

It can never really exist， right， That's my point。 So we've got that carry in bit to this whole design。

 It can never really exist。 But， you know， it's there。

I could take a four bit adder and chain it to another four bit adder。

Where its carry then goes into this one。 So it's therefore designed for， you know， for the scaling。

 right。It does exist， even though we're not really using it here。But this is it。 This is two。

4 bit numbers being added together， which is really nice。

 It's just four full ladders chained together。😊，So's open up digital。Here。

 I was scaling like doing two， but let's。So there's the design。 We zoom in。

Where were the two numbers，0110？0，1。1，0， and 0，0。1。1。We have zero。Oh， I've got the wrong number。What。

0 are oh。0，0。One， one， I was going the wrong way。 I was looking this way， not this way。So we see one。

Qish。0，01， and the carry bit is off。If we want to have some fun， let's just add a one to here。

And we can see that， in fact， the carry bit goes high， which is， which makes good sense， right。

And we never need another car bit， because。The most we could add together is the two biggest four bit numbers we could add together are 15 and 15。

 which you put together is 30。Which could be representable by one more bit。

 We would never need more than one more bit。 we've established this last time。If you don't remember。

 we were talking about it somewhere around here。Yeah， in general。

 when adding two n B numbers together， N plus 1 Bs is sufficient to output the correct sum。 Remember。

 adding a bit doubles the number of representativeable values。 Consider the following。Yeah， whatever。

 we don't need more details than that， right？Guo。So any questions about this full adder idea。

This is how like， okay， we could chain them together。 But， you know， that doesn't you know， whatever。

 But if we go into here and we go arithmetic。Attter。Okay， let's zoom in。This is what we see， A and B。

Are the two words， are the two numbers being added together， the two integers C is some carry in。

S is there sum。And then there's a carry out bit， right？

Like if I have a four bit bus and that carry outfit it is high， it's kind of like lost。If I have 11。

1，1 plus 0001， what do I get， I get 10，0，00。But if I only have four bits。

As far as like the computers concerned， oh， sum of these two numbers was 0。

 but they carry bit was high。So like， if this is a4 bit。

 like imagine there's a bus and it's got4 bit。 It's 4 bits wide。I can't put5 bits on a 4 bit signal。

 So this carry out needs to be like its own separate line。Okay。

 I could chain these together pretty easily。Right， I would just have to go like。Okay。

 let's make it a little。Right， and then I could keep doing that。

 You could think of this as as a 1 B full adder。I could chain them together。

 but do note that we can go in here and be like， well， how many data bits are there4， great。

 Now I'd say4 bit adder， alright。Yeah， happy sad。Let's。

See if I can get this working real quickly here。What did I do wrong， Do I really need a C in。

 Sometimes you get lucky where you can kind of ignore things， But I guess this one really needs。

 I guess that makes sense， right， What's the carry， either a 0 or a 1。The wireirs。Constant。There。

This is ugly。 I know。Don't ever make your designs look like this。 If you submit something like this。

The marker will I'll tell them to let loose， right。Rightright。Oh， now what，4 bit。 Oh。

 these need to be 4 bits， right。4。😡，4。but of course， the carry bit is only a one。Let's try now。

 perfect。 So let's add the number。F。And the number one。Apparently， the F didn't go through properly。

Fine。No， all right。There， so what's the sum。 Well， apparently it's 0， but the carry bit is high。

 right。If we made this， let's make it three well we should see。Two， because the number is。Right。

Is that right， yeah。Right， so we see。2， and then that carry bit。That's what we're seeing here。

happy sad。What do we think。Okay okay。Any other last chance vote adders。Look， we yeah。

 like I was saying last time， we have a way to store data。

 We have a way to move data around the system， and we have a way to do arithmetic now， great。

Addition， if you can do addition， you can do a lot of things。However。You know， right now。

 we've only talked about integers。 In fact， we've only talked about positive integers。Okay。

And you might not realize this。Yeah， we kind of need negative numbers here。

But how do we represent negative numbers？Well， at the end of the day。

 this is a bit of a design decision。 Now， there is a really good design that we're going to work towards。

But at the end of the day。This is a bit of a design decision。

 How are we going to represent negative numbers。I mean， I know what binary is。Could I just do like。

Okay， have I have the number like 10。Right， and I want negative 10。 Well， just you know。Negative 10。

 right， but I mean， like what is this？I guess， you know， maybe we could have like a sign bit。 Yeah。

 we have like another bit。Maybe that can。Mean one or0， I don't know。Will that work。

 Well I don't know。 We'll have to figure something out here， so。As long as enough bits are available。

 any possible integer N 0 can be represented with N bits， the total number。

 the number 0 through 2 to the n-1。 The reason we have the -1 is because we include 0。

There will be a total of2 to the n unique numbers right， can be represented。

 This would be what we call an unsed integer if we were representing the numbers 0 through 2 to the n minus1。

Okay。However， can negative numbers。Yeah， what are we going to do？A sign bit。

 like we just kind of talked about， a sign bit。 So all very。

 all binary numbers so far have been unsigned。They can only represent positive integers， and 0。

So consider the following table with the number five represented as an eight bit binary number。Okay。

 here we go。So here's an8B binary number。Each bits place is like value is represented here， right。

 If this was decimal， we'd have 1，10，100000，10000，100000 a million，10 million。Right。

 but here we have just binary。 So it just doubles up as we go down。

And we have a one and a one and a one and a four。 So we have a total of。5， this means 5。

 These zeros are included all the way up to 128。 So to determine， yeah， what the number represents。

 you add the place value of each bit。 That is one。Technically。

 you would take the value of each digit。😡，And multiply it by like two to the power of whatever it's like4。

But， I mean， one times whatever is always whatever， right， So we don't， we kind of forget that part。

 But if you were doing base conversions， don't forget that point， right， you would do。 It's like。

 well， I 5，2，10s。That's 20， right，2 times 10， right， right。So to determine it。

 you just add the columns that are ones。4 and01 is a 5。 So as discussed on early topic。

 this works the same with base 10 numbers。 All of these rules are the same。

 It's just what base are we working in。😊，Addition in binary also works the same way as in base 10。

 but with only two symbols。Add up the values。 So here， here's， I'm adding the numbers，92 and 154。

Right， that's what I want to do。 If I'm doing it in decimal。Well， how do I do it， Well。

 I take  four and2。 Well， that's a 6，9 and 5。 That's 14， but I can only put。The1s value。

 the four there。 and I carry that one， and I get one plus 1， and I get a two， right， right。

Works the same way in binary 0 plus 0 is 0。0 plus1 is 1。1 plus 0 is 1。1 plus1 is 0。

 but we carry the1。1 plus1 plus 1 is 3，1。 carry the1，1 plus 0 plus 0 is 1，1。😊，Oh。嗯。

We can't have that。 We lose that last bit， right，1，2，3，4，5，6，7，8。

 We would need that 9 bit to represent 200。Does that make sense。1，2，3，4，5，6，7。What is 1，1，1，1，0，1，1。

0？Something feels wrong。Am I crazy？what was it？One， one， one shoot。One， one， one， one， one， one， one。

 one。0，1，1，0。

![](img/4a192acd21904c9fb72d1d3565b2f001_1.png)

2，46。

![](img/4a192acd21904c9fb72d1d3565b2f001_3.png)

2，46。Oh， am I just， okay， hold on。Carry the one。No， there's no carry。 And then it's a one。

 And then it's a one， Yeah， okay， I don't know what I'm doing wrong here。

 I don't know why I thought there was a carry on that last one。 My eyes， oh。Everything's fine。

 don't worry。Alright， the above table shows addition of two numbers in binary and decimal。

 The left side is binary and the right is decimal。 Cool， happy。 Yeah， there we go。😊，As a way to show。

 I've added another row called Cary， right， where the carry was coming over。

A simple way to represent negative numbers is to use the most significant bit as a sign bit。

 so consider the number five。0，0，0，0，0，1，0，1。All right。We could use a sign bit。Well。

 so to represent negative5， we could use a1 in the most significant bits position。

So negative5 could be 1-0，0，0，0101。Okay。Now， you might say， yeah， but that's also the value of 120。1。

28 plus 5， so 133， right？But yeah， but we'd have to know what we're dealing with。

 Is it an unsigned integer or is it a signed integer， Not a big deal。

 We just have to pay attention to what our data is。And if you think， like， that's kind of a pain。

 Well， yeah， you're right。 But I mean， that's what our computers have to do all the time when it comes to types。

 Is it a character。 What does it mean， What do I decode this value to， Is it an integer。 Well。

 if it's an integer， This is what it is， I it， is it a s integer， well， that's what this is。

 It all depends on what the data is， Remember， the difference between the encoding and the decoding what the data is and what it means。

That was that whole information versus data， right？

Since the most significant bid is used as assigned， fewer positions are available， though。

 if the 128 bit。😡，Represents a negative number。 That means I suddenly can't represent the numbers 128 through 255。

 right， because well， that means negative。Right？So。Now， though。

Let's go back to a four bit example where I can show all combinations， there's 16 unique values。

 right？I want to make my point clear if I have like。1，1，1，1。Did mean 15。

But if we are saying the most significant bit。Mean s。 suddenly it's， well， whatever this is， oh。

 and it's negative， okay。So it might feel like， okay， well， we lost all those numbers。 Yes。

 but we gained negative numbers before I had 0 through 15。 Now I have negative 7 to 7。Right？Yeah。

Because 1，1，1，1 is negative 7，1，1，1，0 is negative 6。 You just basically look at what is the number，1。

4 plus 2 is 6 out of 1。So， it's negative。1，0，1，4 and 1。 Well， that's 5。 Add the one。 It's negative。

And so on and so on and so on。 So now we have。A solution， but what do you notice in this table？😡。

It's not a big deal， but， you know， you might notice it。 What do you notice。Yeah。

 we've got two zeros。0，0，0，0， and 1，0，0，0。 Now you might say， okay， is that really a big deal。

 I can write 0。 I can write negative 0。 It doesn't really matter。 Yeah， but first of all。

 there's no real meaning to negative 0，0 is just 0。 It doesn't really have a sign。 It's just there。

So， okay。And there's also like a problem of like having， okay。

 we can kind of dismiss the whole like negative of0。 Okay， Who cares， whatever。 But remember。

 we are dealing with a very limited system， right， I have 4 Bs。 I can represent 16 new unique values。

 but I've lost one because one unique， I have 16 unique bit patterns。Right？

And I have two bit patterns meaning the same thing。嗯。So that's kind of annoying。Right， right。And。

Yeah， what else， There are some other issues。 Okay， so first。

 one may have started to know some issues with the strategy， there are two patterns that represent 0。

1 is negative。 this does not really have any meaning for integers。 Another issue is the pattern from。

Is that the pattern for the numbers changes depending on the number of bits。 Yes。

 so this one's kind of an an annoyance， too。If I ask you， based on everything I've said so far。

What is negative5 somebodybody tell me what do I write down to say negative5？110，1。Why wasn't it 10。

0，0，0101？Yeah。Like what like。Like the bit position depends on， well。

 how how many bits are we dealing with that's not that big of a deal， but there's a bit of a。

 you know， we can kind of get an appreciation for， okay， that's kind of funny。嗯。

 but consider the4 bit binary number and the8 bit。 Yeah， okay， both represent negative 5。

 yet they have different bit patterns， right。And， finally。And perhaps the， the big one is。Well。

 you know， when we add negative numbers with decimal。5 plus negative 5 is0， right， right。

 Like you do addition on the negative numbers and you just effectively do subtraction。Right。

So if you were to try to add negative numbers with a sign bit。Something weird happens。

So that's just new addition。Right？Okay，1 in one， what 0，1。Okay， that's a one。0， carry the one，1，0，1。

0， carry the one，1。So apparently，5 plus negative 5 is2。That makes sense， right？Of course not。

 That's ridiculous。 It doesn't make any sense。 Well， really， actually。Well。

 I guess it's like negative too， because the most significant bit is a one。

 but then again that was a carry bit。So is it negative2 or is it8 is it 10。

 I don't know what's going on， right？Some， some funny here。

Even if one ignores the fact that the sign bit got carried to a fifth bit。

 because that's what happened here， right， is this was like a sign bit。

 It didn't really have a value。And yet we added it like， something funny happened。

So we just did addition with a negative number， how we encoded a negative number。

 and it just doesn't work。唔。A potential alternative。 Okay， before I carry on。

 any questions about the idea of a sign bit。I want to be clear that if you really wanted to make a sign bit work for your computer。

 you could。You could hack this hardware away to make it do its thing。But。

There might be better alternatives that we're going to。Come to。And if we really spent the time。Like。

 if I constructed a lab or I gave you an assignment where I kind of like posed a series of questions to you。

 I'm willing to bet you could kind of like get to two's compliment on your own。

 You can kind of figure it out。 Maybe not。 Maybe I don't know。

 But we could start to discover the problems and maybe some solutions。

So what we can do as a step in in the direction in addressing these issues is we can do one's compliment。

All， the strategy is similar to a sign bit， but with one's complement。

 all bits are flipped for the negative numbers。Take the complement of each bit。Okay。So。

If I had the number seven， and I want to represent it as a negative number。You just not。

 you do like bitwise not。Okay。Native negative 7 would be 1，0，0，0。Okay。6 wouldn't be 0110。

It would be 1，0，0，1。 You just invert everything。 Okay， We were literally just doing binary。

 like bit wise， not。Okay。Any questions about what this table is showing？Okay， the the the。

It's simple to identify negative numbers。 We still have that one in the most significant bit location。

 So you can look at a bit pattern if you know it's a s integer。Right。

 if I know that I've got a bit pattern that is a sine integer。 I don't know is。

 is it actually a negative number or a positive number。 I don't know。 But by looking at it。

 I can quickly tell if it is because the most significant bit is a one。 And that tells me something。

 It's not a sign bit by ver， but by virtue of like one's compliment It effectively is a sign bit。

 okay。But the issue of the pattern for negative numbers changing depend on the number of bits。

Like it's somewhat resolved。呃。Like。With  three bits， negative 3 is represented by 1，0，0。With 4 Bs。

 negative 3 is 1，1，0，0。 do you see what I mean， how like。Well， the pattern changes。

Remember with the sign bit， how this was5， this this was negative 5。 This was negative 5。

The difference here would be。そ。I didn't leave enough space， but。So like there still is。

 but like instead of an infinite number of zeros out front， when it's a negative。

 we think of it as an infinite number of ones out front。So， you know， it's the。

 the patterns are different， but they're actually kind of like less different in a weird way。

 you see what I mean。Yeah， as opposed to infinite number 0 is cool。

 But what are the problems are limitations。 Well， we still have that funny oddity of having two patterns for。

Zero。唔使。And again， you might say， okay， how big of a deal is this。

 And in the grand scheme of things in an abstract mathematical way， does it really matter。

 I guess not。But when it comes to like the engineering hardware limitations we have on our systems。

 does it matter。 kind of， Yeah， we're wasting space。

Further addition with negative numbers is still not quite right。So。Okay， if I do 5 plus negative 5。

what do we get？Well， we got one。1，1，1。 Well， that， hey，1， that was， that was， that was negative 0。

 It's still 0， great。But it worked。为 that。So addition of a negative number as it's encoded。

Does subtraction 5 plus -5 better give us 0。 It gave us negative 0， whatever。 But， you know。

 it's still a 0。 In fact， maybe that's valuable knowing it's negative 0。 we be like， well。

 we got this by doing like subtraction。 And I don't know， right， but。Right。Right。With binary。

 what do I have here？With binary addition and a fiction number of bits。

 any carry that results in an overflow will ultimately be ignored。 Like I was we。

 we talked about this before， right， for example， consider the4 B number 7 plus 1。

 the result is clearly 8。 But since there are only 4 Bs available。

 the overflow value is lost when the result would actually be 0。This was that whole car bit thing。

 right。Now。If we carry on， though， with doing addition with negative numbers， okay。

5 plus minus3 should give me2， right？Well。What do we get？1， zero， carry the one， carry the one。

 we ignore this， but we get back one。5 plus negative 3 is one。So close， right，Sot。Well。

 maybe we got unlucky， let's try another number， right， negative of6。Plus。Sorry， negative 2 plus 6。

 Allright， so just add them together。 So this is the negative 2。1，0，1，1，1，1，0， carry the1，1，1，0。

 carry the1， ignore it。 And what do we get here3。Negative 2。Plus 6 is 3。No， that's not quite right。

 it should be four， right？Adding negative binary numbers。 And what have we got done here。

 So this was a positive plus a negative。 This is a negative plus a positive。 And let's two negatives。

 right。😊，Negative 4 plus negative 2。 Well， if we do that out，1 plus 1，0 care the 1。1，1，0 carry the 1。

0 carry the 1，1， carry the1。 We ignore it 1，0，0。 That's negative 7。

 negative 4 plus negative 2 is negative 7。But it's so close， right？How much are we off by here？One。

 in fact， we are like one less than what we need it to be， right？We needed to be four。

 but we got three。We needed to be。Negative6， but we got negative7。

 we're always one lower than we need it to be。And like， you know， when you look at that table。

It's kind of interesting。 It's interesting that like， sure，0 is correct。 Okay，0 is fine。

But like we needed four， but we got three， We needed two， but we got one。 we needed negative 7。

 but our negative 6， but we got negative 7。We needed zero and got negative zero， which was fine。

 but you'll notice we are off。5 like one every time， even though the zero was right。

 it was right in a weird way， though， right， you agree， it was right and not like well。

 we got this one， but there really is no such thing as negative zero so you know。Right。

So how could we fix this？Could we just like？Add one。Would that work？Could we just like， okay， look。

 if after doing every subtraction， we just。Remember to add one。To the result， would that work？Oh。

 you have to think。If the negative number you were adding was bigger。But then， again， like。

I don't know。 Like， like， let me， let me。Let's take a moment。It's like I'm saying， do like negative3。

plus negative one。Equals。So this would give us。 So， I mean， really， we should get negative 4， right。

 But I'm guessing if we did the addition with one's compliment， we'd get。Negative。5。

 so we just magically go， well， and then like。Plus one， just add one， just add one。Right， now。

 you might also remember， though， when you're doing arithmetic， you know like。

Does it matter like does the order？Do I need to do this plus this then plus one。

 does the order that I do in the like is negative 3 plus negative 1。Plus one。

 does the order in which I apply these things matter。No， I don't need to do this plus this。

 then this。I could do this plus this， then this， I could do this and this。

 and then it doesn't really matter。 right， Remember that when I add the one doesn't actually matter。

Anyways。So， okay， the fact that the overflow value is lost is important for addition of negative numbers to work。

 However， when looking at these results， it's clear that the addition with negative numbers just doesn't quite work。

 We're off by one。呃对对对。Except for when the sum is 0。

 All results are less than one than they should be。 In fact。

 that whole negative0 thing was kind of weird。 right， We were all。 We were like， down by one。

So instead of what we do， if you want to represent a negative number， here's what we do。And yes。

 it is as cheesy as it sounds， but it works。You do twos compliment。

 which just means flip all the bits。And add one。That's it， flip all of the bits。Do the compliment。

 and then add one。Make it one bigger。However， due to the associivity property。

 one could add before any arithmetic。 So what I'm saying is like。

If I was doing like five plus negative three， right？

I'm saying don't do this and then magically add one at the end。

I'm saying bake in that add one to the negative number in and of itself。😡。

So we don't have to like remember to add one after doing this plus this。😡。

I'm not saying do this plus this。 Oh， and then add one。 I'm saying just to represent negative3。

 do that whole bit flip thing and just add one to it before you do any arithmetic。So give me a。

 let's say the number five，01，01， right， that's five。😡，I say okay， flip every bit， 1，0，1，0。

 and then add1，1，0，1，1 there。That's negative5。Am I right，1，0，1，1， I am right。 Look at that， Hza。

The number zero。ok。Would be 1，1，1，1。 But if you add  one to0。Well， that's zero。1，0，1，0，1，0，1，0，1。

Who care it' zero， right， like it still there is no。 but what's cool about this？Is。

There's no negative zero。We regain that double duty pattern or that number that had two things on it。

 and we actually just tack it out that negative 8。1-00，0 is negative8。

So instead of negative 7 to positive7。We actually get one more negative number with twoth complement。

 When we're dealing with twoth complement， we get just one more negative number。😊。

I really want to stress again if I'm saying。Imagine we have one's complement and we have the number five。

0，1，01， and the number negative3 and negative 3 would have been okay。110， zero， right？

That's negative 3 with one's complement。 right， If we do the addition 1，0，0，1，0，1， right。

 and we get one， but we needed two， right？ So then I'm saying just。Add add one to this， right。

 So we would get。0，0，1，0。 addinging a1 to 0，0，0，1 gives me 0，0，1，0。 Do we agree。All I'm saying is no。

 no， don't add the one post ho。Add the one to the negative number prehawkc。

Like before you do anything。 So if we go here and be like， okay，3 would have been flip everything。

 Add one suddenly。The addition magically works because， again。

 it doesn't matter if we add the number before doing the。

 the addition of negative numbers or after it doesn't matter。

Add the order doesn't matter if it's all addition， so that turns into 0，1。

 and then of course we ignore that one。And we got。2。Right， so we don't add a one after we add it to。

 we bake it into the negative numbers。 fliplip all the bits。 add one。 That's two's complement。

Did someone have a question。Notice with the encoding of negative numbers。

 the peculiarity of having two zeros is eliminated further， like with one's complement。

 different bit length numbers don't have different bit patterns for negative numbers。嗯。Yeah。

Which is pretty cool， right？So remember， imagine the negative numbers have an infinite number of leading ones。

 and finally arithmetic with negative numbers worked perfectly。Anyways， cool。I mean， we， it's。

 this is kind of a lie。 We still have the weirdness of it， but it's better than the fact that， like。

 if that negative 5 and 5， when we just had that sign bit， it's slightly better。

But we just have an infinite number of leading ones， okay， fine。Appy sad。It's pretty cool。So， now。W。

 with two。With two complement knows how the okay， I'm just showing a bunch of examples。 We get 0。

5 plus negative 3。 We get 2。 Again， this is the twos complement， negative number。Negative 2 and6。

 negative 4， negative 。You have 6。Allright， with twos complement。

 notice how there's an uneven number of positive negative numbers。 It is what it is。 With four bits。

 there are 7 positive numbers and 8 negative numbers。 It's because of that0， right。😊，However。

 with four bits， there's still a total of 16 unique values。

 So the number of unique values stays the same with twos complement。With ones complement。

 we had 16 unique values， but we only represented 15 unique values， similar with the sign bit。

 because that whole zero thing。All right， activity time。Show me the twoth compliment table。For。

Another thing that's kind of neat to look at is if you were accountinging and binary。La， everyone。

 I know you're Russian， but give me a moment here。If you' were to count binary from 0， okay，0，1，2，3。

4，5，6，7， what comes after 7，8， which is 1，0，0，0， and then 1，0，0，1 would be 9 and so on。

 but you notice that the pattern continues perfectly。Up here，1，0，0，0，1，0，0，1，1，0，1s， and so on。

 So it's kind of like you just kind of take that continued part and just put it up top。

 but you started at the negative of whatever， which is kind of neat。Anyways。

Draw me a table of two's compliment numbers。And in order。

 similar to what you may or may not see on the screen。



![](img/4a192acd21904c9fb72d1d3565b2f001_5.png)

I'm going to stop recording now。