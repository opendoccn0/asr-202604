# 【全集】圣弗朗西斯泽维尔大学-计算机组成原理-中英字幕-1080P-p02-Lecture-2---数制与布尔代数入门--BV1iNwQzZEff_p2-

All right， now we've got the mic。 All right， so we didn't miss much。Counting base  two， base 10。

 same pattern。We named the digits in base 10。This one here is like assuming this is like。

 that's decimal。 right， We've got the ones， the tens， hundreds。

 thousands and so on and so on and so on。 And it really means， like with the example with like the。

 the money。

![](img/6660b9afd5d48039720254acedb1c4e5_1.png)

![](img/6660b9afd5d48039720254acedb1c4e5_2.png)

Like this number would be 1，2，3。 I've got 1，100，2， tens and three ones。 How much is that in total。

123。

![](img/6660b9afd5d48039720254acedb1c4e5_4.png)

The same ideas there for decimal are binary， but we've got like the ones， twos， the fours。

 the eighths， and so on。It goes up by multiples of two， multiples of the base。😡。

Multiples of the base， 1，10， 100， 1000， and so on， Multis of the base， ones， 2，4， eight， and so on。

If you want to know what the number is， you say like， well， how many if this is the number？

If I've got1，0，0。I have。 Okay， so remember， this is 1，2，4，8。Can you see that over there？Good enough。

Let's do this。How many8s I have 1，8 and 1，2，8 plus 2。 That's 10。 That has the value of 10。

It works the same way as decimal， but I realize like with decimal because we're so used to it。

 we skipped so many steps。Where with binary， like we feel the need to translate it to decimal to understand what it means。

Which is， you know， fair enough。 But， you know， it， it works the same way。 I know it's like， oh。

 with binary， there's extra steps。 It's actually the same steps。

 It's just we like to think of things in decimal， which causes the extra steps。Right。

 so like base 10。And here's another example，1，1，1，1，0，1，1。 By the way。

 usually I'm going to read these numbers like left to right。In the same way， if I said like 1，2。

3 for the number 123， right， I I would do that。 So note that I'm like reading it from most significant to least significant。



![](img/6660b9afd5d48039720254acedb1c4e5_6.png)

Most significant means like the most important digit or bit， right， this， the8。

 why because it's the most， it has the biggest magnitude。 It's the most significant。

 That's what I mean by that。So if I have the number here， 11，1，1，011， well I have 164， I have 132。

 I have 116， I have 1，8， I have  zero，4s，1，2 and 1，1， so that would be so two to the6， that's 64。

So I have one times 2 to the 6， which you'll notice is 1，2，3， Okay，0，1，2，3，4，5，6。

's that's its place counting from 0。 So this would be 0，1，2，3。 What's 2 to the 3，8。 Oh， that's the8。

 Yeah， it follows that pattern as well。 Just like decimal does。Right，0，1，2。 What's 10 to the。

10 to the 0 is 1，10 to the1 is 10，10 to the  two is 100， right it always works like that。

 It's the same。If it feels like I'm beating a dead horse。Good， that means you get it。

 But I want to make sure you really get this。 It's the same。So if you add all this together。

If I have one to that， well， okay， 164 plus 132 plus 116，1，8，0，4s，1，2 and 1，1， of course。

 adding the zero4 is is kind of useless， but I'm including it there for like clarity。

You add those all together。 What do we get， That number is 123。



![](img/6660b9afd5d48039720254acedb1c4e5_8.png)

Meat， right， so the position here really matters。

![](img/6660b9afd5d48039720254acedb1c4e5_10.png)

Have you ever counted to 31 on one hand？You can。 It's easy。So count to five on your hand。

 Everyone put your hand up and count to five。Start start like this and count to five。

 count don't just get to five， count。How many figures am I holding thing， like what number is this？

What number is this？What number is this？Its far you're just like counting the number of fingers I've held up。

 but the thing is， I'm not making use of position。At all， you can make use of position。

To count a lot higher。On your hands。Because I have zero。Wen。Now， watch this。2。Wait， two， it is。

 three。4our。5。6ix。7even。8，9，10，11，12，13，15， 16， 17， 18，19， 2021， 22， 23，24， 25， 26， 27， 28， 29， 30。

31。What did I do， I counted in binary。 I made use of like。

 which finger the position of the finger matters When I have like this， What do I have， Will I have。

 O，0。Okay， so1，2，4，8，6 I have 1，16。And 14 and 11， that's 21。You can count a lot higher on one hand。

 You can kind of hve a lot higher on two hands。If you count in binary。So like well like why， well。

 it's because I'm making use of the information， like the context of where the ones are。

 the ones being my fingers， Where are my fingers on my hand also have meaning。They are digits。

 but I didn't want to call them digits because it's like they bit。 It's a whole thing。 But yes。

 they are digits。Good， that's funny。 And for everyone that didn't laugh， what's wrong with you。



![](img/6660b9afd5d48039720254acedb1c4e5_12.png)

Alright， so there you go。 What number that， that's 19。 Why， Well， we have 16。



![](img/6660b9afd5d48039720254acedb1c4e5_14.png)

116。1，2， and 1，1， 16，17，18，19。 Isn't that neat， That's pretty cool。



![](img/6660b9afd5d48039720254acedb1c4e5_16.png)

Now you can impress all your friends with this new magical ability you have。



![](img/6660b9afd5d48039720254acedb1c4e5_18.png)

So we talked about base 10， and we talked about base 2。

 Do we have any questions about base 10 and base 2 at this stage。Perfect。

Picking a number base is entirely arbitrary。 Like， why did we pick 10 now， We have 10 fingers。

 like We like tens。嗯。Why base 2， Well， there's utility in base 2， especially in computing。

 But like it's kind of like， I could have a base 3。 I could have a base 72 if I wanted。

 I could have a base， whatever， Some are more like have more utility than others。

 But the base of the number system of like how we encode our numbers is， you know， it's arbitrary。

 We could do whatever we want。And here's another one that we often do use in computing called hexadeadecimal。

 often we call it hex。

![](img/6660b9afd5d48039720254acedb1c4e5_20.png)

But it's hexadecimal， where we actually have 16。Unique。Symbols。

So using a base larger than 10 is fine。But there's only 10 conventional numbers。

 so we need an additional like six numbers。Well， we're really creative and we just use some letters。

Right。So any symbol can be used。 We just need a symbol to represent like 11。 Well， we start with a。

 Y because。

![](img/6660b9afd5d48039720254acedb1c4e5_22.png)

So if you were to count in hexadeadecimal， I would go， okay，0，1，2，3， and there's an ordering。

There's a magnitude as you go that way， there's more there。 So 0，1，2，3， 4，5，6，7，8，9。

 what comes after 9，10。 Well， how do we represent 10 with a single symbol， Well， in hex。

 unlike decimal where we needed two symbols， we had to restart at zero right and increment the next in Hex。

 we have a symbol， one symbol for 10， we say a。B， D， E， F， F means 15。Once I get down to okay， C D。

 E， F， F means 15。How do I get to 16。 I want to represent the value 16。 I'm out a symbols。

 What do I do， I restarted 0 increment the next。 Because remember， there's leading zeros。

And like I said before， when you have a one and a0， whenever you see like10， that's always the base。

😡，And why is it always the base， Well， this is the ones。

 And then the next digit is always the base to the power of one。 And if you have one of those， it's。

Going to be the base。It must be， otherwise you've done something wrong。

So that's how we go and like I was showing you counting works the exact same way。



![](img/6660b9afd5d48039720254acedb1c4e5_24.png)

Zero， one， yada ya at nine。How do I represent 10 a， we don't write 10， we write a。BC， D， EF。

And then 10 comes after 15。Although it's not really 10， it's 10。😡，Right， so 10 means 16。1，1 means 17。

 Why we have 1，16 plus 1，1。 That's 17。Eventually， we get to FF。 That's 255。So with two symbols。

 I can actually represent the number 2，55， which is kind of cool， right。😊，Well comes after FF， Well。

 okay， that would be like the value of 256。 How do I represent that 1，0，0？Right？Kuo。Like binary。

They don't really have names， but we can call these digit positions like the ones， the 16， the 255s。

 the 4096s， and so on。Pardon。Yeah， it should be sixes。 How many 2506es， Yeah。

 you want to fix that one or no， I'll do it later if you don't， but good eye。

What he brought up is the third digit shouldn't be 255， it should be 256， he's right。

 because the biggest number I can represent with two symbols in Hex， let me get rid of this。

There's a couple of ways to demonstrate this， but consider like FF。That is the number 255。



![](img/6660b9afd5d48039720254acedb1c4e5_26.png)

So what comes after that，0，0，1， so that this digit must be 256。 How many 256 is if I have one。

 I have， you know， 256， Also， what is 16 to the power of 0，1，2。What' 16 to the power of two？256。

Someone quickly do what' 16 to the power of three。Well， just look it up。 Let's。

 let's make sure if I made one mistake， maybe I made another mistake。オリナにサ。4096。 All right。

 Without that one got right， cool。All right， cool。Like decimal and binary hex hexadecimal numbers can be broken down into sum of their positional values if it wasn't obvious already。

 So if I have the number 7 B， I have 7，6s。Plus， 11 once where B means 11 because A is 10 and B is 11。

So。That would be7， if I' have 7，16s， well that's7 times 16。And if I have 11 ones plus 11 times 1。

 it's 11。That's 123。Cool， that's pretty neat， right？Any questions about hex before we move on？

Surprise no one has any questions。 I guess you all are experts accounting。I wouldn't have guessed it。

 but here we are。No questions。 Everyone's happy。Convering between number bases。Okay。

 we've only talked about three bases， there's nothing stopping us from having base5 or base 123 or whatever we want。

 it really doesn't matter。

![](img/6660b9afd5d48039720254acedb1c4e5_28.png)

Usually what you would do is you'd add a little subscript to the number to specify the base if there is any potential ambiguity。

 like if I had the number。Like if I just like after this conversation。We just talked about decimal。

 we just talked about binary， and we just talked about hex， if I wrote the number 101。

 what is the value of that number？😡，And well， that depends。What。I had a number in my mind。

 I encoded it as 101， but you don't know how to decode that number， is that a decimal number。

 is that a binary number， is it a base 16 number that could be the number 101 or it could be the number5。

 or it could be the number 257。You don't know。 So if there's like look in everyday life。

 we don't go around and mention the subscript in our numbers。

 We don't go around in write little like 10。 That's how I would say that is a base TD number。Okay。

 that's usually how we write it。If there's ambiguity。We write it。If there isn't。

 like if you get your bill。They're not tricking you with base 16 numbers， right that's absurd。

So when there's ambiguity will specify。A lot of time in this course。

 we're going to be dealing with binary and I'm not going to specify binary all the time。

 Usually you should figure it out from context， but if you're confused， if you have questions。

 raise your hand and ask because I may have missed making it clearer。If this was like this， well。

 that's base  two。If it's base 2271， that's base 2，271。That's ridiculous， but it would be that。

That's what that means。So that's what I mean about like eliminating ambiguity。

 eliminating any uncertainty， about what that value could actually be。 because remember。

 it's just an encoding。101 has meaning if you know how to decode 10，1。Right？So like I said。

 what's the number 10。 is it， you know， is it base 1，10， Well， not base 1。 Is it 2，10， whatever。 So。

 yeah，10， base 10， subscript 10 means 10， Subscript 2 means 2， subscript 16 means 16。

And in computing， binary and hexadecimal， though， if we're like talking about this really in like the context of computing。

 usually we would write。Like0， B10 to mean binary， or if it's hex， you write0 x10。

 that means he space 16。Cool， cool。 raise your hand if you've ever seen this in your computer before when like playing around with Python in another language。

 yeah。😊，That's how you would specify a binary number。😡，Or a hex number。嗯嗯。



![](img/6660b9afd5d48039720254acedb1c4e5_30.png)

So it's often useful to convert numbers from one base to another base。

 And we've kind of already done this like from like binary to decimal or hex to decimal， right。

 We just need to know what the meaning of each digit is。

Multiply how many things of that position you have。With its like magnitude。

And just add them all up together。 right， That's what we did to convert from like to decimal， right。



![](img/6660b9afd5d48039720254acedb1c4e5_32.png)

Saying 100 okay， it's often used for numbers between basis since that is what is used in everyday life。

 We're used to using base 10。 We're human。 We've been using it since we were this big。

 Our culture has been using it since it was this big。 We know what we're doing in base 10。 So yeah。

 saying 123 is a lot easier for us to understand than saying 1，1，1，1，0，1，1， base 2， or 7 B， base 16。

Obviously， representing these numbers in that way with these encodings has value for us in certain contexts。

😡，Several of which we will see as we carry on in the course， but when talking just about numbers。

We like base 10， obviously。So。Like I said， though， in encodings and encoding。

 they all mean the same thing。 It just depends on what the value was encoded and how we decocoded it For both the binary and hexadecimal bases。

 numbersumbers were already converted to decimal。 Like I showed you。 All you do is you take。

How many each？Like magnitude， like the digit's magnitude or the bits or positions， whatever。

So we have one， two to the six， plus1， two to the5， plus  one， two to the4， plus1， two to the three。

 plus0， two to the two， plus and so on， you add them all together and there you go。

When I took this version of the course， like one third of my semester was converting numbers between bases。

We're only going to have one topic on it， so don't worry， but I'm talking about this， I just like。

 oh man， what a wild ride that was。Anyways， and then 7 B。How like， okay， I have 7。

16 to the ones plus 11，16 to the zeros。 Add them together。 We get 123。Okay， we've already done this。

 That's how to convert from one base to what we're used to。



![](img/6660b9afd5d48039720254acedb1c4e5_34.png)

In general， multiply the value of the digit in base 10 by the value of the base。

 in base 10 to the power of its corresponding position，lah bh blah bh， blah， that's just a fence。

 that's me describing what I just showed you。😡，So for example。

 given some number of n digits D and base B。You would follow this pattern。Okay。

This is the pattern you use。So consider the number J2，04 in base 20。Here， J would be like 19。Okay。

 why， Because if I went to the alphabet， that's where I would land to get to like 19。

 and then 20 would be 1，0， right， if that wasn't immediately clear to you， go back and read。

So how would I do this calculation， Well， if I have 19，20 to the threes， that's 80，5 19，800s plus2。

400s plus 020s plus 4 ones added together， I get 152804。It's kind of neat， right， like with four。

Like symbols， I could represent a much bigger number。Obviously。

 because each position can have more things。Have you ever like played？The， the game， I。

 I remember being in like。This should be obvious to you。 And if it's not your normal。

 because it is like a brain teaser。But I remember it was like。If I said。Let me just put it like this。

 right？If I had。Give me an eraser。 What are we doing for time。 Oh we're in great shape。

You work at a factory， no， a warehouse and you have to like store things and you you're hired to come up with like codes to represent all the different types of widgets you have in your storehouse。

 and for whatever reason you're using a really old computer and you are given only four。



![](img/6660b9afd5d48039720254acedb1c4e5_36.png)

Positions to to like encode your unique identifier for each widget type you can have in your factory or in your warehouse right So you know。

 you like numbers， right， We like numbers that's easy to do arithmetic on numbers。 We like it。

 How many unique values。

![](img/6660b9afd5d48039720254acedb1c4e5_38.png)

How many unique things like these are supposed to be how many possible unique identifiers。

How many combinations of Ford？Base 10 digits。Can I have。Well， we have0，0，0，0。0，0， no，1，0，0，0，2，0，0，0。

3，0，0， and so on and so on and so on and so on。 All the way， we get to 9，9，9，9。Right， and then well。

 we're out of spots， right， So how do we。How do we do it while you could do something like。

So what would that mean， Well， that would be 1，0，0，0，0。 But， of course we don't have this。

 We actually looped back over meaning we can't represent more。

 So how many unique things can we represent， We can represent a total of 10000 why 10000 while it was obviously。

 we had 9，9，9，9，9999， but we also had 0， right， and 0 counts。Clear， clear。

But like if you're smart and you're like， wait， I could just use like letters of the alphabet。

How many combinations are there， right？Well， first of all， consider like， okay。

 let's just try to really calculate how many different Let's go back to integers。我不不不不不不不不。

Let's think just integers。If I'm dealing with integers， how many different values can I have in here？

10。How many in here？How many in here？How many in here right？

 And for those of you that don't remember your stats or combinatorques or whatever， it's like so。

For every 10 of these， I have 10 of these。 and for every one of those， I have 10 of those。

 and I have 10 of all the different combinations。 How many，10 times 10 times 10 times 10。

 that's 10000， okay。Well， now if we do letters， how many different letters are there？

26 so now I actually have 26 times 26 times 26 times 26， or 26 to the4。

 which was what did you say it was is 4560。400 that's a lot more than the 10000 unique things。

 So if I use letters， I can actually represent more things。 Why， well。

 I had more options for each position。And if you want to get really fancy。

 we can make it 36 because we can use letters N numbers。 So what's 36 to the power of4。

1 right So if we allow for more uniqueness in each position， obviously， we get more total things。

 obviously。😊，cool。Alright， converting from decimal。

 So to convert a number from decimal to some arbitrary base。

Divide the number by B and keep the quotient Q0 and remainder r0。



![](img/6660b9afd5d48039720254acedb1c4e5_40.png)

I'm just going to show you the example， it's just you can work through this to generalize it。



![](img/6660b9afd5d48039720254acedb1c4e5_42.png)

But it's good。It's going to be easier to just follow the example。5ive， the number。123。

I divide it by two。Okay， I have， what do I have left。 I have 61 remainder 1。 Okay。

 divide the what's left， the 61， the quotient。61 divided by 2。 What do I get， I get 30 remainder 1。

I have 30 divided by 2i of 15， remainder 0。15 dividedvada by2 is 7 remainder 1 and so on。

 You just keep dividing it by the base。 And as you go。

 like the remainder will help you generate the number。 That's how you do it。

It would also work for hex。Right，1，2，3 divided by 16。

 well that's 7 remainder 11 or B because we're dealing with hex and then what's 7 divided by 16。

 well that's zero remainder 7， so it's 7 B。 that's how we do it。If。Like I was showing you。

 converting between arbitrary cherry bases， I'm not going to cover this。



![](img/6660b9afd5d48039720254acedb1c4e5_44.png)

What I would recommend I gave you if I gave you a test and said。

 convert a number from base 5 to base 11， right？😡，You could get really fancy and go straight from 5 to 11。

 but don't do that。Just go from 5 to 10 than 10 to 11。

 It's going to be easier for everybody involved， but there is an exception where。If。

There's a really nice trick when converting between bases 11 is an even power of the other。😡。

Which makes it really easy and this is really cool。

 and this is why we often like to represent big binary numbers in hex because it's very easy to convert between the two。

 and it's less digits is nicer than more digits。😊，RightIf I have an 8 bit number。And it's binary。

 in8 bit binary number。 I can always represent that in no more than two hexadecimal numbers， right。

 And2 is a lot nicer than 8。

![](img/6660b9afd5d48039720254acedb1c4e5_46.png)

So consider a binary hexadecimal。Two to the power of four is 16。

 each group of four bits corresponds to a single hexadecimal digit。 Let me show you what I mean。

So if I take 1，1，1，1， No， wait， yeah，1，1，1，1，0，1，1。Okay， that's actually a 7 B。 binary number 1，2，3。

4，5，6，7。

![](img/6660b9afd5d48039720254acedb1c4e5_48.png)

But what's out front here， what's always up front， zero， Yes， good， good。So。

You take the least significant batch of four， or you can start with the most significant batch of four。

 you just need to take a batch of four。But like starting at one end or the other。

 The reason I'm saying， take the least significant is because you always have like infinite zeros growing that way。

 If I start here， you might get confused and go 1，2，3，4， and then you're left with only 3 in the end。

 So take this 4，1，0，1，1。 What number is that。Well， that's 8，9，10，11， that's 11。Okay。

 and then I have 0，1，1，1。 What is that， Well， that's 4，5，6，7。 Oh， that's 7 and 11。Oh， that's 7 B。

 right， because we write 11 as B and hex。So a group of four bits， in fact， that's not a coincidence。

A group of four bits can easily be represented。As a single hex number， think about it。

 how many you need， okay， look， let's just， maybe I have it here。You know。

 I'll just draw it out anyways。Okay， let me finish this thought before I go get ahead of myself。



![](img/6660b9afd5d48039720254acedb1c4e5_50.png)

So take the least significant batch， 101，1， well， that's 11 in base 10 or B in base 16。

You take the next one， well that's seven。And then all you have to do is just combine them。



![](img/6660b9afd5d48039720254acedb1c4e5_52.png)

And you're good to go。It works because any grouping of four bits。😡，Can have 16 possible values。

 right。If you don't believe me， let's count。0，0，0，1，0，0，1，0，0，0，1，1。 So notice with two bits。

 how many numbers can I， how many different1，2，4。If we only consider one more。Oops。

Whered I put it over there， a man？I need a holster。From my eraser。0，1，0，0，0，1，0，1，0，1，1，0，0，1，1，1。

 How many is here，1，2， three，4，5，6， seven，8， interesting。

Like it's kind of neat like I'm going to like。Pretend this doesn't exist。😡。

I've got all possible combinations of three bits。I'm going to repeat this pattern entirely。Okay。0，0。

0，0， nope， no， no。0，0，0，0，0，1，0，1，0，0，1，1。 I'm running out of room 1，0，0。 I know you can't see this。

 but just pretend you can。1，0，1，1，1，0，1，1，1，1，2，3，4，5，6，7，8， perfect。 right， I repeated the pattern。

 The pattern always repeats。But I got that leading one。Every time I add one more thing， I double。

The amount of things I can represent。Which is neat， right？Every time if I。Because remember。

 there's also zero， zero， zero。This leading zero is there。If I were to now add another one here。

 I would have to repeat this whole pattern of 16 things。😡，Where this is one。

 like every time I add another bit， I double， which is cool。Makes for nice， easy math。

Questions about that？All right， so where was I going with this， Yes， so let's get rid of this。

I have 16， like there's one，2，3，4，5，6，7，8， 9， 10， 11 12， 13，14， 15，16， 16。Well， this corresponds to。

0，1，2，3，4，5，6，7，8，9，10。 They might not be lined up，1，2，3，4，0，4。5，6，7，8，9，10。 What comes up oh a。B。是。

Di。呃，一。And then F is down here too， trust me。Because you can't see it。 The point is。

There's a one to one mapping。😡，Determin， there's no guessing if I have 1，0，0，0。 Well。

 that's obviously 8。 So if I wanted to convert。A binary number to hex。

 I could just take that number and immediately could just convert it nicely to that。A doctor。

He come after9。 It is。 Here's9。1en。Hey。Yep。That makes this fit better。

Did everyone catch what he caught， I wrote 10 foolishol。There is no 10， there's only a。第一。F。

Good catch。My mistake， there we go， much， much better。 There's a nice mapping。

Now there's a nice mapping before there wasn't。 There was a magic。10。Any questions， questions。

 questions， it's really easy to convert。Obviously， like I know that like in my head just now in our head just now。

 we were like， oh， well， that's the number B，1，0，1 that's 11， which means B。

 So I did do that thing where I went from 2 to 10 to 16。 I know I did do that。 but like， It know。

 it just feels a lot easier when it's an even power of one thing。

 This would also be true if we had like a base 8 number。 It would be really easy to convert。

 but I would only need three Bs， groups of three Bs to do it。

 B 4 numbers would also work the same way too， but I only need two bits to represent those things。



![](img/6660b9afd5d48039720254acedb1c4e5_54.png)

![](img/6660b9afd5d48039720254acedb1c4e5_55.png)

This works in general when one base is a nice even power of the other。

 Base 4 can be obtained by containing two Bs from base 2。

 B 8 can be obtained by containing 3 B from base 2，16，4 B from base 2。

 Base 16 can also be combined 2 base，2 base 4 Bs and then are digits or whatever you want to call them。

 As long as those all line up。 We're in great shape。😊。



![](img/6660b9afd5d48039720254acedb1c4e5_57.png)

Which is really neat， right？Like here's me counting in base four，0，1，2，3，1，0，1，1，1，2， and so on。

But I can convert to base 8 really easily。And so on and so on and so on and so on。

 which was pretty neat。FY i。So any questions about swap it around number bases or anything？😡。

Bless you。Like I was saying before， it's really important for you to understand。

How we are encoding and representing numbers， the numbers。I mean。

 we could play a philosophical game of like what is the number。

 is it the number 101 or is it the meaning， is it the more abstract idea or is it a quant。

 we could play that game fine， but the point I'm making is。

 what am I trying to convey and how did I represent what I'm trying to convey to you？

These are separate things。 They are。 whether you like it or not。

 the idea of a cat in my brain is not the same thing as me writing CAAT T。

The encoding and the meaning are separate。😡，And this is important。 I mean， don't get me wrong。

 It's important to know about converting bases around because we're going to be doing some of this type of stuff。

 That is important in and of itself。 But a big part of this is making sure we are aware that like。

 and it's funny。 There actually is a。A nuanced difference between the meaning of the word data and information。

Of course， I'm going get it wrong。 I bet I'm gonna get it backwards or something。

 But like data is just like。A statement like it's it's just like a number。

 But like what it means is like the information。 So there actually is even a difference in like the wording we use in everyday life。

 By the way， we might not be thinking about it， but there is distinction in our。

 in our vocabulary for this type of stuff。Questions， thoughts， concerns， comments， anything。Perfect。

How many of you have ever thought about counting like this much before in your life？



![](img/6660b9afd5d48039720254acedb1c4e5_59.png)

I didn't think you did， you're weird。It's a compliment， though。Bolean logic。

 raise your hand if you've ever heard of the idea of Boolean logic before， Of course you have， right？

I'm saying much of the following will likely be a review， it better be a review。😡。

If any of what I'm about to， actually， that's not true。

 the second half of this is probably going to be new， but you kind of already know it。

 but you never learned it explicitly。 But most of the early stuff， you better know this already。

 It's just review。

![](img/6660b9afd5d48039720254acedb1c4e5_61.png)

This topic is covered for completeness， but I'm going to keep it at a high level。

So Boolean operators and opera ans， I'm going to make sure I've got a clear space here。

 so part of me will I clear this off。あ。First of all。

 let's make sure it's clear what I mean when I say operator now operator is actually kind of a funny one。

 it usually is used to be like okay， if I want to perform the operation of addition， okay。

 that's an operation。😡，So I say like plus， that's the operator。

 That's the symbol that means like addition。 and the operaans are like one and2。

 So if I perform that operation， I get three。Operator， opera ans， right？6。

Hopefully learn this at some point in your life， but it may have been a long time ago where these words were described to you。

 but like we usually deal with these things at a high enough level that we don't talk about them as operator and operas very often。

 but that's what they are。

![](img/6660b9afd5d48039720254acedb1c4e5_63.png)

Bolean logic is a form of algebra that operates on Boolean values， not like numbers。

 where addition works on like numbers， right， We are going to deal with Boolean values。

 And we all should probably know that Boolean value， like。

How many unique values are there in integers and infinite， there's a lot。

 how many unique values are there in Boolean， to， true or false？Sometimes we write them as true。

False。Sometimes we might go T F。 Sometimes we might go1，0。 Sometimes we might say like on off。

Might say high， low， high voltage， low voltage。Five volts ground。The point is。

 I've got this like one or the other。 Okay， We'll use a lot of different words throughout this course。

 depending on the context， but they all have value。



![](img/6660b9afd5d48039720254acedb1c4e5_65.png)

TheyThey all have like the same meaning in the context of Boolean algebra。 okay， usually if I say。



![](img/6660b9afd5d48039720254acedb1c4e5_67.png)

On or off， which one do you think is true and which one's false？On's probably true。

And if you didn't know that， well， now you do。There's a lot of ways we can write this。



![](img/6660b9afd5d48039720254acedb1c4e5_69.png)

And I will be flip flopping around all the time。These two different values are states are typically called true or false。

 and depending on the context， like I said， they might on off 1，0， high voltage， low voltage。

 whatever。

![](img/6660b9afd5d48039720254acedb1c4e5_71.png)

And within the algebra within the algebra， the operaans are these values。

And they can take on one of two states。So it's easy。 It's simpler than basic arithmetic， right。

 The operators act on these opera ends to produce a new Boolean value。Okay， so if I say true and。

False。Operator。Opperand。What do I get？False。Don't get confused by missing a step。

 It's actually amusing isn't the right word。I laugh and cry at the same time。

 whenever I have a test for 161， and I give them something like this and they get it wrong。

And if you're looking at this and you're like， how could they possibly get it wrong， It's because。I。

 I will explain to you exactly how someone can get it wrong。 Okay。

 it's possible that the person has no idea of what's going on， which is wild。

 But it's because they're always used to thinking of these operators in the context of a question like。

 am I wearing a hat。That is a question that gets evaluated to true or false。

 So like they can't this isn't even this is a simplified version of that， but they can。

 they can't see that this is a simplified version。 They're like， this doesn't make any sense。

It does make sense。It's just it's a simplified version where I didn't have to say。

 is it sunny outside and is it raining， right？So true and false is false。This is an example of a。

I guess binary operator。One that takes two operaans。

 but you are all likely familiar with a uninary Boolean operator who wants to guess what that is and what that means。

It only uses one。 And what Boolean operator that I know， you know， Boolean。 I'm not saying binary。

 I know it can sound confusing。 What Boolean operator do I know you all know， only Axon one opera。

Not， right， So if you have。Not true。That's like a symbol for not。 Sometimes they'll do it like that。

 Sometimes they'll do it like that。 Squeakgle not。 There's a lot of different things。

 You'll pick it up。What's not true， false， what's not false， true。

So we have binary and uninary Boolean operators。We can generalize。啊。🤢，Like I said， I need a holster。

We can generalize the Boolean operators or the binary operators。To be like。True and false and。True。

 you can be like， well， this is like， we can make and work on three， really， But really。

 it's actually like working on it。 It's just doing it twice， right。

And this would be like true and false。 Well， that's false and false and true。 Well。

 that's still false， right， But the point is， like。

 sometimes you might see like end being applied to three opera ends。

 But that's just like a shorthand way of saying， like， well。

 we're applying and multiple times to make it work。 It really only ever works on too。



![](img/6660b9afd5d48039720254acedb1c4e5_73.png)

Okay， in this term， okay， if the terminology is throwing you off， remember， okay。

 this is like what I said， right， if the terminology is throwing you off。You're thinking too hard。

 classicic mistake of computer science students。 Remember， computer scientists are stupid。

If we if things get complicated， we've messed up somewhere。 we。

 we can't deal with that type of stuff。 So just remember， we're stupid。 So， you know， one in doubt。

 think dumber。Just the same thing with addition， right。

1 plus2 operas are the numbers operator is addition。There are three basic Boolean operators， not。

 this is the unary operator only operates on a single operator and produces a single whoa。



![](img/6660b9afd5d48039720254acedb1c4e5_75.png)

A single value。Given some boolean value， we invert it。 What do I mean by invert well。

Just flip it to the other one。 There's only two binary values。 So if it's true， make it false。

 if it's false， make it true。And yeah， like I said。

 we typically denote it like that or sometimes like that。 This is common commonly how we do it。

 sometimes people write not， sometimes we'll do till these， whatever there's a lot。

 It'll be kind of obvious because there's only three of them。



![](img/6660b9afd5d48039720254acedb1c4e5_77.png)

And is a binary operator takes two operas， given a Boolean value， A And B return true。

 If both values are true， false otherwise denoted like that， typicallyy。

 if you're writing this like as the Boolean algebra syntax。If you're doing it in Python。

 what do you usually write， you type A and D， if you're doing in Java， what do you usually write。

 you do ampersand， right？What did you say， false。Who knows why he's wrong？

What does double ampersin mean？I'm being nasty because yes， it means and but by the way。

 we'll end on this。 Well， let me finish or or we know what or is to operate a single value。

 It returns true if either of them are true， otherwise it's false。😡。



![](img/6660b9afd5d48039720254acedb1c4e5_79.png)

And we represent it as like this upside down V or like a U。 If this sounds a lot， like。

 raise your hand if you've ever dealt with like sets and set operations like unions and intersects。



![](img/6660b9afd5d48039720254acedb1c4e5_81.png)

If this sounds a lot like that， yep。Correct， it does， because it's like the same freaking idea。

 in fact， I stole these from Wikipedia and just changed the symbols。😡，From intersect in union， right。

 it's the same thing， right？

![](img/6660b9afd5d48039720254acedb1c4e5_83.png)

Cool， but。The difference between。Like in Java or C plus+ C sharpp C and a lot of other high level languages。

There is。So in Python， there is such thing as an am percent。

 but it's a bit wise and as opposed to like and and。

 And we'll actually learn a little bit about that later in the course。

 A single am percent in Java means and。Double a per sand in Java in a lot of other languages is a special and that means short circuit and。

 So let's say I have a function。 I'm not going try to draw。😊，There， that's my double am percent sand。

 I know it's not。 So this is some function。That returns a bulloleion。

And here's another function that returns。A bulloleion。Right？Now。

 some might argue this is bad programming style to begin with fair enough。

But if this function returns false。😡，Do I care what this does， no？

So double ampersand is short circuit of meaning if we ever get to the situation where I know the result of this whole expression。

Is false。 don't waste your time。 Imagine this is like an O N factorial thing。 It's crazy。 Yeah。

 you just saved yourself。 I love a lot of time。

![](img/6660b9afd5d48039720254acedb1c4e5_85.png)

That's good， but it's also entirely possible that this function has some side effects or something。

 where like， even if this。

![](img/6660b9afd5d48039720254acedb1c4e5_87.png)

Even if I know this is false， this better still run。In that case， I would say just  a percent。

 where it guarantees that both sides run， even if I know that the final result is false。

 that case probably store them in their own value and then put them in。Sure， fair enough。

 or you shouldn't have side effects in your code anyways。

 because that's just not the best thing to do。 what side effects they would do basically the same thing as。

It would really depend， but anyways， there is a difference and I use you as my example。

 so thank you for that。

![](img/6660b9afd5d48039720254acedb1c4e5_89.png)