# 【全集】伊利诺伊大学-机器学习中的编程方法-中英字幕-1080P-p19-Lecture-18---生成对抗网络--BV1Rww4zXE9a_p19-

Enjo here Friday， at least a little bit。 O， so。Machine learning。What is it， So we have to。We have to。

 we're on the 20th lecture of this， this course。20th lecture。 we're nearing the end。

 So we're getting into more advanced machine learning models and so。😊，What do we discussed last。

 So the last two lectures were basically principal component analysis。K means clustering。

 Gaussian mixture models。 These are all sort of these are all examples of unsupervised learning。

 So today is yet another example of unsupervised learning， which is generative adversarial networks。

 So this is another example of unsupervised learning that we're gonna discuss。 and then， you know。

 we're just going slowly make our networks more complex。 So beforehand， you know。

 when we did classification， we had supervised learning。😊，Data label， we want the model。

 predict the label， right。 Then when we discuss PCA。 when we discuss cas clustering， we had data。

 we had a bunch of data and we wanted to just like use the data in some manner。

 So today we have we're gonna go， we're gonna we're gonna sort of piggyback off of that。

 And basically， we're gonna piggyback off of that and do some more interesting things with unsupervised methods。

 building off PC， building off ks， building off all of that good stuff。

 So we're gonna get to know the theory behind generative adversarial networks。

 We're gonna go through implementation of GNs， and we're gonna go through the many uses of GNs。

 And particularly， I think。😊，You know， I mean， one of the things that I think makes this class unique compared to a lot of other things that you see online。

 you know， with machine learning， I think there's a lot of people basically that will spit out the whole same like spit out the same usage they'll spit out the same party line of why things work like sort of the concepts behind me。

 So we're gonna go through that concept。 but also I want to really spend some time on the implementation。

 because I feel like at least for me personally， I only learn from examples。

 So hopefully that could be useful for you guys too。So。Yeah， unsupervised learning。

 So the two unsupervised learning tasks that we discussed heavily。No。That's a weird air。

 That should have happen with Markdown。 Okay， so the three main， sorry。

 the three main supervisor earnings has that we does clustering。

Data visualization we discuss and compression， compression。

 we actually you guys will have a homework problem on compression in homework 9 coming up tomorrow。

 So clustering make basically segmenting data into like groups without actually having labels that's pretty important。

 PC。 we did that through just analyzing the future space， finding eigenvalues， etc cetera。

 with with data visualization again， that's mostly for us。

 that's mostly for us because we need a way to just sort of visualize the data space。

 We need a way to visualize the whole data set。 and you know， the data set has 784 dimensions。

 We are ultimately three dimensional， maybe four dimensional beings depending on how you look at it。

 So we can't really visualize 100 dimensions。 So what do we do。 We need to compress the data。

 We need to organize it into a smaller number of dimensions。 So that's another use of。

Supervised learning。 and then we have compression。 We basically again。

 does a we have M this data set，784 features or 784 pixels。 each pixel is a feature。

 Do we need that many need that many features to represent to represent some handwritten indits。 No。

 not really So you're gonna see that in homework but but that's basically the idea behind compression that you could compress a lot of data into a smaller space。

 And then you could uncompress it and get the most of the data， most of it back。

 most of the qualities of it back。 You don't lose very much information okay。So。

The unsupervised task we haven't talked about yet is generation。 And arguably。

 that is the biggest thing。You got that's the biggest thing we use machine learning models for or one of the biggest。

 I should say， depending on your field。 So Cha E like Gemini， all these things。

 These are generative models。 They produce data。 They produce new data that they haven't seen。 So。

 you know， you could take this is from Cha E， by the way。

 I should write that should write that for somewhere。 but you could take an image， for instance。

 the front of the EE building， you could give it a prompt。

 the prompt was make this into the style starry night。

 And then chat ET will sort of recreate that image in the image of starry night。

 and actually quite beautiful。 it does things pretty well。

 although all these wires only have a single wire going into the wire nu making you wonder why the hell you would use a wire nu at all。

 So there are little things that logically make no sense。 But you know。

 it's pretty easy to look at so。😊，That's the example of generation。 right。

 We create a new piece of data。We want that new piece of data to have the same characteristics as the other data set that we are getting inspired from。

 So in this case， the other data set we're getting inspired from are is starry night。

 that that piece， that that that famous painting。 We want the new piece of data to be very close to that。

😊，Okay， but the thing is， we don't have a image of EC E B with Starry Night there。 So what do we do。

 The machine has to sort of learn to generate a new piece of a new piece of data。

 And the question is， how do we train that， How do we teach a model to create a new piece of data that has never been revealed before。

 right， that's not supervised learning， because in supervised learning。 I mean。

 the only way to do that and supervised learning would be basically to have all the images the sis starry night and then send it through and then send it through a model。

 That's that I mean， we can't do that。 There's way more prompts And there's you know。

 undecidable amount of problems and you know， a deccidable amount or yeah or decable amount of problems than an undecidable amount of input space。

 I don't know so。We can't。 We can't really train this in a classic supervised fashion。

 So the question is， how do we train a generative model and。G and so。

Generative models come in in many varieties。Common variable variety a generative model。

 The class of general models is we basically call it implicit implicit general models。

 which basically define a probability distribution。

So you start off by sampling a fixed sample distribution。This is a code vector。

 And then the generator generator network uses that sort of that uses that code vector and computes a differential function that maps。

That maps the， that maps the code vector to a piece of data in your data。Okay， that's the idea。

 So you basically。The whole thing here is that you have。Let me go to here。 Remember， Andre。 Oh， man。

 what was his last name， Andre， Oh Carpathhi， I was gonna say Cuspersi。

 our Andre Carpahi's image that Andre Carpathhi's image of Shar of Scihar here。 right。

 This is what we looked at when we did PCA analysis。 when we had a huge data set of images。

 and we wanted to view it in a 2D space， right。

![](img/2241c92767240d158c5643e5f0d4f6c2_1.png)

So。Hredge's massive mural here is taking each of these images and pasting it in a 2D space。

 according to its， its PCA reduction。Okay， a beautiful mural here。But。

Think about what think about what we're trying to do。We're trying to。

 we want to create a new image that hasn't been seen before， right， we want to create a new image。

 Now， this new image needs to have the same distribution as the images in your data as your target image is in your target data。

 So this right here， This mural is a data distribution。Right， it is a data distribution。

 It is basically saying images that are of。Images that are of marine life are sort of around there。

 Images that are of。Food， I guess。 yeah， the images that are food are around there。

And images that aren't around here， these， these are now part of that data set。Right， so even though。

 I mean， this is， this is， even though this is compressed to 2D， even though an image has。

Let's say 1000 features，100000 features， depending on the resolution。

 we could represent that whole data as a probability distribution。

 There are elements in that dimensions that belong to that data。

 and then there are parts of that distribution， parts of that space that don't belong to that distribution。



![](img/2241c92767240d158c5643e5f0d4f6c2_3.png)

So what this generative model is trying to do。Is it' trying to。Recreates， oh， nope。There we go。

What this generative model is trying to do。Is this trying to recreate。The distribution， that。

 the target distribution。 So you have a target distribution， the true data distribution。

 and it's trying to just create images that if you collect enough of them。

It will give you the target distribution。 Okay， it won't be perfect。

 but it wanted to be close enough。Okay， so。What's the deal with the code vector。

 The deal with the code vector is， again， the network is deterministic。 Okay， I mean。

I'm gonna say this with a small caveat is I'm sure if you search online。

 you could look at schastic differential models and all of that。 That's a whole different thing。

 But computing in general， computing as in general is a deterministic process。

 right So you have a model。 And the model takes in some value and it outputs something right。

 So you wanted to output a image here。 and you wanted to you wanted to output a image and you wanted to output an image that adheres to this distribution So what do you do。

 Well， you need to give it something in And so in order to get it to output a variety of images， you。

 for instance， for if we just wanted to output some random some random images that adhere to that distribution。

 we just input a bunch of random values right and then it sees a random value and then it outputs that random image right This is the same idea of。

A random number。 When you generate a random number， it doesn't come out of nowhere。

 It basically first give the computer a seed。 Then computer takes that seed。

 passes it through a whole bunch of whole mess whole mess of chaotic chaotic functions to get a random value at the output right。

 And then that random value， hopefully adheres to whatever distribution you want。

 It be a normal distribution， a uniform distribution， whatever else。

 whatever you could formulate a random random generator to generate any distribution you want。

Same thing here here， instead of generating random numbers， we're just right now， we're the。

 we're just trying to generate random images。 Okay。

 and we're trying to generate random images that adhere to a to a probably to a image distribution that we've seen before。

哎。Does all that make sense。O。So again， yeah， so。So Andre Kpaths。

 I never gets tired of looking at that。 But again， the image here， what the。



![](img/2241c92767240d158c5643e5f0d4f6c2_5.png)

I think this is Sar。 the images here。 So what the image collection he has here。

 all these images here。 These are all part of the distribution and images outside of here are not part of it。

 So ideally， you want your network to generate images that are part of the distribution。

 you want it to generate images that would fall inside here。

And you wanted to not generate images that will fall outside here。

 So the idea is that images that are inside here will be real images。

 images that are outside of this distribution。Would probably represent nothing。

 would probably be static， right， would probably be nothing， nothing visually interesting to us。



![](img/2241c92767240d158c5643e5f0d4f6c2_7.png)

O。So。Okay， so that's what an implicit generative model does。 Okay。

 that's what an implicit generative model just generates a piece of data。

 according to some distribution， if given some random， some random input。Have。So the question is。

 how do we train such a network？So。That is a big question。 And there are multiple methods。 Okay。

 big thing that we need to remember。A big thing that we should know。

 you you guys will just have to trust me on is that if you try to do it directly。Let's say。No， man。

I was， I was up very late last night。Let's say you want to do this directly。

 Let's say youre just gonna randomly get a bunch of images。 You're gonna get just a huge network。

 a huge like CNN， like 50 convolutional layers， a bunch of linear layers。

 all that good activation functions just mix throw into activations functions，10 H， leaky re sigmoid。

 Just throw all that in there。 And then you take it， and then you。😊，Take the。

 take the put a bunch of random numbers in。And then。Train it and then。

 and then output and take the loss between an image in the data set and that random number。

 If you do that。I'm not going to lie to you。 There is a possibility that it works。But it's very。

 very low probability。 It won't work well。 Okay， It won't。 The direct training does not work well。

 And it's simply because usually you don't have enough images。Okay，You just don't have enough images。

 You need a whole lot of images for that to work well for basically a direct training method to work well。

 And it's because you know there's no labels。 there's no real feature space。

 So you're getting a bunch of random numbers。re you're sort of mapping them to some images。

 which is fine。 But the thing is， you know you're gonna run out of images So do you have to use the same random numbers for the same images。

 do you have to do some random numbers correspond to certain images， but not others。

 There's a whole bunch of weird thing， weird nuance is that the machine learning model will try to learn that you don't necessarily want it to learn。

 know， you give it a random number that's basically1 thousand15 and you map it to like a cat Does that mean 1 thousand15 corresponds to cats only。

 What if you take1 thousand16。 and then you map it to a picture of a boat。

 So what will then model do then it'll try to like it'll try to split that hair， like。

 say thousand15。Definitely， this picture of a cat，016 is this picture of a boat。

 and it won't sort of。It won't sort of generalize。 Okay。

 And that's sort of the thing that we want with machine learning models。

 We want the ability to generalize。So。So direct training does not work well。

And theres a bigger issue that， you know， ideally， we want images that we haven't seen before。 right。

 The image right here。Of the EC B， we haven't seen this before。 This has never existed before。

And we want to know， does this belong to， Does this make sense if we get this from our model。

Is this a good image， How do we train it， Like， what should our loss function look like。

 Our model will spit out this， And then do we just compare it against the original starry night。

 That doesn't seem to make sense because there will be probably significant， I mean。

 there definitely are significant differences。Do we。

 it's not clear how we adjust that loss function there。Okay， so。

 so there's a bunch of there's a bunch of issues there。Okay， so。

Direct training does not generalize well。 And the larger issue is that we want a way to be able to say。

We want to wait for。We want to reward the model for generating a new image that looks like it could belong to the new data set。

 And we want a way to punish the model for generating an image that is way off that is very。

 very obvious， does not belong to their original image space。Right， so what do we do in that case。

 well。We need to discriminate between good images and bad images。So， thats。Is what we'll do。

We need to。Build a moto。We need to add。 We need to have our gene， generative model。

But instead of simply。Fixing the output to a particular image from the data set。 Instead。

 what we'll do is train another model。That another model。

 So the other model takes in whatever to generate or generates。And discriminates。And tries to guess。

 is this image a real image？I did it come from an actual data that were interested in。

 or did this image come from just something that was generated。 is this completely made up。

So that is so this model So this architecture right here is what's called a discriminator。

We have a generator you get a new image from just some random input。 We a new image。 Ideally。

 this new image belongs。 look will look like it belongs to the to the original data set。

But in order to test whether or not this image belongs to the original data or it should look like it belongs to the original data。

 We'll test another。 we'll train another model。 And this model's only job is sort of to say。

 all right， if I get this if I get this image， I'm supposed to say false， the picture is not real。

 if I get an image from the actual data， I'm supposed to say true， it is real。 Yeah， please sound。

When in this。再给你比。Onender。The generators。し験も。建内。Oh， perfect question。

 So how do we know if the models are doing good Because the question was， as yeah as St pointed out。

 if the generator is doing a really good job， then the discriminator will have a bad job。

 and it's gonna start doing a poor job。 If the generator is doing a bad job and the discriminator is really good。

 Then the discriminator is gonna be doing a really good job。

 But the generator is gonna be doing a bad job。 So have this So you have this battle between the two。

 right， So that's what makes this actually， what's called。 this is why we have the term adversarial。

😊，You have these two models， and their objectives are in conflict， right。

 One models objective is to fool one model's objective is to fool its partner。

 And the other model's objective is to real is to figure out when its partner is lying。

So these are these are contradictory goals， right。So how do we formulate so。

I will answer your question in the next couple slides。 How do we formulate how the models。

 How do we formulate when the models are doing good， So let's， let's go on to that。So。

We formulate how well a model is doing。By a loss function， same as anything else。

It's always a loss function。 Okay， and this is where neural machine learning gets a little mathy。

Ma math math， Okay， there's a difference between mathematical models and math models。

 math mathematical models are something like very tangible， very absolute。

 You can comprehend the input and output。You could calculate it yourself。

 Ma models are what happens when， you know， like something gets so complex that， yes。

 it is does make sense。 But the model is more a sort of a formalization of logic than something that you actually calculate。

Okay， so， for instance。You know the models that we've the loss functions that we used in the beginning of the course where we had basically some sample data sets。

 and then we could calculate the loss， the loss ourselves when we're trying to fit a function to when we're trying to fit data to a very complex function。

 That was a mathematical model。 Ma models are basically you know。

 like you see in a lot of sort of sociology or economics papers or something。 You know。

 you have a model， this variable represents X， this variable represents the people that are in X。

 And then you know， they're related by the log of the inverse of the cosine of whatever。

 right I there a truth to it， I mean， when you when you look at the data， the model fits。

 But there's no fundamental truth to it， right same idea here right in here， the models。

 the loss functions now start going from something that were derived， for instance。

 binary crosscenttropy loss where we actually derive that out that's important。

The law function now goes to something that we're just trying to formulate our logic。 Okay。

 and hopefully， our， thankfully， we live in we live in a day and age where。😊，You know。

 where we have a complex， where we have， you know， complex libraries that a whole bunch of engineers have spent decades worth about man hours on to sort of take our formalized logic and make it into a mathematical model instead of a math。

Okay， so what's our loss function look like this case well。Let's have some notation。

 Let's just put down some notation。 Let's say that the generator will。

 will denote the generator as G。It takes in。EWe， we denote the generator as G。

 It takes in some random code vector Z。So this is just some random value。

 and it has some parameters theta。Okay， so this generator outputs a particular piece of data。

 It's an n dimensional data。 for instance， if it was， if it want， if we wanted to output。

 if we wanted it to output the M Ms character， then we will have it outputs a。Then it's gonna output。

 you know， a vector or a 28 by 28 vector of 784 values between 0 and1， right。

And then we have our discrimin model。 We'll denote that S D， it has parameters， W。

And our discriminatory model， outputs one。If。The image is real。Okay。嗯。If the image。

 if the image is part of the original data set X， then it's supposed to output 1。

And if it's not part of the， if it's not， if it doesn't believe the image is part of the data X。

 it outputs a 0。 and then if it it has all， it has a whole continuous space between0 and one that determines its confidence that an image is real。

可。So it outputs anything between 0 and1， the corresponding to if the image is0。F are discriminator。

The law function of what our discriminators should be if it gets a image。If it gets a particular。

 if it gets a real image， X。Okay。X is a real image。 actually， maybe I should write that。X。Is a image。

From the。Target data set。Okay。If it gets a real image， then we pass it through the discriminator。

And the discriminator will output either something。0， I mean， if it gets a real image。

 we want it to output a one， right？ So if it outputs a 1， then the log of one will be 0。

 And so that is the bottom of our loss， 0， right， If it outputs a anything less than 1。

 If it outputs 09 in our image is real。 Then that means our log of that would be something greater than1。

 It will be negative， something greater than 1， right。😊。

And then negative times the negative will be positive。 So it will be something greater。 Oh。

 something greater than 0。 So sorry， something greater than 0。

 So if the discrier outputs something less than one for a real image， it will be something negative。

😊，It will be negative， some value。And then negative times the negative。

 That's where this negative comes from。 Ne sum value will give you that value。

 And so you would have something greater than 0 for the loss。Okay， so this is our loss function。

 If the image is real。If them is just fake。Let's say we will have a particular random。

 We have that those random inputs into the generator。 Okay， again， those random inputs。

 it's literally。Let's say a， a feature a vector of 100 values of just random， random numbers。 Okay。

 so if our image is fake。Now， what do we do。We wanted to output a 0。Right。We wanted to output a 0。So。

What is 0。 So instead of saying， saying this directly。Instead， I mean， we can't just。

 we can't just do log of this value directly because it will give you undefined if it outputs is 0。

 a complete 0。 We just simply say we want it to if， if， if this， if D W outputs is 0。

 when the image is fake， then we want the loss to be 0。

 So instead we take the loss of one minus the confidence that the discriminator estimates it's fake。

So if it estimates anything， if it estimates anything greater than。嗯。

If it estimates anything greater than 0， then this whole thing becomes less than one。

 Then you have some negative some value。 the negative cancel out。

 And you get some positive value in the loss function。Does that make sense？

I know I'm playing with negatives a lot。 I'm playing with negatives a lot。

 But the important thing to know is that with with the law we're we're just using the properties of log to say that we basically want always to get we the ideal case is if we get a log of one。

 So we want the discriminator， we want this function inside the log to output one， if it's correct。

 So if the discriminator gets a real image， is's correct。

 it should output a1 and then it will be correct。 if the discriminator gets a fake image。

 it should output a 0。 So you just take one minus the discriminator and then it will be correct in that way。

😊，Okay， everyone good with that。 Okay， so that's how that loss works。On the other hand。

 the loss function， the cost function for the generator。Is reverse， right？

 We wanted to fool the discriminator。 So what do we want， we want it。

 we wanted to fool the discriminator。 I。e。 we want the discriminator to estimate a one when the image is fake。

 And yeah， we wanted to estimate a one when the image is fake。Right， so what do we do in that case。

 Well， this stuff， We have these we have G， and then G is a bunch of G has a bunch of parameters theta。

 So really， if we take the derivative of G， these will end up not value not mattering anyway。

 So we don't need to worry about this part of the function。 Instead。

 we need to worry about this part of the function。 Okay， because the only。

 the only place theta is present is right there。Okay， so。

If we worry so if we look at the loss function here。We see that。If。We want to optimize the generator。

 We want to to optimize the parameters of the generator。Such that the generator is such that。We can。

I think I oops， I know what I did。Oh， I I don't。 Okay， never right。Okay。

 so we want to optimize the generator so that this here becomes as large as possible。

 So before right here， we try to minimize the discriminator loss function， right。Over here。

 we want to maximize the generator loss function， right。

 because we want basically the discriminator to estimate that whatever this generator gives is real。

 We want to give a one。 And then if we give it a one， the closer it gets to  one。

 the closer log gets to 0。 and then the closer the more this whole expression explodes。Okay。

 so what we want to do， we want to minimize the discriminator loss。

 and we want to maximize the generator loss。Okay， so this actually occurs many times in machine learning most famously again。

 but it does appear in other models。 But this is very， very well known as a mini max formulation。

Okay， basically， you have a particular loss function where you're trying to minimize。

 you're trying to minimize some aspects of your architecture。

 You're trying to modify your parts of your architecture。 So it minimizes that loss function。

 And then you're trying to。you're trying to change other parts of your architecture。

 other parameters。 So it maximizes the loss function。Right， so you have a loss function that is。

 that looks at your entire architecture。 Your your again is really two parts。

 two models put together discriminator， which has， oh， yeah， a discriminator。

 which has a bunch of parameters W and a generator， which has a bunch of parameters theta。 Yep。

 a generator， which has a bunch of parameters theta。 And so。😊，Using this same loss function。

 we want to minimize the loss function。 we want to modify W to minimize this loss function。

 But at the same time， we want to modify the to maximize this loss function。

 So you have that you have that sort of dichotomy going on。

 okay so this is a formulation for what you were saying。

 Dominique that you have two different desires。 the generator wants to screw over the discriminator because it wants wants the discriminator to perform badly。

 It wants it to basically be fooled。 and the discriminator wants to keep the generator honest。

 It wants it to work hard to produce something that even we would be convinced belong to the data set。

 if we didn't know better。 Yeah， please Daniel。你有。D omega。Where's omega。Oh， DW， Oh yeah， yeah。

 Oh yeah。 Oh my God。 Sorry。 Yeah， D DW is 01。关全。W PC that they would be。Would be log 1 D W would be。

 yeah， from 0 to 1 as well， yeah。不知道他。If D W goes to one， well， it's going to one from 0， right。

Am I getting any my logs mixed up on log。0。5。 I think that it has to be， it has to be negative。

 right。Yeah， it gives you a negative value， right， If you anything below low1。

 it gives you a negative value。The log gives， the log function gives you a negative value。

 Anything above one， the log function gives you a positive value。So when D W。

 so when this goes to one， when the discriminator goes to one here， this gives you。

 this whole thing goes， gives you a negative value。

 And then that times the negative here gives you a positive value。有。Yeah。Yeah。

 I know you're playing with negatives a lot。 So it's easy to get confused。Yeah。Yeah， and exactly。

 So remember that we're keeping things the same。 We're trying to keep the loss function the same because it's gonna be really annoying if we have to have two different。

 two different loss functions。 So we try to keep the loss function the same。

 So we could keep the loss function the same。 But but we want to minimize this。

 we want to minimize the loss function here。 We want to minimize We want to change the parameters W to minimize this function。

 but we want to change the parameters theta to maximize this loss。😊，Okay。Yeah。嗯。Yeah， okay。

 so all that makes sense。Yeahep。Okay， so this is the basic formulation。 This is how we， this is like。

Version 0 of the loss function for again。 Okay， now there is a problem here。 There is a problem here。

 which is why it didn't like the Gs sort of only became popular like not only became popular。

 but really came to popularity in in 2014 is with the generative with the seminal paper that's referenced in the end of the slides。

And there is。A issue here， which is thats where you want to maximize data。

 minimize minimize W so that this whole thing。To， we want to minimize。

 we want to minimize W to minimize this whole thing。

 And then we want to change to change the theta to maximize this whole thing， right。But。

Let's ignore this part。Let's ignore this part for a moment。

 This is this center part and look at simply maximizing theta if we wantimizing maximizing this function with respect to theta。

So let's say the generator is really， really good。 At some point in our training process。

 the generator is just asing is generating images that will make this generating images it was generating images that are very close to the original data。

😊，So。The original So D So it generates So D W D， So the discriminator is unable to。

 the discriminator will simply output a1。 It will approach a one because the generator has become so good。

Okay， so what happens in this case， This case， the total expression is very large。

 This whole thing becomes very， I mean， this whole， yeah， this whole thing becomes very large。

 which is what we want， right。Great。But what if the reverse is true。

 What if the discriminator is really， really good， but the generator is really， really bad。 Okay。

 I mean， is what if it's always able to tell that degene what the what an image from the generator is。

So the loss function will be very， very close to 0。Right， this whole thing。

 this whole thing will be very close to 0。Whi is， which is， which is okay。Which is okay。 I mean。

 we want the discriminator to be good。 So the loss function， it will be very close to 0。

 But when we try to optimize data， when we try to optimize the parameters theta， right。

 when we take this derivative。Like the massive derivative。

 We're gonna have a massive home we're gonna have a massive， a massive， sorry， we're gonna。

 we're gonna have like a massive network。 and we're gonna take the derivative with respect to。

 We're gonna take the， we're gonna take the derivative of the loss and then modify the parameters of data。

 What will happen when this whole thing is close to 0。Well， the derivative will be close to 0。

 and then the change of parameters will be very close to 0。 right。

 So this has happened to us once before， right， Does anyone remember when this issue has come up before。

Yeah，Yep， exactly。 when we were discussing the sigmoid function。

 we came into this issue again that if。The model was very confidently wrong， right。

 If the model was very confidently wrong in some extreme， we wanted to change the parameters。

 and we should change the parameters greatly。 But the sigmoid function at the extremes is basically flat。

Right， and because it's basically flat， the gradient would also be close to 0。

 And so we have a problem there。 so it means that training the training the parameters for the generator would become an issue there。

 right， so。How do we fix that problem。Well。He， I should note before， before I forget， a。

 this is called the saturation problem。Basically， for obvious reasons。

 you saturate your sort of confidence。 You become very， very confident in a wrong direction。

 And then it's， and then it simply completely kills the gradients。So。

So how do we fix the saturation problem， We fix it basically the same way we fix the sigmoid function。

 We do it by simply changing that We do it by simply reformulating the loss function。

And in this case， we formulaulate it by changing that max into a min。Okay。

 so when we change the max into a min， we're saying we want to change sort of the direction of the。

 of the growth of the， of this whole function。 So instead of doing1 minus D W G0 Z。

 we are instead just going say log of D W G0 G theta Z。 Okay， so what will happen here， Well， if。

The discriminator is really good， but the generator is really bad。

Then this will mean that the discriminatory will give you a0， will give you something close to0。

 and this will give you something close to 0， which would make the log of this value。

 the negative log of this value very large。 And so you want to minimize that。

 so this will make it very large。 and you want to minimize that。

 So you would have a very effective gradient that way。O。So。So that is。

 so that is so you readjust this term。 You put it back here。

 and that is how you get your loss function for general adversarial networks。

 And it basically mirrors。What you get with binary cross entropy loss。

 that is binary cross entropy loss， right， taking that into account， taking account the label。

 remember， binary cross entro loss， we derive it by simply doing the we simply took into account the actual labels。

 we were like y times y times log plus one minus y times log that whole thing same idea here。

 same idea here。 So we just change around this min theta this max theta to a min theta and we change around this function So that everything works morepotheically so what's special here is that because we change this around It plays much more nicely with with pi torch it plays much more nicely with pi torch because all the loss functions。

 that pi toch gives us by default， they want us I mean， all the optimizer， sorry。

 all the optimize pch gives us assumption is we want to minimize values。 All。

 so if we get binary crosscenttropy loss。 if we use binary。😊，crosscent should be loss with this。

 We want to minimize it。 So that's why we have to have the minimization term there。 Also， Okay。

 everything works out。嗯。Cool， so。So that's the logic behind， that's the logic behind GNs。

 or thats should the logic behind training GNs optimizeizer。

Or that's the logic behind optimizinggenative adversarial networks。

 We'll talk a little bit more about how to train them。But let's do that through an example。Okay， so。

Let's talk about example  specifically。 Let's talk about our favorite sort of。

For favor motivating data， which is M this。And。Oh。Nope， that's eight。嗯。Really always。No， lo， there。

Let's make screen bigger。 Okay， so what do we want to do。

 Let's say we want to generate fake images that look like they belong in the Mnes data set。

 So remember， the Mnes data set is simply a collection the collection of handwritten。

Nummerical digits。Okay， there are 10， there are 10 possibilities。 I mean， this is a label data set。

 but we're gonna ignore labels。And we just want to， you know， create a generator network that just。

Creates handwritten in digits， right。Okay， so how do we do that。 Well， same thing we do。

 We have a generator。 The generator takes in some some control vector。 That's just a random noise。

 It generates a fake image。 This fake image given to the discriminator where it determines real or fake。

 We also give it some real images where the discriminator has to test whether something is real or fake。

Okay， so how do we write this in code？ Well， it's not too bad。We simply need to have two models。

 okay。We need to have two models。 One is a generator。 And for de generator。

 I I'm just keeping this simple。 Really， what I should be doing is using convolutional convolutional neural convolutional layers and all of that。

 These are images。 So probably convolutions will work better。 but， you know， I mean lazy。 So I。

 So I just put in a bunch of linear layers。 The data set is simple enough where you probably don't need I mean。

 you don't really need convolutional convolutional layers。 So。😊。

So I just put in a bunch of delineier layers。 just basically went from a， we go from a。

ate we go from some particular input。It would call the input has some latent dimension。

 I think I set the input dimension to 100， and we just pass it through a linear layer to to get the dimension count to 128。

 Then we expand， get the dimension count to 2 fixed6。 We spin out the layer， get get it to 5，12。

 Then we eventually take the big layer。 and then create a 228 by 28 image。Okay， so very， very simple。

 very simple linear linear network that we've seen 100 times before。Yep。

 simple network we've seen 100 times before。 Then we have a discriminatory network。

 and the discriminator network is similarly simple。 We have just three different linear layers。

 We take in a particular image，28 by 28。Image， then we pass it through to a linear layer。 That's 512。

 Then we take that and reduce it down to256 features。

 Then we reduce it down from 256 features all the way down to one single feature。

 And then we we pass this feature to the stigmoid function。

 because the output of because the output of the discriminator is a single value either one if the discriminator believes that that the image is real or a0。

 if the discriminatory believes that the image is fake。 Yeah， domin。😊，Oh。

 is there a reason for these different activation functions。

 Not really just sort of in into it like instinctually， I know what will probably work best。

 So I just put that just put that in， but it will probably work。 I mean， I'm sure。😊，Actually。

 I don't know exactly。 You could test it。 But I， I'm pretty sure that even if you replace this leaky re with normal re。

 it'll work fine。 you could use sigmoid instead of tan。 Wait。

 could you use sigmoid instead of tanage。😊，Yes， yes。 you could use sigmoid instead of Tation。

 In that case， it would just change sort of the image。 Actually。

 I probably should have used sigmoid instead of Tation。 I don I'm thinking about it。 Yes， yes。

 I definitely should have。Because I think I normalize my image to be between 0 and 1。

 And the issue is that10 issue is between negative1 and one。 So I probably shouldn't have done that。

 That's a good catch。Anyway， but yeah， there's no specific reason。

 you just sort of try a bunch of stuff。 And then something will eventually work。

 And so and if it works well， Great。 if I mean， well， well as a relative term。 something will work。

 then you just mess up the parameters get it work a little better。 we get it work a little better。

 And then the paper deadlines coming up。 So then you're like， well， this is it。

 I'm just gonna I'm just gonna put the code into a zip file right to paper and be done with it。 Yeah。

 good， thank you。 I think I'm gonna try that at least the next time around。 next time around。

 I'm gonna test to see if that works better。 yeah， but again。

 discriminator takes in an image I'lls a single value generator takes in。😊。

Something it takes in a vector of that。 It takes in a random vector， and it outputs a image。

 a 28 by 28 image。Or in this case， a flatten 28 by 28 image because the because M this is so simple。

 Okay， so does that。Oh。Okay， so let me go through， actually。I don't need。

Let me get out of the slide mode。There we go。哦。Oh， okay， there we go， so。So high。

 so the latent dimension is indeed 100 batch size 64。 Remember what batches do。

 you basically you basically combine the combine the gradients of a bunch of different images together because training becomes becomes more stable in that case。

 you don't want that constant like random noise。 So if you have batches training becomes very much more stable a number of epochs you could choose any number in this case。

 well， actually the results I have are for I think epoch of 160 or something just because was short on time。

 but I think epochs of 300 or so works best in this case。

 but you'll still need substantially itll be it will be you'll need a GPU and it'll be like an hour or two training anyway。

It's， it's not a super optimized。 It's not a super optimized game network。

 but it's just sort of a very barebone someone。So we want to get a model a generator instance discriminator is we want to we want to use an optimizer for the generator I guess we I mean I mean in past I've given you guys sample code with stochastic gradient descent which would work probably also here but in general in practice the atom optimizer is pretty standard just people have found that it works it works better than others and then the parameters here correspond to different parameters for for the advanced optimization functions like you know we talked about momentum and stuff that's what this is for So play around with these values。

 the learning rate is really， really low just to make the training is slightly more stable again。

 play around with the learning rate and then the loss will simply be the binary crosscenttropy loss because we reformulated we fix。

saturation issue before， and so when we fixed the saturation issue before。

 it basically became very similar to the it basically became equivalent to the cross entropy loss we have seen 100 times before。

All right， so。Data， as far as data set goes。We could just load the data sets directly。

 We could load the M S data set directly， and。And the rest of the。

 and the rest of this is just for visualization。 Okay， so we have the discriminator。 We have the。

 we have the generator model。Now， the question is， how do we train them， right。

 Do we train them all at once， Do we train them one at a time， so。How do we train these things I the。

Is the question。 And in， in order to。Do that。你认嘛？Come on back here。There we go。So。

How we train this is actually pretty simple。We first trained the discriminator。 We got to。

 We got to We first make sure the discriminator is optimized。 Then we train the generator， okay。

Linking them together would yield。Unideal results。 So training them separately should work fine right now。

 because in order to train the discriminator， we need to get a bunch of random images from the generator and then to estimate fake or true。

 And then we need to get a bunch of random images from the， from the。

From the actual data set in order for for it to get real， right， with the generator。

We want the discriminator to stay to stay， to stay standard， right？ We want the discriminator to。

 basically。Know that the debate we want the discriminator to estimate that the model is saying we want the discriminator to。

 yeah， we don't want the discriminator to change while the generator。

 is trying to generate a new image， right， because if the generator。

 because if the discriminator is changing while the generator is trying to generate more realistic images。

 it just yields instability， right， the generator has to hit sort of a moving target。

 which makes which makes training the generator much more difficult。 So in this case。

 well keep the discriminator will keep the discriminator values constant。 And instead we give the。

Generator， we just generate some random samples。 We pass it to the discriminator。

 and we just use the loss function to determine whatever values of the generator should change。So。

For each。 So we're training both the models separately。 Okay。

 because the discriminator needs to get data from the generator in order to be trained so we can't have the generator trained changing and the data input data for the discriminator changing while this is being trained。

 It becomes unstable。 Sam thing in reverse for the for the generator。Okay， so how does this。

 how does this translate to code well。Very， very simply。Actually。Let me go back， yep。

How does this translate into code， It's basically we take the training loop for each of the training loop。

 We calculates the， we have a vector。 So for the batch sizes， we have a vector of。Yes。

 this is real labels that this is a real image and then we have labels for that we have sort of the ideal outputs for the discriminator if the images are fake。

 so we either have ones， a vector of ones or vector of zeros， that vector corresponds to the batch。

Okay。It's a vector because of because we have a batch。 If there was no batch。

 if we were doing this one image at a time， it would simply be a single one。

 and it will be a single0。 Okay， so what do we do， First thing we need to do is train the generator。

 which is， well we could do that we could do it reverse to。 But we could first train the generator。

 which is simply that we zero out the gradient of the generator，Have a bunch of。

 we generate a bunch of random inputs。We generate a bunch of images from those random inputs。

 and we put each of those images。Into the discriminator。And we basically set the discriminator to be。

We set the discriminator to be true。 Yeah， we， we put those images into discriminator。 Yeah。

 there we go。 We put those images into the discriminator。 We calculate the， we calculate the loss。

Between the true value and the。Yeah， we calculate， we want。

 we want the discriminator to output a one， but the discriminator hopefully is good enough to not output a 1。

 it will probably be fooled by at least some of the images。 So it'll output a 0 or whatever。

 We calculate the loss between those values。 We calculate the gradient。

 And then we optimize the generator。 Does that make sense。So the target for。

 So I want to just emphasize this。 The target when we're training the generator is that the discriminator outputs true。

Right， that's the target。 Now， if the generator isn't working optimally。

 then it will probably the discriminator will probably be good enough to output a 0。

 But that's not the target you wanted。 But that， But if it outputs a 0， the difference between0 and1。

 that will be the loss。 and then you will propagate the loss back into the generator network。

 And then you would optimize the generator network。Does that make sense？O。

Same thing with the discriminator， or slightly similar。We zero out the gradient of the discriminator。

 We calculate the loss。 We first feed the discriminator real images。

 and then we tell the discriminator you're supposed to output ones for those real images because these are real images。

 You're supposed to output a one。 And then if it doesn't output a one， there's a loss。

 And then we propagate the we have a loss there for the fake images。 Similarlyly。

 we capture a bunch of general a bunch of generated images。 And then。Kind of important。

Is to detach these images because you don't want the gradient to propagate into the generator。 Okay。

 you don't want to train the generator at this step。 So if you separate the images。

 then the gradient would not propagate into the generator parameters。 Okay， kind of important， so。

We simply get a bunch of generated images。 We pass that into the discriminator。

 and we tell the discriminator you're supposed to output a0 in this with these images。

 And then if it doesn't output the 0， there will be a loss。 And then you get that sort of fake loss。

 You average these two losses together simply because you have the same number of real images and the fake images。

 So you could average these two losses together。 You backproagate， and then you optimize。Okay。

 so first you first， you train the generator。 first， you， then you train the discriminator。

 and then you do a bunch of bookkeeping。 You calculate the epoch loss。

 you do calculate the images at each epoch and so on and so forth。 Okay， so for every 25 epochs。

 I mean， right here， it's just formulated So at every 20" epochs I capture some sample images from the generator。

 So we could view what it's looking。 Okay， so。What do we start off with。This is after。

 this is after 20 epochs， actually， And we see that after 20 epochs that the generator already starts input。

 starts outputting some。Some images that sort of look like digits， but also not completely， right。

 It's rough。I forgot to capture that at epoch 0 at epoch 0 is basically outputs just noise。

 So epo 0 outputs， noise at epoch 20， It starts getting something。 And then you see after a couple。

After 100，1050 epochs， it starts outputting some images that are that could definitely be。

Mistn for actual M this data points。 You see， M this images。 So you see。

 it's getting better and better every time。 So this is after 150 epos。

 If you run this for the full 300， it'll get some very strong results that you could put into the actual data set。

😊，Okay， and then if you look at the loss。One important thing， if you look at the loss， we。

 we want to look at the loss and see what does the law。

So let's ignore the generator loss for for a moment。 Let's look at the discriminator loss。

What is this discriminator loss， Why is it hovering around 50。Why is this sort of plateau around 50。

Any ideas。 Yeah， Ben， please。现在。一你。Yeah， that's exactly it。

 We want basically because because Az is an adversarial network。 So if the generator gets too good。

 then discriminator will have to get better。 But if the discriminator gets too good。

 the degene images have to get better。 So always， you'll sort of with again。

 youll sort of end up with a discriminator that hovers around 50%。😊。

It gets some of the it gets some of the inputs It gets some of the， some of the。

 it guesses some of the fake images correctly。 and it gets some。

 it guesses some of the fake images incorrectly。Okay， and that's really what you want。

And so so it gets progressive more difficult to to estimate the fake and real images and in fact。

 the generator loss doesn't mean a whole lot， but what we see is that even though the loss here stays relatively stable。

 we see that the generator actually gets far， far better at generating actual data points that belongs to a particular that belongs to the data set。

And actually， one thing one thing that's cool about the MIS is that especially with their earlier data points。

 you see getting very good at sort of， you see it constantly generating ones and stuff。

 like simple shapes， ones and fours And then after a while。

 you see it generating more complex shapes， like nines and twos and stuff because those shapes are more difficult to I don't know why。

 I guess those shapes are more difficult to generate so that so that those shapes only come up later in the training process。

Yeah， it's， it's hard to actually measure。 It's hard to actually measure when these shapes come up because anyway。

 I have to have a classification network and all of that。 But actually。

 that might be an interesting project。 That might be a interesting demo。

 Maybe I'll do that next time。 Yeah， don me。😊，I need better。Look the generated image。Likes。言ましたっ。

Is there is a benefit for the discriminator to be wrong。About。Then be real。I don't know。

 that seems like an open problem。 I mean， you in general。

 you don't want the discriminator to be too good or too bad。 You know。

 that's you sort of want to hover around that 50% far because on one hand， if it's too good。

 than it makes then even though we fix the sort of loss function。

 it still sort of affects the generator， like during the early generator training。

 it does make it harder for the generator to get even slightly good at at at。At generating images。

 right， So if the discriminator starts off perfect and then I mean。

 the discriminator starts off perfect， and the generator starts off basically at random。

 It would be very hard for the generator to get to actual image。

 even with like a large loss because it's because you're fighting against， it's like having like。

 you know， putting up a five year old against like an NBA player out of basketball match。 like。

 I mean。😊，It would be a learning lesson for the five year old。

 but it probably won't contribute much for his skill。 should just be dominated by someone， right。

 But it's much better if you ask someone at equivalent skill that they slowly make each other better。

 And eventually he works up to the NBA player， right， So I don't know if there's a benefit if。

 if the discriminatory is better one way or another。 But if you find a paper。

 let me know that's an interesting question。😊，Yeah please。Cl High， right now。

 we're not giving any consideration。Yeah。Yep， right now， we're not even considering the labels。

 We're just taking the data set as a whole。 And then if you want labels。

 we could talk about how to manage that in a moment。 But again， like just for here， data sets。Yep。

 data， data loader， tor shoe toes， where is the images？Images， yep， there we go。 Yep， there we go。

 Here we go。 So we from the data we're taking the images。

 and then we're basically tossing the tossing the animals。 Yeah。

 so all we're trying to do is represent the Mist。Thing the M this data set。 And then if we wanted to。

 for instance， represent sort of the M this5s data set and stuff。 we could do that also。

 It would just be slightly different。 We would just have to。

 instead of the code vector being a random thing。 we could add in a label like a one hot label to the code vector and then have it say you want to generate a5 when this label is supposed to be a5。

 And then， and then， and then at the same time for the discriminator。

 we would have to give it images of fives。 And so it would get better at at developing images of fives when the label is5。

😊，And we'll talk about that in more in a minute。Yeah， exactly。

 It becomes basically you just treat it as a separate problem。

 And how do you treat things as a separate problem in machine learning。

 You just add a slightly more dimension to the input space。 And then hopefully。

 the model figures it out。😊，嗯。🎼Yeah， so okay， before you go。 So a couple things I wanted to mention。

 okay， I'm gonna quickly， I'm gonna make this very quick。 So in the code。

 you'll notice I try to I try to avoid GPU training as much as possible。

 But as the models are getting more and more complex。 them onU isn't really useful。

 So I wanted to just toss in a bit about GPU training because you guys are going start your projects and you might need it So you could use Google coabab or cale or something that give you GPU models give you GP instances and all you really need to do for training your code on a GPU is simply first find if you have a GPU available to you。

 So Torch gives you this nice device function that tells you if you have a GPU available to you then you simply move the models to the GPU then you move the data then you move the data to the GPU and everything else is the same。

 Okay so literally it couldn't be simpler。😊，have to move the data。

 You have to move the models to the GPU， and。Everything worth much faster。

 And I highly recommend making sure you you could have a GPU at your disposal because because training these larger models becomes very。

 very slow and tedious without them。 Also， so just to finish off， our talks about Gs， Gs are。😊。

Haves have， have。Have developed greatly since。2014。

2014 was a seminal paper basically titled generative adversarial networks。

 that sort of made GNs very popular。 Since then this is a 2017 paper where they use GNs to create high resolution images。

 So not just celebrity faces， but the celebrity faces is important because really。

 in order to recognize faces。 you need this thing to be high resolution。

 And the way they train if you just try to train the again right from the start。

 it becomes very difficult。 like just flat out， do it do it the way I did。

 basically define a model and just train it that way。

 it'll take forever and probably not yield very good results。

 This paper actually found that one way to improve the training of the GN is simply to start off with a very small model that gives you a very rough image。

 Tra that。And then make the model slightly bigger and have it give you a slightly greater resolution image。

Trained at make it slightly bigger。 You give it a bigger。

 have a train slightly bigger resolution image。train that and so on and so on。 So basically。

 you're going from a small model giving a crappy image。 But still like， you know， related。

 you get a small model crappy image to larger and larger and larger models to higher resolution image。

 So this is actually a very common。 this， this is a very common technique。

 You see in a lot of difference machine learning networks now。

 But this is especially important in GNs in order to get some visually pleasing data。😊，嗯。

Cyclegan is was also a big thing， Basically that you wanted to。

 there is this thing called style transfer in machine learning。 And you。

 we saw it basically in the beginning of the slide。 I wanted to show。

 I wanted to paint the outside of the E E B building within the image of Starry Night， so。

How did So so doing that the term for that is style transfer。 And really。

 there's multiple different ways to do this diffusion models and stuff。 But one way。

 one way that works exceptionally well with Gs is simply the same idea that we just were discussing。

 We give again a particular input image， we have it learn we have it give a real image and and the style that we desire。

 and then we discriminate between the real image and the style that we desire。

 and the in the and the changed image and that de generator changed that to that style。 Okay。

 and the clever thing here is that not only is it。Not only do we want the do we want the generator to be able to change the image to the new style。

 we also want another generator to change the to change the generated image back to the original image。

 Why is that， Because if you don't have this step。Basically。

 the generator is gonna just gonna generate any random image。 It'll just。

 itll just sort of treat this as a random vector。 Itll treat this as a random input and just generate a random image in the same style。

Random image of zebras。 But because you have this second generator network that you wants to to retrieve the original image from。

 you can't treat this as a random image。 The random image information from the random image has to stay contained in the generated image。

 So you basically get the style from you get that style applied into the input image。 Okay。

 so that's a very clever， that was a very clever idea。 this was called cyclegan reference in there。

 you could check out the loss function there。 other things， Oh， one other thing。

 So sort of combining those two ideas is was a big paper stackgan， basically agan model。 But again。

 we learned that we oh。😊，Stack in， but basically， the idea here is we want to go from a text description to a image。

 So basically what chat E does effectively right So how do we do that Well。

 we take you put the text image， we give it to the generator。

 And then we give that then we take the text image generate a sample from the text image。

 we compare we discriminate between that sample in the input image， and then we output a1 or a0。

 And then this combines the other iterative training process that we saw earlier because first we generate sort of a rough image that's 64 by 64。

 a very low low resolution image， and then discriminate based off that。

 Then we train a larger generator to get a higher resolution image and a larger and a larger discriminator to better discriminate between between the generated and real images and。

And discriminate based off that。 So you have multiple stages of generation and discrimination。

 And doing that same idea you get you could go from a text text text segment to a actual image。 Okay。

 so that's largely how that's the basic idea behind how a lot of these large language models work。

 This is one of the。 This is one of the many， many ways that they train large language models。Okay。

 so many， many different uses。 there's a， there's a nice little pie There's a nice little Github repository of many different actual coding examples of GNs。

 If you want to check it out， that's the link to that。😊，嗯。And that's all for today。

 And so homework9 will be posted either by tomorrow or by Saturday。

 There's one problem that we're still working through。 The project descriptions have been posted。

 Caal infrastructuref is coming shortly。 again， one topic we just need to finalize that that contest and most importantly。

 have a good weekend。 All right， All right guys。😊。

![](img/2241c92767240d158c5643e5f0d4f6c2_9.png)