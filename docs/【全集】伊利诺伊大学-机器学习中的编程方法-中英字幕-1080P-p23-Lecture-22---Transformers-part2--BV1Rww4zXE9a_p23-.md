# 【全集】伊利诺伊大学-机器学习中的编程方法-中英字幕-1080P-p23-Lecture-22---Transformers-part2--BV1Rww4zXE9a_p23-

![](img/60641c8cb790d0849145bcdfabb3f8e5_0.png)

![](img/60641c8cb790d0849145bcdfabb3f8e5_1.png)

![](img/60641c8cb790d0849145bcdfabb3f8e5_2.png)

All right， why don't we begin。So today is the 24th lecture。We only have two more afterists。So。Yes。

 so today's lecture， we're going to continue our discussion on transformers。Hopefully。

 we have a pretty good idea of what， what the architecture for transformers is like。And now， really。

 I just want to go over just， you know， slightly more advanced methods when you're using transformer models。

 different transformer models。Multi layerers， special tokens， that sort of thing。Okay。Alright。

 so first thing I wanted to go over。 last time we left off。 Well， first thing I want go over。

 this is just code to， to generate to load a model。 So again。

 I'm pretty much just using distill G2 because。

![](img/60641c8cb790d0849145bcdfabb3f8e5_4.png)

Slight weight and slight weight， and it runs on my CPUU pretty well。嗯。I have you progress on file。

 please update Jupiter。 Oh， no， that's fine， right。



![](img/60641c8cb790d0849145bcdfabb3f8e5_6.png)

Are you okay， Yeah， all right。Yeah， so， so yeah。 so that's just the model I I'm loading every time。

 So first thing I wanted to do is talk about language generation。

 So last time we talked a lot about inference。😊，Well。

 we talked about generating text during inference stuff so。We should talk more about it。So。



![](img/60641c8cb790d0849145bcdfabb3f8e5_8.png)

Let's say we wanted to generate text， right。 So last time we talked。



![](img/60641c8cb790d0849145bcdfabb3f8e5_10.png)

We talked about generating text。 and we said we start off with some particular prefix。

 The meaning of life is 2。 and then we count on the model to， we count on the model to fill in。

 right， So every time we put in a piece of text， What does the model do， It gives you a。



![](img/60641c8cb790d0849145bcdfabb3f8e5_12.png)

Probability distribution， a probability distribution among all the possible words in the vocabulary。

 So there are approximately for distilled G2。 There's there's about 50000 tokens。

 So for each of those 60000 tokens， it will give you some probability， right， some probability。

 and then you have to determined， based on those probabilities。 what you choose the next word to be。

 So， for instance， for this prefix， G2 would give us the three highest probabilities。

 it gives us words， it would be B live and say， And then， for instance。

 if we add B to the if we add B to the。

![](img/60641c8cb790d0849145bcdfabb3f8e5_14.png)

![](img/60641c8cb790d0849145bcdfabb3f8e5_15.png)

![](img/60641c8cb790d0849145bcdfabb3f8e5_16.png)

To the prefixed。 And we could， then the most， next。

 most probable words for the meaning of life is to be are understood A A。

 most the meaning of life is to be A。 Yeah， that is to be a person and so on。嗯。

So this is sort of a decisionary， right， It's a Mar decision。



![](img/60641c8cb790d0849145bcdfabb3f8e5_18.png)

So， the question is。What do we do is So the question is， how do we choose the next token。



![](img/60641c8cb790d0849145bcdfabb3f8e5_20.png)

So last time， last time we discussed， I gave you basically the。



![](img/60641c8cb790d0849145bcdfabb3f8e5_22.png)

Much the very， very like， sort of basic。

![](img/60641c8cb790d0849145bcdfabb3f8e5_24.png)

呃。

![](img/60641c8cb790d0849145bcdfabb3f8e5_26.png)

The basic generation scheme， which is， which is you start off。 And then at every sort of next step。

 we just choose the most probable token。 right， So in this case。

 we start off with the meaning of life is2。 And then we have three， these are the three highest。

 I mean， you have 50000 more branches coming out of here。 But I， I don't want to。

 I don't think graph is going render that。

![](img/60641c8cb790d0849145bcdfabb3f8e5_28.png)

![](img/60641c8cb790d0849145bcdfabb3f8e5_29.png)

So， we。

![](img/60641c8cb790d0849145bcdfabb3f8e5_31.png)

Choose the most probable token， which is B。 And then next， we have the meaning of life is to B。

 where we look at 50000 more entries。 But these are the three most probable。 And it looks like 4。

55 is the Lee is the most probable there。 So we choose。



![](img/60641c8cb790d0849145bcdfabb3f8e5_33.png)

![](img/60641c8cb790d0849145bcdfabb3f8e5_34.png)

So we choose that token understood。 So we have the meaning of life is to be understood。

 and then following that。We have the 50000 tokens， probabilities for each of the 50000 tokens and so on and so。

Does that make sense？So each of these numbers， the way I've generated this particular tree is each of these numbers are a cuulative。

 are a cumulative probability distribution。 So I'm taking the cumulative log probability because if I take the cumulative log probability。

 that's like taking the。That's like taking the multiplicative。Probability。ま series。

So I'm just taking the sum of the log of probability。And， and this is where we end up。

The meaning of life is。

![](img/60641c8cb790d0849145bcdfabb3f8e5_36.png)

To be understood as。Something， right， so on and so forth。 I think the。

 I think the idea was to be understood as a whole or something like that。 Very nice， very nice。

 But if we look at this graph a bit。😊，If we look at this graph a bit。

The meaning of life is to be understood as is not actually most probable。The most probable sentence。

If we look at all the possibilities， right。For instance， the meaning of life。

Is to be able to has a much lower probability。I mean。

 it has much higher probability than the meaning of life is to be understood as。Right。对。

We went down this branch。Understood as because the probability negative 4。

5 is greater than probability negative 4。80， right And because we went over that because we chose this branch。

 we actually ended up in a less efficient in a less in a less probable state than if we went down this branch。



![](img/60641c8cb790d0849145bcdfabb3f8e5_38.png)

But how could we know？Right， at every step， we're just looking at the next step， right， generating。



![](img/60641c8cb790d0849145bcdfabb3f8e5_40.png)

Looking at every possibility，3，4 or 5 steps ahead of time， iss like infeasible， isnn't it。

 Because it's an exponential increase in， in like possible tokens。

This is just three of the highest probabilities at each step。 But you would have 50000。

 But even if you took only three， you would have。9， it 3，9，27。 So looking three tokens ahead。

Would require you to look at 27 possibilities。 And that's not even to mention that why is the。

 why is looking three tokens ahead most probable。 Why not look4 or5 tokens。I mean， we don't know。

 Theres， there's a very， theres a chance that is， the meaning of life is to be is to。

 and that whatever here would go up to negative， I don't know 10。 and then。

The meaning of life is to live in a something in a thing would sort of stay around that negative six point。

 right。So。Really。We have a problem。You have a problem， which is that there's no good。

 there's no good solution for this There's no good solution here。We want to choose the most probable。

 We want to choose the most probable sentence。Did we want to choose a greedy method。

 But greedy methods， as you guys are probably well acquainted with。

 greedy methods often don't lead to optimal results。 On the other hand。

 if we want to get the optimal results， that's computationally infeasible， just straight up。So。

What video in this case。Well。

![](img/60641c8cb790d0849145bcdfabb3f8e5_42.png)

There are two main options， and I'm going。 and there's one probably more more， more common to other。

Is， which is to keep track of the top K possibilities at every every iteration。 Okay。

 so instead of having one path that you're greedily， that you're greedily adding to， whyna have 3，4。

5，10 paths。Right， now， is that ideal， Probably not。But it will give you some variety。

 And it hopefully could lead you down a path that you wouldnt have already let down。 right。

 So the way this works， for instance， let's look at。



![](img/60641c8cb790d0849145bcdfabb3f8e5_44.png)

Let's initialize our model and say we have three possible outputs that we want to consider。 Okay。

 so the first， so the first step， the meaning of life is to， when we look at the words。

 we just simply say， well， we have three possible outputs to store。

 We could store three possible strings。 So we'll store a string。 The meaning of life is to be。

 We'll sort string。 the meaning of life is to live。 and we're store string。 The meaning of is to say。

 because those are the highest probability strings in the that model outputs so far。😊。



![](img/60641c8cb790d0849145bcdfabb3f8e5_46.png)

哎。当人。We have a choice。 Then we have three possibilities， and then we generate。

Three more possibilities for each of those outputs。 right。

 We generate three more possibilities for each of those outputs。 And for instance， for B。

 we generate the possibilities。 The meaning of life is to be understood。

 The meaning of life is to be able。 The meaning of life is to be A。 And we calculate， again。

 the cumulative log probability。 or yeah， the cumulative log probability。 Okay。

 and then for this beam。For this beam， we'll do the same。

 We'll calculate the meaning of life is to live in the meaning of life is to live period。

 and then the meaning of life is to live with， right。

 and we'll calculate the cumulative mean of those the cumulative Yeah。

 the cumulative sum of those log probabilities，😊。

![](img/60641c8cb790d0849145bcdfabb3f8e5_48.png)

And then with our final beam， again， we'll look at three possibilities。

 three roads our final beams to take for the next path。

 Well say the meaning of life is to say that the meaning of life is to say comma and the meaning of life is to save is to say semicolon。

Okay， and then we'll calculate the cumulative mean for those possibilities。 Okay。

 and then once we have all of that。We， once we have three three possibilities for each of the three beams。

 we don't want to。 again， we can't store every single possibility。

 So what we'll do is just with these cumulative。With these sums that we calculated， we could say。

 okay。This the， what are the smallest sums。 Well， the smallest sums is negative。 I mean， the。

 the largest sums is negative 4。5。Negative 4。8， that makes sense。 And negative 4。94。59 The。

 the beams， the outputs from this beam didn't amount to anything。

 They amounted to lower probabilities。 So this beam will just travel。Right here。OK。

So we'll just sort of deactivate that beam and activate this beam to keep things going。



![](img/60641c8cb790d0849145bcdfabb3f8e5_50.png)

Okay。And then we'll do the same thing again。 Well， we have the meaning of life is to be understood。

 is to be understood。 Then we'll calculate each of those three probabilities。

 calculate the the cumulative log probability。 same thing here。

 The meaning of life is to be able to dot to comma and we'll calculate all those cumulative log probabilities。

 and we'll do the same thing here。 The meaning of life is to。😊，Live in and calculate those three pro。

And then once we have those 9 probability， those 9 values， then。

Then we just look to see which of those， which of those beams has the smallest has the highest probability。

 has has the highest log probability。So in this case。

 it would be the meaning of life is to be understood as that's 6。4。

 the meaning of life is to be able to。 That's negative 4。82。

 And the meaning of life is to live in a that has negative 5。9， everything else here， negative 6。39。

 negative 6。57， negative 68。69， negative 6。73。 All of these are higher than those than those possible。

So now， again， we'll just extend our beams those ways。Okay， so this is what's called beam search。



![](img/60641c8cb790d0849145bcdfabb3f8e5_52.png)

It's called beam search because it's effectively。 The idea is that you have a beam。 And。

 if you have end beams， then you sort of just keep extending end beams to， to。

 to to collect outputs of the lowest probability。 And if a particular beam。



![](img/60641c8cb790d0849145bcdfabb3f8e5_54.png)

Does not。 if all the outputs of a particular beam do not have the lowest probability。

 then those outputs， then that beams transfers over to a beam。That does have lower problems。Okay， so。

So that's how beam search use。 So， so this is actually pretty much everyone that uses machine learning model。

 I mean， everyone that does largely language modeling and text generation pretty much you have to use beam search。

 Its， its like it's pretty much a requirement。 I will just as an aside。

 I didn't put this into slides。 But there is one other way called top K results。

 which is basically you come out and you just calculate So for instance。

 if if we you are calculating top3， you calculate the top three tokens and then choose a path at random that gives you that gives you sort of a a more variable output。

😊，Typically， that's not desirable variability because you can't reproduce it， but。It is there。



![](img/60641c8cb790d0849145bcdfabb3f8e5_56.png)

But yeah， beam searches are very commonly used。 So if we have some code。



![](img/60641c8cb790d0849145bcdfabb3f8e5_58.png)

If we look at our code， no， and no output， Okay， that it didn't generate。How could you possibly know？

No man。 Oh， never right this Oh。 So this so the following two code segments are just to generate these trees。

Just to generate these trees， this is all in Python。 So if you want to play around with that。

 if you want to play around with how the beam are be stars。

 just to use use this beam search tree function， just set the start text to whatever you want。

 and then it'll render some particular trees for you。 that's using the graphs library。



![](img/60641c8cb790d0849145bcdfabb3f8e5_60.png)

But I was looking for。This。Function， which I wrote just in order to be able to visualize what Bhe research is doing。



![](img/60641c8cb790d0849145bcdfabb3f8e5_62.png)

There we go。 Oh， no。So let me get out of this。 This view is terrible。Area。So all this function does。

Is literally， it's manually calculating out the beam search。 So for the number of steps in the。

Max light。Of the beams。

![](img/60641c8cb790d0849145bcdfabb3f8e5_64.png)

You simply calculate the next token logics， and then you calculate all the possible probabilities。

 then you append the highest probabilities to each of the beams。 and then you compress the beams。

 So so you start out with three beams。 you take three probabilities for each of those three beams。

 So you end up with nine possible upon9 possibilities。 then again。

 you don't want to keep extending these as exponentialial curve。

 So after you look at those nine possibilities。 you compress those nine possibilities back into three possibilities。

3 beam。 Okay， so that's all this function is doing。

 And it just has like a little verbose thing that allows us to visualize it。 So， for instance， here。

 we could see for the meaning of life is2 for a prefix。 the meaning of life is2。

 It adds in B or live or say for these and it gives us these probabilities。😊。



![](img/60641c8cb790d0849145bcdfabb3f8e5_66.png)

That。The second step， the meaning of life is to be understood。 The meaning of life is to live in。

They live in something。 The meaning of life is to be able。 So this beam。

 the meaning of life is to be got extended to understand and able to。 And we abandon this beam。

 the meaning of life is to say。Right。Mainly because the cumulative probability。

 the log probability after this， after this token was added was all higher than the cumulative log probability after。

To be able was added it。And then you sort of just go down the line。You go down the line。

 De meaning of life is to be able to。 De meaning of life is to live in A is to be understood as you go down the line。

 De meaning life is to be able to be。 De meaning of life is to be able to live。

 De meaning life is to be understood as a。 De meaningan of life is to be able to live in de meaning of life is to be able to live。

😊。

![](img/60641c8cb790d0849145bcdfabb3f8e5_68.png)

![](img/60641c8cb790d0849145bcdfabb3f8e5_69.png)

![](img/60641c8cb790d0849145bcdfabb3f8e5_70.png)

给我。Be able。 the meaning of life is to be able be to be able to be to。

 meaning life is to be able to be to live in a meaning of life is to be able to live in harmony。

 meaningan life is to be able to be able to live in harmony with the meaning of life is to be able to be able to be able to be the meaning life is to be able to be to be able to live and so on and so forth。

 So you see what's happening。 its sort of starting to repeat。 And then as it starts to repeat。

 there's one particular repetition that has a lower cumul probability than the other sort of repetitions。

 And then that repetition， that cycle sucks into other beings。 Okay， so now perfect。

 It doesn't solve any other， it doesn't solve you know。

 core issues such as repetition with these models。😊。



![](img/60641c8cb790d0849145bcdfabb3f8e5_72.png)

![](img/60641c8cb790d0849145bcdfabb3f8e5_73.png)

I'm using a very simple model here。 but， you know。

![](img/60641c8cb790d0849145bcdfabb3f8e5_75.png)

It does work for a while。 It does work in for a while。 So you could。

 there are ways to fight against this。 You could try could。

 There are ways to fight against repetition。 The biggest is just use a different model that has the end token。

 I I think that's an optimal way。 There are options in the actual， actually， let me， let me。

ll come back to that。 I thought。 So this is how beam search works。😊。



![](img/60641c8cb790d0849145bcdfabb3f8e5_77.png)

![](img/60641c8cb790d0849145bcdfabb3f8e5_78.png)

![](img/60641c8cb790d0849145bcdfabb3f8e5_79.png)

![](img/60641c8cb790d0849145bcdfabb3f8e5_80.png)

![](img/60641c8cb790d0849145bcdfabb3f8e5_81.png)

So the final beams is to be the meaning life to be able to be able to be able to be able to be able to be able to be able。

 So on this notice， this is a different be。 This is a different result than with greedy search。

 right。😊，The greedy research。Was the greatest we talked about last time。 the。

 the optimal sort of in the text generation was the meaning of life is to be understood as a whole。

 to be understood as a whole， to be understood as a whole， to be understood as a whole， right。

 So you have a very different， you have a very different text here。 So you have a different cycle。

 Basically， So both cycles are have some log probability。

 And the truth is this cycle has a lower log probability than the other one。😊。



![](img/60641c8cb790d0849145bcdfabb3f8e5_83.png)

Yeah， so。I know you guys enjoy hearing me say the meaning of life is to be able to， but。



![](img/60641c8cb790d0849145bcdfabb3f8e5_85.png)

In case you。Don't want to go through every single possible。Every single possible。

A possibilitys in case you don't want to go through every single possibility you just want to sort of get to the point and don't want to have to write beam search by hand every time there's transformer's library。

 the transformer's library。 This is separate than like the normal Pych Torch library。

 there's libraries for everything in Python right So the Transers's library has a has a model generate function that sort of takes care of these things for you and you could actually set the number you could actually enable beam search by setting the number of beams2。

3 or two a value larger than one。And then you should be fine。

What happens when you set the number being C1。Yeah， please。Yep， that's just a greedy search。 Y。

 beam search is， is still a greedy search。 V search is still greedy search。 It's just sort of。😊。

Hedges its bets of it， you know， so， so it's like， it's like a guy at the racetrack。

 you could have someone that's greedy and bet it all on one horse。

 or you could have someone that's so greedy。 But， you know， he's like， well。

 I'm just gonna bet on a couple different horses。 So there's more of a probability that I get what I want。

😊，Same thing。 Allright， good。嗯。Yeah。So。Yeah， I mean， I set the max length to be fairly small。

 So you get two， three different beams。 You set the max length to be larger。 Again， PC see。

 we converge on one， we converge on sort of one text cycle。嗯。Okay。嗯。Theres all that makes sense。

 Any questions before we move on。 Allright， cool。 So feel free to play around with these functions。

 There are so also the model that generate function has a has a lot of lot of options and it has a couple options with regard to like stopping repetition。

 there's like a max repetition and and something else I forgot I've never had left with that。

 I honestly have tried so many times to use these like these repetition these repetition suppressants in these functions。

 with smaller models。 and they have never worth for me。 if anyone actually gets them working。

 sees an example of them working， I'd love to see it。

 But for me personally I get the same result every single time。 So feel free to play around with it。

 you know， I'm I don't know everything about them。 But yeah。

 just that's why I didn't include it here。 for me， personally， it just never worth。😊，嗯。

Caesars just get a larger model in a end token。 okay， so。



![](img/60641c8cb790d0849145bcdfabb3f8e5_87.png)

There we go。 So， let's。Let's go on to new subjects。Why is this f。Let's go on to new subjects。

 which is。

![](img/60641c8cb790d0849145bcdfabb3f8e5_89.png)

Okay， I'm not going to play around with it so much。 It appears much better on。

So let's go on to training。 So with training。嗯。I didn't get to this， but training could be done。

 Well， I got to this。 I think two lectures ago。 And so training is pretty simple。

 So we're gonna talk about fairly some， some different forms of training。

 But I want to jump in quickly and talk about basically standard training。

 because then a lot of other subjects on。 And then we'll come back to different forms of training。

 towards the end of the lecture。 And so training。

![](img/60641c8cb790d0849145bcdfabb3f8e5_91.png)

Literally， you could do the same type of training that we've done before with transformer models。

 So basically， we have a transformer model。 We could have a， this is an encoder decor model。 So。

 for instance， let's say the encoder the task itself is。



![](img/60641c8cb790d0849145bcdfabb3f8e5_93.png)

![](img/60641c8cb790d0849145bcdfabb3f8e5_94.png)

![](img/60641c8cb790d0849145bcdfabb3f8e5_95.png)

Mary had three apples， but a one。 How many does she have now。

 I had this incorrect on the previous lecture。 I corrected it now， but。

We could start off the output by sort of a prompts。 I mean， really the。

 the output we start off with by just saying start a sentence， right。

 whenever you want sort of an answer from these encoder decoder models。

 you just sort of at the output。 you put in the question in the encoder and then out the output。

 you just sort of say start a sentence and it should generate Mary has something。

 It should generate some English sentence。 but。Yeah， but may But still still has an error。 Oh well。😊。

So， so when we have this start a sentence， we give it a prefix， and then we put it through a decoder。

 So remember what the decoder does。 it has a mask multi head attention。 Remember。

 half them head attention is masked for the decoder because we don't want the decoder to sort of be training on。

Sentences， we don't want the beginning， the beginning tokens of a sentence to be trained on the ending tokens of the sentence。

 right， So that's the issue here with the decoder。 We want it to be unidirectional。

 We wanted it to have a one way flow in time， because when we have actual inference。

Its doesn't have the knowledge of future sentences to go off of right。

 So for training on future future tokens。 and then we're modifying the weights on future tokens and a nearing inference。

 We don't have future tokens， it's gonna just lead to bad results。 right， So we give it。Mary has a。

 then。Ebedding， position encoding。 Then it goes through a mass multi head attention。

 a mass multi head attention， just the different this is just half the attention network that of this。

 And then addition norm。 And then we go through the cross attention。

 which takes in the output of the encoder， which gives you information of what， you know。

 the question is it gives you。 and then it takes in the output of the mass multi head attention。

 to basically。Bring take to basically tell the model， given the given the question。

 you need to pay attention to this part of the this part of the sentence。

 And then it adds that information to whatever it has before。

 It does a bunch of it does a bunch of weights and stuff。 And then eventually。

 you lead to a probability distribution curve。 Again。

 you're just generating a piece of text one text at a time。 And you get the next the next item。

 which is hopefully to could be one， Who knows the LMs aren't arent genius they aren't stupid either。

 So it'll get some it'll get some number。You'll get some number。 You'll get some word。 It could go1。

 It could go 2。 It could go banana， but every single every single word in the vocab list has a specific probability。

And then it is up to you to figure out how to choose that probability。 right。

 So in the case of actual training。We just， we just do greedy decoding。

 There's no point in doing be in search or anything。 So we just do in training。

 we just do greedy decoding。

![](img/60641c8cb790d0849145bcdfabb3f8e5_97.png)

So we just take the the word with the highest probability and then append it here and then hopefully move on until keep generating text until we get to end of sentence。



![](img/60641c8cb790d0849145bcdfabb3f8e5_99.png)

So。How do we train this， How do we train this？ Well， we know what the output is supposed to be。 Okay。

 so， for instance， with the question answering tasks。

 there are data sets that have the question and have the exact output of that question that have literally Mary has。



![](img/60641c8cb790d0849145bcdfabb3f8e5_101.png)

2 apples。Okay， so then you train it basically by every token。

 you you compare the token to whatever the sentence of the output。

 to whatever the sentence of the output in the data set is and then do。Cross times for free loss。

 right？That simple as that。Now， is that perfect， Of course not。 That is by far not perfect。

 mainly because。I mean， it's very possible the model wants to say that has the right answer。

 For instance， in this case， the model might want to say， well， thinking of this for a while。

 I want to consider that the possibility and blah， blah， blah。

 might put in a bunch pream but still come out to still come out and say， given all this information。

 I believe I believe this woman has only has only two apples left。 That's still correct sentence。

 right， But it would still be marked as wrong。 And we still forced we would still train the model to。



![](img/60641c8cb790d0849145bcdfabb3f8e5_103.png)

Output， the sense， whatever the data set says。You know。

 this is one of the hard things that you have to realize with how when people see these large language models。

 they think like the， that， the way they're trading like。

There's some way that we're actually giving it。 we're evaluating correctness and the way that I evaluate correctness on your exams that actually read your exams。

 And， you know， if it's an equivalent phrase， then I mark it as correct。 And if it's not equivalent。

 Then only then do I mark it wrong。 That's not， that's not what we're doing here。 this is a machine。

 It we have a data set。 We can't go through every single answer and say， well。

 this is correct or this is mostly correct or whatever。 We just want the machine。

 We just have an input from the data。 and we want it to produce that output exactly。😊，Yes。So。

We're like very happy everybody。话。Yeah， I think I largely。マological。Yeah。Yeah。

 able you like no precise answer。 They're like extra stuff in there。They're like doing that。Or is it。

for。So you mean like， you mean like it like just in general or like with with like open AI specifically。

 which has P or like when modern。嘉面。ま。Be off the way。Yeah， so， so yes and no。 So， so they。

 so the model， I mean， these models are huge， right， Theyre， they're absolutely gigantic， so。I mean。

 as 73 times 73 times 28， I mean， it probably hasn't come up a lot in our lives。

 But given the size of the data sets that that open AI and Microsoft open AI and Apple and Google are dealing with。

 it's probably somewhere in there。 And there is actually a good body of research that shows that。😊。

The the larger， like like these these L Ns are actually pretty terrible at generalizing addition of multiplication。

 If you make the numbers big enough， eventually， they're accurately falls off a cliff。

 and it's likely because they don't see like no one really uses the numbers that are that big。

 So it's like it's very likely that they are just memorizing。 They're very intelligent parentss。

 The other thing to be aware of is that the very common at least with like open AI， I mean， listen。

 I have no proof。 So so I don't have I don't have I don't have a proof of this。

 But with open and the commercial ones that you see that gets super accurate results。

 there is there is a a large body of literature on adding tools to language models to just help them be more accurate。

 So basically giving them Python。 So open so there is， so I believe。



![](img/60641c8cb790d0849145bcdfabb3f8e5_105.png)

I don't know what happened。 So I'm fairly certain， like given the research。

 And given basically how far more advanced open AI is than basically things you see on in hugging face。

 one of the things I think they're doing is basically when you ask when you ask the model a question like this or just a mathematical question。

 It's very likely converting it to code。 And then evaluating the code and then spitting something out。

 So that's so that's referred to as tool enhanced language models。 And it's very。

 there's a large body of research on it And the past like three or four years。 So。

 so that's what they're doing。 for simple things like this。 I mean。

 I don't know what open AI does for simple things。 I mean usually if you train enough。

 the language model will get this。 This will come up。😊。



![](img/60641c8cb790d0849145bcdfabb3f8e5_107.png)

For the advanced math and stuff， he's on with you。 The advanced math and stuff is it's incredible the stuff it's able to come up with。

 And really， it's。😊，Really， it's both a function of it has tools at its disposal。

 And what those tools exactly are is it like released publicly。 if you train on。You know。

 the models on hugging face， you know， Facebook releasesllma every。

 like a new version ofllma every year or two。 If you train on those， if you train on those， if you。

 if you evaluate those models， you will see that there is a star。chat GPT。

 what you get in GT and what you get when you use Laama or mistal or。I don't know。

 T 5 or any of these models that are on honeyging face。

 And I think the biggest reason for that is chat GT basically includes all the tool uses and stuff with their models。

 These models on hugging face are literally just transformer models。

 It's just a bunch of weights that people download and get stuff out of。 And they're far。

 far less impressive。 So that's that's a big， So that's a big difference。 Yeah， so I would。😊，Yeah。

 so， so this。Is very impressive what like you could do with an insane amount of data and like this structure is very impressive。

 But also even right now， I think your T Nira1 to to one to nips in December and there was plenty of papers on just just large language models just be terrible at math。

 like even like even chat GBT being awful， awful at math。

 and so so really it's a good it's a good trick I know there's like a lot there's a lot of arguments there's a lot of I mean I'll get back to the lecture。

 but I know there's a lot there's like a lot of talk about will AI replace will AI replace like software engineers and stuff。

 and at least from my standpoint， I mean， when I try to make AI make a figure that requires precision and stuff。

 it it just fails。 It's not really good when I use it it's much easier if I just make the figure myself。

So， I think。All your jobs are safer now。I think， I think this happened。

 Does anyone remember when Google Translate came out。It was late。 It was lateaughts。

 and it basically was basically used like machine learning models and all that。

 And when Google Translate came out， I mean， people were stunned。 I remember this。 I was like in。

 in college or maybe late high school。 I remember people were going nuts being like。

 this is gonna replace all the translators in the world。

 That job is completely useless now because we have Google Trans。 And Google Trans works so well。

 We don't need translators anymore。 So fast forward， got it。 It's almost 20 years now。😊。

There are still plenty of translators。 all businesses like youth translators。

 And it's the big reason is， because while。Google translate works well， like 95% of the time。

 turns out that extra 5% is pretty important， right， It's the same reason why， you know， lot of。

 like lot of the robots or stuff that you， that people are developing。 if。

 even if self drivingriving cars work well，95% of the time。

 that extra 5% is the reason we need humans， not that 95%， so。



![](img/60641c8cb790d0849145bcdfabb3f8e5_109.png)

![](img/60641c8cb790d0849145bcdfabb3f8e5_110.png)

So yeah， so that's a long winded way of saying。Yeah， so the， the， the。

 the models are capable of logic。 But as far as I know。

 there doesn't seem to be any real evidence that it's actually doing anything logical， you know。

And so at least with arithmetic， it's very like you just if you keep increasing that if you want to test out。

 keep increasing numbers and eventually it'll just fall off the accuracy will fall off。 And oh。

 so one thing I want to， I want to go on to before I leave this is that when you read research papers。

 So， for instance， what question answering past right， there is a number that's correct here。

 like two， they're gonna give an accuracy number， how often did this model。

 get this get this question right And then then so how does it evaluate it， well。

 no one's actually reading the output of the model and saying， okay。

 this is the correct answer what they're doing is basically doing a search for two。

 they see if they do if they do a re X C2 come out of the model， then they mark as correct。

 And if they don't see to come out of model， then they don't mark as correct now。Is that。

 is that 100% on the up and up， I don't think so。 like， right， that's， I mean。

 the model could have been like， well， given it like it could have just gone on a tangent on like。

 oh， given the two people in this problem。 John and Jake and something。 And in that case。

 too has nothing to do with the answer is just sort of saying some nonsense， right。

 But it would still get marked thats correct。So。So one of the things that you know when you're reading these research papers and you're reading these accuracy numbers。

 like， just know that the accuracy numbers are rough。You know， in the spirit， I mean， you， I mean。

 no one could really go in and read every single output。

 So you need to have just sort of a shorthand。 But most people don't think about what the sort of short accuracy estimate is。

 And if they knew， they would sort of be a little horrified。

 So so at least with the question answering， all these questions。 So if you look at GSM A K。

 grade school math，8000。You have questions。 You have sort of the answers that you train on。

 And then you have sort of a actual number that you need to search for in order to learn accuracy。

 in order to gauge if the model got something correct or not。嗯。Okay， all that makes sense。Okay。

 so as far as training goes， I just wanted to emphasize。

 we train this model same exact way as we train any other model。

 We just get a bunch of probabilities at the output of the softm function。

 And then we know what the actual token is supposed to be。

 We know the actual token is supposed to be2。 even though it says one。

 We know the actual token is supposed to be2。 So we just have basically a vector therefore we have a vector where each spot represents a vab word。

 and then it's all 0，0，0，0，1。 And then we compare that against the output of the transformer。

 the softm， which will have probably not 0，01s， probably have some very small numbers and probably hopefully have a large number at the word 2。

 and then we compare that and then we compare that and then do binary cross entroies。

 and then the pi force will take care of take care of like implementing the gradient and shifting the weights in correspondence with the gradient。

 Does that make sense。😊。

![](img/60641c8cb790d0849145bcdfabb3f8e5_112.png)

![](img/60641c8cb790d0849145bcdfabb3f8e5_113.png)

![](img/60641c8cb790d0849145bcdfabb3f8e5_114.png)

So I know we're getting a little bit more abstract more and more as we go on more and more。

 But literally， I want to emphasize this。 I can't emphasize this on。 It's not impressive。

 We've done this。 It's just doing things at a bigger scale and more automatically， okay。😊，All right。

So。Okay， so one other minor thing I wanted to touch upon。

 I I talked about this a little bit last lecture， but I wanted to touch upon again。

 is that the many models use special， special tokens。 So， for instance， in the mini L M model。

 I think this is a Microsoft model。 Yeah， I'm pretty sure this is a Microsoft model。

 I'm not sure why it's not hosted by Microsoft anymore， but it is a Microsoft model。😊。

When you tokenize the student student graduated with honors。

You get a bunch of special tokens in a studious。That's a special。

The studious student graduated with honors and then period in that separation。Oh， yeah， okay。

 So basically， this model， this models tokenizer inserts a whole bunch of tokens into。

 into the sentence。 Okay， so the big thing it inserts is the C L S token and the separation token。

 What are the C S token。 The C S token is short for classification token。

 It's inserted like most models inserted at the start of every input and it's used to it's used as a sentence representation token。

😊，So。The C， S token is if you want to do something like sentiment analysis。

 if you have something where you want to classify a sentence as a binary variable， right。

 you attach that binary variable to a linear net。 And then I mean。

 you have to attach something to like a network and then get something out， right。

 So instead of attaching all the tokens to a linear network and doing a whole bunch of other nonsense。

 what we what people typically do is attach the C S network to that V network and then softm it to a one or0。

 Okay， so what does the C S token do。 In this case。

 the model learns that the C S token is supposed to absorb all the information of the rest of the sentence segment。

😊，So that's why so it's so when you use one particular token for sentence classification。

 it's important to have。That one token have an extra token that sort of absorbs the information about the rest of the attacks。

So that's the idea behind the C S token。 We'll see an example of that in a minute。 The separate。

 the Se token is a separator。 the separator token is just it inserted between two sentences or between any。

two segments， I guess I've seen it inserted in between。

 for certain tokenizers insert it in between like equation and text， stuff like that。Again。

 it's just one of those things that， you know。You're giving the model more information， ideally。

 And hopefully， the model is better able to process the information。 If you give it more information。

 it better process the sentence if you give it more information， so。Does it so does it work， I mean。

I don't know。 The people that designed the model thought it did。 So that's why they put it in there。

 But that's basically what it's doing。 As far as C L S goes。

 we're going to talk about Bert A littlema Moore in just a moment。 But again。

 I just want to emphasize that。Bert is just a transformer model。

 You could think of this as an encoder。 So we pass in a particular sentence。

Starting with the C S token into this。 And then at the output， remember。

 when we go in the encoder with the encoder， the output has the same dimensions as the input， right。

 So the output has the same dimensions as the input in every one of these spots corresponds to the probability of what the next token of what the probability distribution of what the next token should be。

 assume what the next token should be after this token， right， So this little thing right here。

This output right here correspond， this vector output right here corresponds to the probability distribution of what what should come after help。

 Okay， so if we just， if we didn't have any special tokens。

 if we didn't have any special tokens and just put this out， then the question is。

 if we want to classify a sentence as positive or negative。

What token should we actually attach it to or should we attach it to what token or should we attach it to all of it。

 It's not really useful。 It's not really useful。 I mean， there is a。

 there is trainer thought that you could attach it to all the words。

 You could attach to all you could you could do a very large classifier。

 attach it to all the wars and do that。 But you're not really using the transformer。The transformer。

 the transformer attention， if you do that， because you're basically just reducing all of this to a a linear layer classifier。

 So in order to use all this special attention stuff into the transformer。

 basically you just send in an extra token。 And then when you want information。

 when you want to use information about the text to do something。 for instance， spam or not spam。

 you could simply say to your model， say to your say to your code that the model this token attaches to a classifier network and puts out a0 or1。

 And then you do binary across entropy on the output of this classifier。

 then this this creating a back propagates into the into the into the transformer encoder and the transformer learns that okay。

 this token is the important one。 So I got to make sure this token。😊。

This token represents what's in the sentence so far。What's in rest of this sentence， okay。Yes。Yeah。

需要。给那。O， you go。Would it not be better to be like？Oh， that's such a good thought。

That' such a good thought。 Does't matter。I'll ask you that。 It doesn't matter。

Because I guess I'm still thinking about this from a。Yeah。Of the input was be。Yeah。え明ので。

Pos authority。So there is a positional encoding， But each of the positional encoding is So the positional encoding is added to the token。

So because the positional encoding is attitude to token， we could flip these tokens around。

 But as long as we keep that positional encoding the same for each token。

 then the model will still see everything the same。You know， so it'll still see。

 So if the positional encoding here。2 is help3 is Prince 3 is May Mayukku。

 Then we could flip these around the actual sort of we could flip the actual connections around。

 but still two will be attached to help， even if help is over here。

 So the model will just learn So the model isn't looking necessarily for what is attached in this space。

 It's just looking at what's the token， what's the positional value。😊，So from that standpoint。

 that's one of the nice things about the transformers。 And that's one of the advantages over to R N。

 It's sort of position agnostic。😊，Okay， and that's what you want。

 because depending on how big your sentence is or how small your sentence is。

 you don't want it to sort of， you don't want， you don't want it to give more weight towards the beginning than towards the end。

 because if you have an especially long piece of text， then the long pieces of text will suffer。

 because then only their beginnings will be considered。Right， so you want。

 so you want the transformer to be agnostic of its own weights。

 you want just to be able to do calculations on whatever is input into it。

 But you still want to be able to flip the wires。 As long as the data is is the same。

 You want it to do the same thing。 Does that make sense， it doesn't。They were。Yeah。

 it doesn't matter， yeah。Yeah， it doesn't matter。Yeah， so， so I mean， if you wanted to。

 if you wanted， I mean， the C， L S putting it at 0 is really good because also the sentence is variable length。

 right， So sentence is variable length。 So if you put it at the end of the sentence。

 then you would never really know where the C L S token where the C， L S token is。

 So then it makes training the model and all of that little constructing the whole this whole system。

 It makes that little more。😊，Not impossible， but just not straightforward。Does that make sense。Okay。

 so， so yeah。 So that's the C， S token。Let's see。Training flexibility。

 what was it pooling here's the reason。

![](img/60641c8cb790d0849145bcdfabb3f8e5_116.png)

Oh yeah， so， so basically， I wanted to， I mean， you already asked that。 you already asked that。

 then so， yeah， so the reason we included is training flexibility， attention mechanism， pooling。

 multi segmentegment inputs pretrain， fine tuning。 It's basically just a token that's there tos it's a token that's there to basically captured the input the information about the entirety of the segment。

 And then you be used for whatever task。 you know， And so there's there's all sorts of tasks that。

 yeah， Sen classification。 spam， not spam。

![](img/60641c8cb790d0849145bcdfabb3f8e5_118.png)

You know， even things like question answering and stuff， that it might be useful for that， too。嗯。

Okay， yeah。 so it has its own so it's， it's a token。 like。

 it's literally a token like any other word， has its own em bedding。 It has its own embedding。

 has its own hidden state， interacts dynamically with it interacts with a attention。 and basically。

 it becomes a summary vector。As long as the model learns to make it one。

So the training is a trick there。All that makes sense。Okay， so。So as far as special tokens。

 there's lots of them。 We're gonna to talk a bit more about Bert， but Bert has C LS S S has pad mask。

 unknown。 Roberta has other tokens。 It uses it angle brackets。

GP2 has no explicit set of special tokens。 That was one of the things that open AI was a little late to the game on。

 no special tokens。 So that's one of the reasons why why it's so susceptible to repetition。

 because it has no end of sentence token That's a problem Yeah。

 T5 is another model has its own special tokens。 Yeah。

 so so one of the frustrating things about life is that the more you get towards towards the bleeding edge。

 the closer you get to is the bleeding edge， the less things are well definedfin and then you just sort of have to roll with it。

 people make decisions and then eventually someone will win eventually one of these systems will win people more people will adapt and not adapt it。

 but weve gotta wait a couple decades for that。 you know So until then。

 whenever youre using these different models， you have to go into the tokenizer and learn what are the special tokens of these models and what do you have to which tokens should you use for your particular task。

😊，嗯。Yeah， so。C， S beginning of sentence and the sentence。Et cea， yeah。So you look it up。 Okay， other。

 some other minor things。 We're， we're just gonna run it through some like minor things about transformers layers。

 transformformer layers。 Remember recurrent neural networks。

 Remember what what layer we had inrecurrent neural networks。 We had， we had layers。

 So how did layers look at R N。 It was simply。😊，He had one R N， and then it fed it。

 it gave out an output。 and then that output went to another R N， right。

How does how do you think layers in a transformer order。Yep， just， you know。

 one output to it to the other。 So， I mean， of course。

 there is an encoder and decoder in transformers。 So typically the way layers and transformers work the encoder feeds into another encoder feeds into another encoder feeds into another encode feeds into another encoder encoder。

 decoders are the same way。 The only slice subtlety here is that you have cross attention。

 If you have an encoder decoder model， you have cross attention So what should you do。

 the typical thing to do is simply to feed the output of the last encoder into the cross attentions of all the decoders basically give all the decoders the same cross attention the from the last output of the encoder。

😊，This seems to be what people use。 I know。 I know some of you are thinking。

 why can't we put the output of the first encoder into the cross attention of the first decoder。

 like make it more ladder symmetric。 There are， there， there is a paper on this。

 I forgot to include it in the slide。 So if someone wants to remind me of Piazza。 there is。

 there is a paper that does this， but it doesn't seem to have caught on。

 And it's and it's computationally more， more expensive。 So I think people just。This works。

 This is one of those things that works。 So this is just typically what people do。 So when you see。

 when you see。When you see so in your so when you load a model and when you load a model。

 you are going and you load the outputs or logics， youre going you're going to typically have to select between layers。

 Just know that this is how everything is structured。Nothing special。

 It's just something that's not clearly explained on Internet。 So I wanted to put it here。嗯。

Bdirectality， we have R ends are bidirectional， right， Basically， we had。



![](img/60641c8cb790d0849145bcdfabb3f8e5_120.png)

We had， we had a R N we put， we trained R N Ns by having a forward R N。

Putting tokens in in a forward fashion。 We had a backward R N N。

 putting tokens in in a backward fashion。 And then we put those combined outputs of those two to get a new output。

 right， That was a bi directionional， That was a bidirectional R N。嗯。So。What does。

 what does a bidirectional， What does a bidirectional transformer look like。

What do you guys think a bi directionional transformer looks like？I mean。

 this has already been spoiled。No I'll see who's paying attention。

What does a directional transformer look like？Yeah。Yeah。Oh， perfect。Oh， perfect。 Okay， good， so。



![](img/60641c8cb790d0849145bcdfabb3f8e5_122.png)

Oh， perfect。 you caught it。 Okay， so。Why is this formatting not working？How is this not there。So。



![](img/60641c8cb790d0849145bcdfabb3f8e5_124.png)

So in the transformer model。This， the encoder is bidirectional， right。

 Transformer models take all the tokens at once。 It's not like R and N has to wait on each token。

 right， one step at a time。 Transformers take all all the tokens in at once。 And then the attention。

 at least in the encoder， the the encoder is bidirectional because attention is calculated because you have a attention head。

 and attention is calculated for all tokens everywhere。 right It's all crisscross。😊，Right。

 so an encoder is bidirectional， but the decoder is not bidirectional。

The decoder is not bidirectal because。You have that mass multiha attention because we're specifically telling we're telling the。

 we're telling the transformer that we do not want you to be bidirectional。

 We want you to generate something1， one token at a time。Okay， so you have this mix。

 So depending on what your what your language model looks like。

It might be bidirectional or it might not be bidirectional。 And so good。

 now is a good time to tell you guys that。

![](img/60641c8cb790d0849145bcdfabb3f8e5_126.png)

You don't necessarily have to use an encoder decoder representation for your language models。

 In fact， most language models are not the combination of these two things。

Most there are language models that are one or the other。

 So B itself Bt stands for bidirectional encoder representations from transformers。

 Bt is probably the O G L large language models that exists。 Okay。

 it is one of the first transformer， large language models that was released， so。

What is Burt is literally an encoder only architecture。



![](img/60641c8cb790d0849145bcdfabb3f8e5_128.png)

It is a layered encoder only architecture， and the input is。

 it takes an entire sequence of tokens at once， and it has a self attention。 And then the output is。

 it produces embeddings for all input tokens simultaneously。😊，Okay， and so as we discussed。

 it has that C， L S token。 So if we want to do some sentiment classification， we do that。 But that。

 but it is a encoder only network， so。

![](img/60641c8cb790d0849145bcdfabb3f8e5_130.png)

What is， so here's a rub。Because Bt is an encoder only network。It does not generate text， right。

But it is still a large English models。 It could still do other NLP tests。

 It could do sentiment classification。 It could do。

It might be able to do some form of question and answering if you， if you constrain the question。

 if you constrain the answer in a certain way。Here。

 here is where we're getting sort of a bifurating of the language models。

 We are getting language models that do some specialized tasks that are basically built to process text and give out。

Yes， no。Et cetera， give out some classification outputs。

 And then you have language models that take in text and are were meant to generate vortex。

So Bert is a former。 Bert is simply a language model that takes a sentence and needs to process it。

Just understand it。 And it gives out some classification for it。 spam， not spam。 Yes， no。Like 1，2，3。

4，5，6，7，8，9，10。 That sort of thing。 Okay， so。So。So in that case。

 Bt is an example of a encoder only architecture。 and because it is encoder only because it uses a standard encoder from Veswae。

 then it is bidirectal。Does that make sense。So。Birds， so what else I。 So as far as training bird。

Now it was a good Italian to come back to training because because we need to be able to train this。

 right， So I showed you last time training a model， you could do it。

 You could do it like with question and answering and all of that。 you could。

 you could train it directly， right， You get an input。

 And then you want a certain certain sequence of tokens inside output。

 And you just do sort of a cross entropy training directly。 That's great。 but。😊，Most of these models。

 the thing is。We don't want to have to have a different model for every single task， right。

 We don't want to have to train a new transformer model for every single task that exists。

 We want what's known as a pretrain model。 We want a model that basically could understand English outputs something。

And then in order to do a specific task， we could just slap。

 we could just slap a fee forward neural network and some softback on it and then get some particular output。

 right That's what we want。 We want basically the whole understanding English part out of our hands because the understanding English part is a huge amount of data and time is a huge amount of data。

 The only people that could do that our Google， our Apple and stuff。

 And it takes it takes a shocking amount of electricity and servers to do that。

 So we want to be able to train the model to understand English to understand yeah， well， I mean。

 to understand language in an unsupervised manner because we don't have labeled data sets。😊。

And so the question is， how do we train。A model on language unsupervised。 Okay。

 so the two big methods I'm gonna show you in this lecture is one is called mass language modeling。

In mass language modeling， you just take an input sequence。You know， you just scrape Wikipedia。

 get a bunch of sentences， and then you input that sentence into the into the model， but。

Instead of input putting all the tokens into the model。

 some of the tokens you replace with a mask token。Some of the so for some of the models， the， the。

 the embedding is for mask that gets inputted and for the other sentences， that is fine。

 And then what you do is basically you attach a feed to the offm at the end of the at the add transformer。

 and then you force the model。2。Output what the original words should have been。Okay。

 so the model learns that when it sees a mass token。

 it's supposed to output the embedding for that corresponds to a particular word word。Okay。

 so I know it seems weird。 I know it seems weird because like， why should this work。

But the reason it works is because you're asking the model。

 basically you to look at the spaces in its input and look at the surrounding text。

 And then based off the surrounding text， you wanted to estimate what the actual。

 you wanted to guess what the actual word missing there was。 So， for instance。Like for us。

 particularly， like as a human being， if we see at that blank there and we say the quick brown。

 something jumps over to lazy dog。We would。Yes， probably an animal， right。

 That's because we understand language， right。Model has to do the same thing。 right。

 That's why ourre is being trained。 And so it turns out if we're doing that。

 if we keep doing that mass language model over enough text， it sort of starts to understand English。

Makes sense。Makes sense。 Seems simple， but it is， It is strangely effective。 This， by the way。

 is not our original thought。 It's a thought that was introduced with word embeddings。

 with word tove。Right， but they extended it to work with transformers， which is pretty spectacular。

 So that was one of the innovations of Bert。This is just a training。

 this is just some code to train with。 I just wanted to say that mass language modeling you could do it automatically。

 and so there is a trainer object that allows you to do that automatically other the other method to train language in your transformer model。



![](img/60641c8cb790d0849145bcdfabb3f8e5_132.png)

Is next sentence prediction。 This is probably what I would have gone with first。But apparently。

 mass language modeling works better。 And census prediction is similar to。Yourre2。

2 is vast language is next sentence prediction。 It basically works by taking two sentences。

Iputting two sentences into a model。 And then。Inputting。

By having a pair of sentences that are similar。 So， for instance， that are related。

 He wanted to store， he bought a milk。 Those two things are related。

 We could input that into the model， and the model is supposed to see that they're related。

 Similarlyly， what if we input two sentences he wanted to to store， the I tower is in Paris。

 Those two things are not related。 So we have the model taken these。

 if the model takes in these two sentences， it's supposed to output that they are not related。

So forcing the model to identify whether two sentences are related or two sentences are not related also forces the model to learn language。

Right。It's basically， again， a classification task。

 except now the classification is these two things are related。 These two things are not related。

Yeah。嗯。So， like oh， last a couple minutes。 So good。 So general purpose。

 So as far as that is an encoder only model， a decoder only model is what we are very acclimated with。

 which is a general purpose transformer。 It is a decoder， It is a decoder only architecture。

 That is what open I uses。 That is most language generation models And used to today。

 They are decoder only。 Basically， you just have the decoder。 And so the question is。

 if you don't have an encodeder。 How do you have the cross attention with the decoder and the answer is。

 you don't， You just remove the cross attention from the decoder and you just move on。😊，So， yeah。

 so decoder only models。Decoder only models are useful because you need them you need decoder to generate text。

 And it turns out， you know， for a lot of stuff。 I mean， you can make the decoder just huge。

 You don't necessarily need the encodeder。 So that's something。

 But what but what is important is that with decoder only models， they are not bidirectional。 Okay。

 so they're not as good for things like classification and that sort of thing。

 They are good for generation。😊，Encoder encoder work encoder models work for classification tasks。

 decoder only models work for generation tasks。 And so like Bt is an example of encoder only model。

 G is an example of decoder only models。 There are examples of models that have both that are sort of a hybrid of both that you could do more tasks with that you can do a greater variety of tasks with。

 T5 is example of that。 But， you know， people are just releasing models。

 So you just got to figure out what model works best for you。😊，Okay， and so。

That's a good place to end。 So homework time is new Monday。 Midterm is next Thursday。

 The skill sign Chi will be out by today。 I'm gonna I'm gonna release the sample。

 I'm gonna wait till till the weekend to release the sample because we're still debating one or two questions on the midterm。

 And I want to make the sample similar to the similar mid not exactly the same。

 but I wanted to be representative。 Okay， I not promising exactly the same。

 So I just want a extra day or two to if there's a question that I'm gonna drop midm。

 I want to drop from the sample to。 So， you know， so give me till the weekend。

 And so that's gonna come out。 And most importantly， I have a good weekend。 Allright， guys。

 thank you。😊，Yeah， course。

![](img/60641c8cb790d0849145bcdfabb3f8e5_134.png)

![](img/60641c8cb790d0849145bcdfabb3f8e5_135.png)