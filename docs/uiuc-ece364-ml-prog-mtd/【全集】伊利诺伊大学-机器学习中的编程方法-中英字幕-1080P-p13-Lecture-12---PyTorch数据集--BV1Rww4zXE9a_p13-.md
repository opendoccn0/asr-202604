# 【全集】伊利诺伊大学-机器学习中的编程方法-中英字幕-1080P-p13-Lecture-12---PyTorch数据集--BV1Rww4zXE9a_p13-

All right。How's everyone doing？It'Such such a beautiful day。 It's a chance to be inside。

We should have like outdoor classroom。Like a nice little projector set up with a big screen that comes out of the ground。

 That'd be cool。That should be somewhats senior design project。嗯。Anyway。Okay， so today。

 today we're gonna be talking about。 So today is the second part of basically using the quote unquote Toch fat N N module。

 So last time we talked about optimizers。😊，嗯。We talked about optimizers。

 We talked about basically up until last week， we were pretty much doing all the gradient optimization stuff ourselves。

 Codont thought ourselves。 You know， we could。 we started out calculating the gradients。😊。

Then calculating the step size， going through different optimization， step functions。And， you know。

 that's good。 It's good。 We did that。Because， you know， we have to know how these things work。 right。

 So next step， we said last week， we said， okay， if we there's this nice little library torcht N N that allows us to。

 whoa， Okay， let me back up a little bit。 The next step was， of course。

 using torch to calculate the gradient themselves， right， That's the next step。

 We could first do everything ourselves， basically use pi torch for very little。 we just calculate。

 we know the function。 we know the we know the function。😊。

And we calculates the great answer of that function。 And then we calculate the change of parameters。

 all of that ourselves。 We don't even need pie force for that。 We could just use。😊。

Dumb high or something for that。 That's how everyone did it。15ish years ago， right。

 then the next step was we're using pi tos to calculate the gradient because， again。

 some functions it becomes tedious to constantly calculate the gradients or some， as we'll see。

 functions could get very complex and calculating the symbolic solution to to a complex function。😊。

Is not fun， right， even if you have the chain rule， even if you have the computation mass。

 it's still a bit of a tedious process。So enter pie torch， we use。Like， we use loss。

 that backward calculates a gradient for us， but we still manually set the we still manually set the parameter steps and the parameter functions and all of that。

 A。 Now， then we go， and last week， we introduce the optimizer， the optimizers。

 the To shot and N library。 and specifically， we talk about optimizers。 So with optimizers。

 we don't even really need to。😊，Think about optimization functions。

 We don't need to think about momentum。 Well， we need to think about it。

 but we don't need to program it in ourselves。 We don't need to program in momentum， velocity。

 all sorts of different weight decay， all these little things。

 We don't need to program in ourselves are nice little handy functions that pi to will give us furthermore。

😊，As far as designing the fitting functions， we don't really need to do that ourselves。

 We just put it into a class， right， We don't really need to calculate， okay。

 the input gets put into like this function that gets put into this function that gets put into this function。

 All of that。 every single four loop。 That's that's a lot， that's a lot of work。

 All we do is design a network we design a， we basically build a class that describes that network that initializes all the relevant parameters。

 initializes that tells that a defines what a forward pass through that network look like。

 looks like。😊，And then you connect that to a optimizer， and optimizer will。

Do the same thing that we've done。 It will calculate the gradients。 And furthermore。

 it will adjust the parameters itself。Right， that's the beauty of that。

 So we don't even need to out adjust the parameters ourselves。 We just we just attach our。

 We just input our parameters into the optimizer and optimize like cool beans。 I。

 I'll handle all of that ourselves。😊，But。The one， the one piece that was missing from all of that is that we were still giving the input to the network ourselves。

Right， we were still giving the input， handling the data allocation ourselves。

 which up until this point， not a big deal。 the data was， I mean， the data wasn't big。 You know。

 we were working with1s， maybe maybe 100 points。 I mean， not too much。

 It's not too difficult to handle to you know， handle the processing of that data ourselves。

 especially most of it was synthetic anyway， and most of it was just X and y， single value of x。

 single value of y， right， but。We now， but we're gonna get to the point where we want to do some interesting things。

 right， Working with synthetic synthetic data is great。

 but we want to get to a point where we're working with real world data， right。

 And real world data isn't a simple X。 you input X and you get an output Y， right。

 real world data is， for instance， a 4K screen grab that you need to input into a network。

 And then you need to get a particular classification。 That's one of。😊。

5000 that's one of 5000 categories， right， Real data has many， many inputs。

 Real data has many outputs。 And furthermore， in order to train the networks。

 we can't just give the network all the data and and ask how accurate it is because the network will fit itself to that data。

 But that's not what we want。 We want to a network that once we train it could go and see data it hasn't seen before and then perform just as well。

 So there has to be a bit of we has to set up an experimental test bench We can't give it just all the data。

 we have to give it some of the data and make sure that even if it hasn't seen a particular new data set before。

 that it will perform just as well， right So all of these considerations basically leads to the creation of a new classtorch called the data class。

 and what the data classes is it's just way to it's just basically a bunch of helper functions for us to divide up the data to random。

😊，ize it to process it so that we could feed an incident network and get and get some measurements out of it。

 okay。And it becomes very， very useful， again， especially when you're dealing with large。

 large amounts of data， especially if it's something as simple as， for instance。

Randomizing the data because a lot of the data sets that you see the data， I mean。

 we're human beings and we naturally want to organize things。

 And so we're typically gonna have all the images of dogs together and then all the images of planes together and all the images of cars together。

 But that's a terrible， terrible thing for training。

 because if we just train the network on all the images of dogs。

 it becomes really good at categorizing dogs。 And then we train it on all the images of the planes。

 it becomes really good at categorizing plays， but then it forgets about the dogs。

 you have to randomize these things a bit。 You have to work against the network。

 Comps want computers want to avoid learning too much。 it's like biological systems。

 biological systems want to want to just do the objective and nothing more。

 So if you just so if you have， So if your data isn't， for instance， randomized。😊。

Then the network will just try to。Forget everything。 will forget the earlier categories。

 And you avoid that by randomizing the data set。 And， you know， little things like this。

 it's tedious to do it yourself， but it's it's simple and and easy to do it with like the helper data class。

 okay。So， that's our motivation。Sorry。Voice。So。So， let's first start off with。

How we set up machine learning problems， Okay， Because so far， we've basically had a piece of data。

 We trained it。 We just fit a model to the data。 But again， we don't necessarily want to do that。

 We want a model that generalizes to data。 it hasn't seen before。But。

How do we know that the model will generalize to data hasn't seen before well。

We don't give it all the data。 simpleim as that。 We don't use all the data for its training。

 We just use a subset of the data for its training。 This is what's known as the training set。

This is what's known as a training set。 It's a collection。 It's the， it's a subset of the data。

 which you train the model on。 Okay， this is a data where you put it into where you basically send this data into the input。

 You get a particular output。 you compare what the model。

 the model's output against the ground truth and then calculate the loss。And then back propagate。

 back propagate all the weights and retrain the parameters。 Okay。

 that's all this training data set is。 Basically， every data set we've dealt with so far has been the training data set。

 right。So。But， we want。But we wants them to see how well the model generalizes。

 So we want to test it on data。 It hasn't seen before， right， So there are two， there are two。

 there are two sets of data that we test the model on。 we don't train the model on。

 We test the model on。 One is the test set。This is the data set that the model hasn't seen before。

 And this is the data set that the model will。This is the data set that the model that will evaluate how good the model is in sort of a random setting。

Right， so ideally， we have whatever it was trained on。

 Let's say it was trained on the Igenenet data set。

 It was trained on recognizing dogs and cats and planes and stuff。

We had a whole bunch of data we trained it on。 And then the test set is a small， It a small。

 like 10% of the data where which the model hasn't seen before。 And then we input it into the model。

 and we don't use it to train。 We just use it to evaluate the accuracy， right。

 So this is what this test set is what you report into your research paper。That basically， you had。

 you， you got， I don't know。 your model doing things a certain way with this model gives you 53% accuracy。

 It's now 50%。53% accuracy on the training set。 iss5 to 30% accuracy on the test set。

 The data that the model hasn't been seen before。 This is， this is the idea is that this is， in fact。

 a good indication of how accurate the model will be just in general。

 when you release the model out into the wild。 It's done training。

 It's now is task is to do whatever the task is you were training for for any。

Any example of data in the future， that's how we gauge， how well that model performs。

 just based off the correctness of the model on the test set。Okay， and then in between that。

Measuring the accuracy is great。But。The issue becomes， what if we're training。

And we're training the data。 we're training。 and the model。What if we're training。

And then we want to see how accurate the model is， right。

 But the issue is that if we train the model。And then we give it the test set。And then see， okay。

 our model is performing really well on the test performing really badly on the test set。

 Maybe we should adjust something and go back。 Then this test set becomes part of the training。

 right， that that's going that evaluating the model and then readjusting the model and then doing the evaluation again。

 That's not really scientific。 right， It's not it's not training in the sense of you're not modifying hyper parametersameters or anything。

 But like not directly。 But you are are sort of doing that indirectly。Right。

 you're looking at the test set。 You're saying， oh， it's doing something so poorly。

 Maybe I should modify the learning rate。 Maybe I should change the learning algorithm in just such a slight way so that it does better on the test set。

 right， Well， you're sort of ruining the scientific experiment that way。 right。

 a better way is to have another subset of data。 This is called the validation set that allows you while you're training。

 it allows you to evaluate how well the model is gonna perform。😊，On the test set， right。

 that's sort of the idea is that you， as a scientist or as the sort of models of parents。

 you shouldn't have access to what the model is gonna be examined what the model is gonna be tested on the future。

 right， But you still want to prepare the model， the best you can， right， So what you do。

 you train it， you make a study。 But also you come up with some sample worksheets and then you give those sample worksheets and then say。

 okay， just just sort of as as a test to say， okay， if I did test this model today。

 how well is it gonna perform。Not well。 Okay， that's fine。 Maybe I'm doing something wrong。

 Maybe there's a hyperparameter that I'm that I should tune。 Maybe I should。

Maybe the model is getting overfitted， right， Maybe the model is getting overfitted。 Well。

 this validation set could tell me that right away。 if the training loss is super low。

 but then when I test the data， when I test the model on the validation set。

 The accuracy is not high。 It's low。 Then there's something wrong。 There's likely it's overtrain。

 it could could tell me everything about the training。

 it could it could categorize the training data very well。 But that's not really what we want。

 We wanted to be able to categorize data that it hasn't seen very well。

 So then we have to change things there， we have to modify hyperparameter。

 We have to change the model of it， etca， etc ceter。 Okay， so。That's so this is the key。

 These are the terms you have to remember。 Well， you'll see it in papers all the time。

 You have the training set that's simply the data that's used to modify the hyperparameters to train the model。

 You have the you have the validation。 Oh， that's sorry。 yeah。

 the training set used modify the parameters。 I should say the parameters is the model parameters。😊。

And yeah， the validation set。 This is a collection of data that the model does not train on。

 but you use it to evaluate how well the model will perform on data it hasn't seen before。

 So this is used again。 You could use it to change the model around， Add add another layer。

 Add a different change the layer shape， etca。 You could use it to tune to hyperparameters。

 but you don't use it to actually train the model。 You just use it to sort of get a big picture of how well the model is gonna perform。

And then you have the test set， which is basically your your model is as good as you could get it。

 you think。 So the test set is a set of data that you're basically gonna give the model to just eventually say my model doing things this way。

 it gave me X accuracy and and X accuracy and you just have to live with bit， you know。嗯。Yeah。

 does that all that make sense。This is actually， this is this is。

 this is how it works in the ideal world。 I could say there is like controversy on this also。

 because， for instance， a lot of the data sets that you see online， like people want to。

 people report evaluation numbers for chat GPT and Bard and all these different LLM models。 But。

 you know， all those LLMs。😊，Have been trained on everything on the Internet。

 which includes a lot of the test sets that people are using。 So there is， there is some。

 so a lot of the research papers are not perfect。 But this is I， this is the ideal case。

 This is ideally how it's supposed to work。 Okay， I just want to put these。

 I just want to give you these nuances。 I don't want to confuse you， but I also don't want you。

It gets suckered because。Yeah， it sucks when you do。 Okay， so。So。So also， by the way。

 the typical breakdown， I mean， the breakdown people say naturally is that you use 80% of it suppose you have a corpus。

 you download online， you use 80% of the data for your training。

10% for your validation and 10% for your test set again。

This could change depending on how big the corpus size is， et cetera。

But that's about the breakdown you typically use for a large。

It's that you see for a large class course versus。Aist。That sort of thing。Okay， so。嗯。

So high torch data sets， you know， the， regardless of if you love or hate object oriented programming。

 that it is， it is sort of the law of the land at this point。To define everything as an object。

Actually， it's not such a bad thing。 in it case the data sets， it helps you give helps。

 It helps you define the data sets and define a lot of utility functions that are specific to a data。

And I could go， I'll go into that a bit later。 But a P torch。

 the Pi torch data is a class is a the P torch， I should say， torch torch has a class for datas。

And the three。And it inherits the data based class and it has three methods that you have to define。

 so it has the initial method， it's a constructor and unlike with the torch。

 unlike with the NN do module class， you don't need to call the super dot in it。The。

 the constructor of this of the data set class。 This is。

 this is mostly because you don't really need to initialize anything with the data set class with。

 with a module that N N class， you had to sort of initialize the computation map。

 And you has to tell toch to a to to require a gradients and all of that。 So all of that takes。

Set up， right， It takes preserving memory and all of that。 with the data set， it's not really。

There's nothing really that it needs to keep track of that it needs to There's nothing really needs to keep track of that greatly。

 It's just a bunch of helper functions。 So because of that。

 you don't necessarily need to call the supernet in class。 It doesn't do much。And。Yeah。嗯。By the way。

 I spent， I spent a good like good hour on the weekend trying to think of why。

YouCa why you have to call this the parent constructor in Python to versus like you don't have to call it and C plus+。

And or Java， because that's how I learned programming。

 like I learned programming in S S it calls the it calls the parent construct like thats that's how programming。

 I thought it works。 There's no good answer。 the best answer is simply that Python doesn't really Python just treats in the constructors as another function。

 And a lot of people like to pass in pass in values into the in it into the superconor after processes it a bit。

 So so making the making the constructor call explicit， lets you sort of。Mess。

 it makes you gives you a bit of flexibility with how you structure the construct。

 How you how do you。How you。Strucd， the constructor function， but。I found that explanation， very。

Very unsatisfying。 If anyone has like a really good explanation for why Python did it this way。

 I would love to hear it， but apparently。C and C++ are the weird ones that do it automatically。嗯。

Yeah， interesting。Anyway， tangent， sorry， okay。😊，Okay， so we have we have the constructor function。

 We have， we need the length function。 You know， it's a corpus。 So one of the most， I mean。

 pretty much the top thing that you're gonna ask is how， how many examples you have so。

That's a bit of a hard thing， depending on the， depending on the data set， right？ I mean。

 you could have， again， you have。 there are data sets that are simply set of inputs， output， right。

 great。But there are data sets that， you know， have sort of trees as inputs。 And each like。

 it's like not， not a straight one to one conversion between an input and output。 It could be a many。

 if many types of inputs go to a particular lead to a particular output or。Or， for instance。

 if you have a data set of images is the length， the number of images is the length。

 the actual size of the data set， I。e。 the number of pixels， like that sort of thing， right。

 So in order to avoid or in order to basically make this as flexible as possible。

 the pi torch wants you to define the lens function。And so the land function is simply overr。

L E N in normal in normal Python。 And it just， it just needs to return the length of the data set。

 And， you know， typically， you'll simply have simply。嗯。It typicallyically， you'll。

 it'll be something very simple。 you'll define a very simple function。 For instance。

 you'll look at the data set shape and then return one of the dimensions or something。 But you know。

 you need they want you to define it yourself so that。So that。

Python doesn't have to guess on what exactly length means on data sets that aren't really necessarily one to one correspondence between infinite。

And then， and then， of course， theres the get get item。 There is the get item method。

 which overrides。Get item for everything else and Python。 And again， the brackets。 I mean。

 you guys would you probably haven't known this。 But again。

 the brackets simply once you pass the brackets to the compiler。

 you get sort of you get the brackets converted to the get item function。 So again。

 this get item function for today that overrs the brackets and。

It is simply takes in a particular input， I。e。 I， and then you're supposed to output what you want to output。

 And again， you have different data sets for some data sets， you have。For some data sets， you know。

 like， again， image data sets when I say。Image。Bracket。Do I want the whole image？Do I want。Image row。

 that sort of thing。 So that's why it's important to。

That's why Pi Hch wants us to define our own sort of。呃。Data retrieval function。Because， you know。

 data isn't necessarily just a single value， a single value input， a single value output。

The input could be anything。 The output could be anything。

 So that's why you have to sort of define how he gets a particular datum yourself。Okay， so。

Let's so let's look at like an example。And let's look at an example of a synthetic。Data set。

 So again， we have a particular synthetic data set here。So。All we do。So again。

 this is just what we are trying to do。 We're trying to just do a logistic classification。 right。

 We did that two lectures ago。 It's very simple， so。Oh。

 and there was an example last lecture two And so what do we do？ Well， we'd have a bunch of points。

 We have 100 points。 So we want to generate 100 points。 So with this data set。

 since we're not drawing off anything that we've seen we're not drawing off a particular library or something that we've seen before。

 All we need to do is simply in the in in the in， we're just gonna add some code that allows us to generate a random set of points。

 basically the random set。Basically， a bunch of points for the positive class。

 a bunch of points for the negative class。 Okay， and then we concatenate these things two together。

 and then we label these points。 Okay， simple as that。 So that's our initial。

 that's our in constructor for this data set。 We use this。

 we use the opportunity when it initializes to creates the data。

 because this is a synthetic data set。😊，And that。What we do is we have to define the L E N function。

 L function。 So in this case。It's pretty simple what we。

 what we intend when we ask what the length of a particular data set is。

 We just want the number of points。So at a number of points。

number of points we could very simply say is the length of the number of labels okay because we have positive points。

 we have negative points but the labels incorporate all of that so we'll just return the number of labels and I think that serves our purpose time。

We could have just as easily as he said， L plus class plus L negative fast。

 it should give you the same。But， you know， everyone code it。嗯。And then we have the get item。

 and we have a get item class， which is simply， again， we take in self。And then we take in index。

And we take in the index that we want。We return。That particular data point。Pretty simple。

All that is reasonable。 We oh， and we， of course， return to values with the input and output pair。

 right， So again， this is one of the things of the， of how you define the data。 You could could。

 do you want to actually like return to input and output。 Do you want to just input return to input。

 Do you not care about the output？ How do you want。

 do you want to concatenate the input in output that might serve you better。He sort of thinks about。

嗯。You know， you might not always have an output for a lot of un super applications。

 You don't necessarily have an output。 You have just。encyclopedia。

 And you just train the set on that。 So you have to return。

 you have to define the get item to only return sort of the next to。Not necessarily。

So that's why it's important to define it yourself。嗯。O。Okay， so we just sets。

The number of points per class equal to 50 that gives us 100 total points。

 and then we just create a new data set based off the data set class， passing in the sigma。

 the standard deviation。And。Plus， data negative data， data set， that negative class， data set。

 that positive class， and then we plot it all up。And we get the data like so。So that's how we。

 that's how to basically create a data set class。Okay， so。I don't know if it saved you anything。

 but it does make things organized， right， at least， at least from right off to outside。

 we could see how this does help things stay help things stay organized。Because all the。

All the little all the data and stuff remains in this class。

 So when you want to refer to a particular， when you want to refer to a particular data points。

 it's pretty easy to simply say data at index2， then you get out a particular inputs and outputs。

Makes sense。 So it does help organization at the very least， at this early stage。Okay。

 so we have the， we have the data sets。 so that's how to use the data class。 Come on。There we go。

And one thing we need to know。I've seen this in my code previously is aside for making custom data sets。

The reason the data class becomes especially useful。Is because To vision has a lot of pre。

 a lot of predefined data sets。 And so when you import a data。

For vision when you sort it from Huging face， you access that data set using this data class。

So you don't have to。 So it's not， you're not really accessing。 you。

 You don't really have to worry about。The arrays or how it's structured inside or whatever。

 you simply note that data set points from you， if you have a data set you imported from somewhere else and you're not exactly sure of its internals。

 you can't be sure of that。A data set that you could find the length of the data set by using。

Data set， you couldt be sure that。Find a particular。Data datatum by doing data set brackets。Okay。

So that's where it really helps。 Def things customly yourself。 I mean， it helps keep you organized。

 but also， it helps。Loading data sets from other places。And being able to use that。

Without a great change in the code。Make sense。Yeah，O。So。

The big benefit of the pietor is the data loader。 Okay。

 so the data loader is a nice little custom interface that will simplify the process of sampling batches of data。

Suffling the data set and partitioning into that training validation and testing data set and a lot more。

 The data loader actually， it becomes super necessary if you do any sort of pi like if you do any sort of large models and you're doing sort of parallel training。

 that sort of thing， you need a data loader， you need to basically parallelze the process of loading the data into the model。

 getting gradientance and all of that。 So that's where it comes into play。

 but even even not doing that， just in normal stuff， being able to partition the data set。

 being able to get batches of data， remember。😊，Talk about batches of data or simply collections of data that who you evaluate the gradient at once。

 right。because you don't necessarily always want to calculate the gradient for the entire data set at once。

 Data sets could be huge。 You get a subset of the data， You get a batch of the data set。

 and then you evaluate the gradient， adjust the gradient based off that batch。

 move on to the next batch。 right， That's a whole that's。R。嗯。So。So yeah， it provides batching。

 it provides shuffling， it provides a sampler。Again， I mean， it provides a sample or。

 this is pretty useful when you're debugging and plenty of other options so。

Just looking at how to use the data loader。That we with the synthetic data set we had before。

We simply。Have the data set before。 you， I mean。The definition is on the previous slide。

 We went through that。 So in this case， we could simply。嗯。We could simply。Sorry， yeah， in this case。

 we define a training validation and test data set size。

 We want to break the data set up into training set validation set。And test set。

And then we do a bunch of different options。 These are just a bunch of examples to show you what you can do。

 You could you want to get the indices of the data。 That's fine。 And then you could shuffle the data。

 That's probably important because remember the way we constructed the synthetic data。

 we basically had all positive examples， all negative examples。 and then put them together。

 So not a good thing。 not a good thing。 if we passed it like that into the model because the model would just be like。

 oh， I just got to predict all yeses。 And then oh， I just got to predict all those。

 And then training would be very difficult。 That's why you want to shuffle them up so that the model learns。

 okay， maybe there are two different two different output options that I should。😊。

That I should choose between。And then， we simply。Get some training indices。

 We get some validation indices， we get some test indices， all of that。And then we could simply。

Have a batch size。 So， and then we we could define a batch size。 So here。

 when we define a batch size of 8。We could pass this。

 We could pass the data set two the two the data loader。 We defined the batchge size。

 We define the simpler。 And what this will do is that。4 batch size so four。yes。诶 okay yeah。

Just making sure。 So， for instance， what this will do is for the validation data set。

 it will give you。It will give you batches of data。 Basically， it will give you8 datums at a time。

And then it'll give you8 data daums at a time。 And from the data set at random， and it will。

Give you the inputs， and it'll give you the labels for those inputs。 Good， that seems right。

 And then how big was the validation set， The validation set was 20。20 daums along。 So he gives you。

8， a batch of 8， a batch of 8。 that's 16 and a batch of 4。 That's 20。Does that make sense。

 So all the data the lit is doing is， is that it's getting chunks of the data set and。Returning it。嗯。

Makes sense。Yeah， so not hard to， not hard to understand。 And also， you don't have to do anything。

Too crazy with the data loader。 I mean， you just sort of iterate over each batch by using a for。

That's one of the beauties of Python is that you don't even have to do like indexes and references you just say for something in something。

 just give me the values。Everything works out that way。Okay， so that's how the day load works。Nope。

 come on， okay。So， using the data set。Using the data loader。

 Now we could combine it with the toch data N， N。Aptimization with the To data N M model that we designed last lecture and get a new and improved training group。

So what do we do， Well， remember last lecture， we had the logistic regression towards an N model。

Had a。We simply wanted to， we wanted to describe a logistic。

 We wanted to describe a logistic classifier。 So we had two。 well， we had， we made this sort of。

 we made this general general。 So we wanted to define a n dimensional logistic。

N dimensional logistic classifier。 So we have n possible slope parameters。

 We have one possible bias parameter， and we have a forward loop， right。

 which is simply the sigma function。😊，And so we have this model。

 we have the actual we have the actual machine learning model that we defined using a Torst and N。

 and then we add in a little helper， a little helper definition for to make our lives a little easier。

 simply we want to evaluate the accuracy of the model by simply passing in the model。

 passing into input data， the labels， and then just evaluating the model。

 getting the predictions from the model， deposit positive predictions， the negative predictions。

 and then talling up how many times the model is for。😊，Right。

 this is just a nice little helper function to evaluate the accuracyctor。Of the model。

 and it'll be useful it。Well， itll be useful in just a second。 So always good to have this function。

 It's always good to write a function to， to evaluate your accuracy。😊，Don't do it in the main loop。

 you're screwing yourself over。It gets very confused。Anyway， okay， so new improved ti training loop。

We do the same stuff with the data loader that we did in the previous slide， training， validation。

 test accuracy， we do。We train we do， we set a batchche size equal to the eight。

 and then we simply want to set up the training so as you guys， I'm sure remember perfectly。

 we set up the binary， we set up a criterion basically a loss function In this case。

 we want the loss function to be the binary cross entropy loss and the reduction mean simply means that it's the mean of all the errors for each datum we could do the sum。

 we could do。We could do the sum。 We could have the thing do。

 We could set it to none and have the error for each particular datum。Given back an effect there。

Doesn't really matter。 Theres， There isn't a big difference between mean or。Meters。In this case。

 I should say， then we have the learning rates。Then we have the model。

 Weve got to define a particular classification model。

 So we use the class we built and set the dimensions equal to 2。Again。

 and then we have the optimizer， which is stochastic gradient descent。

 We give it the parameters in the logistic model。 we set it the learning rate。

 we give it a momentum so that it helps the update and we give it a weight the game again。

 to help update a bits。And then what do we do， bunch of epochs， and so for each epoch。For each epoch。

 by the way， epoC is simply the epoch is simply the number of times you go through the entire training set。

 Okay， so for each epoch， we get the batch， the inputs of the batch。

 the outputs of the batch and the training loader， we zero out the gradients。

And then we get the predictions from the logistic model。And then we calculate the loss。

We calculate the gradients and we just tell the optimizer to optimize our parameters。Simple as that。

And then we。And then we simply， this is just bookkeeping。

 This is just sort of evaluating the loss at each epoC and。And the accuracy at each ech。嗯。

Accuracy longer yep。Its the training accuracy， I should say。嗯。Yeah， all that makes sense。So。

All of that is good， all of that is good。 And after each after each epo， this is a training accuracy。

 after each epo， we also want to know the validation accuracy。 So we have a little bit of。

 we have a little bit of code to get the validation accuracy。 This is sort of why we made。

 we made generating accuracy into a function。 so we can quickly go between training accuracy。

 validation accuracy， so on。😊，And then。We plot it all out。And we get the following。That。We have。

The model goes to the model loss quickly drops to around。3。

 the mono model loss drops and the training accuracy goes very high。

 and the validation accuracy is pretty high， though not perfect。Okay。And that makes sense。Right。

 all of that makes sense because， again， training accuracy is almost always。

Higher than validation accuracy， simply because the model sees the training examples and it's trying to fit itself to。

 it's trying to fit itself to to categorize the training， the training set as good as possible。

That's not a bad thing。Now， it's not a bad thing， but you have to be careful。

 You have to be careful because this doesn't mean it just because you get a training accuracy of 90% doesn't mean that if you give the model a whole new data set。

To do the same task， you'll get that same accuracy。

 And that's what the validation accuracy shows you。 It shows you that， okay。

 even though the training accuracy goes high， even the training accuracy goes up to 90%。

 the validation accuracy is simply only around， you know，75，80% okay， And also remember。

 you have the validation there there are only 20 points in the validation accuracy So it's jumping 5%。

 simply because you know， maybe there every time it gets every time it misses a point or。谢谢。Oh。

 how it。It it's， it's jumping 5% because every time it misses a point or improves a point， you know。

 that's 5% of the points that it gets as correctly or incorrectly。So that's why I jumping practice。

That's why it's good to have your data set as large as。嗯。Okay， all of that makes sense。Yep。

 all right。So， you know， we look at this right here。 validation accuracy after we train it。

 after we go through the validation accuracy， and we say to ourselves。Okay， could we do better？

 So at this point， once we see this whole thing， we're like， well。

 the validation accuracy is not too far off with the training accuracy。

 but maybe if we change the learning rate， maybe if we change the actual learning model。

 instead of stochastic gradient in acent。Ugrient descent， maybe we could use Adam or something。

Maybe that'll change。 So we try a bunch of different things and see if the validation accuracy changes or not。

Okay。So。Let's do another example。Just to sort of show you guys how much how much more efficient this makes makes things。

So。Again， we talked about multiclass logistic regression。I want to say a week ago。Or maybe 10 days。

So let's try to implement that。 And so what was the special thing about multiclass logistic regression。

 simply that instead of using a binary sigmoid and logistic function， we had to go。

 we had M classes So we don't have sort of that thing of saying is this a part of a class Yes or no。

 I this a positive sample or is this a negative sample。

 Those were our two choices with binary logistic regression。 In this case。

 we have M choices right So we needed a function that would output how that would output a probability that a particular input is part of a particular class and it outputs one probability。

Per class。So that's what the that's what the softm function does。 You have M functions。 So you have。

 you have the sum of the probabilities that this that the x is part of class 1， X is part of class 2。

 X is part of class 3。 X is part of class4。 That's all the probability。

 that's the whole probability space。 And then to get the probability that x is part of class K。

 We simply say what's the probability we simply calculate the probability。😊。

X is part of class k divided by the probability of x part of class1。B plus x power class 2。

 plus x bar class 3， plus x bar， class 4， et ceter。That's all softftnax is doing。

 And the special thing about softftn is that it makes everything a package wraps this linear function up into an exponential。

😊，So because it wraps the linear function up into it exponential。

 it means that even a small difference between the two linear functions。

 the linear function that X is part of class 1 versus the linear function of X is part of class 2。

 even a small difference between those two gets exaggerated because it it's exponential。So。

That is the beauty of softm。There， I mean， again， like a lot of stuff in machine learning。 you know。

 there's lots of explanations for why softm correct is correct。 This isn't physics。

 This isn't mathematics。 This is no， like there is no over supreme truth in this case。

 This is just a function that people have experimented with。 And softm works pretty well。 And again。

 if you guys are interested。 There's a great paper that hates softm and tells you why softm isn't an optimal function。

 and there are better option。😊，I could， I could post that also。

 but soft vaccines pretty good for most people。 So that's what we're use。嗯。Okay， so。

Instead of computing each parameter 1 by one。The loss of each part like z1 by one。

 basically going a basically going w times x for w for x of1 plus B of1 W times x for x of2 times B of2。

 instead of doing that one by one， we could do that as a matrix。Right， we could do。

 We could calculate all this as。Basically， we could calculate all the， all the predicted values。

 all the， sorry， all the logics of the input X at once。At once， okay， using matrix。

 using matrix math。We have all the input X。 we have all the weights for each of the x values。

 This row gets multiplied by this column plus this value would give you this logic。

Why do we want to do this？Why is this important， This is actually very important in machine learning。

 why。Yeah， please， are。Yeah。😊，Yeah， yeah。 I think you're mostly correct。 so， so yeah， it basically。

 you're doing one computation here。 but are you so。Prior to。You guys grew up with GPs and stuff。

 I want to say the first time a GPU was used for scientific calculation。

 There was a predecessor to like， there was a predecessor to Kuta called Phs X， P， H S P， H， Y， S。

 X there our former great professor。 I mean， what we still here He's still around Supreo data actually started the company that did that that did that thing。

 That was that company started by using GPUs to calculate vector and matrix math。

 And it was initially proposed as a way to render graphical。😊，Environments。Right。

 and that was sort of a big breakthrough the time because no one had ever really used GPUs to calculate to do matrix math。

 And， I mean， the big thing was like， you know， gamers were super psyched about it because it made the physics of games like much more real。

😊，The 40 games that supported it so。The beauty there is that if we're if we're putting this all on the CPU。

 this doesn't change much。 Okay， it doesn't change much because we're still doing the same number of additions。

 We're still doing the same number of we're still doing the same number of multiplications， etc。

 right， But because we have GPUs in the modern world。

 And because GPs literally have specialized specialized AUs specialized。 I mean。

 now we havesor tensor cores that are very much specialized for matrix multiplications。

 matrix and vector multiplications。😊，Then even though that in theory。

 this is the same number of additions as this doing the things 1 by one for a GPU， this is one。

This is one edition。So the reason this becomes so important that of calculating the logics for a bunch of data points at once。

 structuring these as matrices and structuring and calculating all the。

 all the logics at once is simply because we have GPUs now， if you w to run a。

 if you w to have a model that's。Big enough to be worth anything。 you have to use GPUs。

 There's a lot of accelerator libraries that will use the GPU， the matrix， the matrix multiplication。

 the matrix addition， a functions of GPUs to make these calculations much， much fast。

And so that's a lot of the reason why the data loader stuff。

Became so popular because we had now have GPUs。 And so because things aren't serialized。

 because they're paralyzable， then you have to structure。

 then it behooves you to structure these as tostructure everything as matrices and calculate a bunch of data at one。

O。嗯。And that was actually the beauty of Alexander。Like all the concepts of Alex existed before him。

 but Im， I'm blanking on the， I'm blanking on his name。Okay， you guys could look it up。

 But the big beauty of Alex was that it was one of the earliest times that someone used a GPU to make it to calculate。

 to train a massive model。😊，Models like that existed before then， But， you know。

 no one was able to sort of train it in as good of way， as Alex author said。嗯。Okay， so。

So we could so that was a sort of sorry。 that was a sort of long song advance on why matrix multiplication。

 matrix math is important。 I torch， we could use， we could implement multi class linear linear regressions very efficiently using the linear class。

 So in this case， we don't even have to specify the calculation。 We have a we have a natural。

We have a natural helper function that specifies linear， linear， linear。Math for us。

 a linear layer for us。So。Let's just use that。 Why not， right？ Use the library。

So multiclass linear linear regression。 We just simply say we have the input dimension。

 the number of classes。And then we define all the possible weights， which is simply。

The weights are simply the number of inputs times the number of classes。

 and we want to set the bias to be true。 so we don't have to add in that bias parameter。 You know。

 itll it'll figure it out anyway，ll it'll add in a bias parameter itself。 and then。We just simply。

We just simply。Yeah， and then so this is linear。 So this is a linear layer。

 And then to get the actual forward loop。 I mean， you actually calculate the logics， we just。

we just say linear classification layer， we just basically use the linear classification layer that we defined and say return that。

I mean。Nothing too bad at all。Yeah， number of input dimensions， number of classes by yep。

 So does that make sense， So all of， all of the stuff we did previously。

 it's all handled by just that。 And literally， if you go in， you are more than welcome， by the way。😊。

You are absolutely welcome to go look through the folder the files that consist that the Pytor library consists of。

 Just search on your machine for a particular function。 It'll give you， it'll definitely get O X。

 The search on O X is pretty good。 It'll take you to the actual file where it is is defined。

 You could look at the actual function。 And all it is is the same is the same stuff we've been doing just with a lot of other helper code to make things a little faster。

😊，Okay， so。Multiclass linear regression。 We don't even have to do anything。

 We just simply use the linear classification function that we've used previously。 and then。

 and then。We want to calculate the loss function。 We use the soft well， again。

 we want to calculate the， the output and so。No， we want to calculate the loss function。

 and the loss function is the soft max of all these， of is the softm of the output of this model。

 okay。And， in fact， we could have included the softm in this model and doesnt calculate the。

 and that we calculated。The， the loss function， but whatever。 It doesn't matter。So， we simply。

Have defined our loss function。 And then。We simply define our code。 So， again， we have a data sets。

We have。 remember， we're using this class， the multi class logistic regression。

 We define our data set， and our data set is simply consists of。

A multi class our data set is simply a multi class， a multiclass modification。

 so we want to have four classes。Why not？And。We go。We want to just have a two input data set。

 but we want to have multiple classes。 in this case， we have a class one， class 2， class 3， class 4。

 again， we're just generating this data set synthetically。

 we're just saying for particular input value。For a particular two dimensional input value。

 we'll just assign those all to be class equal to 0。

 Well have will'll make the input sort of a random distribution centered around a particular。

A particular。Points in the 2D， in the 2D input space。And then same thing we did before。

 to the length of the data set， to find the actual way to get the items。

So that gives us our synthetic data。And so again， the synthetic data， x1， x2。

 and then the different classes all good。So what we do then。Is the idea。

 The formula is create the different training validation and testing data and testing segments of the data set。

And then for the training loop， we use a multiclass religistic regression model using the cross entropy loss function。

 not binary cross entropy， just normal cross entropy loss function。And we。

And we track the model accuracy。We track the model accuracy。

 then we experiment with training parameters。And then change the and then experiments with how well it does with other。

So we go to our actual model。We divide our model。 We have our helper function that shows accuracy。

 In this case， we wants a 200 we want a 200 input data a data set。

 So we have 120 datums for the training，40 datums for the validation set and 40 datums for the test set。

We make her batch size 16， why not， we make it a little bigger because our data set is bigger。

And now we simply shuffle up our data kind of important since we defined the data one class at a time。

 So we have to shuffle it up。Then we trade the， then we break our data that we。

Then we define a data loader for each of the train， the validation， and test the test subsets。

And then。Define our model。Yeah。Dine our model。 There we go。Findin our model。Yeah， there。

Define our model， Def our our loss function。 Def our learning rate。 We set we create a optimizer。

 stochastic gradient set， model parameters， learning rate momentum。

 And simply we want to keep track of the loss values。

 the training accuracies and the validation acuracies。 Then we go through the we go through the。

Trading process，0 out the gradients。Have the predict calculate the predictions。

 calculate the losses based on the predictions and the ground truth labels。

Calculate the backwards loss。 Calculate the step。And then keep track of the， keep track of the loss。

 keep track of the training accuracy。 Keep track of the validation accuracy。 And eventually。

 we get something to the effect of。This。There we go。We trade our model。 We see that as。

 as we train it， the training accuracy， would the training accuracy increases rapidly。

 The loss decreases that rapidly。 That makes sense。

And then it pretty much pets out at a certain points。 the training accuracy Peters out at around 90%。

 and it gets very noisy。 But again， this is a very small value。 So not a big deal that it gets noisy。

 log scale makes little little changes bigger。 And then we get a validation accuracy of close to 100%。

Okay， so that， so that works pretty well。Right。It pretty well。And。Yeah。

And the beauty of this is that we actually didn't train much code。 A lot of this is just copy paste。

 right， This loop。Is almost completely the same as。The previous binary linear binary。

 the binary classification model， right， The only thing that's changed is sort of the variable names to keep track of the。

 to keep track of the accuracy。 But none of this is different。 It's just copy and paste it。Right。

 so that's the beauty of this。 If you could reuse code by keeping things standardized using these different classes。

That's pretty much what you should do， right？U。Okay， so that is data sets。Data sets， data loaders。

 come on。Go on you could do it。 Yes， Okay， so last note， last note。

I'm sure in the last couple lectures， you guys have been wondering why。

Do we have to constantly reset the gradient， right？ Why doesn't pie torch。Set like。

 reset the gradient itself。 Like why， why doesn't it， why like my， my， when I first learned this。

 like my presumption。Would be that， you know， whenever you calculate the gradient。

 you just want to calculate the gradient， right， It should initialize to 0。

 and then it should give you a value。 Why why is it cumulative， Why do we have to reset it ourselves。

 And so the reason we have to reset it is， again， because we're not necessarily calculating the gradient for the entire data set every single time。

 right？ So we might be calculating gradient for a portion of the data set。

 We might be calculating gradient for just one little datum， right？ And so。The thing is。

 if we're calculating the gradient for one little datum。

 we don't want to change the model based off one little training piece， right。

 We only want to train the model。 We only want to change the model parameters based off a large collection of training pieces。

So。The people thatve built pie torch thought it's a good idea。

That maybe instead of resetting the gradient every time， we just make it cumulative。That way。

 the user could say themselves， okay， I want to reset the， I want to reset the gradients。

 I want to calculate the gradient for。100 difference。Data，100 different prediction。

100 different prediction loss losses after， after c for 100 different predictions。And so。I do。

 I don't need。 I don't want to have to override。Pitorrch in order to do that， right。

 I don't want pitorrch to do too much for me。 That's sort of the。

 That's the tension when you're writing a piece of code that's used by other programmers。

 You got to make it so that， you know， it takes a lot of the load off the programmer's plate。

 you got to make the library so that a lot of helper functions are useful for the programmers。

 But if you but if the helper functions are start doing stuff that the programmers don't want to do。

 that's pretty much the death of that library。 The minute that the minute that the minute that a library starts taking control of what someone wants to write is pretty much guaranteed that that library will fail。

 So there's that tension when people build pietorrch。

 do we want to automatically assume that the gradient resets or do we want to just you know let it accumulate and let the user let the user say explicitly when it resets。

And so in the case of this particular example， that's the compromise reach was that you just want the users to set it when it resets okay and then it has a technical there is a technical implication also the gradient actually gets calculated using a buffer。

 So resetting the gradient is actually not completely simple。

 you know you you have to reset the buffer， And that' that's taxing right So you don't want to reset the gradient too often anyway。

 but that's the reason why we have to constantly say gradient equals to 0。 And you know。

 depending on do you want to calculate the gradient after going through the entire data set。

 you want to calculate the gradient after going through only one datum。

 if you want to calculate the gradient after going through one batch，10 batches， so on。

 That's the sort of thing that you have to determine for yourself that you have to experiment on for yourself。

嗯。Other than that， that's it for today。 By the end of today， I'm gonna post sample midterm。

On I'm gonna make a Piaz post post a sample midterm and， and skill set。 And then。Yeah。

 we'll have a review section next week， next time。 and then the midterm will be next week。

But don't forget， homework six is also due on Monday。 So， you know， start that early。Anyway。

 have a good day， guys， Go outside and enjoy， enjoy the beautiful weather。 I'll see you on Thursday。

😊。

![](img/be46b0c3fb81c19a08319eee1338378f_1.png)

![](img/be46b0c3fb81c19a08319eee1338378f_2.png)

![](img/be46b0c3fb81c19a08319eee1338378f_3.png)