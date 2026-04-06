# 【全集】伊利诺伊大学-机器学习中的编程方法-中英字幕-1080P-p17-Lecture-16---卷积神经网络与循环神经网络--BV1Rww4zXE9a_p17-

嗯。Allright， so 17th lecture。17th lecture， only a few more go。

 or almost they were nearing the end of the semesters， which is semester， semesters。

 we're near the end of the semester， which is great。But we have a lot more to cover。 So today。

 we are gonna go over。Finish up our discussion of convolutional neural networks。

 there's just a few things that I didn't get to last time that I want to still cover then we'll go we'll have a discussion of important machine learning models and then we'll have a discussion of recurrent machine learning models and then we'll go back to some machine learning basics for。

The next three lectures starting Thursday。 So， yeah。So。

One thing we one thing that we didn't get a chance to do is with convolutional neural networks is simply the idea of blocks of modules。

 So with convolutional neural networks。I think that's better。

Let's do that with convolutional neural networks。 You know， we had multiple layers。

 multiple convolutional nets， multiple filters， one after the other。

 And then we defined that all in a， all in a。Toorch that N N class。But we can abstract this。

 We can abstract this creation a bit more using the N N sequential class。

 So the N and sequential class just allows us to bundle collections of layers together that will be called sequentially。

 So it's pretty useful in the sense that， you know。

 you don't necessarily need to you don't necessarily need to keep track of every single layer。 So。😊。

This becomes especially important when you have multiple layers operating in parallel。

 We haven't seen very much of that currently。 But when you get to some of the more advanced models like Alexnet。

Like really anything you see in literature currently。

 you get you get this whole idea of multiple layers operating concurrently。

 And so when you have that， you know， it just gets hard to keep track。

 So it's nice to organize things into blocks。😊，嗯。So all the， all the torchdot sequential does。

N N does sequential， sorry， the N N does sequential， does is simply organize things into blocks。 So。

 for instance， in this in this convolutional neural network。

 which I believe is we explored last time also actually， no。

 this' is a bit more complex than the one we explored last time。 We have a 2D convolution。

 We have a number of in channels， number of out channels， kernel size， et cetera， et cetera， padding。

 stride， we all we know what that means。 Then we pass it to a。We passss it to a activation function。

 then we do another 2D convolution， we pass it to another activation function。

 then we pass it to a max pool， then to compress the number of features of it。

 then we have a second block and a third block that largely do the same thing just with different parameters。

Just with different parameters， for instance， we have n channels are 32 here instead of 16。

 we have to match the out channels here to the in channels here， that's why we do that。嗯。

So we have these three blocks。 And what's nice is that when we define our forward function。😊。

when we define our forward function， we could simply define the forward function by using each one of the blocks instead of by calling each one of the different layers。

Okay， so。It shortens things up it shortens things up to a certain degree。

 What's very useful also is that， for instance， if you have。

 if you wanted the two blocks to operate parallelly， for instance， if you wanted block1。

 if you wanted two of block1 to operate parallelly， you would simply say x1 equals x1 equals block1。

 and then something like。X2 equals block 1 times x， and then you would block 2， you would pass in。

 I don't know。You would pass in x1。Coma X 2， right， So that sort of thing。

 So you it just allows you to do that sort of thing very easily。 That's the only reason that people。

That I'm bringing this up because you will see it。 And it makes your life substantially easier。

 in many cases。嗯。Yeah。Especially when defining the forward function。

I think that's all I want to mention there。And this is， of course， just testing the。

 just printing the model。 So remember， you can always print the， you could always print the model。

 and it should the print function is overloaded so that。When you ask it to print the model。

 you get the actual layers that are needed， the actual layers in the model and it lists them like layers1。

 two， three， four，5， and then of course if you use sequential blocks you'll organize it by the blocks as well。

嗯。Does that makes sense？Very basic thing， but it is very useful when you need it。



![](img/da35cb336ac343e25108423bf826146c_1.png)

Yeah， okay， so。

![](img/da35cb336ac343e25108423bf826146c_3.png)

Let's go back to fully convolution network。 So last time we discussed when we discussed in convolution networks。

 we had a input。 and then we passed it through a bunch of convolutional filters。

 one convolutional layer after another convolutional layer after another convolutional layer。

 and they all connected together， and they。😊，And then they output it a classification or something of that sort。

 So that is what's known as a fully convolutional convolutional network。 Basically every weight。

 all the weights。Fan into fan in or fan out to each other。 There's no weights that。Basically。

 have no parallel blocks。 You have no， no cases where things diverge and then come back together。

 That's all that。 That's all that's all that， that fully term means。 And this is the same。

 This is pretty much analogous to fully connected， fully connected networks。

 basically at every layer， all the layer。 all the weights from layer n -1 are connected to all the weights from。

Layer on layer n。嗯。So convolutional networks could be applied to many tasks beyond classification。

 And so one of the big tasks is。So one of the big tasks， for instance， here。

Is called image segmentation， simply the idea that we want to basically break up an image into different categories。

 into different parts。 So， for instance， we have a picture of a street with some cars here。

 and we want to be able to identify the vehicles。The vehicles。

 and then we want to be able to identify the road， the sidewalk， the buildings， etc cea。 All right。

 So what we do in this case， at least this is the first step to sort of image processing on a road is simply that you want to know what parts of the pictures belong to what class。

So there are a bunch of ways to do it。 For instance， one way is to， so for for instance。

 there are a bunch of ways to do it。 but the first sort of step is simply to。

 for every pixel to identify what class that pixel belongs to。Allright。

 that's sort of what what we do visually。 We look at a picture and we see that this is the road。

 we're looking at every single pixel and we're like， okay， the road is all this stuff。

 And then we just basically color in the parts that are at a road So that's pretty easy that's a task that we can do with a convolutional network we could take we could look at every pixel in the road and then categorize it as a road or a sidewalk or a building。

 etc。😊。

![](img/da35cb336ac343e25108423bf826146c_5.png)

So。What we could do in this case to accomplish this thing。

We have to come to the realize that the difference between what we need right now versus what we did last time is right now。

 we're taking in an input， a whatever N by M input， N by N an image。

 And so last time we were just sort of classifying whether or not the image was a car or a。



![](img/da35cb336ac343e25108423bf826146c_7.png)

A car or a letter or some or a cat or whatever。 right， This time。

 we're not just doing one of one of eight categories。

 We're not just classifying the whole image based off one of8 categories。

 We're classifying each pixel as one of8 categories。 So the input is now。

 so the input is N by N image。 So the output also needs to be the same size。 N by N image， right。

 The only difference is that whereas each pixel was some R RGB value here。 Now， each pixel is some。

Is one of。One of M classification。So what do we do in this case， How should we construct our network。

 Well we can't just do a straight fan end because we need to have the same amount of pixels at the output as we had added input。



![](img/da35cb336ac343e25108423bf826146c_9.png)

So what we do is what's called a encoder decoder structure。 We have。

 we do our normal convolutional network to sort of get features from the image。

 compress those features， fan in a bit。Right， we don't necessarily want to have make the network too large。

 We want to have some sort of compression。 So same thing we do。

 So the encoder is simply there to sort of look at the input image。

 get all the features so that we could later use that information to get the output。Then。

We use what's called a decoder， which goes from the features。

 all the features you got from the encoder and basically use those features to reconstruct the reconstruct the reconstruct the image or output into whatever manner you want。

So in this picture right here。

![](img/da35cb336ac343e25108423bf826146c_11.png)

In this picture right here， we have a encoder， we have this input。 it goes into an encoder。

 which again， is just a bunch of convolutional layers， same as we had before。

 you could use it as a block， but you could do it as a block， whatever。

You have multiple convolutional layers in between each convolutional layers。

 you have a nonlinear activation function。And then you get， and then through this processing。

 you get to this point。 you get to an end of the encoder where you have some。

Some size vector that basically contains a bunch of values that represents some aspect of the image。

 It represents some aspect of the image doesn't necessarily need to be a one to one correspondence to the image。

 It could be this， the number of features at this， this point could be much larger than image。

 It could be much smaller than image。 Who knows。But you get to this point where you have some set of values here。

You have some set of values here。 some matrix of values here。 That's called the state of the network。

 That's the encoder output state。And then you have some set of values that represent the features of the image。

 You pass this into a decoder， which simply looks at the features from the input image。

And then simply wants to know， okay， I have those features from the input image。

 I want to reconstruct the image， except now， instead of reconstructing the image visually in terms of RGV values。

 I want to reconstruct the image where each pixel is， is particular class。So all that。

 So you do all of that。 You pass it to to a decoder。 You do all that。

 and you get what's known as a segmented image。Basically。

 every pixel is basically you break up the image so that every pixel。

 every group of pixels represents a different type of object。So this road so in the example again。

 you see a bunch of buildings， you see a road， you see a car some cars。



![](img/da35cb336ac343e25108423bf826146c_13.png)

![](img/da35cb336ac343e25108423bf826146c_14.png)

And the sky。 So that's how image So that's how image segmentation works。Basically。

 you have a encoder， which is the convolutional neural network that we discussed last time for a forward stage。

 I mean we have an encoder， which is a convolutional neural network that we discussed last time。

 and then you have a decoder， which is basically the same thing， in fact。

 it could be a mirror image of the encoder of the encoder。

 the only difference is that it's the same thing。 the only difference is that you go from some amount of states to an output to an n by end image。

嗯。Okay， yeah， does that all that make sense。Oh， I forgot to mention， so。This is this。 So if you。

 if you， I don't think。If the pooling layer is so pooling layers aren't necessarily fully aren't necessarily fully connected layer or not。

 right， So if you have mean pooling， then you have the weights that combine together and form a mean。

 And then you go on the output。 But if you have max pooling。

 you could see that if you have max pooling。 well， no， it's fully connected to。😊，Yeah， actually。

 yeah。 I I I'm gonna scratch that thought。 I have to， have to refer my text。

 but I do think that convolutional network with cooling layers still counts as fully connected。😊，嗯。

Yeah， I'm pretty sure it does。 Okay， sorry about that， so。Oh。

 converting from a lower features converting from a lower number of features。

 a lower smaller matrix to a larger matrix。 This is also， this is known as up samplingling。

 Another term that you see a lot in literature， basically， I mean。

 it' referentially or simply taking a lower amount of data， that smaller amount of data increase。

To a larger amount of data。And。This simply， I mean。

 you simply do this to increase the resolution for feature maps。 you do this all the time in like。

 I mean， I don't know if any of you use power Photoshop on a regular basis。

 but this is a pretty common function to make your images higher resolution。



![](img/da35cb336ac343e25108423bf826146c_16.png)

Other than segmentation， there are many other types of there are many other types of image classification tasks。

 there are denoing。 Basically you have a noisy image and you want to make it。

 you want to clean it up。 you want to make it clear image super resolution。 again。

 thats that sort of follows closely with up samplingampling， just improving the resolution image。

Semantic segmentation which this example is and object detection， detection。

 which involves placing which simply involves finding where a particular object is， so for instance。

 if we want to know where the car and image are， that is an object detection problem and typically the way that people handle object detection problems is that they simply train a model to output what's called a bounding box。

 what is a point and what is simply a origin point and a width the times height of a box that is overlaid over the image that basically outlines where a particular object。

So bound， so bounding box problems are also very， very common and， and。



![](img/da35cb336ac343e25108423bf826146c_18.png)

En vision。Okay， all that makes sense。Yeah。嗯。Okay， so。As far as as far as as far as image processing。

 as far as machine learning tasks go。You know， there's there。Really。

 a lot of machine learning comes down to how good your data set is。 There's really no way to avoid。

 There's really no way to build a good model， a good generalizable model with a data set that is tiny or data set that is of poor quality。

But。If you have a mediocre data set。If you have something that maybe isn't as large as you want。

You know， there are ways to make it go further。Okay， so there are。

 so there are there are ways to simply improve what's called model generalization。 So again。

 as we noted， as we showed， I think。And one of the previous lectures。

 if your data set is small and you keep training the network on a particular set of data。

What happens？ It becomes overtrained。 right， It learns to become really。

 really good at identifying those pieces of data。 And so that's a bad thing because we want， I mean。

 presumably， the whole point of a machine learning model is to be able to ship it。

To other people in order be able to take it and have it work in the real world。

So have a work in a real world on data that you haven't seen before。

 And if the model is simply learning to only be good at at identifying the training data。Then。

That's a problem。 right， It sort of negates the whole point of your negates the whole point of machine learning。

So。So this is how so this is this is what motivates basically the training sets the whole division between training。

 validation and test sets。 you need a training set because you need to train the model。

 but you don't want it that to be the judge of how well the model performs。

 So you keep a bit of data for yourself。 That's your validation set just to give yourself an idea of how well your model is doing on sort of a general piece of data that it hasn't seen before。

 and then you have a test set， which not even you see。

 which is used to compare your model with other people's。In competition。So。

So your training set could be huge。 And this is pretty large。70。80 K examples。 That's awesome。

 Or it could be pretty small。 A lot of data sets aren't more than 1000 or aren't more than 1000 to 10000。

😊，O。That's just， you know， most data sets are basically hand curated and you know it's really expensive and tedious process to to hand label an entire data set。

I mean， I've been through the process， many of you who will probably encounter that process some time of your life。

So。So we need to make our data go as far as possible。And how do we do that。嗯。Well。

Maybe there's a way to artificially modify。The idea is there may。

 there might be a way to artificially modify the data so that it's subtly different。

But when the model sees it， it still has to label it as the same thing。



![](img/da35cb336ac343e25108423bf826146c_20.png)

So for instance。Let's say we had an image。嗯。O。Let's say we had an image of a parrot， right。

 The model is being trained to identify parrots。

![](img/da35cb336ac343e25108423bf826146c_22.png)

Okay， so we have this one image of a parrot。Looking majestic。Which is great， Which is great。

 But we can't train the model on this one parrot。😊，100000 times。

So may you so we need other images of parrots。 Now。

 barring us actually going to the Amazon and and like taking a bunch of photos ourselves。

There are things that we can do to make some， to make some。

New images that are very to make some new images from the old one that are similar。

 but are still different enough。Okay， they're different enough to the model so that。

There so that itll it wont only train It won't only learn that parrots are perfectly framed inside inside this box and always sit on a branch and stuff。

 It will learn other features of what a parrot is。 So， for instance。

 we could crop the image so that whereas before we see the parrot's full body and feet。

 now we only see the parrot's face。 So if we do this now on this image instead of looking at the model looking and seeing a branch or defeat identifying that。

 oh， this is a parrot because it has a certain type of foot shape。

 Now well have to see this image and sort of have to learn that， okay。

 parrots have this sort of beak shape。That becomes a thing that becomes a new feature that some particular convolutional filter will identify。

 You could flip the you could flip the image horizontally again。

 parrots don't always have to face the left。 They could face the right so that will make the image slightly different You could blur the image。

 You could make the image a larger contrast。 you could change the saturation or even the colors。

 I mean， parrots have all sorts of different plumages。And you can change your gamma value。

You can change the gamma value to get all sorts of different images。 right， So from this one image。

 you could get。You know。10 or maybe 20 more images。



![](img/da35cb336ac343e25108423bf826146c_24.png)

And if you do this， and you send this to the model， it turns out that this actually does help。



![](img/da35cb336ac343e25108423bf826146c_26.png)

This， this does actually help， help the model train to be get better identifying parentsts。

 And more importantly， it stops the model from over training。

 because that's the real hazard that you have with small data sets。

 You have such a small amount of data。 You don't want the model to basically。



![](img/da35cb336ac343e25108423bf826146c_28.png)

![](img/da35cb336ac343e25108423bf826146c_29.png)

Infer too much。 You don't want the model。 If you only， again， if you only had this one picture。

The model could very easily assume， okay， parrots always have this green foliage in the background。

 That's always what a parrot is。 But that's not true。 That's not really relevant。

 So that's why close being closed up or changing the colors。



![](img/da35cb336ac343e25108423bf826146c_31.png)

![](img/da35cb336ac343e25108423bf826146c_32.png)

That， those things started。嗯。Machine， machine learning。

 the whole idea behind machine learning is that the computer wants to be as lazy as possible。

 It doesn't want to actually learn anything。 It's like the worst。



![](img/da35cb336ac343e25108423bf826146c_34.png)

You can imagine it's just trying to get， it's just trying to get as as low a loss as possible and call it a day。

And so part of your job is to make sure that， yes， it is learning。 It is getting a lower loss。

 but it's also learning the right。So it's a little bit of give and take there。

So these are what's called， these are what what are they called image augmentations。 Basically。

 you have just a set of things that you can do。You。

 there are just a certain things that you can do to go from a single image to multiple images that。

Are the same image， but just subt changed in a way。And hopefully。

 the model will see those changes and realize that， okay。

I I need to look for a parrot feet instead of looking for a par feet。 I need to look for。

 I need to look I shouldn't care about which way a parrot is facing。

 It could face left or right and so on and so forth。Makes sense。 Oh yeah， please。Oh， yeah。 Yeah。

 So you could do multiple of these transformations on the same， on the same image and。

You could do it yourself。 I mean， by all means， if you want to like it's not actually。

 it's not too hard And Ptorch。 I grew up with like C plus plus and basically reading memory and manipulating memory and data。

 especially with like PGs and Jpegs， which aren't weren't bitms。 That was a whole thing。

 But Ptorrch makes that super easy。 So you could do a lot of these transformations either yourself。

 But Pitorrch has this neat little pi torch and basically torch vision have all these nice little helper functions that allow you to make all these transformations。

 And。😊，I think they have a couple functions that basically create do combinations of these transformations for you。

 just randomly for you。Be careful。 All I could say is that please sort of love a God。

 If you use To vision to make all these transformations。

 please just look at the data set once you're done with doing it。

 because you will not believe how many people I've seen that do these transformations and then just feed it straight into a model without looking to see what came out。

 And it's very easy to go。 It's very easy to do a whole bunch of transformations and end up with images that look like nothing afterwards。

😊，Look at your data。That' that's the most important thing I could say thiss the most important advice I could give you。

 look at your freaking data， look at what your model is actually outputting， yes。

 the loss graph is important， but it's not the whole thing in machine learning。Okay， make sense。

All right。Other aspects， I'm sure you guys have seen this。

 A dropropout is another way to prevent a model from。From overfitting。 So again， we have a model。

 This is a fully connected model， and it will try to find certain features and match on certain features and train itself to identify every possible little nuance in a image to make its job easier。

 So again， with the parrot， I'm sure that there is part of it that would look to see four green foliage。

 It would look at those pictures。 And if all our pictures with parrots had green foliage in them。

 There is part of the model that would sort of come to a conclusion。

 Parrots clearly have to be surrounded by leaves。😊，That's not necessarily true。 I mean。

 you can imagine a pair at a pet store or something。 That's not true。

 Real world caseword assumption will fall apart。 But that's sort of what the model wants to do。

 It's just trying to find little features that it could cheat to lower the loss as much as possible。

So a way to stop it from doing that。Is to break some of these connections。 Okay。

 if you're becoming too good at sort of identifying every little trivial detail。

 then maybe I could hack off part of your brain。 And so those so you stop being able to look at every single detail。

 and you're gonna focus more on the detail， the big details that matter。

 So that's the idea behind dropout。 The dropout is simply meaning that。😊，If a model is the dropout。

 the idea behind dropout is simply that if a model is overfitting。

Then the assumption is the model has more capacity。 It has more ability to it has more capacity。

 more memory than there are important features in the image。哎。So。

What we do is just sort of break up the model's capacity。 We just sort of， while we're training。

 this is important。 while we're training， we sort we just simply omit some of these weights。

 We got rid of some of these weights。 Some of these outputs。

 just break them and then train the model like normal。Okay。So。

Doing this actually does negate a big doing this actually helps a model。

 It stops the model from overfitting because， again， it's working with less。

 So because it's working with less， it has to concentrate concentrate on only those features that matter。

 only the big features， like what the beak or like if the， if the bird in the picture has a beak。

 if there's a wing， if there is a branch。That's， it has to focus on that。 It can't focus on， oh。

 is is this particular color present in the picture or not。So that's the idea behind overfitting。

I want to make sure okay， I'm wondering。There is， oh， please。い業い。Oh， so good， good question。

 So with dropout， are you actually manually going in。 And so for the longest time。

 the answer was yes， especially if you were using like sort of a basic coa or C plus loss。

 you would just use sort of a random permutation。 And then you would you would just sort of get a mass value。

 You would just you have a number of parameters。 You would calculate sort of a vector of randomness set of threshold。

 And then those values， you would just tell your algorithm， Don't update those values。

 That's just the idea behind dropout。😊，But right now， Piytorch lets you do it automatically。

 So no one does it manually。 But yeah， it did did pretty much do manually Also。 you。

 you had to do it manually back in the day。 But thank God Py Tors。😊。

And you could set the dropout rate also， so you could set between like， you know。

1% of the values could be， could be dropped or 10%。Probably， I haven't seen anyone ever go above。

I've seen 20%。 I haven't seen anyone go about 20%， though。 It's very rare。

 It's usually on the single digits percentage。嗯。Yeah。嗯。Okay， so other thing， batchs normalization。

 again。 So one of the， one of the。Okay， so we need non nonlinear activation functions。

 Why do we need nonlinear activation functions between each layer。ThatYeah， please。Exactly。

 if we don't have those nonlinear activation functions between each layer。

 then the layers could simply combine together。 You just make one massive linear layer。

 And that doesn't really help us。 I mean， for very simple problems。

 a simple linear network is useful。 But other than that， we need more， we need some nonlinear， right。

 so。That's good。 So that's good。 The only slight problem is that。

 especially if with certain activation functions， the introduction of these non linearities could introduce。

😊，Could introduce weird distributions。 You know， so I'm talking basically。

Pulseman like distributions， where you have a very strong， strong center around 0。

 and then you have a very long tail。So， in those cases。Generally， you don't want that。 General。

 those types of distributions that have very long tails that have lots of outliers。

 maybe that are bimodal。Generally， it does bad things to the network。 I mean， not it's not huge。

 Well， it depends on the network。 but generally， you want every， every。

 every layer to have sort of a Gaussian distribution of weights。Okay， so that's what you want。

You don't necessarily get that always。 So what you could do is simply normalize the layers。

 normalize the outputs at each layer so that they follow a particular。

 you they follow a particular standard normal normal curve。 And that's what bastion normalization is。

 All it is， is that。If you have a particular feature map。Hight times width， but times， you know。

 a number of channels， whatever。 Then you calculate the mean of the feature map。

 You calculate the standard deviation of the feature map。 And so what you take。

 basically all you're doing， this right here， this term right here is simply converting。The feature。

 instead of having a feature that's say，100。You are simply calculating how many standard deviations away from a mean that feature is。

Right， so that's you're normalizing it。 right， So instead of an absolute grade， for instance。

 you guys have， for instance， in a lot of your classes， you have absolute grades that are terrible。

 right， in the 30s。Real kick， A real kick。 real kick in the head when you get that， right。

 But if the average is 10 and then the standard deviation is like  two points。

 then you're sitting pretty， right， if you get a 30。😊，So same idea here。 We want to basically。

Compress in a certain degree。 we wantanna， we want to just renorize each of the variables to say。

 for instance， if there is one bear， if the average is。Let's say100。

 And then there's one variable that is 1000。 but the standard deviation is also。500。

 Then we don't necessarily want that huge range of values。 It'll just mess with our calculations。

 It's easier to just simply say， okay， that variable is simply。

2 standard deviations away from the mean。 That variable is simply 3。Or two， sorry。

 that's the variable simply too。So that's what batch normalization is。

 It's just simply normalizing the data to be normalizing the data to a more consistent scale。

And it's easier and it's easier for most， and it's easier just for on a computer from a computational from a computational perspective。

 Comps in general don't like to work with big numbers。 They like to work with small numbers。

Most of you are computer engineers。 you know， I mean。

 you could probably tell why that is from from your computer architecture courses。And。

Everything just works out much better that way。So the batchchelor normalization of function is simply the actual value。

 the feature value minus the mean divided by the standard deviation。

 This will give you the number of standard deviations away from the mean， a particular value is。

 Then we have two fitting parameters， gamma and beta which beta just sets the new mean instead of having a mean a 0。

 This will give you always a mean a 0。 maybe you want a mean some different mean。

 you could allow you could allow the model to take a new mean。And the， the deviation gamma， again。

 standard deviation gamma， which the model will pick itself。Okay。

 so just just renormalizes the data and makes things slightly easier to calculate。 Make sense。

Nice little trick。 Sometimes it works， sometimes。I don't think it's ever a negative。

 There are lots of times it doesn't necessarily work。

 but I don't think I've ever seen a time when this actually broke network。嗯。Okay， so major thing。

 So with dropout， typically with dropout， you want。Your。

 you want to you drop out only during training， right。

 You want the model to be slightly stupid during training。 so it doesn't overfit。But you don't want。

 like during evaluation， during when you calculate the actual validation accuracy， the test accuracy。

 You don't want the model to still be stupid， right。

 You want to use all its neurons it has available。So this is why Pytorrch gives us。By towards。

 she gives us a training mode and evaluation mode。If we do model that's train。

 this turns on training mode。 This means that when you go to train to model， Dout is activated。

 fashionization is activated， etc cea， etc cetera。 When you go to turn on。

 and then when you say my model that evaluation mode， then。Dropout is disabled。

 basically when you put the image， when you put the image through the model。

 you get you use all the all the neurons out to get the answer。

 Same thing with vascular normalization， same thing with a lot of other modes that you could selectively that you use with Ptorch so。

That's a neat little trick， I think one of one of the better things with Pi source is that it's its ability to basically allow you to simply switch between training mode and evaluation mode。

Essential， this is simply to turn dropout and batch normalization and other training tricks on and all。

Makes sense。嗯。Okay， so a bit of。Neural network history。 And really。

 this is convolutional neural network history because fully connected linear networks have existed for many decades。

 It's only in the last 20 years that machine learning has become popular mainly because of convolution neural networks。

 mainly because of GPSus because convolutional neural networks are amazing， but the downside is。

 you need a ton of computing power。 they have a ton of features， right。

 So you need a lot of computing power in order to train them。 So you know，30 years ago。

 that wasn't really possible to do on the standard CPU。 It will be too slow。😊，But then we get GPs。

 We get， we get basically large multi large processors that are thousands that are that can perform thousands or thousands。

 tens of thousands，100 thousands calculations in parallel。

 So that's what allowed convolutional networks to be。Trainable。

 And that's what allowed us to finally be able to。That's when it would allow machine learning and AI to explode。

嗯。So。The first class to generally benefit from CNNs was image classification。

 and we've seen image classification multiple times。

 effectively we get an image and we want to know if that image is a cat or a dog or a horse or a truck or whatever else。

嗯。So。So some of the important events with， with image classification。19， I forgot that this。

 I forgot that this was before 2000。 but Lena was was published in 1998。

Which was simply a convolutional， a very small convolutional network developed by Lecon at Bell Laboratories。

I' I don't think Bell laboratories exist anymore or if it does， it's a shadow of what it used to be。

 But this was actually this was used for the handwriting digit classification。 The MN data。

 So one of the reasons why MN is so popular。 like we use it all the time is because the MN was one of the first data sets that was successfully classified using convolutional neural networks and the convolutional neural network network。

 Licon showed it was actually very， very small。28 by 28 image，5 by5 convolutions。

 2 by two average pooling， another convolution， another pool， and then linear a couple linear layers。

 and that's basically it。 but it works really well on the MIS data set。That was。

 that was a huge success。 Then the image data sets。 Then after that。

 So the M this data sets had images of。 So we know what M this data set is， right。

 It's one of it's 10 categories of images。 just each category has。😊，8000， Yeah，8000。

8000 handwritten samples of of a particular digit。So that's awesome。 And like， that's a huge boon。

 Thank you thank God for the National Institute of Standards and Technology for creating that data set。

 It really helped prop up， prop up machine learning， but。😊，You know， that that it gets old。

 That data set is simple。 and， you know， it could be， it could get old eventually so。In 2009。

 Fei Fei Li and a whole bunch of coauthors started the creation of imagenet class data set classification。

So， this one。So here， they just simply wanted a large image classification data set and。

This one was took years。 took years。Took years and was hand labeled。

 And that is what's nuts about this data set。 is that even this is， this isn't even two decades ago。

 This is like 15 years ago that if you wanted a good data set， you had to hand label it。

 And so Fei Fei Lee like organize a huge effort to hand label， I think。Tens of thousands of images。

hand label tens of thousands of images and then and then host a image。

 host a host a image recognition challenge every year to see。

To see who could classify these images as well。 And this thing has been， I mean。

 this has been ongoing。 I think image is still ongoing。 It has a ton of images now over 1。

2 million00 classes and it's readily available in this Github repository。

 But the creation of this image in that data set and specifically this challenge sort of motivated a lot of people to explore to explore image classification。

 And then， of course， in 2012， only about 10 years ago， little over 10 years ago。

 Alex and I has published which。😊，Which was one of the Well， I mean， wasn't the first。

 prior to Alex that there were， there were entrants that use CNNNs。

 but it wasn't too popular in the computer vision and machine learning community， mainly because。

 again， convolutional neural networks are hugely are hugely resource intensive So there wasn't really a great way to train them。

 You just had to sort of do it one by one on your CPU。 It took a long time。嗯。And so。The genius of。

 the genius of Alex Khesky。Is that he figured out how to use GPUs to train his。

 to train a much larger network than。Was seen before。 So he used convolution here networks。

 but was able to use GPUs to basically calculate each of these layers parallel。

So it gave them a huge boost。 Again， it still， it still took， you know， days。

 weeks to train these models。 I mean， you know， Kudo was still new at the time。 So its it wasnt。

 and GPs didn't have tensor cores or anything like that。 So it took still took a long time。

 but at least the time was tractable。 At least it took days and not months years to do it。

 So by using a exceptionally large well， not exceptionally by using a large for a time convolutional neural network。

 Alexnet was able to。😊，Was able to pretty much dominate the 2012 CBPR conference。

But I think he got an accuracy of 80 ish percent。Which was。Which was substantially better than。

 oh yeah。 Okay， So 84%， which was substantially better than anyone else had had at the time。Yeah。

 this was， this was a huge thing。This was a huge thing at the time。 Then you have VG G。

 You have deeper convolutional neural network models。You know， you can always get deeper。

And so if you look at this actual。If you look at this actual model， I mean， it's kind of nuts。

 In two short years， you go from Alexcent， which was pretty much like basically。A hole just a few。

5 by 5，3 by 3，12 by 12 convolutions to just。An insane amount。

 But E G G basically got an even better accuracy score。 There we go。Yeah， then you have resonates。

 oh。Then。So。And then you have a new issue。Which is that there is a issue with a making the models ever。

 ever larger。And specifically， with making a， if you make， if you make， if you make a neural network。

 keep making it larger。 or keep making it deeper。 The issue。

 there becomes this issue of catastrophic forgetting。 Basically。

 the input becomes so far from the output that。A whole bunch of stuff happens intermediately。

 And then you start， the model starts forgetting。Features。From the input， it just keeps sort of， it'。

 it's like a game of telephone， right， If you guys have played that in school。

 you just get the image and then you get some features from the image and get some more features and get more features。

 But if you do this too much， you sort of forget the original image。So。Not good。

 So this is so there became。 So， you know， GPS allowed us to make bigger models。 But then there。

 but then we realized the deeper， like， if there's a point where the model gets so deep that it basically becomes worse。

 that it becomes worse。 and so。What do you do in this case， You simply。And what you do is this case。

 Well， resident researchers came up with what's known as a skip connection。

 This is one of the early forms of attentiontention， basically。

You have a bunch of feed forward weight layers， but also。

 you get the original input and you let it skip a couple layers。 Okay， so again， a big。

 a big step up for machine learning models。Is this idea of attention。

 which we're going to discuss later this semester。嗯。But。

The use of these the use of these skip layers allows us to make dramatically deeper layers because。

 again， we have basically the image doesn't have to go through every single layer。

 It could skip a bunch of layers and go and just get added to the feature set。So its this。

 this forgetting problem is effectively negated。 if you do this thing wisely so。

So that's where we're at。 That's where we're at， which is that you want。The image。

 and you want to know aspects of the image。 You want to basically get features of the image。

 but you also want to retain your original image。 So all this is doing is basically。

 you're taking in an image。 You're taking in parts of image。

 You're calculating features from those parts。 So you're looking at the new parts of image。

 You're calculating new features， and so on。Okay， so。This you do this。 Basically。

 this creates a deep network。But there's another way to look at this。

 And the way to look at this is basically。Time。the way to look at this is that you're first taking a small part of the image。

 you're calculating based off that。 then you're looking at a new part of the image。

 you're calculating based off that。 then you're looking at a new part of the image。

 you're calculating based off that。 and slowly you calculate new features。

 and then you process the image bit by bit and you combine that。Over time， Over death。Okay。

 so that's what motivates the next part of what we're gonna talk about。

 which is recurrent neural networks。 Yeah， Domin。哦。Oh。I honestly don't remember。

 I would have to look at the paper again。 This， this is taken directly from the paper。

 I don't remember completely what they're done。結断。At those。Maybe， maybe， I'm hesitant to say。

 I don't want to say the wrong thing。 Yeah， Patrick。Deline you can。You can't just。

Conal fans of one is thank。I not trying to recognize。So in。La which。Alright， thank you。 Wow。

 thank you， Patrick。 Did you read the paper。Oh， really， Oh， okay， I don't remember at all。 but okay。

 good。Okay， yeah。 So， so the idea you get ever deeper networks。

 The idea is that you process inputs piece by piece。

 You go process inputs and hiddener layers concurrently。 This brings you to the idea。

 This brings you to to pretty much the idea of recurrent neural networks。😊，嗯。So。In the。

 in the deep net architectures， we've explored for both both multilayer perceptrons and convolutional neural networks。

 These are all referred to as feed forward networks。 Basically， they have no memory。 It's just。

 you know， you have an input and it's just one state getting past to another。

 They cast a long chain of calculations。Okay。Now。Here's the thing。 So in life。

You don't necessarily have all the information all at once。

 You don't necessarily know the size of the information immediately。

you think of a sentence and with an image you have a piece of information that's always that you know as that the resolution is what 28 by 28。

 awesome。With the sentence。You don't know how many words in this sentence is。

 could be five words in the sentence， could be 43。So you need a new type of network that basically could take in。

A input piece by piece， and then process it over time。He， please right this。

So that's the motivation behind recurrent neural networks。That effectively。

 you have a network that is simply a memory state。Right， a memory state。

 and that takes in a particular input。 So the combination of this memory state and this input gives you a output。

 and it gives you a new memory state。😊，That's all our RNN is in its simplest form。

 You have a sequence of data。And at every data points， at t -1， you have the memory state H -1。

 you calculate a new memory H of T， and you calculate a and you calculate the output Y of t -1。

Then you go to the next input， you have a next input X of T， you calculate and a memory state。

 H of T， you calculate a new memory state， H of T minus1， and you calculate a new output， Y of T。So。

This model is computational though。 This is a recurrent neural network。

 It's named recurrenret because it's basically self referential， recurrent。Recur recurrence， right。

 I know everyone's favorite， everyone's favorite concept in computer science is recursion。

 you have so you get to enjoy here also。So。The most basic type of recurrent neural network。You。

 I whatever。There we go， okay。没。Is based the most basic type of recurren error1 network is again。

 you have a hidden state。 you have a X， you have a input state。 These get appended together。

 and then they get passed into two linear layers。 One linear layer is used to create a new hidden new hidden state。

 The other linear layer gets passed to， I mean， soft mass function and then gets and then its used to create an output。

Okay， so this is the simplest type of R N model， input， output hidden state。

There are many other more complex R andM models， but let's stick with this one for a minute。

Let's look at this simple pi torch R L model。 Let's look at an actual example。 For instance。

 let's give them the problem。That you have a name and you want to understand the nationality that the name comes from。

We want to categorize it according to what a nationality。 So a nice little data set we have。

 We have a nice little data set， and。无异议。嗯。And we simply。Have the names from 19 nationalities。

 We have Arabic names， Naha Baaz， Amari， Sal very Arabic。 We have Japanese names， Akimoto， Kira。

 Sakuami， we have Russian names， Bainovob， Kovi， Salalko， and each of these names sort of。Has a sort。

 a certain sort of。Quality， right， you see a lot， you see the T S a lot with Russian names。

 You see sort of names that end with 0 with O or a or I with Japanese names。 You see Nahas Baaz。

 you see a lot of Z and Arabic names， those sorts of things。 right。

 So we want to train the models to sort of identify the nationality of each of these names based off the name itself。

Okay， so what do we do Well， first。We have to pass a name into the R N。So how do we do that， Well。

 we could， Well， we would need to pass the data in sequentially。

 A name is simply a collection of characters。 So we need to pass in one character at a time。 Now。

 up until this point， weve the inputs have always been numbers， which。is。Not up until this point。

 the inputs have always been numbers。 You know， with images， each pixel is an actual RGV value。

 but that doesn't help us here because。You know， letters aren't numbers， right。

 So how do we pass in a letter into basically a numerical constructs？ Well。

 multiple different ways we could assign。 we could embed each of the characters as a particular。

 as a particular digit or embedding or more common。 We just embed the characters。

 What's as what's known as a one hot vector。In a one hot vector。

 I'm sure you guys have seen this before。 It's simply a vector of zeros。

 except for the place that that corresponds to a particular character。 So， for instance。

 a one hot vector for。For， if our alphabet was ABC D， E and the1 hot vector for a would be 1，0，0，0，0。

 the 1 hot vector for E would be 0，0，0，0，1。T out one hop actor's work。Fairly well。Yeah。

 one how vector work very well。 We'll get into other methods to embed。

 We'll get other into other methods to embed language or， or characters later in the semester。

 But this is basically the the the zeroth method， okay。So we have a one hot encoding strategy。

 which we could write a bit of， which we could write a bit of a bit of code about credits to。

What's his name， Oh， man， I'm blinking on。Credits to Patrick Lober。 There we go。

 Cred to Patrick Lober for making these nice little making this example。

 He has a nice little YouTube YouTube channel that。He teaches machine learning on。

 So thank you for credit to him。 But basically， you have a bunch utilities。

 utility functions that create one hot vector based off a particular。

That create a one hot vector there I create one hot vector there for every character， sorry。So。

For instance， for instance， the in the data sets that I mentioned the there are the characters are a through Z。

 both lowercase and uppercase and a bunch of and a bunch of。N a few， I should say， N a few。

A few punctuations。Especially like the apostries used a lot in African names or Middle Eastern names。

 So we need these few punctuas there。 So we have 5757 potential characters。 So we。All we need to do。

So so for each letter， for instance， for the letter J。

 we create a1 vector where it's all zeros except for the one which corresponds to that position J。

Okay， and if we want to have a， if we want to convert Jones to a vector， we simply have five。

1 hot vectors of size 67。Does that all make sense。So。Doing all that。

 now that we could process the data， we could actually look at the code。

 We could actually code up the R and N。So we imported our libraries。

And we simply recall the R model that we're trying to implement。Input， input， input。

 hidden layer goes to linear layers， softm output。And we write that in Pifor。 again， we。Again。

 we simply need to define a in function。And we need to define it in net function。

 We have two linear layers corresponding to here。And then we have a softmax layer here。

So we need to initialize these hidden layers， and then we need to have to know what the hidden size is。

 we could choose a hidden memory element of any size。And then we just calculate the forward network。

 We simply say the hidden。This， this is equal to the linear layer。

 the linear layer on the combined input and output。

On the combined where the input tensor and the output tensor arecatenated。

The output is simply equal to this linear layer。On the combined after。

 and that goes through the softmax。 And then you return the output and hidden。Values。

And then we also need to having a different function to initialize the hidden layer here。

So if we do all this。If we do all this， there we go。If we do all this， we could write the same。

 this is almost exactly the same code that we've written0 times100 times before。

 The training is simply we initialize the hidden， the hidden state to be equal to zeros。

 and we simply calculate the we calculate each of the output and hidden。

 we calculate an output and hidden for each character。Just run the R N on each character。

 And then we calculate the loss on the last output。We take the last output。

 we calculate the loss against the ground truth， and then we do the zero gradient。

 We calculate the loss backward， and then we optimize。

 and then we use the optimizer to optimize the model， okay。

And so if we do that and if we do that and we calculate we calculate the loss。

 we see that the loss goes from3 ish and it goes significantly down to 1。

3 okay not not the orders of magnitude decrease that we're used to， but again， these are names。

 names don't fall neatly within any particular nationality。 I think the model works pretty well。

Given that the input data is not。Names aren't very clean in general。Makes sense。Okay， so。Then。And。

 okay。Then there are other types of recurrent neural networks that we could go through。嗯。

But before we do just remember that Pytorch， like most things。

 Pytorch has a built- in library for current neural networks。

 So instead of actually programming the forward network。

 like we did last time we simply say instead of programming in the linear the two linear layers。

 the softm layer， etc， we could simply say that the R and N that we simply define a R and N layer thats simply N N do R and N input size。

 hidden layer size， number layers， batch first we'll get into what those mean， etc ceter。

 and then the forward will simply be the input， So the input put through the R andN layer。

Easy as that。And then the output could be anything。 Again。

 the R N gives you an output at every input step。So for certain situations。

 you might want the output at every input set but for certain situations。

 maybe like the one like classification， like what we're doing right now。

 we only want the output at the last step output after the recurrent neural network gets every single character。

So for that， we simply take the last outputs and then pass it through our fully connected layer to get a lo its。

Given that it's given to the cross entropy function to calculate the loss。Make sense。So。

Pi to is free， so it saves us some effort there。Other。

 other aspects of other improvements you can make on the recurrent neural networks。嗯。First， spelling。

Second， other aspects。 So one of the problems with forward only recurrent neural networks as we designed before is that。

 you know， not all the not all information is present in prefixes， right， there， I mean。

 the way we talk， You know， some of the information comes in at the end of the sentence instead of the first。

 that could be especially relevant because。Sometimes an apple is an apple。

 and sometimes Apple is the company。And so the model needs to be able to distinguish between the two。

 but the only way to distinguish between the two is to get the information at the end of this sentence instead of at the beginning。

So what do we do， So how do we improve a model in this case？ Well， we do what's called。

 we use what's called a bidirectional。N R N。Not elsesia。To calculate the output， we simply have two。

2 R N Ns running concurrently。 And the first R N gets， I mean。

 the first R N gets the input from x 0 to X N， same as before。

The second R N gets the input in reverse。 It gets the input from X， N to x 0。哎。So。After you。

 after you calculate the hidden states of both R N Ns。Basically。

 you calculate you get the input from0 to n， you get x0， you get the hidden state starts at 0。

 you get a new hidden state。 this new hidden state goes here。

 you get x1 new hidden state that goes here， so on。

 you calculate the hidden states of the forward RN， you calculate a hidden state of the backward RN。

 Then once you have the hidden states of both R andN。 at every point of the input。You then。

 you then put that pass them both to the2， to a feed forward network thatll let you get。

That'll let you get the output。Okay， so that's the idea behind a bidirectional R N。 Basically。

 you run a recurrent neural network forward and you run a neural network backward。

 and then you combine those two the outputs of those two recurrent neural networks into a set of outputs。

And then for instance， if you wanted to classify， you could， for instance。

 take the first output and the last output and then send those to a classification or do something different。

 It doesn't matter。 depends on the problem。 But the idea is that you could do the idea is that you can make a R andN。

 you could run it forward。 you could run it backward， you could run it both ways。 And in general。

 it performs better than if you simply ran it one way。And the nice thing is that， yes。

 this makes the calculation more complex。Especially if you had to do it by hand or like in Ny。

 but given thanks to Torch， we have given torch the NN do R&N module has a little bidirectional has a little bidirectional option that you could set to true to make the re neural network bidirectional。

Sacks RN， similar idea。Well， stacked R N are simply the same idea as stacked feed networks。

 You want maybe having more layers allows you to get more more complex non nonlinear functions。

 right？ So， for instance， in this case。You have a single R N that's calculated as normal。

 Then the output gets fed into another R N that's calculated as normal。

Same idea as a multilayer network， I mean。Its， it just works better because it allows you to get more。

 it allows you to fit the data in a more complex。 It allows you to fit more complex data。So again。

 a bit harder to calculate。 But thanks to pietor， you could set the number of layers。

 a default to one， but you could set 2，3，100 layers。

 and it'll be able to create a stacked R and N structure。Okay， so one of the issues with。

 with R N S is that especially for long inputs， the further you， the it has this idea。

 this issue of forgetting。Basically， you you keep， you keep running the R and N。

 And then the further it gets from the beginning of the input。

 the more the the less likely it is to remember features from the beginning of the input。

 It only has one hidden state。So， you know， it keeps recalculating and hidden safe based off the current input。

 and things get lost。 You know， it's like no， it's like human beings。You keep doing stuff。

 you keep doing stuff， the stuff that you did at the very beginning of your project gets forgotten compared to the stuff that you did right now。

So to avoid this problem， other R N structures have been proposed， the most popular。

Of which is the long， short term memory。 The idea behind this。

 this structure is simply that you could have multiple gates。To multiple hidden states。

 you have a hidden state and you have a cell state。 The cell state is a memory。 The hidden state is。

 is the cell state is basically like a module memory。

 The hidden state is basically module thought process， feature mapping。Okay。

And so what you have here is that you could have multiple options to forget or add。

Add data to the cell memory。So what you do here is that you combine the。

You combine the x and H inputs。And you have what's called a forget gate。

 or over here you have the cell memory。This is passed through a multi This is multiplied by the sigma function of the sigma function of x1 times H times the respective weight parameter。

 So what do we know about sigma， We know Sigma goes between 0 and 1。

So because sigma is between 0 and 1， there is to be some values 0。 There will be some values 1。

 right， So this gate right here is going to tell the cell those values that is going to set certain values to 0 and tell the cell。

 just forget that data。We have another gate。That is simply called。The input gate。

 this new gate takes in the takes in the hidden state and the input and adds it to the cell memory。

Okay， add a portion of the input in hidden state to the cell memory。 So basically。

 at every so we first forget some part of our memory， then we add to some parts of our memory。

 And then finally， we calculate the hidden a new hidden state。 That's called the outate。

 So this is the idea behind a long， short term memory。

 You have some long memories that persist over multiple cycles。

 you have some short term memories that get that get added and get forgotten at every at every possible time step。

😊，Okay， so a little bit of a complex， complex function， but it works pretty well。

 And as you probably guessed。Pi tour allows you to implement an LSTM fairly simply。

 just simply using the N N dot LSTM file， N N LCM file。嗯。And。There， I mean。

 I included links all throughout this lecture so you could look at some very good tutorials all over all over the Internet。

 One last or R M before I let you go is called the G recurrent Ne network G recurrent unit。

 it looked simpler than the LSTM， but actually came after。 And so the idea。

 the issue with the LSCM that people had was that it was complex。 So oh。

 I forgot the authors of this paper。I forgot the authors that made the GRU。 I'll remember eventually。

 but the idea was to simply make a， a simpler LSTM。

 So the good thing about the G RU is simply that you could get the same performance of LSTM。

 except without that cell hidden state。😊，You， without that cell cell hidden and say。

 instead it's' it's instead of a cell memory， you have what's known as a candidate activation vector。

 which is， which acts a lot like a memory， but is actually just just a new layer that。😊。

New layer that gets values from the hidden layer and then produces a new memory based off that。

 So again， GRU very popular and works large。 It works as well as LCTM sometimes better。 And again。

 with pitorrch， it's very easy to implement for whatever function。

 You simply replace LTM with GRU All that that's that。And then there is a very。

 I highly recommend there's a very famous blog posts called unreasonable effectiveness of RNs。

 And it talks about how pretty much every every different machine learning problem can be constructed。

 can be solved using a R architecture。 So this is a picture from a blog post。

 and it just simply describes there are some problems that have a single input and a single output。

 This is like image classification。 So you get a single image in。

 You get a single classification output。 There are certain problems that have many input into one output。

 This is like sentiment classification。 You get a Amazon review。

 and you want to know if it's positive or negative。

 There are many problems that are basically many input and many output。

 So this is like text this is like translation， part of speech tagging。 that sort of thing。

 many to many。 So all these problems could be handled by recurrent neural networks。

 which is why there're so。😊，They're so important。O， all right。Long lecture。

 but that's all I have to before today。 I included a lot of links inside this inside this Jupyter notebook。

 so feel free to go through it and go through all the little blog posts and references that I included because I tried to only include the ones that I really like。

😊，All right。Have a good day， guys。 I will see you Thursday。



![](img/da35cb336ac343e25108423bf826146c_36.png)