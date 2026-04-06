# 【全集】伊利诺伊大学-机器学习中的编程方法-中英字幕-1080P-p24-Lecture-23---期末复习--BV1Rww4zXE9a_p24-

啊。All right。W is so。Okay， so。Today's lecture。Today's lecture 25th lecture。嗯。

And I wrestled with doing some new topic that might be just interesting or doing a review。

 I think I settled after with the TAs， I settled on just doing a review。The material we talked about。

The second half of this course。嗯。I actually kind of enjoyed teaching this course because it really let me sort of。

On my p tour skills and like。really hammer in a lot of machine learning。

That I might not have been super， super comfortable with。 So， so that's funny。 I mean。

 I wanted to actually like start， maybe do a lecture or two on reinforcement learning。

 But then I would have， we would have to rush。 And I'm sure there would be a non a non negligible number of you that would like be upset by like just sort of introducing a topic。

😊，you know that really isn't going to count for homeworks or anything so I think what I'm going to do is I'm still going do those lectures just for my own sake and I'll probably put it on the ECEML site later on so feel free to check back periodically because I'll probably want to add more lectures just as a way to sort of。

You know， brush up on concepts， read review papers。 But for today's slide。

 I thought it would be nice to have just like an easy one。 go over some。😊。

Go over some problems that might be relevant in the midterm， might not be。

 at very at least the concepts will be relevant in the midterm and maybe field any questions you guys may have。

 And then， yeah， we could leave it at that， right。So。So， so today is a review lecture。 I mean。

 as I posted the skill set and everything on the website。 So the skill set is like everything from。

After the break on， I forgot exactly what that entails， but it entails deep neuralna。Let's see。



![](img/d1812935888244a3b444ad52f2e9d243_1.png)

Yeah， we have a browser here。Yes Sir。

![](img/d1812935888244a3b444ad52f2e9d243_3.png)

Yeah。Oh， Ju， what happens to your site。Okay， something has happened through this site。

 I don't got to fix that。

![](img/d1812935888244a3b444ad52f2e9d243_5.png)

I oh， god。Every day。Every day， I got a feeling someone made a someone made a commit that like right as I was coming here。

 I was uploading to the site。 and I noticed there was some extra garbage in my。😊。

So I got a feeling someone broke it。 Okay， I'll fix that when I get back to my。Well， but yeah。

 so itll be， it's everything from deep mountain and neural nows on。 Of course。

 that does not mean concepts from the first part of the course are you could ignore。 I mean。

 you still need to know what an activation function is， what different activation functions are。

 These things are cumulative。Okay， so please， please don't wear me。 Okay， please， like， you know。

I'm trying to， I'm telling you that the focus is going be on the stuff that we learned after Midterm 1。

 but concepts from before Midter1 are still relevant。That's how， that's how knowledge。嗯。So。那。

That's just so the way I like to do re review lectures is just， I mean。

 I could summarize things from previous lectures。 but， I mean， you have recordings of those lectures。

 So I don't really see the use of that。 Instead， I think what I wanted you to do is just go over a couple questions。

嗯。And if we have time， you guys could ask your own questions。But yeah。

 I'll just go over a couple sample questions。 So first one。Following two layer network。

 let's look at this two layer model。 if you， if you。If you remember。

 this is the two layer model we discussed in the lecture。

That was basically when we discussed the two half moons graph。We were discussing a wide， deep wide。

 deep network。 and it works because it combines a bunch of linear classifications， right。

 So instead of having a straight， straight division between data points。

You have multiple divisions between the data points。

 A second layer sums all those divisions together， and you could get something that's curve。So。

That's， so that was the point of so that was the deep neural of that lecture。

This was the code from deep neural nets， But unfortunately， it doesn't work。 What's wrong with it。

被上诉人。We need a nonlinear activation function。 Where， where do we need it。Yep， yeahep。

 we need a nonlinear activation function between these two。Between these two。

 between the calculation of these two layers， like。So。Right， so remember。

We need non linearity in between all the layers。 Why do we need。These that are already Dominique。

 but I'll if anyone else wants to repeat it， who is listening。Yeah，对对。Yeah， if you。

 if you don't put re in here。If you don't put re in here。

 you basically have you basically have this matrix times this matrix gives you Z， right， X equals W1。

 W2。Yeah， I mean， Z equals W1， W2。And in that case。

 there's no functionally no difference between W1 times W2 and just a large matrix。AW。

So because of that， because the network can't see that， because the network can't see that。

 you have to sort of find a way to differentiate between the layers。 You have to tell the network。

Mathematically， these layers are separate。 There has to be something that's separating these two layers so that the two weight matrices don't just combine on their own。

So that's where you need something nonlinear， Some nonlinear activation function。 re is a common one。

What is the value activation function。Who remembers what value is？Yes对。Right。Yeah， if x is positive。

 then you pass you pass it right through。 If x is negative， then you pass it through a 0， right。

 So you have that hinge。😊，Right there。 Hngecraft， yeah， so。

So you need some sort of nonlinear so you need some sort of nonlinearity between the weight matrices to ensure that they don't get multiplied together。

 Any other examples of nonlinear activation。Oho， sorry。

 any other examples of nonlinear activation functions？Sigm， good， Any others。Yeah， please。T0 H， yep。

10 H。 what's the difference between 10 H and sigmoid？Exactly， sigmoid goes from 0 to 1。

 That has that S shape。 It goes from 0 to 1。 T0 H goes from negative one to one， right。

 So T0 H is is basically for those times when you want to。😊，Add in a particular。

 you want to add in values， but you want to basically give the model。

 you want to give your the model the opportunity to flip the signs。 That's what T0 H is good for。

 Sigmoid is when you want to add some values in or you want to or you don't want to add some values in。

Okay， so you only want to add in some of the value the some of the values。Does all that make sense？

Okay。嗯。So。So yeah， so basically， we， you have when you need， when you have the， sorry。

 when you have the two layer model， you need to add some sort of non linearity somewhere between each matrix。

嗯。You need to add some sort of linear between each matrix。

Why is this not I have something there between those two。Oh， I know why。Okay， so。I'm gonna。

 I'm gonna take a moment away from review。This is something interesting。Our computers。

Our computer is linear。Our computer is perfectly linear。If I， if I give you a， I mean， well。

 inteure is probably， but integer is a discrete value。 really， when we say linear。

 we want to know that something you get a real and you get a real out， right。

 But a computer doesn't actually give you。 can't actually represent a real number。

An exact real number。There is a precision。 There is a bit off， right， why。对。Yeah， exactly。 Yeah。 So。

 I mean， the way we， the way computers work， we have the little floating points。 We have this little。

 this little formatting。 This is where're F 32。 I know F6 course standard not， but。😊。

I don't have space， so we have a sign， we have a particular exponent， and we have a fraction。😊。

And so basically， this is taken from Wiopedia， by the way。 So basically， we take this number。

We have a inure here。Particular in here。We have a sign here。

 and so this represents the number negative one to whatever this is。

 So if you see your then it's one， if it's one， then it's negative。That。We have two to the exponent。

 So two to whatever this inger is times  one points。This scratch。Right。So。That works。

I think there's error somewhere here， isn't there。If this is a fraction then this point1。

 And then this。2 to the exponent，2 to the。Wait， it's not one point， something， is it。

We could figure this out。これこれ。It was a Xona。 It was significant， yep，Oh man， as you look at the。



![](img/d1812935888244a3b444ad52f2e9d243_7.png)

I'mooming this off the top of my head。This is， oh，-127。 That's the thing I missed。 Yeah， that's。

I mean it with something。对对。You're right。Yeah， whoever said， it was2，1，27。 there we go。



![](img/d1812935888244a3b444ad52f2e9d243_9.png)

Okay， so。E into minus-27， two， y y， okay。So。So。What does this mean， This means that。

That computers cannot represent all real numbers， right。

 when we're trying to represent all the numbers。For instance， there is a tiny， tiny step。

There's a tiny， tiny step that we have to that we can't get through。 So for instance。

 float is4 to float 32。1。4 to float 32， if we w to actually go from negative 4 to the negative 38 to positive 4 to negative 38。

 you have sort of this。Continuous， you have these discontinuities。So。What does that tell us？Well。

 there was a very famous。 There was a very well known open AI blog post。

 I think it was published in 2017。 I want to say， which actually thought that。

 which actually identified this and actually said。

![](img/d1812935888244a3b444ad52f2e9d243_11.png)

That， you know， at the smallest scale， addition itself， edition itself becomes nonlinear。

 So what they did。Is they basically used， They basically trained a。Line linearar neural network。

 but had all the activation weights be very， very tiny。

Extremely tiny so that you capture some of this layered。

So the trick here is that you can't really do this with great Anan。

 Great Anan is all about sort of fake swings。 And sort of one thing you want to do is。

One thing that they wanted to do purposely here was make sure the gradients。

 like they wanted to make sure the actual weight values stayed around zero very。

 very and just changed by extremely small like  ten to the negative 38 increments right So what they did was they didn't use gradient descent they use what's called evolution strategies。

 I don't know if this isn't something I commonly used， but or have much experience with。

 but does anyone watch veryassium。Yeah， Bar Ta him is sort of like a science YouTubeber。

 He has like a lot of like math and science videos。 There's a great。

 there's a great video that he did。😊，A couple like two or three months ago。On these sand walkers。

 I don't know if you guys have seen those like big those big sort of weird sculptures that look like basically beasts with lots of legs that have sails and basically walk around the sand。

 I think it's from I think it's I think the artist is in Norway or something。So how he。

 so various Haan did a video on those and how he was describing how he designed those machines using evolution strategies。

 So evolution strategies in a very high level is basically the concept of basically starting from a bunch of difference。

Basically， it's an optimization algorithm where you have a bunch of different starting points。

 And then you iterate on each of those starting points a little bit。

 And then the starting points that perform best， according to some metrics。

 you let them have more children and the starting points that。Don't perform that perform less good。

You let them have less children。 And if you run this， if you run this。

 if you run this algorithm optimization algorithm enough the。

The optimal strategies will have more children and then basically you get sort of an optimal pattern。

That's sort of an alternative to gradient in descent。 There are all sorts of optimization。

Strategies out there。 But what was interesting was that open AI， you can't do this with gradientcent。

 but they basically use evolution strategies to train a deep， linear neural network on Enist。 and so。

😊，If they just did that with gradient and disscent。

 they sort of got an accuracy of 94% and testing accuracy，92%。 But if they did the。

 if they trained the linear network using， you know， these evolution strategies while。

Maintaining sort of very small swings of those。madeade very small swings and the weights。

The same network achieved a 99% training in a 96。7AC。

So all this is to say that it was a very interesting blog post。 But So the reference is there。

 feel free to go into it。 But all of this is to say that non nonlinearity is everywhere。😊，So。

In theory。You know， you， you don't necessarily I like I。

 you don't absolutely must have activation function。

 It's possible to make something work without that activation explicitly because our world is nonlinear。

 but。But the activation function makes it much easier。 And if I ask you on the exam， what's missing。

 you still have to say actually。Don't worry me。 But I just thought this was an interesting blog post。

 This is one of my favorite blog posts。 If you， like。

 it's a good thing to bring up in interviews because。😊，Because a lot of people don't， it。

 it's a good， it's a good conversation starter。All right， okay， anyway。

 So that's just side that that's just an aside。 But yeah， so with the original。

 with the original concept， the major thing we were missing was activation functions and you need activation functions to go in here。

😊，Is there anything else missing from this？When， when you would design sort of a network。

You werere designing。 Let's say this is for M this。 Sorry， let's say this is for M this。 This I。

 I copied this。I copied this for， for a different problem。

 But let's say this is for were wantanna classify the M this digits。嗯。What else are we maybe missing？

In the network。No。Oh perfect。 Okay， yeah， Oh， very， very。😊，Completely correct answer Patrick。 yeah。

 So if this is a classification network， you would want you would probably want soft effects towards end there。

😊，呃。Or it depends on if you're using the， yeah， as you said。

 it depends on if you're using the binary cross entropy loss function， which just takes in logics。

Yeah， either way， was， I wouldn't even think about that， but good point。Okay。

 so let's just talk about， let's just do some layer outputs。Problems。Alright。

 so let's say we're given a2D matrix。Iage。And dont know。 Well， yeah， let's say it's an。

 It's TV D matrix。And we have a particular kernel like so。We have these values stride， it's one。

 the padding of zero。No bias， no activation。What is。What is the size of the output matrix？

What's the size of that。We're applying the kernel we're applying the convolutional kernel to the。

To the2D input matrix。 So what's the size of output。All right。嗯哼。Any guesses。对有。Yep。

 the size is 3 by3。 You want to guess what the actual output is。So what's this value here？

Negative4 good。What's the， what's the valuelia。Negative， wait， negative 9。Yeah， so I so my。

What's the value？I guess so。嗯。Positive for you。Then。three， good。Okay3。对。啊。Yeah，大。Oh oh， yep。

 you're right。Not too bad， right？I promise I'm not， I'm not here to trick you。 Let's do。

 let's do another one。呃。Back fully。So I did。 I did。

 I know you guys don't necessarily haven't seen this， but。

I think you'll probably figure out what the actual code is。What's the size of the output， Or yeah。

 let's start off。 What's the size of。How many rows， How many columns， Let's put it out like that。

What is this doing？Why is it like that？The window还 just solve the window， yeah。Say kernelel。 Yeah。

 but I yeah， I always get confused because usually when I， when you do convols， you say kernelel。

 I always say when。嗯。Yeah， size of the window， right。

 The windows don't necessarily have to be square。So two rows by one column， right。And then。

And then we have a stride along each dimension of two rows or two positions by。For the why。

So how big would the output be。What do mean you need a different。Well。

 you don't necessarily need to worry about the other Colel， right。This is， this is just well， both。

 we want the output and the output itself。 But this is， this is separate from the previous one。

 So this is， this， this input is not the from the previous output。 So， yeah， so this is。

 this is just separate from。有。You want to give it a shot。Well， what size is out。

 but let's start off that。Okay， sure。 Why not。Yes， I agree。 I agree。 I should say that。 Yeah。

 I agree。 So what would the actual values be。8， no， I。1，8，9，6。You know， if I was smart。

 I would' have made that like 4，5，6，7。8ight，9。Oh， foright。Tray thing。 Okay， does that make sense。

So not too bad， right？You know， there will be， there will be。

There will be at least one question asking you what。Is the output。But particular。Layer。

So just make sure you know。嗯。All that makes sense。嗯。Okay， all right， let's see。

 Sho me on to the next one。Allright， let's do， let's do a little bit of a harder one。

I know you don't like this sunday。We have to a have to include a problem on parameter estimation。

I know。Right的。It's okay。Oh， I sure we are it。That's why we're doing in practice， though。嗯。

I promise this was already in there before you told me， don't like it。😀。😊，So， but we。

 but it's not too bad。 Let's， let's try it out。 We wan to。

 we want to estimate the parameters for a network。And I just created this network。

 It probably won't do anything。Real turn in real world， but。You know， it's something。It's something。

 So， so we just want to estimate the number of parameters。 We want to we well， for each layer。

 let's take a layer of by layer。 Let's determine the number of learnable parameters。

 And then we should probably determine the total number。😊，嗯。So I think that's fine。So。The inputs。

The input is a。3， what is it 3 by4 by4。2维。啊。Okay， so convolutional layer。Convolutional。

Or is there only one in there， there is only one in there。 So how many。

 how many parameters are there in the convolutional layer。贵生。Oh， I no。 I'm not the convol。

 I missed the batch normalization， sorry。National normalization layer。And I think that I say it here。

 that I say ba Nor 2D。No， I didn't。 but that is a 2D v normalization layer。Batuch normalization。

To the。O。So how many parameters are there in a batch normalization layer。

 What does batch What do we remember batch normal。What's the new2 mean。有。

Where there's three channels， right。休ちの。right。So how many， so let's say if there。

 if there was only one channel， how many， how many， how many learnable parameters in a basor。Sa得嘅。

Right， so， so there is the hair。 Let me pull up。Yeah， it has two parameters， yeah。Yep， there we go。

Yeah。Yes， exactly。 yeah， so there's two。 So with ba realization， there's two parameters。For each。

 for each。Let's say layer。A shadow。So the two parameters are the。Me， which gets subtracted out。There。

And the very。Which sortrt of compresses or extends the compresses or extends。

Opresses or spreads out today。So because we had two， because there are two learnable parameters per。

2D layer。And there are。There are three channels， so that means there are。3。Times 2。So， this is equal。

Does that make sense。So bachelor organization， remember。

 every balor organization simply simply calculates。

 bachelor normalization wants to basically center all the data points around 0。

 and it wants to get all the data points with roughly equal。With roughly equal variance。Okay。

 because we， because in practice。I'm not aware if there's a proof on this or not， but in practice。

 people notice that if you have data points wildly different variances， it makes training harder。

If you have， if you have data point， if you have data distributions that are all roughly equal。

 training becomes easier。 Does that make sense。Okay， so convolutional layer。La。So that's the only。

 this isn't really the only tricky part。So。How many， how many learnable parameters？

Are there in the convolutional layer。You think you got it Domin。对。OK。Okay。Okay。It's nine time。喂喂。Oh。

 yeah。 it's， it's yeah，27 times。Yeah， it's 27 times6， which is， tell me again。Very good。Alright。

 Well， yeah。 So so easy way to remember this is， I mean， I saw many most eloquently put it out。

 It was basically input channels。😊，Each input channels is connected to each the each of the kernels。

 right， So we have the number of input channels， all the weights that connect the kernels。

 then times the kernel size。So here we have a three by three， it could be everything really we want。

 and then times the output channels。Does all that make sense。Yeah， please。No， so， tell me so me。

Right， right。点。So thes the kernels have terms also。Yeah， here you got it， yeah。No。

 the convolutional layer is the hardest one。 in my opinion。

 is the hardest one to gauge the number of the number of。Parameterters for。 But honestly。

 if you remember。This number of， science kernel size， science channels。And。

What are other layers We don't We shouldn't。 We shouldn't stay die yet。 Okay， so max pooling layer。

Hopefully I really got it。So max pooling layer， how many parameters into pooling layer？Google一般。Yeah。

 please Patrick。Yes。Yeah， exactly。 It's zero。But the average pooling layer， how many， how many。

 how many parameters are in average pool。Also0。 Okay， fine。Yeah， he won't fall for it。 Okay， good。

 Alright， so， and， and finally， what was the last one linear layer。😊，Vinear layer。Pinard layer。

 How many。How many parameters in fully connected linear layer that I， I there a ba。It's not， okay。

 So if it's not stated explicitly， we're gonna assume that there is a bias term。Yeah。

 let's go with that。 It's not say explicitly。 there definitely is biaser， so。How many。

 how many parameters in the linear layer。I mean。That depends on the size output at the cooling layer。

Yeah。2 by two by。ちま。Thats this。I might， I might have wrong with my notes also。 So let's do this。

 I need to see this real quick。 So toba norm。 So we say with each input channel。

So then we have parameters。 I have a number of parameters。What was the input up was 4 by 4。

 So the batch normal just understand that。 So we still get。4 by4， then the convolution。

 What does the convolution doing。Coel size is three by three。Tride of one。3 by three is getting。

So what's the out， what's the size of the output at the convolution。Yeah，6 by  two by 2。

 That's what I have， yeah。Yeah，6 by two by two。And then。

What about at the output of the pooling layer。Yeah， it's by1 by1。 Okay， that's。That's what I have。

Yeah。And then， so。So now how many linear So what's the input。

 How many parameters are at the input of the linear layer。7even， wait what。Oh，70。 Oh， God got it。

 Yeah， yeah。 So outputs 10 units。 So how do you get 70。😊，Yeah， yeah， exactly。

 We want the size of the output， the size of the input times the size of the output。 So that's 6。10。

Plus， the number of icees， which is， again， the size of the output。And equals7。Right。Okay。

So all this together， how many， how many total parameters do we have？2，38。 Yeah。

 that's what I would to get。 That's whether I think， Let's check it programmatically。

This regard our own sanity。So I just wrote a quick function。So again， just let's see。

 batch normal where the number of features is three yep。Three channels， 2D。

 where the number of input channels is three， the number of output channels is six。

 and now kernel size is three， well it's 3 by 3， but I don't have these yet to 2D。

That's all makes sense。 then the pooling is kernel size of two， strideta 2。

 then the linear layer is6 to 10。Input is 6， output of 10。And then forward。

 so we get a total number of parameters of 238，That all works， right。

I that all that make sense to everyone。行。嗯。Those are are actual those are actual model parameters。

So the model itself sort of sets those parameters。So it's not just for each batch。

 you derive the mean and the mean of variance because you could it changes between batches right。

 so just the model you give the model the ability itself to to take the mean to basically shift shift the distributions as it sees。

So so， I mean， I I'm I'm sort of， I mean， it' sort of my fault why you're thinking the way you do you are thinking sort of correctly based off what I'm saying that。

 you know， ideally ideally， the argument is that if all the distributions are equal。

 then it trains better。 But in practice， also you could give the model sort of ability to shift the distributions around a bit。

 that also makes it train better also， So so just just being sort of stringent on mean0 and variance of whatever isn't optimal either。

 it's basically has to let the model sort of learn how each of the different features should be shifted around to combined well to get a particular。

😊，But it does， I mean， in practice it usually all sort of comes down to everything that is around the same mean。

 but it's not perfectly。So that， that little bit of variation is kind of important。

That's what people thought。嗯。So， good。Any other questions。No。嗯。Yeah， don't be afraid。

 Don't be afraid of the parameter resume。嗯。Let's see。Alright， what， What else do we got。

 network shaping。 Oh， this 1 I wanted to go over。 This is。

 there's a question like this on the sample。 There's gonna to be a question like this on the midterm。

 so。I know that。I just don't want anyone to sort of be scared off by it，嗯。Very classic。A problem。So。

Probably good idea。So。TheThe goal of this problem is simply to basically replicate a particular output function。

 given。Some。It was given some network。So the networks that you're given。In this case。

 the network that you are given is basically some layer that in our case， x is some real number。

 it's a single dimension input。W is a two layer， is a two hidden elements layer。

W2 is one linear layer that has two elements。 A is some bias。

 And then you pass it through activation function。 and then you pass it through another。Another。

 another hidden layer， another linear layer to get some particular output。So。Yeah， that works。嗯。Yeah。

 you probably pass it through another linear layer that has a single output。

 that's that's what I want。You pass it through another linear layer that has a single output。

 and you get some particular font。 Then you get some particular output。So this。

 this linear layer has two outputs。 This linear layer has one output。 It doesn't really matter， but。

Hopefully， all that makes sense。This is， this is literally just a linear layer that we've explored a whole bunch of。

And the problem is saying that we want to， basically。This， we want this layer。

 this neural network to replicate the function， X plus 5。So。I mean， we've discussed training。

 We've discussed all sorts of optimization techniques。But in this particular case。

We don't really need to train or optimize the or stuff， because。We're humans。Of our。

We have our massive pattern recognition of brains。 And we know that we could probably just assign some values to W 0。

 W1， and A to get this function。So all this problem is asking， what are the values of W1。

 W 0 and a that will give you the function x plus 5。And further。

 this sigma is not the sigoid function。I know notation。 This is like。How people do it。

 This sigma is actually， we just， we just is just sort of a generalized some at some linear function。

 And we just give you that the sigma is really。嗯。If we put re in there， it also looks weird。

 So I just left it。 I'd say one。O。Does all that make sense？Okay， so the question is。

 what should the values of W 0， W 1 and A B in order to get。A function that is。

So helpful here to remember。Is that value。Of 0 comma 5。Okay。So。That works。

So how should we approach this？Oh， that's just the standard form of re。 Well， I mean。

 Re uses simply means， oh， not 5 or sorry。Really excellent。X， X， there we go。对。😀Yeah。😊，I嗯m。Max of 0。

5， Wait to make sense。 I don't know why。 Okay， yeah， okay， so。Oh lo， so。

How should we play around with some values。Set x to 0。Oh， that's。Okay， I I， I like that。 I。

 I haven't tried that before， but I like it。 So let's assume X is Z， let's like assume。X is 0。

 x is 0。 then what do we want。 We basically want。Of。Equal to W1。Times。I'm gonna write R。

 I know it'll clear， but I we want R A is equal to 5， right。😊，And we know W1 is some sort of vector。

Like this。And we know， A is。Also， some sort of vector。 I w to say， Yeah。

 it is also some sort of vector。So。What could we do in this case？A is a two dimensional vector。

You plug in a few valuess。 So what you want to plug in on it。For W1 and 11 for A。So。

 this will give us。This will give us values， and this will give us。1，1 times。3，2。

 And I think this is。Tranposedse3，2。 So y， so then。This was transpo and that does give us five。

 That does give us five。Why not。Or there are a bunch of values that work， right， Why not？

 this also works。 For instance， if we put five here。We put five here。え。0 here。

 this would also work 1，1。Right。安个的。I'm gonna， I'm gonna I'm gonna leave this thread for a second。

And， instead of setting x to be equal to 0。Let's say， let's do the other one。

 Let's say set A to be equal to 0。 Let's set the， let's just set。Let's just， let's just。

 let's just simplify this a bunch。 Let's get rid of A。 Let's get rid plus 5。

Get the rid of the biaseses， right？We want W1 transpose1 is equal to value。Some， some matrix。

Like this。And W1 transpose。W1。Okay， so here's what we want。 We want this to be equal to。

We want this to be。 let's just say this one。 we want this to be equal to x。So。How do we do this？

X is equal to if x is greater than0。Or greater than or equals。 if x is greater than and equals to 0。

What do we want。We would like。W。Let's just， let's just， for instance， make W1，1，1。

What value of x would we need to put into W0 to get it to be equal to x？X is greater n 0。1，0， right。

1，0 will work here。1。0。Because then in this case， we really。Rue of。忘记。0。Times。So one one。

This is just equal to。X， if x is positive，0。Times。1，1。Tranpose。Which is equal to。Right。

 F X is positive。Ax is negative， though。If x is less than0。No what to see this。 Okay， I'm gonna。嗯。

X is less than 0。 What does value of 10 x be。Ralue of。1，0。X。Would again， be value。 Yeah。

 the value of。X 0。So then this would be equal to 0，0。Right， X disappears。How do we fix that？

Is there a way to get it so that X doesn't disappear when you pass this matrix through。

This through this ceelo。Yeah， please， be。第二。Yeah， yeah。 exactly。 So if x is negative。

 then if we make this negative x。So if we make this negative one， then this will be negative one x。

 So then this will be negative x。Which means x is negative。 So it will be0 up top here。

 But then on the bottom here， this would be。The positive value of x， right。The magnitude to x。Right。

 which is close， Which is close。 But the unfortunate thing is that we're multiplying this by the 1。

1 transpose。1，1 transpose， which isn't quite X。 This would still be the absolute value of x， right。

So what could we do here to get this back to be negative。OrWY。We do one negative1 for W1。

 So how does so if we do one negative1 for W1， then if x is negative， you pass it3 to value。

 it gives you the magnitude of x。 Then that multiplifies by negative1， which gives you。X again。

Does that make sense。You guys were。So。We're basically sort of negating this value function。Right。

We're basically just altering the altering the weights。At X。

 altering the weights for the first layer and then altering the weights for the second layer。

And basically， just getting around this rally function that only lets positive values pass through it。

Makes sense。Everyone with me。 Okay， so。So we have a general format for what we like。

You have a general format？So， we want。I shouldn't have eraseed that， but okay。F of x is equal to。W1。

1， negative 1。Times。Ralue。The museum。There was one negative one， also。Native one。Times X， right。

 But now we have this bias turn。 We want to get。Is equal to。Plus 5。So we have。

 I gave you an extra constant term。 that's also a matrix。Call a。

 So what should this A be in order to make everything work out。Yeah。Same thing， by instead。

 we put 5 negative 5 here。 So what does this mean， It means that。嗯。X is greater than 0。

 greater than equals to 0。 Then we have R。嗯。All of this。Would be x is greater than or equals to 0。

 would be value of all of this would be， this will be positive。 This will be negative， so。

We would have。X。Plus 5。The matrix x plus 5 times negative x minus5。So then this would be negative。

 I mean， this will be negative。 And if x is positive， this would be positive。 Therefore。

 this passes through and we gets。1， negative 1。And then we get。 So then this doesn't pass through。

 This does pass through。 Then maybe we get。X plus 5，0 times。1， negative one transpose。 then we get x。

Plus5。And same thing with the reverse， except negative signs everywhere。

Does that make sense to everyone？OK。Sort of remember that general format。

 There's a very similar question in the in the sample。

 There's a very similar question I going be on the midterm。 Okay。

 so just remember that general format。 It's not too bad。

 but this is more a problem of sort of understanding the activation function and understanding how neural networks might get around the activation function。

Okay。Yeah， please say yeah。Like， what do we have to show or。Yeah， yeah。 that's O。Yeah。Oh。

 could you just say for a peace5 solution， No， no， you have to actually just get the answers。 Well。

 I mean， it asks you。What does it ask。problem hand designing simple neural network assumed provide the appropriate weights。

 Yeah， okay， so it's asking you just to provide the weights。

 So you can't really put the conditional on the weights。 You have to give the actual weights。😊，嗯。

Yeah， yeah。 You have to actually give the weights。 And then。

 and then you just have to show why the weights are correct。Oh。

 how nice that would be if you could just tell your computer if。

 if the template is between these values。I mean， well， you could actually do that in Pyth。

 You definitely couldn't put layers like that， but you can't hear。😊，Yeah。

That's actually sort of the magic thing I was found about pietorrch is that it has， I mean。

 we went this was towards the beginning of the semester where I talked about how for every possible function。

 there's like there's like a list of gradients that that pietorrch has created。

 So like if you go through it。 like you have to things like that。😊，And seal。

 And then you have like some really weird mathematical functions。 like gamma functions stuff。

 And all of those gradients are in there。 So you could use all those functions in your neural network。

 I mean， I don't， you don't， I don't ever see a neural network with a gamma function。

 but I've never seen it， but I just sort of want to do it just because it's there。 anyway， that's a。

That's a tangent。 Anyway， any other questions。 Yeah， please。I mean， just。

 just basically what I did here， just to say that if you could assume W1 is this。

 you could assume W2， you could assume W1 is this。 You could assume W 0 is this。

 You could assume a is this。 And then， you know， if x is greater than 0， then， you know。

 if x is negative 0， then you could do out the whole computation and be like you still get a negative X mindset。

来。That's all that。 That's all closure。嗯。Yeah， you could。 You could。 You could show it either way。

Yeah。对。Oh。嗯。Yes， but then you would just show three conditions。 Basically。

 I think it still works with only two conditions。I don't think you necessarily need to。

I think about this。Oh， because it really function， Oh， you're saying if x plus 5 is positive。

 x plus 5 is negative。 And then you're saying， oh， if x plus 5 is somewhere in between or if。

Then you。Yeah， yeah， yeah。 Yeah， yeah。 yeah。 If x is so you would have。

 you would have to throw three， right， you would have to because if if x is equal to 0 and if x is between 0 and negative 5。

 do we still have to show that is it it's still x plus 5。 But that's easy to do， right。

 These it would be a mix of the two things。That works。I think that was。OK。O。Oh。

 we're running out of time。 Is there anything else。Okay， allright。

 let's just do a couple rapid fire transformers。 I actually times this out well for once。 Okay。

 so a couple three types of attention in the standard Waswae transformer。

In the standard Veswae transformer architecture， what are three types of it。

 What are the three types of。What are the three types of attention in the standard transformer model。

 The， the 2017 paper。 I know there's a whole bunch yeah， But yeah， this 2017 paper。

 Who remembers the three types of attention。Please man， yeah， it's you get else。Cross south， yeah。

Do you want help。Youre B， Dominique。Nt， yeah， nice，Yeah， mass is。 what does the mass。

 What does the mass attention do， Dominic， What does mass attention do。It was without。Yeah。Yeah。

It was more suggest so that like it wasn't。Training like way you wouldn。Yeah， basically， it was just。

 it was just not letting you create attention values to tokens that are further up the line that are in plus in。

 in time steps that are forward from the token。 So you've just masked half of the attention。嗯。Any。

 any， anyone know of any other types of attention other than those three in the original paper。

 Anyone could think of it。This is， this is well beyond the mission。 but just like。

I've heard interviewers ask this question， so I'm just wondering。Spare attention is a good one。

 Sprse attention。 Not every attention looks at every single tries to relate the， the。

Correlation between every single token。 And， in fact。

 doing that gets kind of expensive If you're context size， the context window size is like。

20005000 tokens， just calculating that enormous vector is kind of expensive。

 So there are other attention So a lot of the other attention attention mechanisms that came after this or sort of ways to compress the amount of values that you have to calculate。

 So one of those is a very， a very wellknow one is sparse attention。

 where it just looks at sort of how well this token relates to a few other tokens to the most probable other tokens。

 not necessarily every single one。Yeah， anyway， that's， that's a tangent。 Okay。

 so besides missing the encoder， what is the difference between the standard transformer model and a decoder only transformer model。

I mean， obviously， the decoder only model doesn't have the encoder。

 but it doesn't have something else。 What else is it missing。Yeah， Patrick。There the that。Yeah。Yep。

 decoder model has no cross attention because there is nothing to cross。 Yeah。

 so you're just sort of that， that whole area is just sort of。Pass through。嗯。

What types of tasks are encoder only transformer models good for？Yeah， please上位。Q classification。

 Yeah， classification is a big one。 Q And A is。Yes and no。 Q And A。

 It depends on if you want to generate。 It depends on if you want to。 Well， let me ask you this。

 what task are our decoder， our decoder only transform models before。等一个判序。Yeah， generation。

 So chat E， those are all decoder only models because you know you they want to generate text。

 So decoder only models are good for generating text encodeder only models are good for classificationifying analyzing text and then question and answer is a little bit of a strange task because it's sort of falls in between a both if you question and answer could mean you want to generate a answer like you want to hold drawn like chat E does you want to hold drawn out you want to hold drawnout explanation so that would you would be more inclined for a decoder only model or it could also mean that you know the question to answer is like four or like 10 or something if it's some discrete value that you could put a classification layer on the output up then an encoder model will probably work also。

So there's a mix of those。 I mean， I would try accept either one。Yeah， okay， so I think。

 I think that covers it。 We're out of time anyway。 So any last minute questions。Yeah， please。

But like I did that。欧 yeah。Yeah。快。Yes， I think I think you could make the argument that you could still generate text with encoder only models。

 Yeah， so so's not it's a bit squishy。 it is a bit squishy。

 Also like not every AI model is only encoder or only decoder。

 A lot of models are mixed between the two。 So very famous1 T 5 is both encoder and encoder decoder model because specifically because they wanted to build an AI model thats could do all the tasks。

 Well but the general rule of thumb is that if you want to generate text is harder to do it with an encoder only model than a decor only model or encoder decoder model。

 So pick your battles sort of the thing。 But in theory。

 could you could do either with any of them squishy。😊，Any other questions， Good question。

 though Any other questions。Allright， so the exam the midterm2 is on Thursday。 I won't be here。

 I'm traveling， but your T As Ne would be here。 Make sure you keep plugging away on your final projects。

 I think everything is working。 Some hiccups of Cago。 but we got it all sorted out。

 So that should be good。 And I'll see you guys next week on Tuesday。 All right good luck， guys。😊，Hey。

Yeah， please。大き。一口。InIn class we we taught both the encoder and decoder。

E is like the image like you have a big image Well， the encoder here， let me show you is。



![](img/d1812935888244a3b444ad52f2e9d243_13.png)

W welcome。

![](img/d1812935888244a3b444ad52f2e9d243_15.png)

Its about those three like in decor。At attention， like。Really， like， I get encoder。Previous。

Ss like him like。The image one， like you have a encoder that shrink down。

 and then you have decder that。 Yeah， yeah。 But I mean， you've seen the。

 but you've seen the encoder before What I don know how it works。

Let me see if I find the lecture again。 I know， I'm not pretty sure， but。

 when you were talking about image， you have an in decoder model。

I because all you talk is about lecture mentioned in lecture 20。

I sure it was in the transformer lecture。 Okay， here we go but。Yeah， there you are。So this， yeah， so。

 so this is the， so this part is the encoder。 and this part is the decoder。 So， yeah。

 so you could have both of them together。 You could have one or the other。 That's fine。 But you。

 I mean， you have both an encoder model that just takes in text and just turns it into something same dimension as input。

 but just some other。😊，Just something processed， some process information。

 and then you have decoder model， which again takes the input。

 but processes and actually tries to give you text that output。Does that make sense。I see。

 But then how do you encourage the classification。have the same size of。 Oh， then you just。

 if you want to do classification， if you have an encoder only model。

 then you just put like a linear layer here and just compress everything down to one。

Or what encode are we doing like what does encode mean I mean， what does I mean，s encoder。

 it just means it's processing something right， So it's like looking at the text meaning like。

 you know， they're talking about men and， you know， running or something， something about athletics。

 you know， it's just sort of trying to understand what what the text is referring。And encode that in。

Okay， so its based on the functionality we wanted to achieve。 We just do some。Operation on the。Yeah。

 exactly。 Yeah， yeah， yeah。 So yeah， yeah， Okay， So that's the thing that was confusing you。 Yes。

 So if you wanted to use this for classification， you would still have to。Oh， there we go。

 You would still have to put a like a layer here Like you would have to put a linear layer here similar to you know。

 there's a linear layer and a softm layer here， right for like generating tokens like you would if youre。

 if you have an encoder only model， you would still need a linear layer here to to give you whatever。

 whatever you want。 like if it's a classification， you would want linear layer plus softm if it's。

You know， question and answer， like actual number sort you would want that Also， something。 Yeah。

 linear layer also， and the decoder。As。what's a dec。

 Why can the decoder just like do some operation matrix n Well people have seen people have seen that the decoder does do that right people have seen that the decoder。

 you don't necessarily need an encodeder E they have decoder only models but the encoder decoder but the two things together become relevant when you're trying to。

 for instance， like translation when you want to translate English when you want to translate like Chinese English you would put the Chinese would put the Chinese text towards into the encoder it would sort of process it and give you sort of the meaning in numbers of that text and then you would you would use the decoder to generate the English text So you would get sort of the meaning that you want from the English text you would use encoder to generate that meaning and then you would feed it into the decoder into decoder generate one word at a time what the English text should be or like question and answering。

 if you would have the encoder like you would put the question into the encoder and then you would use the deco。

to generate the answer so that you didn't absolutely need it。 No， I mean。

T has shown us that you could get away a lot with just using the decoder， right。

 But also like there's a lot of research that shows that know having both together especially when you're a resource constrained。

 I mean open AI isn't resource constraint They could do trillions and。

 you could really overcome any problem you have if you have just an insane amount of computing power with you right。

 So don' choosing a good architecture because less relevant when you have like like billions of GPs training your models。

 But if you don't have that。 you have to be smart about choosing the right architecture。

 then then it could make sense that to use the encoder and。😊，So， that's why。

And what is the attention doing。Attention is just sort of relating。

 This token is related to this other token。 And then we're just like going combine or separate tokens that are related。

 So that's all attention is doing， like。The boy， who was very bright。Like SAT on the bench。

 They just sort trying attention is just started trying to process the language to say， okay。

 the boy， I'm gonna to add in some information to Mark that he's bright， that he's intelligent。

 So that's all attention is doing is combining tokens and separating tokens between that。Yeah。Okay。

 so what does it do really specific， like in the matrix？Like how do you do the operation it's just。

 it's just the query key values something to do。 Yeah， yeah， it's just the weights and the query key。

 like it's just the。嗯。You just change the number in the matrix somehow。Yeah。

 it's just the weights of the matrix change， right， because you multiply each of the。

 you multiply each of these things by weights， right， so。When you have lots of weights in there。

 as you're training it， it just changes the weights and then sort of based on the weights you know。

 things happen。Okay， and self。Why related to itself。Yes。

 self attention is just like when the query and key and values are all from the actual input。

So the relating input was the cell， like say there are five words in the input in the because those five words was the cell。



![](img/d1812935888244a3b444ad52f2e9d243_17.png)

And and crowd attention is like when you're。