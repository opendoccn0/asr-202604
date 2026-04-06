# 【全集】伊利诺伊大学-机器学习中的编程方法-中英字幕-1080P-p12-Lecture-11---PyTorch神经网络模块与优化器--BV1Rww4zXE9a_p12-

All right， so。嗯。Thank you for coming。 The weather is beautiful。 So， yeah。

 I wouldn't have blamed you if you guys wanted to just be outside， but。😊，We can't take the projector。

So we have to be inside for a moment。 Allright， So it's shorter lectures today because we've sort of been circling this topic。

For a while。 So now it's not to formally introduce it because when we get to deep nets。And。Yeah。

 basically when we get to deep nets and all the good neural network architectures， transformers。

 all of that， it's going to be really， really， really annoying to calculate the loss gradients by hand and do all of that。

 right so。You know， this being we're engineers who are supposed to use tools as much as I would。

 as much of a good learning experience， it would be to force you guys to implement a transformer without pie toch or really anything other than dumb pie。

I'm not that cruel， so we're going try to use we're going to learn some of the advanced tools。

 So when we get to that point， learning those things won't be so bad。So。

So today is just the Ptorrch NN。t module library， we're just going to go through some examples of what it is and then of how examples of how to use optimizetheizers it provides。

 which are very similar to what we've been doing so far。And then， and then just yeah。

 and then just a standard recipe slash example on sort of a more advanced classification that we talked about last。

So。Let's go on。 So recap， we have a data set with endpoints。

We have a model with some learnable parameters data。 So when， that's a good， that's a good thing。

 when we talk about when you read papers， usually they didn't know all the learnable parameters。 I。e。

 all the weights with the term theta， right， This data is a set of all the weights in the model that can be adjusted。

 So it's not an input。 The inputs cant be adjusted。 The inputs are。😊。

The output is just whatever the model spits out based off the slopes and biases that exist in the model that have been trained so far。

 Okay， so that's theta。 So the model is， we say the model is simply a function of theta。

That takes in a input X。And then， outputs。系。Output， why？And actually， using my。I want to use T here。

Because I used。That。For for the actual targets that we train。嗯。Then we， of course。

 have a loss function。This， by the way， in case you guys were wondering， well， the the。

 the actual number is the actual， the actual。Thing in latex。 this is an actual symbol in latex。

 It's called E， L。 Also， I've in latex。 This is just a sort of a latex advice。 There's a。

Set of symbols under the Math cow library， so it gives you sort of fancy fancy letters。

 it stands for math calligraphy， so that's how you get this sort of fancy cow。

I don't think this is standard， the L is standard for the loss function， although it's common。

 but we say the loss function is a particular function that takes in a model。

Consisting of parameters。And optimizes it， given some targets。There we go。 That's what I wanted。So。😊。

the learning algorithm。To the learning algorithm。To update the parameter values using the loss function。

 the。Creating the sense is called。Is called the optimizer。So we have three different things going on。

 We have a model。 We have a loss function， and we have a particular opt。

And those are really the only three things we need to define。 I mean， the the data set。

 presuming the data set is already defined and formatted for us to get a actual neural network model。

So。For example。Maybe put this on a separate slide。I wish they allowed you to have difference。

Have different sort of slide types or different monitors， because like。As a notebook。

 that looks good as a fragment， but anyway。Well， my screens at home， it looks good as a fragment。

 but then when you come here， the resolution slower。There was。Anyway， so again。

 in logistic regression that we talked about last time， we have a data set D。 I'll change this later。

 which is， well， I'll change it something targets。Consisting of。Ones and zeros。

 So I should say really， this is binary logistic regression。And then we have a model F 0。

 where or F of theta， where F of theta is simply the model trying to output the probability that that the model outputs something equal to one。

That the probability that the targets。Of I is equal to one。嗯。And in。

 in the case of the logistic regression， we use the sigmoid function， which， again。

 is one over one plus E to that linear。That linear per parametric model。

And the parameters theta of WB are simply any real number。Okay。嗯。Are elements of real。

 Why is it real for。Why did I do real for？I'm do that。So the loss function may be， okay。

 so last time we talked about multiple loss functions。

 The loss function we could be either binary crosscenttropy， As I put on the side。

 Why did we not use mean squared loss for， for logistic regression。members yeah， please。Yes，Oh。

 perfect。 So yeah， exactly right。 So we we ran with logistic regression。

 We ran into the issue where we had something like this。 We had a sigoidal function for the loss。

 So the issue is that， you know， if if the model guesses correctly， I mean。

 the loss is very close to 0。 So that's good。 On the other hand， if the model guesses incorrectly。

 the loss is close to one， but worse， the gradient of the loss is close to 0。

 So it makes optimization difficult。 not impossible but very difficult and not ideal， right。

 So that's why we use a ocentroppy， because it gives that little hinge loss。😊。

That little hinge loss where if you're correct， you have pretty much a loss of 0 with a gradient of 0。

 But if you're not correct， you have a ever increasing loss that increases the further off correct the model is。

 right， That's what we really want。So。嗯。Good， so binary cross entropy。

 we defined it as so we could define this further with logistic regression。

 but we don't really need to。 at the moment， we could keep it like this。

 And everything will work out just fine。 And by the chain rule， we obtain the。

We obtain the gradients or the partial derivative with respected weights。

 the gradient or a partial derivative with respect the device and use a learning and use gradientcent descent with a step size and with some particular step size or a learning rate of alpha。

So that was our formula and it worth pretty well。 The only issue is that it was a little tedious to code up。

 right， So it was a little tedious to follow it up。 So that's why the Torch N N model。

 the Torch N N library is very useful to us because it makes things a little easier to code up。

 So before we get to that， let's just review a little bit about objects and classes，😊，A class。

A class。 This is most of you know this from object oriented programming。 I of curiosity。

 you guys do objectiented， you guys do object oriented programming。 and what 2，25。

 something like that。2220， do you use， do you use Python or do you see。C plus plus， okay， allright。

 well， so it's mostly the same， mostly the same， although Python plays a little looser with the idea of classes and inheritance and stuff like that。

😊，But you could， you could keep we're not going be doing anything to advance。

 so you could keep the same idea。So。Clas is a collection of attributes and functions。

 Attris are the little are the little actual variables inside the class that you know。

 define the class。 For instance， if you had a class of0， one of the attributes。

 E variables might be radius， something like that。😊。

And then you have a bunch of functions in that class， which is， again， if you had a class of zero。

 I mean if you had a class of circle， then a function might be area that returns pi R square。

 a function might be circumference that returns to pi R。

 that sort of thing right so you have a class collection of literally variables， attributes。

 we call them attributes and functions and so or methods I should say。

 and the methods are just functions that are specific to the class and a objects。

Is an instance of the class。 So same way when you call a function， when you call a function in C。

 you're calling， you're creating an instance of that function on the stack on the stack in the operating system。

 same thing here encoding when you're create a when you create a when you when you create an object of a particular class。

 you are creating a physical thing， right， the class is sort of a map。

 But then the object is the actual location。 The actual physical thing that that map describes the actual particular map。

 Okay， so so the object is an instance of a class And。😊，Separate objects might， I mean。

 the reason for this is because separate objects may apply may have separate functions， right。

 So again， if we have a object of the class circle。

 one object of the class circle may have a radius of one。

 One other object of the class circle may have a radius of two。 That's why we want different circles。

 right， different physical things。And so unique to Python， not necessarily。

You can't remember C plus plus。 did you have self。And C plus plus。He had this， though， right？Yeah。

 this。 Okay。 so the same thing。 Yeah， like you， I use， you know， it's amazing。 I。

 I still use rose every time I need to use a programming language。

 I like literally put rosetta code on one screen to just relearn the syntax of that of that programming language。

 So so in Python， you have this self identifier， which literally tells the。😊。

Tells the function that or tells the function or whatever that you are referring to yourself。

 you are referring to a particular value that is in this class。 Okay。

 so it's kind of important because without it， the function won't know， won't automatically assume。

 for instance， if you say if you say return pi times radius squared。

 It won't know you mean the radius that is in this class。

 You have to say return pi times self dot radius。Okay。

 that's that's that I always found frustrating with Python because you end up self。

 you end up with self like just everywhere， but you know， to inches on。So。Using the self keyword。

 you， you access the attributes and methods of the particular object in the with the class definition。

 of the particular object that you are in。Okay， and also you have you have the in method that is a reserve name for Python classes。

 That is basically the constructor。 It just runs when the new object is created。

 So when you say x equals a circle， X equals a new class circle。 then when you create it。

 that's where the in method comes into play。 you could you could omit it。

 but typically you want to actually use it to define whatever attribute to actually put a default value to the attributes you have that you need to define。

 Okay， so that's just the constructor。 All right， that's just a of that's just a bit of。

Bittter terms that most of you are probably familiar with in general， already。

 even if you're not familiar with the particular。Even if you're not familiar with the particular names。

 you'll pick it up。Okay， so。The N N do module class is the base class for neural networks。Okay。

 so for all the four neural networks and more broadly。

 the trainable models that are found in the torch N package。So a NN module is simply a function。

 simply is simply implementing a common function that people use often in machine learning。

 This is like re， linear rectified linear unit right or sigmoid， these functions， these things。

 these functions， they call them modules in Hrdot NN。Okay， and。The R。

2 methods and the two methods that you should pretty much always implement。

 I don't think you have to implement them。 I want to check on this。 I don't。

 but you much you pretty much do always implement them are a constructor， which is。You want to。

 when you create a neural network， you want to actually tell it what functions go into the network。

And the forward class， you want to actually save the calculation， right。

You want to say what the calculation is。 So again， in mentioned it specialifies a constructor and。

And of course， you guys know about inheritance。 So when when in it is called the first call the super dot in it。

 which is specifically to the NN module class， which you guys will almost never。

 you guys probably don't need to worry about。 This is useful if you're actually making like a unique type of neural network。

 then you can modify that。But。You but but when you call in it。

 you call a constructor where you define a neural own network。

 and then you also implement the forward method， which implements how the model actually processes the inputada for the forward pass。

 And as we know， once we define the forward pass， then torch itself。

Constructs a computation graph that will be used to calculate the backward pass as well。 right。

 That's the beauty of sch。 You only need to implement the network in forward in the forward motion。

 and then it'll take care of everything that you need to do when you do graph propagation。 Okay。

 so for an example， An example， we did polynomial fitting。Two lectures ago， three lectures ago。

 So let's try to do that again。 Third order polynomial regression。 And in this case。

 we have F is equal to a times X Q， B times x squared， C， X and D。And so。

The trainable parameters are A， B，C， And D。 There is one input， right， This x is the same。

 So there is one input x。And what output。And so trainable parameters Ab C。

 so we could write the corresponding NN module class as follows。

 simply we have a NN module that is third order polynomial。

 We write this NN module to inherit the functions from the NN module class。

And then we specify the learnable parameters。So remember how before we basically said the weight is。

 is equal to a torch shot tensor。 and then we。It is equal toch torch test sensor。

 and also we specified that requires gradient is equal to true because we torch to keep track of the particular of we wanted torch to keep track of the computation graph。

 starting from those weights。Things become easier。 So instead of doing that。

 we could simply specify that we could simply specify some attributes and say simply that the attributes。

The attributes are， we first call the constructor of the N N module to initialize sort of an N N module。

 And then we could simply say A， B，C and D are attributes of this class。 Okay， are parameters。

 I should say。Premeters。That makes things a lot simpler。 And also。

 we didn't necessarily need to make A， B，C and D separate。

 We could have simply put four four here instead of instead of random one。

 but this is just for visual clarity。And so all that we're doing in the init is basically we're saying we're basically initializing。

 they torch that NN constructor， this allows us to get access to all the good methods that are in torch that NN。

And there are a lot of them， basically optimizers and stuff， which we'll see in a moment。 And we。

 and we'd say what the parameters for this model are。 And then finally。

 we need to tell how those parameters are connected to each other and to the input。

 And so we have a forward。A forward pass。 And so forward is a reserve name in Ptorch that basically specifies that。

The output is simply equal to the parameter， the attribute itself self that a times x cubed。Plus。

 self dot B， the attribute， self dot b times x squared and so on。So。And then we， of course。

 return out。 So this is the our whole model。Okay， not too bad。嗯。And so this is our class。 This is。

 you should say this is， yeah， this is our， this is our model that is a third order polynomial model。

 So we want to initialize a new instance of that class。 a new object。

 So we simply you guys are used to this。 We simply say variable is equal to whatever the class is。

And then you have something and then you list out the attributes and in fact here we know that each of the parameters is initialized to some random number between 0 and1。

 and in fact you see print A。A， B，C， and D are all in random numbers initialized to0 between 01。

 and the prediction is simply equal to the model times the input。 Okay， so the。

 the important thing here is that you don't have to specify forward。

 when you simply pass a input to model。It assumes that you simply are calling the forward function there。

And so that makes things kind of nice。 It makes things clean in the coding sense。

 that all you need to do to actually get the output for a particular model is simply say that model input。

嗯。Yeah， also。So。It's never going to harm you one thing it's never going harm you to put self into these these definitions。

 you don't necessarily have to， you don't necessarily have to pass in self into the actual into the actual methods in the class。

 but if you don't pass in self into the method， then you won't actually be able to call on attributes inside the class okay so。

I've never been happy with this。 I don't think I don't think C does this， right。

 C that you don't have to keep passing in the pointer to that。 Yeah， this， right， Yeah。

 that' so this is one of the weirder。 like this and the whole white space delimiting is some of the weirder weirder choices of Python。

 but。😊，They do this because in theory， they do this because of security。 And so if you don't pass in。

 then you could still have functions that are just methods that you could call that are included in the class。

 but。But not necessarily have access to the class attributes。 And so I guess it's a security issue。

 I've never saw I've never seen the point of it。 But you know。

 every language has its own idiosyncrasies。 We just have to live with it。Yeah， yeah。 it is。

 So why don't you just do that。 It's very frustrating。

 I then I really wish another scripting language other than Python like one。😊，Yeah。Althoughello。

I can't think of many scripting languages。嗯。Yeah， I can't think of anything off the top of my head。

 anyway， that's a whole ramp for another day。All right， important things to notes。嗯。

Important things to know there we go， don't make this fragment， make this a。嗯。Self parameter。

I needed。 Oh， I just said when it as self not needed。

 basically if you want to have a method in the object that doesn't have access to to its own attributes。

 you can use the self parameter。 there's some other there's some other like little edge cases where you might not include the self parameter。

 but almost always people include the self parameter。

 So I just I mean that's I just make it part of the functions whenever I'm writing this。

 I just put self everywhere。And then the model the model parameters are specified using the parameter class。

 yep， we cover that and automatically collects all learning parameters Oh and yeah so one of the nice things about the and then the torch down the library is that you can list out all the learnable parameters by simply saying model dot parameters and it will list out all the possible parameters so for instance here we just print out the learning parameters and we get the four learning parameters we see。

哎。嗯。Yeah。And I know this isn't how computer programming works。

 but I really do wish they gave you the names of that，They usually don't， I mean。

 I don't know any language that would do that， that should be a feature or some language。Okay。

 so let's work through an example。 Well， I mean， the polynomial， the polynomial case was good。

 but let's just work through another example， namely the logistic regression module。 So again。

 we have a particular logistic regression that has a probability that a target is equal to one。

 given by one over one plus e to the negative linear expression。😊，So。We have。

 we could write the code as follows。let's do that。 We have a particular weight。

 and we're assuming a single input X。嗯。One or more。 let's assume one or more。Over here。

 So we simply say that we have， we simply define a dimensionality to the input。 And in this case。

 I'm saying n is equal to one。So assuming that we have an inputs。

 then we want to define a sigmoidto function that has。N weights and a bias。So that's what we do here。

 when we have， when we want to include when we want to create an object。

 we simply include pass in a parameter that is the number of inputs in。

So we pass in a parameter number of inputs n and into the in function， into the class constructor。

 we simply call the torch datata NN constructor just to get the methods。

 all the nice little methods that we need， especially parameter。

 and then we simply say that the self，This the W parameter is simply a parameter that is equal to the number。

 that is a vector， equal of size。Effector of ones of size n。可以。And then we want a bias。

 which is also a parameter， but in this case it's simply a vector of size one。

 and we initialize it to zero。We can use Rand。 We can use whatever。 but we'll just do it this way。

And then we want to define a forward function。 We want to define what the actual model does， right。

 In this case， it's fairly obvious but。Sometimes it could be less obvious。 So when we define forward。

 we simply say that the forward， the forward pass is equal to。That's not needed。

 that was debugging it's simply to forward pass is equal to1 over one plus torch1 plus the exponential to the negative self do w times x plus self do b。

And so this is， again， remember， this is the vector。

This is the vector multiply that we need right this is， yeah， this is a matrix multiply。

 vector multiply， same thing so that everything gets summed together。

 W all the W Xs get summed together and。Yeah， and everything works like that。

 So when we have a particular。 So when we create a object in this case。

 we're creating an object of size 1， we're saying that there's only one input。

 We simply pass in one to the logistic regression class。 createate a new object。

 We say the input is some random number。And the output is。Is the output is the actual function。

 The output is actual neural network， which is simply this forward pass。So output。

 y is simply when we say output， when when we call the class and then it passes in an input。

 it simply matches it to this forward pass function。and then， and then I just included a bit of code。

Qu。Pts。This in the two plot， the logistic function we just defined。So again。

 we're just doing x values or equal to the linear spacing between negative5 and 5。

And then I'm just passing in the X values into the。

Into the log the into the model and then getting the Y values out and then getting the。哎。嗯。

So one interesting thing。 Well， interesting。Is that the X values， let's say I want it。

 Why did I do that， Why did I do that view， So let me。

Let me print out this might be helpful for you in the future。

 so I'm going to belabor this point a little bit。I'm going to print out the x values there。

And I'm going to print out the x values here。 So initial x values is simply a tensor array。

And X values is， again。Oh。I was， I was like， what's going on？Actually。

 I'm going to print out x values at 0 and then x values。Is that's what I'm doing。Okay。

 so one little thing is that。The reason I did the view there is that when I refer to a particular value in the tensor。

 it gives me a scalar object， right。That makes sense。 I have a array。 I defined it an array。 I said。

 I want the zeroth element of the array。 I get a scalar objects。That's all well and good。If I。

 for instance， want。A。if I， for instance， want to pass this in。2。This function。

 this function does a matrix multiply here。Okay， it does a matrix multiply。

 And so if if the dimensions don't match， then it will complain。

 So because because you're doing a scal at times a vector here， it did not。

 high towards should not like it。 So I had to。Basically。

 reshape this scalar into a vector and then pi torch would accept it into the。

 into the vector into the matrix multiply。 Okay， so nice little trick here。

 that's a nice little trick that you could use in the future， when you want to just。

 when you want to do a matrix multiply。 But your'。But your but the high switchch is ballking at it because it it doesn't like scrs to work with it doesn't like using scrs with with the matrix functions。

 Just use the dot view parameter。 And in this case。

 I made it a two dimensional vector where the last dimension is equal to one to match the。

To match the size of W there。Okay， makes sense。Nice little trick。 You guys will see it eventually。

 So you guys will get that。 You guys will get such errors eventually。 So when you do。

 hopefully you'll remember that little this little slide。Okay。

 so we have the ability to define a neural network。 So what do we need next， we need a loss function。

 right， We need to describe how we want to optimize the neural network。 What the objective is， right。

That's why it's also referred to as the objective function。 We want we need to tell the network。 Oh。

 actually， we need to tell the optimizer，5 of5 apologies。

 We need to tell the optimizer how to change the parameters to get the desired output。

 to get our desired output， so。With loss functions。There are， we could define our own。

As we have done many times before， but。The nice thing about torch is that you have。

 you have a lot of different loss functions that are implemented as classes。 Okay， so， for instance。

 N N that means squared error loss is simply the y minus T squared。 to sum of that。

 That's N N that means squared error。I mean， you could do that yourself。 You could define。

 you could define the loss function yourself， or you could use this nice little function。

 get on with yourlay。Across entropy， all those other good functions are there as well。So。嗯。So， as we。

So I mean， I hopefully have been consistent with this is so one of the reasons I usually use the term T of saying why instead of saying why to describe the output of the data to describe the labels of the data is because。

We have the name module model。 We have the inputs are named input， and usually the ground truths。

 the ground truths I。e。 the actual labels and the data sets。 those are named targets。 Okay。

 the labels and the data sets are the ground roots。 and usually they're called targets。

 That's what we want our model match。Makes sense。And then， of course。

 the loss function object is named a criterion or not， of course， but it is named。

 It is referred to criterion because it's simply， I mean， that's what。That's really。

That's how that's， that's how we want to optimize our model。

 That's the criteria we have for improving our model for training it I。e。 So I。e。

 the crion who we'll use to train our model。 That's what we refer to as a loss function。

 So it could be something very standard means we are a loss， binary cross entropy。

 or it could be something completely complex。 something that you're doing that you completely made of yourself。

嗯。And so we define the loss function。 We define the we define the。Predictions as the model inputs。

 this is actual what the model gives out。Right， add a particular for a particular set parameters。

 And so the criterion is simply the loss function， given what the model is currently giving out and what the target。

 what the model should be giving out。嗯。And then this will be used to backproagate that loss function。

 as we've seen before。So， so let's looking back。 we have towardsr shot N N。 we have。

A particular x inputs， some zeros。 We have a particular。Why。We have a particular y。 Oh， sorry。

 We have a particular。 In this case， X would be the predictions。 In this case。

 I'm gonna rewrite this， actually， predictions。Targets， and so this would be。Predictions。

How was that， okay。Veryary。Okay， hopefully that makes the code more readable。 I'll update it。

 I'll update the website when I get back。嗯。So， we have a。

We have a set of we have a set of criteria functions。 So， for instance， mean squared error loss。

 we have many different options for mean squared error loss。

 And so we could either have the loss be the mean of all the data points of all the of all the little losses。

 It could be the sum of all the little losses， the sum is what we've used pretty much constantly throughout this whole thing。

 or it could be none。 you could just get the loss for each particular data point。

 So for each of these points， we could we print out if for instance， the mean squared error loss。

 We want the mean of all of that。 The difference， the mean difference between 0 and1 for four values is of course1。

 if we want the sum a loss between4，0s and 41s。 the differences of course4。

 or if we want each particular loss， the difference is one for each particular data point。

OkayMake sense。 So that's the useful thing about these about using these loss functions that are predefined in the N。

 N do functional library and N N in the N N package， I should say these are all。

 these are all abstractions of N N N N functional。 The nice thing is that not only do you get mean square error loss。

 you could play around very quickly with different options。😊。

Right without having to go up and do a whole bunch of coding to try to test a different way。嗯。

So now that we have a loss function， we need a optimizer。

 And so that's the beauty of the torsch data。 often packaged。 Basically。

 we have all sorts of optimizers we can choose from so。

The big one that we've been using pretty much constantly throughout this course is gradient descent。

 also stochastic gradient descent， because we， because we。Because it's a variation。

 we always we usually define the parameters equal to we usually randomize the parameters。

 so schasticity， gradient inscent。So。So this gradient descent usually implements usually computes a gradient over a subset or mini batch of data。

 We'll go over batching a little bit more later on。 but the long and short of it is that previously。

 what we've been doing is calculating the losses for the entire data set。

 we go through every point in the data， calculate the losses。 and then。And then change the。

 change the training parameters based off that， right， which is fine。

 We've been working with data sets of like tens， couple hundreds at most。

Doesn't really affect things。 But now imagining your data set has millions and millions of。

 millions of data points。Right， if it has millions of data points。

It would be stupid to actually calculate the loss for every single data point and then change the gradient base off that。

 would it would a tax or computer because you would have to store the entire would have to store the entire data and memory。

 not a good thing， especially for some of the larger data sets。

 some vision data sets are on the orders of terabytes。It's hard to even download them。

 can't really keep them all in memory at once。Right， so in order to， in order to。

In order to counteract that。The idea is that。You have a large population。

And you want to determine something about the population。Well， you could go through and do a census。

 I。e。 get that I。e。 ask every single member of that population for that piece of information or。

You could get a good subset 10% of the population have that then fill out the survey and then be like。

 you know， a big enough sample size。 is probably reflective of the population。 So， right。

So that's what stochastic gradient descent is。 That's sort of the idea behind。

 that's sort of the idea behind mini batches is that you just。

Group pieces of data together and calculate the gradient all at once。

 And you don't have to calculate the gradient for the entire data set。

 You have only calculate the gradient for a subset of the data and just sort of assume that this。

 whatever you calculated is represented or close enough to what you would have gotten if you included the entire data set。

So we're going to go over that a bit more， especially when we discuss deep nets and the image data sets。

 because this becomes particularly hard when your data set is large。

 So that's pretty much when we' discuss it， but。That's the reason。

 That's the reason why satochastic gradient descent is the way it is。

It's because it basically assumes that you don't use the entire data set to calculate the gradients。

You assumes that safe assumption anywhere outside of a learning setting that's pretty much guaranteed。

 You won't use the entire data set to calculate the gradient。

 and it assumes that you calculate the gradient for batches of data at once。Okay。So。

 so the pros of this again， I mean， I think I explained。

 pros of this is is faster than gradient descent because you're not going through the whole data set。

 Again， standard gradient descent assumes a whole data set。

 This ca gradient ascent assumes subsets of the data。 That's again。

 it won't be perfect there will be some variation。 but itll be， it's usually good enough。嗯。

And one of the other pros， the theories behind the pros is that if you have sort of a you have a storcchastic gradient calculation。

 you ideally won't get stuck in local minimum。Is that necessarily always the case？Not really。

 I don't know。 I've I've I've been really found it convincing that schasticity helps you avoid local mini all that well。

 I think you usually just want to have different start seedss。 that that helps you far more。

But for some networks， I guess it might help。And then and what the other issue is that， of course。

 convergence becomes an issue because you're only calculating gradients or subset of data。

 and your gradients won't be the same。 So it will be hard to convert on a single universal minimum。

Okay， because there won't be a universal minima because you'll have different minima or different subsets of data。

 so you'll probably hover close the close to the universal minima。

 but you'll just like bounce around a lot。O。The other， the other useful thing， we discuss momentum。

So there are lot of， there are a lot of improvements that you can make to optimization。

 as we discussed in the primal optimization lecture。So momentummento was one of them， right。

 We have a option。 We want to avoid the gradients。 We want to avoid optimize We want to avoid the gradient turning on a dime。

 right， It just hurts us for various reasons that we discussed in that lecture。

 So having a term that remembers the previous gradients and incorporates the previous gradients into the current gradient calculation that was useful。

 So that so having momentum is useful， which is included in the standard gradient and optimizer。

 There are other useful little things that are included in the optimizer， For instance。

 having a weight decay is useful in the optimizer， because you could。HaBecause having a weight decay。

 all the， all the idea behind weight decay is simply to lower， to decrease the weight。

 to decrease the learning rate， the more。Epochs or the more iterations you do。that's all。

 that's all the idea is that the more iterations you do， the closer to you get to the minima anyway。

 So maybe it's useful that as your program goes on， as you train longer and longer and longer。

Maybe we should just decrease decrease the learning rate。

 even if you're not sure you're close to a local minima or not。 But the idea is that what。

If you're training for a long time and you're still not settled down。

Maybe it's cause you're bouncing around the local minima too much， right。

 So it usually never hurts to have some form of what you decay。Just have something。

 just have sort of a upper limit that， you know， I've been training for 100 iterations。

 I should be close to the minimum right by now。 So I'm just gonna to include a weight to that sort of decays by a half every 100 iterations。

 And then eventually， if I keep training it， hopefully it will it will that instability that you get from having too large of a learning rate will eventually disappear。

Right， that's sort of a guarantee， right， Over time， even if there is a instability beginning。It'll。

 It'll eventually disappear if I train long enough。嗯。Other improvements， L2 regularization。

 we discussed。There are all sorts of things you could go through the documentation for hours and discuss all the all the little optimizer improvements that you can enable。

 But what that's for another day。 But the major ones that we discuss are included the major ones that people use with stochastic gradient descent are momentum weight decay。

Regularization， the different types of regularization， more than L just L2。

 L1 and other types of L regularization are often used and。Yeah。

 you could enable this all with stoastic you could enable this all with with the optimize。

That's the usually。And。The more important thing。 and unfortunately。

 I don't think we'll get to it in this course， but there are many other optimizers that are useful。

 such as。Atgrad and at。 So all of these are adaptive gradient methods。 Again， similar to， again。

 similar to weight and K， but they're adjusting the learning rate using other， other heuristics。嗯。

Especially Adam is pretty much。I wouldn't say that a good。I don't know。

80% of the papers I read pretty much just default to the atom optimizer。

 A lot of these use are basically based off the same ideas as normal gradient descent。

 but they have a bunch of other。Advanced learning methods。

 advanced heuristics to adjust learning rates and things like that。

So there's all sorts of optimizers you could use。 Let's actually go in and try to use it。

I should say。 So， for instance， all you need to do。

To have an optimizer is simply to in to create a optimizer object。And you need to。

 you create to optimize our objects by saying。By inputting in the parameters of your model。

 the learning rate or the initial learning rate， if you're using some sort of weight decay or momentum。

 these things change。 So you have an initial learning rate。 You have some momentum value，3。99。

 I usually use 3。90， but it's fine。 And and you have some weight decay values。

 which should be very small。 The weight decay should usually be very small。

't don't put like 10 or anything in that。 thatll break it。 I've done that before。So yeah， yes。追い立って。

Do we always have to reference？そ wait。You have to always reference like L R equals。 Yeah， LR equals。

 I don't think yeah。Actually， this would be。I'm actually， maybe this might be a good。B。

I'm actually curious to see if there is a default learning rate。嗯。SGG。Yeah， optimizer。

I don't think there is a default learning rate。 Okay， I think， I think LR is a required parameter。

 yeah。I'm pretty unless someone correct me if I'm wrong。

 But I think LR is a required parameter no momentum and weight decay or not。Yeah。Yeah。

 but you should always say LR equals momentum equals that's one of the things I do approve of in Python compared to C and C plus that you could specify the particular inputs。

Okay。So learning rate adjustments。How you determine a learning rate。

I can't give you a recipe for that。 That's one of those things that pretty much you'll just have to experiment and determine for yourself。

 It's very natural to have a default learning rate you'll always go to like1。

 E to a negative3 is something I always start off with。 But really， depending on the data。

 depending on the model， these things could change。It's this。

 this the best thing you could do is if your're。Loss， if you try learning rate。

 if your loss isn't converging， try lowering the learning rate。If your loss is going down。

 but very slowly， try raising the learning rate， so you should always try to plot your loss。

 You should plot your loss and then just look at it and see what's happening。

 and then you'll learn how to adjust your learning rate。

 There's no real standard standard formula for that。Okay， so we've got。

 we have all the necessary components of， of creating a。Machine learning model， using T at N N， so。

We need to， so。Before so we need to initialize model。 we need to prepare our data set usually。

 we'll assume that the data is prepared， and we need to define a loss function in optimizer。

 We need to we need to create that object also。 So create a model， create loss function。

 create optimizer， make sure data set is prepared。 And then with all of these things in hand。

 We simply zero out the gradients in the optimizer。 We pass the。

We either pass the entire data set or batch of the data set into the model to create predictions。

 we calculate the loss。From the criterion。 And then we back propagate and perform a gradient descent update by using optimizer that step。

 This is a key thing here。 Oops， this is a key thing here that basically changes the values of the parameter。

Prameter。And then we and then you should always， I mean， this is optional， but not really。

 you should log your actual you should log your losses just to see。

 you you should minimum log your loss values just to make sure your model is learning and try to determine if there are options you can change in order to make it learn better。

 So let's， let's practice with some， let's practice with some。

 let's practice with some example data namely。We have some data here。嗯。We just generate some data。

 sorry。We generate some data here。 So what are we doing here。

 We're just generating some arbitrary data。 We're having a bunch of positive cases and a bunch of negative cases。

 we're going to do a classification problem that we've seen in the last two that like we've seen in the last two lectures。

 So instead of using SK learn， we could just。Use the random function and generate the labels like so。

嗯。And， of course。The data here is centered on one negative 1。

 The cluster here is centered on one negative 1。 The cluster here is centered on negative 1，1。

With some variation， because we're using Torch shot RA。So that's the data we have。

 And we want to classify based off of it。Okay， so how do we do that well。Oh， and by the way。

 these are just helper functions to plot and to plot the data and determine the model accuracy。

 This is actual data。Okay， so we wantna， we want to actually build a model to classify this data。

 Come on。Yes， okay。So how do we do that well。We to we want to build a logistic regression model。Oh。

 we want to build a logistic regression model using the logistic regression class that we built a couple sides ago。

 Just jump right back to it。Right， nope， that was too far。 There we go。

 We have this logistic regression model that's literally has all of this。 You get。

 you pass in some dimension to the data and you get and you get a sigmoidto function for a for1 over1 plus E to the w times x。

 whatever the whatever the number of inputs is， whatever number of x is。

 times the number of parameters of W plus B。So we'll use that logistic regression model。

And say we have a two input model， makes sense because we have a two input model Florida to data that we're trying to match。

嗯。So we create that model too， and then we create a particular criteria。

 namely we use the binary cross entropy loss。 Again。

 this is literally the same as a function that we've discussed in the prior lectures and simply we do the reduction and we say instead of doing the sum we'll do the mean。

 it doesn't make a difference between sum and mean。 Well。

 it usually doesn't make a difference not for us here。 sometimes it can。 but。

But we'll just say we want the reduction to be the mean of the binary cross entropy loss for all the data points here。

And then we define a learning rate， one each then I give two， higher than I was started with。

 but that's what it lets it worth， and then we define an optimizer， Torrsch to optimum。

 stochastic gradient descent， we give it the actual parameters in the model and we give it the actual learning rate。

Nothing else。 Okay， Basically， all the optimizether needs in the beginning is the model parameters and the learning rate。

Okay， and so before we do anything， right， we have the actual objects that we need。

 But we're not actually changing the parameters or anything。 We are simply。We simply created a model。

 right， We created the optimizer and loss function， but we haven't really computed anything yet。

 So when we actually look to see what the model is predicting right from away from the start。

 we see that it's predicting sort of a division that goes from a division between between basically negative values of one and positive values of one。

😊，That makes sense， right， Why does that make sense， It's because。

If we go back to the actual initial。Class we defined earlier。Waits， wait here。

We define this parameter as basically， having no bias。And positive slope for each of the inputs。

 right。So if we go back to what the initial guess for the model is。

 what the initial guess for the classification is。No bias。Cented on 0，0。Oose。Why do you do that。

 Okay， set it on 0，0， and then positive slope M is equal to one。Makes sense， right。

 So this is our initial guess， probability of a positive class。 This is our initial guess。

 And our initial guess is pretty terrible。 It's pretty。

 pretty got off I think I'm pretty sure this is the worst possible learning rate we could possibly get。

 Okay， so how do we train the model。 That's， that's the question。😊，嗯。So。

How do we train the model well？呃。We could。Use no momentum。 So we'll use no momentum， No weight decay。

 none of the advanced stuff。 We'll get to the advanced stuff in a moment。 But for now。

 we just want to train the model and using the very standard accuracy。 A very standard options。 Okay。

 so we have a little piece of code。 Now， don't fret。 Most of this is plotting。Like。

 90% of this code is plotting。 But the important part is right here。 Okay， we have the model。

 We have the crerion。 we have the log model。 We have the optimizer， same as we defined before。

And so what do we do， Well， we need to have a couple that we need to define the number of iterations we want to go through。

 and we need to just define how many， how many data how many data points that we use that how many data points we use for every calculation of the gradient。

 Okay， We could use the entire we could use the entire data set or we could use some subset of the data。

 It's easier just we're using some subset of the data set right now。

 just to demonstrate this to demonstrate what you could do。嗯。So what do we do。

 We zero out the gradient for the optimizer。 We take some subset of the input data。

Some subset of the input data and use it to， predict to calculate some predictions。Using the model。

Okay， so then the predictions that we calculated。We calculate the loss。

Based on the labels that they had in the data。And then what do we do。

 We calculate the backwards propagation。 backward we back propagate， sorry。

And then based on the back propagation， about propagation， we do a step of the optimizer。Okay。

 so notice that we're not actually giving the optimizer the， the loss function itself， right。

 The optimizer doesn't care。 What happens when in back propagate， remember。

 there is a grad FN variable， theres a a gradient variable with each of the parameters that when you say loss that backward。

 that variable gets populated。Right that variable gets populated。 So what the optimizer sees。

 we created an optimizer。 The optimizer is simply an object with that that is simply an object that has a list of parameters that it knows it needs to optimize and what it sees is that it goes through each of the parameters and it sees the gradients in each of the parameters。

 and based on the actual gradient in each of the parameters， that numerical value。

 then it updates the value of those parameters。😊，Okay， so that's actually kind of a clever thing。

 right， because we are entirely separating out the loss function with the optimizer。😊。

It makes it very， very general because the gradient itself using the computation graph is just the number。

 The optimizer is looking， and it's all it's looking is at that number。

 no matter how complex your loss function is。 And believe me， it could get very， very complex。

You don't need to encode that。 You't need to program that into the optimizer。

 All the optimizer at the end of the day cares is it sees a couple numbers and the gradient。

 it sees a couple numbers for a gradient。 And it says， okay， based off these numbers。

 I think I should modify the parameters this way。 And I'll modify that。

 And then we just go through and do the loop again。Okay。

 that's the whole point of computation graphs of defining the loss function separately。

 of defining the optimizer separately is to make this as general as possible。

 as as general as possible。 This is， I think， one of the reasons that pietorrch is more used than tensorflow。

Because Tensorflow does combine these things in a lot of， in a lot of cases。

 It does combine these things。 You don't necessarily have to。

 but Tensorflowlow has very nice raper functions that allows you to implement a deep network with like only a couple lines of code。

 That's wonderful。 But it also takes away your ability to really did to really mess with the engine。

😊，So pi towards is trying to balance that by saying that， okay。

 we don't want the coding to be too cumbersome。 We don't want you to actually have to implement the gradient at every turn。

 right， That's the whole point of computation graph。

 But we also don't need want you to have to rewrite the optimizeomizer if you decide to use a weird loss function。

Right。So it separates out these things。 And so all you do， zero out the gradient。Calculate。

 calculate the predictions， calculate your loss。Calculate the gradients。Optimize。

 and just do that for a bunch of iterations， okay。So， if you do that。If you do that， escape。

Out of curiosity did I no not for this one。 Okay， that's okay。 for the next ones， I was better。2。

If you do that， you guess something that's closer to the classification。Right。It's not optimal。

So you get something that's closer closer to the classification。 Okay。

 so something that's much closer to classification， though。

 I will admit this is not necessarily optimal。Right。It's close。

 but I would guess the optimal solution should be more like that。 Okay。

 so what do we do in this case， Well， we have to use some more advanced features。Of the。

 we have to use some more advanced features。 So what are the advanced features we could use。

I'm sorry。Forting， weight decay， wait decay。嗯。Oh once that。Yeah， why is this not， Oh。

 I know why it's up here。Okay。Go back。 okay， yeah， okay。

 So we have to use some more advanced features。 So what are the more advanced features we use。 Well。

 the obvious one that we discussed during prim during during the primal opt is momentum。

 Moment is a beautiful thing。 It seems to always help。 I can't think of a case where it didn't help。

 So why don't we try enabling it right。 So again， instead of rewriting a whole bunch of things instead of doing a calculation of momentum and everything like I've done in previous lectures。

 Well， we're just using an optimizer and we'll just tell the optimizer。

 Turn your momentum put it put it at 099， that's fine， just turn it on。 Okay， so if we compare。😊，So。

 we could compare。And if we do that， we could look at the two different options。

 This is without momentum。So， again， not the perfect， not the perfect classification。

 not the worst classification in the world either。 but it's not ideal。

 But then you go and see with momentum how much nicer that classification is。 And the model is much。

 much more sure， right， So logistic regression doesn't have a margin。

 But you could see that the actual sigmoidal function。

 The slope is now much greater than the absolute value of the slope is much greater than it is in this case。

 because you see that transition that transition area is much smaller。😊，He。And also。



![](img/4a4013938a9453344bb0125578b83ced_1.png)

Also， one of the things that's sort of nice or sort of interesting to see is that with without momentum。

 the loss sort of decreases very， very standardly with momentum， it's much more chaotic。But。

With momentum， the decrease is far greater。The decrease is far greater initially。

 and then its sort of starts oscillating， oscillating here without momentum。

 the decrease is very gradual。 Okay， so I'm sure if we ran more iterations。

 we might be able to get a better classification， but momentum gives us a good classification and very few iterations already。

 right So why not use it。😊。

![](img/4a4013938a9453344bb0125578b83ced_3.png)

![](img/4a4013938a9453344bb0125578b83ced_4.png)

Okay， so there are other options that you could use。 For instance， you could use the weight decay。

不不不不。You could use weight the A。 So again， we'll go。 We use momentum。 We have momentum now。

 and then we。Can now with momentum， we'll turn on weight decay。 We'll turn on weight decay。

 See how that changes things。 So all we need to do turn on weight decay。 Again。

 we just initialize the weight decay variable。So let's see。 we turn it on。And。Then， we get。This。

 okay， so with weight decay， the loss actually， actually， I would say the loss function improves。

 the loss improves。 It becomes more stable and actually， the accuracy goes and becomes more stable。

 But you guess sort of a loss of a loss of certainty of the classification with weight decay。

 which actually might not necessarily be wrong because you have values here。

 You have values on both sides。 So maybe you don't want the， you don't want the。

The slope to be so great。 It's hard to know what exactly the perfect answer is， both of these。

Both of these relax to almost the same accuracy， although this accuracy is slightly higher with weight P K。

 So if accuracy is your only goal， great， but。Might not be okay only go。 either way。

 weight decay does change things。 So could we improve this even better， well。



![](img/4a4013938a9453344bb0125578b83ced_6.png)

We could。 I'm gonna。Oh。So we could vary the， we could vary the。We could vary the。

We could vary the momentum。 Actually， we did this。

![](img/4a4013938a9453344bb0125578b83ced_8.png)

What's oh。

![](img/4a4013938a9453344bb0125578b83ced_10.png)

Oh， we just vary the learning rate。 I think that's what was this learning rate， learning rate。全国い。

weight the K。 Yeah， we went over to wait the K。I think this was just for varying the training parameters。

Oh， this， this is， I think we， this is just a exercise to vary the。To vary the momentum。

So instead of choosing a 099， you could choose anything。 So point， for instance，0。5 and。

Did it actually go。There you go。嗯。Oh， man。 Jupiter notebook is killing me。Well， you guys could。

 you guys could play with this at home。 Also， the major， the major thing to consider is that。

Doing the things this way， It just makes things a lot a lot easier。 Okay。

 so feel free to go through change the learning rate， change the actual other parameters， momentum。

 momentum weight decay L2 regulars。 I mean， could you could try L2 regularization。

 although I'm pretty sure in this case。 It won't I'm pretty sure it will make a lot things a lot worse in this case。

 But feel free to experiment with that。 And so。😊，That's good。 The one thing， Oh， I remember why。

 So the one thing I I will say is that this。Is't ideal。

 And so a lot of the reason for this schasticity is the fact that we chose little subsets。

Of the data， right， when we choose little subset of the data。

 we the calculated gradient is gonna be different every time。

 And so you're gonna to get sort of this， this randomized pattern， which I would like to point out。

Is not the worst thing in the world because we are dealing with very small changes and loss。 This is。

 this is a log plot， right， So this sort of this jump is basically it's jumping between01 and 0。

 Okay， so not that not， not that bad， but。

![](img/4a4013938a9453344bb0125578b83ced_12.png)

![](img/4a4013938a9453344bb0125578b83ced_13.png)

The only hard thing。Is that over here， we had to do a lot of work to actually gather those little those little subsets of the data。

 Okay， so this work to prepare the data set and stuff， even that's too much work for us。 Well。

 it's not too much work。 but it would be nice if there was a library to do all of this for us。

 And that's what we'll discuss on Tuesday Tuesday。😊，Okay， so that， I think is that for today。

 have a good weekend。 Home 5 to do Monday。 And then we'll talk about the Ptor data management on Tuesday。

😊，😀Yeah。😊，And yeah， just have a good weekend， enjoy the nice weather while it lasts。All right。

 thank you guys。

![](img/4a4013938a9453344bb0125578b83ced_15.png)