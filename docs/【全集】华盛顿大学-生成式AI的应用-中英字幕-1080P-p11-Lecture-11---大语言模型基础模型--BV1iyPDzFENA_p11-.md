# 【全集】华盛顿大学-生成式AI的应用-中英字幕-1080P-p11-Lecture-11---大语言模型基础模型--BV1iyPDzFENA_p11-

Now we get into large language models， which is a big big part of what this course is really about。

Let's start by talking about some of just the terminology that you're going to see when dealing with large language models and in particular。

 foundation models Now some of the code that I have in here does make use of open AI so you should have your key configured in the keys or the secrets section if you're using coab if you're using something else。

 you'll just need to either put it in here or get it from an environmental variable。

 Usually it's a bad idea to put an actual API key right into source code。

 so be careful certainly with that。

![](img/d594c7e651fb2cd248697edefe5accfc_1.png)

![](img/d594c7e651fb2cd248697edefe5accfc_2.png)

So foundation models， these are things like Lama and。Others that you hear of GPT， miststral。

 all these various models， different families of models。

And how do you evaluate all these different models。

 well there's several key characteristics that you'll want to think about， first of all。

 just the weights。Is the model open or closed， Many of these models are closed like GT。

 you can get the actual weights for GPT 40 to download and to run on systems that are outside of open AI。

 you're going to be bound to their APIs。And that's just simply the nature of using that sort of a model。

 there's nothing necessarily wrong with that， but if you do want the weights open。

 you'll want to look at something more like llama or like mystrel。

The number of weights in the foundation model if they even disclose that more and more。

 the closed models are not really disclosing the number of weights in them the weights are sort of a proxy of how intelligent the neural network is more weights more intelligence but that's becoming less and less true so we'll look at the MMLU which is one of the many benchmarks to tell how smart a model actually is You're going to also hear a lot about tokens tokens are basically the individual units that you of information that the models deal with for humans you might think of this as characters like AAB tokens are a little bit bigger than characters they're kind of common parts of words。

 but fundamentally everything can be expressed as these tokens。

The number of tokens that you're sending to the LLM and it's sending back to you is how you billed。

 so that tells how expensive these are in terms of what what costs you're going to see。

 So if you're in this for this class， I recommend that you'll probably need about $100 and open AI credits for the tokens。

 that's why we look at two particular model types G4 and for0 and G40 many and I recommend using many for really just about everything in this course because that will keep your cost centerer control and it is really very。

 very capable。 So let's look at some of the common large language models that you'll have。

 this is across a variety of vendors。 Those first two rows。

 those are the ones we're dealing with primarily in this class because we're using。



![](img/d594c7e651fb2cd248697edefe5accfc_4.png)

We're using GP40， we're using open AI。You can see the opener closeness listed there。

 the score that they got on the MMLU， you'll see that the current reigning Pro is Gemini。

 which is Google's offering。That's very much an arms race that may be a different answer by the end of this course。

And this is the first time that I run this course and just from what I did in the spring semester before。

 I had to update a few things already as GPT40 came onto the scene and this very。

 very changing dynamic changed。So let's let's look at some of the other the context window。

 this is a very important consideration I think of this， I mean the context window。

 that's the only way that the LLM if you're using a foundation model actually remembers things is actually able to kind of remember that conversation as you're going。

Basically the input， the output and any memory that's coming in between has to fit into that context window。

 so the bigger the context window certainly the better you can see that the two models that we're dealing with store about 93 pages。

So we'll at the very end we'll see how you can fine tune the model and actually upgrade its knowledge to include what you're wanting to use it for that tends to be a little more expensive and you may not need to fine tune and say you are dealing with a corporate document that is 50 pages you can just load the whole thing right into the context window。

However， much of that context window you use， though， that is what you're billed for。

You can see Gemini is kind of gigantic， so Gemini is。



![](img/d594c7e651fb2cd248697edefe5accfc_6.png)

Is really really taking some of these things to to the next level and the arms race will certainly continue there you'll also notice that it's pretty common that they provide different sizes of these models。

 that's for cost savings and if you really need a response quick the less expensive ones。

 the smaller ones will be faster but they will not be as smart as the。



![](img/d594c7e651fb2cd248697edefe5accfc_8.png)

As the the more advanced ones， Claude is another one that's for Antroic。

 you see that a lot on the Amazon platform。

![](img/d594c7e651fb2cd248697edefe5accfc_10.png)

Lma is open source， that's from meta， it does really， really very well。

 you can run it in your own data center or you can run it in API through the cloud。

 Amazon has that one as well。

![](img/d594c7e651fb2cd248697edefe5accfc_12.png)

Another one， Miral 7 B。 that is a small large language model。 I can run it on a laptop and have。

 and it is surprisingly smart for its relatively small size。 It is a very inexpensive。

 but you can also see its relative intelligence ranked to these others of 60。😊。



![](img/d594c7e651fb2cd248697edefe5accfc_14.png)

60。1 So think of the MMLU as sort of like an IQ measure and I use the term IQ very deliberately because IQ is a general measure of human knowledge but far。

 far from perfect and fitted to different to a specific theme there's multiple tests for these large language models。

 I tend to use MMmLU as sort of a general line if I'm not going to be looking at multiple。



![](img/d594c7e651fb2cd248697edefe5accfc_16.png)

![](img/d594c7e651fb2cd248697edefe5accfc_17.png)

Now let's talk about cost， the cost that you see down here。15 cents versus five bucks。

 and this is for a million tokens。So I don't even know how many tokens we would necessarily go through in the entire run of this course。

 but that's a big price difference and certainly it's not you're not going to break the bank by calling GPT 40。

 the big one but be aware of that， don't use GPT 40 on your whole。

 or you might well be running out of your 100 well before the class is is over and we'll see some specific information on how many tokens different things are taking。



![](img/d594c7e651fb2cd248697edefe5accfc_19.png)

![](img/d594c7e651fb2cd248697edefe5accfc_20.png)

Temperature is something that you will see。As you。Request information。

 This is the amount of creativity that you want the model to show。 So here I'm doing GT 40 many。

 like you'll see almost all the examples。

![](img/d594c7e651fb2cd248697edefe5accfc_22.png)

And by the way， if you're reading this in in the future， it could be。Like maybe over the summer。

 when I haven't updated it， you may well be seen that there's a new model here and I may update this and not update the videos yet because believe me。

 if they just flip this forward to a model version number。

 I'm not gonna go rerecord all the video numbers just so that this thing that we're flipping through but when you go to the GiHub repositories。

 you'll see what I feel is the most up- to-date model and the furthest that ever gets out of date is maybe the summer semester。

 but I'm often using the summer semester to update this to the latest。



![](img/d594c7e651fb2cd248697edefe5accfc_24.png)

Latest and greatest so the temperature what it does is that's how creative you want it to be if you're having to write a book for you。

 you probably want it more creative if you're getting facts and figures。

 you probably want a zero temperature where it is not putting much creativity in there in it。😊。

It will give you the most consistent sort of answers back。



![](img/d594c7e651fb2cd248697edefe5accfc_26.png)

This is an example here of where I'm just telling it to give you the five most populous countries in the world with their GDP and you can see it often it likes to output markdown so if you can interpret markdown that is useful from a display standpoint Thank you for watching this video and please subscribe to the channel so that you don't miss out on all the new material that I put on for this course as well as into the future and different AI projects that I like to take on Thank you for watching。



![](img/d594c7e651fb2cd248697edefe5accfc_28.png)