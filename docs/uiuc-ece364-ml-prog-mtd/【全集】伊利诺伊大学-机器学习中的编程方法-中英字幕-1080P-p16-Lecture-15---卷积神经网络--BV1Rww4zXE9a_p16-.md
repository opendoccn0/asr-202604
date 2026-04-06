# 【全集】伊利诺伊大学-机器学习中的编程方法-中英字幕-1080P-p16-Lecture-15---卷积神经网络--BV1Rww4zXE9a_p16-

Alright。Let's see。Allrry。Oh， they actually replace the batteries up here。It's kind of cool。

This is the first time I've seen to make back be like uncharged。Okay， yeah， so。What a beautiful day。

 In't a nice， shady day。 But thank you guys for coming。 We today is this 16th lecture。 Yeah。

16th lecture。 So we're making good progress。😊，Les than 10 lectures。

We have 10 lectures after this so yeah we're making good progress towards the end of the year。

 So today we started our discussion of deep neural networks by discussing multilayer multilayer perceptrons。

 multilayer networks basically last lecture Saute we're just going to talk about convolutional neural networks。

 these are the type of networks that you commonly see when we。😊。

When we start processing images for reasons that will become very obvious later。Yeah， for， hopefully。

 for most of you。Well， I'm going to leave that thorough aside。 But in this lecture。

 we're going to discuss convolutional neural networks。

 discuss the attributes of convolutional layers and the advantages of CNNs with respect to the parameters and spatial information within the data。

Okay， yeah， please that way。Oh， sorry。 I forgot to mention M B convert I was using a new library today。

 and M B convert was just behaving badly with it。 So that's where I was all morning。

 I was trying to make this stupid Jupiter M B convert working with the Open C library。

 So I'm gonna I'm gonna upload the actual， I'm gonna upload。 I think I think I know the problem。

 but it's gonna require me creating a new whole new environment。 So I'm gonna。

 I'm gonna fix that later today。 But I did upload the code。

 So you could look at the actual Jupiter No。 But hopefully also we have the slide here。😊，Yeah。

 sorry about that。I didn't realize it would， it would pose a challenge until it was too late。

 I should have tried it last night。Alright， so let's just refresh our memory with with regard to multi layerered networks and。

😊，Let's。Recall， let's recall。 we have a multi layer network。 It takes in an input。

 which is some some vector of real numbers， and it's put through a series of K layers。

And each layer is composed of a multiplication of the weight matrix。

 according and accounting for a biased term， right。

Even though we don't specifically specify it anymore。

 the bias term is almost always present because that little bias sQs true term。

 usually people put it on， and it does make a difference making when you're actually training the network。

So let a particular weight matrix den let WK denote a weight matrix that K。 then we have。Basically。

 this complex function here， where。Everywhere， x is multiplied by the first layer。

 then it put through an activation function。 Then that is multiplied by a second layer。

 activation function all the way down the line that will multiply by the K minus2 layer。

 activation function， K minus one layer activation function and K layer。😊。

So what's important that we discussed last time is that every layer needs to be separated by a non nonlinear activation function。

This is to stop because this is to stop the layers from combining with each other and forming just like one large。

Set of slopes， right， Because if we， if these， if these activation functions were' in here。

 then what you would essentially essentially have would be constant matrix， times constant matrix。

 times constant matrix， times constant matrix， time constant matrix times X。

Which is a linear function， right， All those constants reduce into one constant。

 And you get a linear function that way。 We don't want that。

 So the So the special thing we have to do with multi multi layer networks is simply insert in。😊。

Actation constant activation， sorry， activation functions in between the layers to get to get a final output。

And。And， oh， and I should mention that not every each of these activation， these activation。Oh man。

 this is gonna be hard。 These activation functions don't have to be the same。 after every layer。

 In fact， they frequently aren't。 There's a whole， whole slew of literature， especially。

 I want to say around the mid 2010s， which try to argue one distribution of one like sort of permutation of activation functions is better than the other。

 I don't think there's any sort of theoretical backing behind any of that。

 It always depends on the data。 But I want to really emphasize these sorts of things。

 These activation functions are different。 It is up to the user to decide whats your activation functions should be。

😊，嗯。And so。For a K layer MLLP， we have a K minus1 activation functions。

And so each of the layers with the activation function becomes the hidden layer。And。What else。

First layer has a matrix。 Oh， so remember that the hidden layers is all they're really doing。 the。

 all the hidden layers is doing is transforming a input of size。D to a input。

 input a size n to a output of size D， right， That's really all the， all the each layer is doing。

 It takes in an input。 size Z transforms it into another size N。 and sometimes。

It goes sometimes each subsequent， each subsequent layers makes the input smaller and smaller or smaller out to the output。

 Sometimes it makes it larger。 Maybe you have something convex。 You have a convex network。

 doesn't really matter。 again， up to the user。 But that's all each hidden layer iss doing。

 just taking something small， making it big or taking something big， making it small。

And it does that often enough。 You get a complex function that basically could match。

That could match the。The outputs， the classification output of any date of most data sets。So。

In this case， so in this way， So all this is to say that the depth of a the depth of the depth of a multilay network is simply the number of layers that makes sense。

 But multilayer networks also have a width which generally is defined by the size of the largest hidden layer。

 that's generally what people use as a width。嗯。It's kind of like， oh notation， asymptotic bound。

 largest largest width the largest layer defines the width。嗯。Okay， so last time we saw that。

We could last time we saw multilay networks are useful because they could give you a nonlinear boundary where you initially only had linear boundaries available to you with linear regression or with logistical regression either way。

 you only had that linear boundaries straight line of available to you these multilayer networks。

 What's nice is that they combine all all these boundaries together to get a new super boundaries。

 So they combine linear boundaries together to get nonlinear boundaries to combine those nonlinear boundaries together to get even more nonlinear boundaries。

 And after you do that a couple times you're able to match this sort of classification of the data perfectly。

And we also saw towards end last lecture that multi the multilayer network achieve a near perfect training accuracy on the fashion and this data set。

嗯。With a fairly strong validation accuracy， up to 80%。 Why is the validation accuracy only 80%。

 Let me ask you guys。Why couldn't I get why doesn't the validation accuracy match the training accuracy？

Yeah， please，Yeah， yeah， that's that's a pretty good way to say。 So the important thing to remember。

 remember the difference between the training the training set and the validation set is that the training set is the stuff we're actually giving to the network。

 the stuff that the network is changing itself to match and the validation set is something that we're keeping aside just to give us give us the programmer unbiased unbiased evaluation of the network and then test then there's the test set。

 which is something that you know we compared in our network with with other people that we don't even have access to right But the difference between the training。

 but the difference between training validation is that training。

 the network is trying to match validation the network is not trying to match And no matter what you do。

 there's gonna be some difference between the training and validation the validation sets。

 there's gonna be some minor things that are different maybe there's slightly more dogs than cats in the training。

😊，Set then in the validation set。 So if the network keeps training on that。

 it's going learn it's going sort of it's going to overfi on that thing。

 It's going to make itself more specialized source ox and less specialized source caps。

 And that once you get to the validation set， that's not ideal So that's the reason why。

 So that' that's exactly So the term we use for that is exactly overfitting basically the network keeps trying to perfectly predict the training set。

 which is great。 But at a certain point， it comes to it comes to the detriment of the validation set。

 So either you plateau either your validation accuracy plateaus or worse your validation accuracy you could actually decrease。

😊，嗯。AndActually， I should。 That might be a good thing。 maybe next time I。

That would make a good homework problem to see the validation accuracy decrease。

 I've got to think more about that。Yeah， you have to find just the right data set。 But anyway， so。

 so we， so in the， in the last lecture， we didn't， we saw basically the validation accuracy plateau around 80% makes sense。

 And the training accuracy become near perfectfect， so。😊，One thing that's interesting。Is that。

 in theory。Every， in theory。The network isn't necessarily looking at。The， there's no spatial。

 there's no spatial relationship between the pixels and the network。 right。

 When we take the image in， we basically convert the image into a single vector。

And then we pass that vector into the network。And then every single hidden， every single hidden。

Hden perceptron is connected to every single picture， every single pixel in the picture。And then。

Every single perceptionron is connected to every single pixel。 So therefore。

 there's it doesn't view any pixels as close together or not close together， right。

 because it's just connected to all the pixels。 Every single hidden element is connected to all the pixels。

So why， so what does it really mean。For the network。What does it really mean for a network to。

For a particular picture to be a picture of pants。You know。That's sort of weird， so。

So because it has no spatial， because it has no spatial awareness。

 it means we could do something quite。 It means we could mess around with the。

 with the network a bit。So one thing we could do。Is we could scramble the images。

We could scramble in images for we have our old fashioned Mnes data set here。

And the other thing we we have a new fashion on this data set。

 but we'll call it scramble fashion M this data set。

 And all it does is that it permuteates the data set in some random manner。😊，Okay， it basically。

 we we have a permutation。 Remember， theres it's a 26 by 26 data set， so。Were。

So we're just gonna the what is 784 pixels。 So we're just gonna find。

 we're just gonna basically reorder those 700 find a reordering of those 784 pixels。

 We're gonna keep that reordering consistent among all the images。

 We can't just have a scrambled images for every single different scramble for every single images。

 But we're gonna have the same scramble for every single image。 Okay， so。What we do is， basically。

We initialized a new scramble data set and where we had a picture of pants before， we now have。

Something。We have a whole thing。 We， we have a permutation of that image。Okay， so the question is。

Canden networks still learn this。To us， this is garbage right， to us。

 this is garbage because our human eyes are are't looking at actual pixel values or anything like that。

 or human eyes are looking for edges， they're looking for shapes， etcter， right。

 So permuting the images like this would completely throws us off。

 But it turns out with a multi layerer perceptron。It's not so bad。

 So we do the same thing that we've done before。100 different times。 We have a， well。

 instead of instead of two layers， we're going do a three layer。 MLP Now we have the same。

 we have the linear。 we have the input layer， the first fully connected layer。

 second fully connected layer and an output layer。And we connect them all like so。

 then we do this same old training loop that we've done 10 different times。Which is。Get。

 which is get batches from the training loader。Ofpt set the gradient to 0。 make some predictions。

 calculate the loss。Calculate the gradients。And， and iterate on the。

 and iterates on the parameters in the model。All that is pretty simple。

 And then we simply record the loss and。We record the loss and accuracy for， for the sake of our own。

For our own sake， for the sake of crafts。And then so you do the same thing that we've done 100 times before。

 By the way， isn't it nice that the thing that we've done 100 times before is reduced to five lines。

 Pretty great， right？ Thank you， Pi torch。😊，And also we have a helper function。

 this just calculates the accuracy， the accuracy for a model on a given input data in given labels。

So we do that， and then we plot。 And when we plot， we see。That the training accuracy。No。

 you're not gonna okay。I could go。 there we go。We see that the training accuracy for the original。

 for the model trained on the original images。And。And it trained on the original images and evaluated on the original images non permuted method。

 the training accuracy goes to 100%， and the validation accuracy goes to roughly 80%。

Pretty much the same as if you scrambled the model。 Now， with the scramble model， remember。

 we're still training the scramble model on scrambled images。

And so like it's we're training the scramble model and the scrambled images。

 Apples comparing apples and apples。 But same pattern。 Training accuracy goes to 100%。

 Validation accuracy goes roughly 80%。 Yes， Ka。Are they all sc to be saving？

They're all scrambled in the same way。 So that's the key。 So if we。So just going back here。

So right from the beginning in this scramble dataset set， there we go。

 We calculate a random permutation that we store with the object for all the images。 Okay。

 so if we didn't do that， so that's a good question。 What。

 what do we think would happen if we didn't do that， if every image had a difference。

Had a different scramble。 Would the model learn anything。

Is there no information that the model could abuse used， It'll find something。 Any thoughts， yeah。

Yeah， I think it would learn maybe that， you know， like， like shirts are correlated with higher。

 like higher pixel density， things like that。 So it might not get a completely random accuracy。

 So it will get something above random。 That might be a good experience。

 So if they want to do this at home。 Take the code， try。

 try just a random permutation per image and post on piazza what you get。

 I would like to see the number。 So I don't think it would go down to 10%， right。

 there are 10 classes So 10 classes， you would expect just a terrible model getting correct getting accuracy at 10%。

 right， You wouldnt expect anything lower。😊，Let me see， as I'm saying that， I'm wondering。

 do we start off， Yeah， we start off at 18%。At 20， well， that's。Yeah，25%， yeah。Yeah。

 so you wouldn't expect anything lower。 You would expect it。 You would expect the。

 You wouldn't expect the models to get anything lower than 10%， but。



![](img/0891498281beffa7524141aac7acf1d5_1.png)

![](img/0891498281beffa7524141aac7acf1d5_2.png)

There there probably is some correlation。 There probably is some correlation because the only thing you would have。

 if you completely scramble each image and add a random scramble for each image。

 you would have you all you would know is that。X X pixels had had the value of one。

 Y pixels had the value of 。8。Like Z pixels had to value a。6 and so on and so on。 right。

 So there's probably some information there， but it's probably not。

 it's probably or probably not get very， very far with that information， so。



![](img/0891498281beffa7524141aac7acf1d5_4.png)

But that's a good question。 excellent question。 I was wondering about that， too。

 but I just ran out of time to actually make a test out of it。So the most important thing， though。

 is that the scramble still works。 If the image is scrambled， even though our。

 even though our pattern recognition brains can't recognize images， the model can。

The model can work with a scrambled image work with permuted images to get some good accuracy now。So。

 that's kind of cool。Of course。Let's go last slides。Of course。So， oh， by the way。

 I forgot to say the， the， the word for this is permutation invari。 That's when a model is able to。😊。

When a model is able to process。A piece of data， even if the data is permed in some fashion。

 that's what it's called permeization avari。 And that comes up with and with especially with language processing models。

 often， because， you know， a lot of like bag of words。

Permutation andvari when you toss everything into a bag and just get features based off。

 how many times each word appears in my paper。's what that's what permutation andvari means。

 So it does come up。嗯。So。So that's something。 So that's， so that's a term that's useful。

 And we'll come up later。 Of course， the other thing we could look at is could one model。

 for instance， could the model trained on the standard data set。

Get get anything from the model from the shuffle。 could the model could the model trained on standard data set evaluate the shuffle data set and vice versa could the shuffle data the model the standard could the shuffled model could the model trained on the shuffle data evaluate on the be evaluated on the standard data。

 And so the short answer is no So the short so right here。

 I'm evaluating them on the test on the test portions of the corpes So again。

 with the test with the test we get accuracyacies and the 8080% range。

 And evaluating the standard model on the shuffle data set gives us an accuracy of 9% evaluating the shuffle data set on the evaluating shuffle model on the standard data gives us accuracy of 10%。

 right So effectively we're。😊，Effectively， ran。So。Not great。And actually， as I'm doing this。

We don't need that。 That was debugging。嗯。Okay， so。The question， the major question here。

Is this this a good thing。Is permutation invari a good thing。On one hand。You know。I mean。

 it doesn't hurt。Right， like。Imagine your， your， your video camera screwed up。 And like。

 it's just sending like the， the channels， the bus channels are all crisscrossed or whatever。

 it's sending information in a weird way， but it's sending information in a weird way consistently。

Could be useful。嗯。对。Seeve something wrong， right？ What's wrong with this。Yeah， please Patrick。Yeah。

 yeah。 it， it's not。 it's basically。It it's， yeah， it's pointing。 it's pointing。

 It's pointing to a fact it's suggesting that it's not efficient， right， It's。

 it's it's suggesting that it's using， it's basically a brute force at that point， right。

 And that's not a great thing to be when you're an engineer。 when you're a physicist。

 you're just trying to prove something works， then， the brute force is your is your best buddy。

 But when you're an engineer and you need something to work well。

 because you need to go home eventually。This isn't great。 And it's not great， especially because。

 you know， the model， the the thing we're working on here， the number of pixels。 It's what，26 by 26。

 we have， we have 384 pixels。AndThen we have a whole bunch of weights in layer 1。 We have， we。

 we have 128 hidden layers。 So we multipied that by 128。 We have 128 biases。

 that gives us 100000 parameters just for the first layer between the input and the first hidden layer output。

And then for the second hidden layer， we have 128 hidden layers that go into 64 hidden layers。

 hidden perceptions， So plus 64 biases， another 8000 parameters， another。

 and then for to third hidden layer， we have 10 outputs，64 perceptrons，10 outputs。

 So we get another 650 parameters。 So we have 100000 parameters。Right， so。

It's not a terrible amount of parameters。 It's not， it's not an obscene amount of parameters。

 L L Ms have trillions of parameters， and they're pretty great。But big is only。

 big is only good if it performs a big task well。 And the thing is that， again。

 as we left off last lecture。If the image size goes up to 256 by 256。

 the number of the number of parameters explodes to 4 million。Right。And that's。4 billion， sorry。

 the number of parameters explodes up to 4 billion， so。That's not good。That's not good。

 like the the number of parameters， like the number of parameters。

4 billion parameters to just classify some images is a terrible， terrible， terrible。

 and terrible thing。 Even if you have permutation invari。

 There's not a lot that you could justify that， right。

 There's no point in taxing your graphics card that much。

 If all you need to do is classify images into you think the categories。

 And that's sort of the issue， right， You're not making good use of the parameters。

 There are other issues， of course。嗯。There are other issues where。You know， the model。

 the model becomes is permutation avari， but it also is slightly。It's slightly stupid。

 And so there are， there are other downfall in the models， specifically。

 since we're not using spatial information。It's getting very used to。I mean。

 especially since we're not using relative facial information。

We are using absolute spatial information， right， We are used basically the middle。

 the middle pixel in the image will always appear at the same point in the vector。

So even though we're not detecting an edge in the picture。

 we are still giving it some sort of spatial information。

 We are telling it that the middle pixel pixel in this image is white。

The leftmost pixel in this image is black。 that sort of thing now。Not not an awful thing。

 Not an awful thing。 but when you're when your position。

 when you're the position information that you're giving to the model is always absolute。 Basically。

 you're giving the model， this pixel， this absolute position is this value。

The issue is that if the position changes a little bit， the model becomes。The model screws up。 right。

 The model becomes very sensitive to the change in the position。So to demonstrate that。

 I came up with a little， a little motivating example， similar to the shuffle data set。

 except instead of permuting the image。 So instead of permuting the image。

 all I'm doing is shifting the image slightly to the right and slightly down。Right， easy。 not。

 not too bad。 So I created this So we created a new class standard fashion Ms data set。

 and we fill it out same as always， we download the data from the， from torch vision， we I mean。

 we fill out this， the underscore land function。 And when we do the。

 when we do the get item function。 all we really do。😊，Is shift the shift the data。 Oh。

 all we really do is we shift this image data to to right and to down by some set values。

 When we created some set values and values we passed in when we first created the data set。Okay。

 so for instance， when we first create this shifted fashion on this data set objects。

 I'm telling you shift the image over by two pixels and down by0 pixels。 Okay。

 so I'm literally doing a two pixel shift to the right。😊，And what will happen here。

 I download the data， but when the actual when the rest of my model calls like retrieves the data。

 it will this data set will return the image where the Xstar is moved over slightly and the rest of the image the rest of image the rest of the image is just black。

 zero this is what's known as zero padded。0ero padded data。 Basically。

 you're shifting something over and the extra， the extra bit that's added in， it's all equal to 0。So。

Pretty simple， pretty simple data set。 I'm not doing to anything too special here， so。Again。

 just to visualize it， we have a set of pants， and then we have a set of pants slightly to the right。

 off center， right。This is a thing of the And this data set that most of it。

 I think all the images are pretty much centered。 which sure really shouldn't matter much。

 but you'll see in a minute， if it does。Okay， so that's all that data set is。

 That's all the shift data set is。 I'm just shifting the shifting the image over by a couple pixels。

 the image the columns that the columns that get shifted out of the range basically get discarded and the columns that get shifted into the range。

 I just fill with zeros， which in general shouldn't affect the images too much。

 I wont concede that there might be a case， especially， for instance， in this case。

 if I was to shift down， part of the pants might get might get cut off。

 but it shouldn't do it shouldn't affect that it shouldn't affect the model too bad。

 right it wouldn't affect us。So。If we take the shift data set and evaluate it on the standard model。

 the model that was trained。Using the。Same non， the fashion non permuted data set。

 the fashion M this data set。 if we train， if we just evaluate that model on the shifted data set。

 on the shifted images。The accuracy drops from 80%。To。39%。So that's a pretty big drop off。

And it's not that big of a difference。 That's the issue。 It's not that big of a difference。

 All this is is。A little bit of shift。 It's two pixels。It's not like I'm doing it。

 It's not like I'm completely altering the images。 But the issue is that the model is used to seeing things centered。

And when something is slightly off center， it freaks out。Right， it doesn't completely。 I mean。

 it doesn't completely fall apart。 But this is a pretty big drop off。 and it's worrying， right。So。

New things are required， right What's really we need is a way that instead of saying that， okay。

 this is a pant， because this pixel needs to be white。 this pixel needs to be white。

 the center pixel should be black， etc cetera， et cea。 We want to be able to see that， okay。

 this is a pant because there's a line like this。 and there's a line like this and line like this and a line like this。

 And there's some outline that forms the general pan shape。 We want to basically process our image。

 We want to process each pixel with respect to the pixels around it。

We don't want to process to pixel。On its own or in the company of the entire image， right。

 We want to look at the pixel with around we want to put look at each pixel with regards to the pixels around it。

That's it。So to do that， we need a new type of network。Yeah， we need a new type of network。

 And that is where convolutional networks come into the play。So。Convolutional layers。

remedymed these issues by using spatial information I usually layer。

 and not having the number of parameters scale with the size of the input data。And。

And so convolutional layers， as you can， as you probably already know， rely on convolution， which。

 which we'll look at now in the next， in the next section or two。So， convolution。And。1 sec。

We forgot to make these slides。There we go。So， convolution。Fully connected layers。

For fully connected layers， we know we have a particular image here。

And we know every pixel in this image is connected to every pixel in the hidden layer， right。

 And each of these connections has its own weight， and each of the weights could be different。Right。

 makes sense。 That's what we were doing so far with the multi layer percepts。

We could have locally connected layers。 This is a abstraction of convolutional networks。

 but locally connected layers are a thing where each hidden layer。Is connected to each hidden， Oh。

 each perceptron， each hidden perceptron is connected to a group。Of， of pixels。Is connected to a。

 is connected to a group of pixel。 Basically the pixel， a pixel and its nearest neighbors。

That's what each of of these perceptions is equal。So whereas before you whereas before you basically took an image。

 maybe a 2D image， and you and you connected it to a very long vector of perceptrons。

 Now you take a 2D image and you connect it to probably a smaller 2D image of a 2D matrix of perceptrons right And this。

Isn't a bad thing。 This is a bad thing because mainly because at least in this case。

 you have difference， you have difference hidden， hidden elements。Thats care about the。

 care about the pixel and its nearest neighbors， right。

 You have some relative spatial information going into the model。The bad thing。

 So it's not necessarily about this， is somewhat of a good thing。Of course。

 the not so great thing is that in practice， this becomes a you still have a ton of。

 you still have a ton of weights that needs to be trained。 pretty much the same issue as here。

 except there are just less weights， right。But at least in this case。

 you have much less ways to train。 So this is one optimization we can make。

 We simply say each hidden and perceptron is connected to a local group of pixels。Okay。Not bad。

 but maybe we could do better。The better way to do it is simply to say。Each each perceptron。

 we have a locally connected layer。But we say basically that each of these weights。

 instead of every single weight having a different value。

 we say that each of these weights are the same value。 So， for instance。

 the leftmost pixel the leftmost pixel for each local group has has the same weight that is connected to a particular dedicated hidden perceptron。

Okay， so why do we do this。Well。We do this because the number of weights。

 the number of trainobyl weights severely gets smaller。Right， that's a good thing。 The number。

 this allows us to basically， instead of having。What is it 1，2，3。

 Instead of having 9 weights to train now doing things this way。

 it lets us have only three weights to train。And。It's actually kind of a good thing。 right。

 It's kind of a logical thing because let's say we wanted to look for edges in the picture， right。

 So we look for an edge in the local group。😊，We look for a particular feature， right， the red blue。

 the red green and blue feature。 We're looking for this feature in this local group， right Now。

 when we go to another local group， why would we want to look for a different feature。

 We still want that feature。 right， We want to find this feature in all the different local groups。

 we are effectively filtering each of these local groups and trying to find a particular feature for a particular filter。

 So instead of saying， okay， each of these weights is something different And we got to do all training for each of these particular parameters。

 we simply say， okay， we have one filter and we pass each local group through that one filter to get some new hidden layers。

 And then we do that again and again， to get new features。😊，Does that make sense。So。So。

That is what a convolutional layer is。It is simply the idea that you break the image up into smaller local groups。

And then you pass it through。Through what's called a filter。Right， and with this filter。

 all it's doing is simply looking for a feature， so。

Let's discuss what so this filter is so this is what convolution is。 So let's first。

 let's backs first discuss what a convolution is and then see exactly how。

 exactly what this does to an image。 So let's first jump back in see what a convolution is。

 And from Wikipedia。From Wikipedia or w Wiki A E D。Wki at。 There we go。呃。

We we know that a convolution in mathematics， a convolution is a mathematical operation on two functions。

 F and G that produces a third function， F G as an integral of the product of the two functions。

 after one is reflected about the Y axis and shifted。😊，So what does that mean。

 It means that the convolution of two functions is basically you take F， then you take G。

 you reverse G， and then you slowly pass G through F。

And whatever the area that the intersected area between those two functions is。

 that is your convolutional value。So。There are a lot of simple convolutions that you could visual visualize visualize here。

But。The truth is， I don't think we need to go that heavily into convolutions。

 because most of you have probably seen convolutions before。

 haveve hopefully seen convolutions before in E C E 2，10， right。

 convolutions are our mainstay in signal processing。So。Formerally。

 a convolution between two functions is integral for X， X of X of tau for H as T go minus tau D T。

 Basically， we should flip H around the y axis。And then we integrate the function。As we。

 we integrate tao over this time scale。Okay， same as we saw in the image。So。In the discrete sense。

In the discrete sense。So as an example， for instance， if we have two signals， two functions。

 I should say we have x， which is 2，1， negative 3，04， and we have H， which is 1，0， negative 1。

 What we do with a convolution is simply we flip H。We reverse H。Basically， gets。Negative 1，0，1。

And then we slide H over x。 we slide H over or under x。

 and we simply multiply the overlap of the two functions。So in this case。

 the convolution of x and H is simply the first step that x when x and reverse H intersects。

 basically only the element2 and1 are overlap， so we get two here then H slides to the right so making2 and0 overlap that gives us0 making 1 and1 overlap that gives us one。

And so on。 we do the process。 We slide H to the right consistently until H H and X will no longer overlap。

 resulting in a convolution of the two functions of 2，1， negative 5， negative 1，7，0， negative 4。Okay。

So。So。Used a lot in signal processing， right， This hopefully when you guys had to suffer through four year transforms and all of that。

 this is what you did a lot， right？ So hope， so this isn't new to you。But。But maybe in a 2D network。

 maybe a 2D network is， it might be a bit newer， but it's。

 it's basically follows as the same intuitive pattern。 You have a。呃。哦。It's promise I fix this。😔。

I it didn't I think Google Drive failed to sink。All right。Allright， so pretty simple， whereas before。

 I'm sure all of you basically calculated the convolution using a serial method before。

 one important thing I want to just throw out there is that you could imagine convolutions as a matrix multiplication。

 basically doing the same thing that you did before except except in this case。

 instead of sliding instead of having H side， you basically have X slide。😊，Okay， same idea。

 And you could do。 I mean， you could do it all sorts of。 Oh yeah。 And you could do So over here。

 we simply each row of each row of quote unquote， X is simply the X that overlaps with H。Okay。

 so for the first step in the first instance， x only the first element of x overlaps with H。

 So that's why it's 2，0，0。 The blank spaces are 0 or dont cares。

 then one two overlaps with H than negative 3，1，2 overlaps with H and so on and so forth right So doing it things this way might seem inefficient。

 have you're doing way more computations。 but it's actually pretty useful。

 if you have access to a GPU。 So since modern GPs have tensor process since modern GPs have tensor processing units now。

 this actually calculating convolutions using this matrix format ends up being far faster than。

Then doing it the standard way， using it this standard ceal， for loops and stuff。 Yeah， please。3。

With this kind，ll self they'll use it or they'll。What do you mean working the48MA。

Its sometimes more efficient to convert。Builded into。So。So I know like with neural network stuff。

 theres there's if you search like if you search machine learning for your like machine learning for you。

 you will get so many， you will get so many papers of just like for your for your fourier principles。

 for your transformation principles apply to all different parts of like machine learning neural models。

 So so there are uses for it。 I mean， because because it's a very related thing right So people apply in all sorts of different new layers。

 like new tokenization schemes， all sorts of things like that。 that all comes into play。 So yeah。

 highly just go on Google Schar， search for your machine learning。

 you'll see a whole bunch of papers。 yeah。😊，Yeah， but good question， yeah。嗯。Alright。

 so throwing that out there， moving to higher dimensions， basically， you guys。

Do you guys do 2D signals out of curiosity in time？No， okay。 Yeah， I wouldn't expect it。 But yeah。

 the， the idea when you have to， when you have a 2D signal。

 A 2D convol convolution is largely the same as a oneD convolution。

 The only difference is that you have two summs， two integrations instead of a single one and your。😊。

In both， your functions are two dimensional， instead of one dimension。Right。

 so a good way to visualize this is simply you have a 2D matrix and you have a 2D filter。

 So what you do is you pass this filter over some part of the matrix and gets and multi and do an elementwise multiplication and get the final value there。

 Okay， like you see in the G。😊，So。So2D2D convolution is the same as a 1D convolution。

 except you shift in two dimensions and and filter the image at each shift location and。What you get。

 depending on your con， depending on your parameters， you get a you go from。

 let's say this was an image。 You go from an image that is M by N to a image that is。

Something smaller than M by N， depending on the parameters。Yeah。哦， yeah yeah。why。啊。No。

 that's a good question。 That's a good question。 In okay， So thank you。

 Dominic In Dominic when you in the 1 D case， we started off as when there was only a slight overlap。

 right， we so really why can't we basically take this filter。

 And when just overlap like this one corner right， And so to have two by6 and have like a six element there。

 And the answer is you absolutely can。 you absolutely can that's what's known as padding。

 Basically there's a parameter that you could set in torch and that in torch。

 you could set a pad and the pad basically surround your quote unqu image with extra rows and extra columns of zeros so that your filter could pass could could partially overlap your true image Does that make sense。

 And the reason we don't do it。 is that no one really finds it useful。😊，The only reason is that just。

 just through sheer experience， having the extra padding for whatever reason doesn't seem to provide a huge benefit。

 I guess just having the the partial overlap doesn't give the network much information。

 especially over having starting off at the full overlap。 And you know， like since we don't。

 we're not beholden to some physical truth。 You know， this is just whatever works。 So you're like。

 well， if you're not getting any more information by having that partial overlap。

 you could just start， you could just start。And， you know， the beauty of high torches。

 it'll figure it out。 Yeah， but you absolutely could set a padding parameter to get that partial overlap working。

Excellent， excellent question。嗯。Good。嗯。Yeah， so。Convolutional neural network。 So we denote， oh。

 so the size of the fiction So the size of the filter does not scale with the input image size。

 That's important。 And in practice， as far as I know。 And again， I haven't seen all the networks。

 There are plenty of things I haven't seen。 but usually the filters are pretty small。 usually 3 by 3。

5 by 5。 I think I've seen 9 by 9 a couple times。 but you don't get huge filters。

 You generally keep the filters pretty pretty small。

 only only on the order of only on the order single digits on each dimension。 Okay。

 And you could the filter could be， doesn't have to be square。 It could be rectangular。 in。

It could be rectangular。 I want to go to a code， oh。Yeah， I w to go to when you set the filter size。

 when you set the kernel size and pi torch， you could set an absolute value， like3。

 That will give you a three by three filter。 You could also set， you could also give it a tuple。

 Basically three common2。 It it will give you a rectangular filter that way。

 So so your filter could be， could be a rectangular。 It could be。Could be square。

 but usually it's square。 I mean， that's just， you know， again。

 it's one of those things that in practice， it doesn't really make a whole lot of sense to have a rectangular filter。

 I mean， your images are gonna be largely square or at least like 60 by 9。

 Having that little little extra adjustment just is not， is not that important。嗯。Okay， but anyway。

 so convolution neural networks， we write the function for the convolution neural network。

 same way we wrote it for multi layer perceptron， except now we're simply writing X。

The X star H1 pass through a activation function。 That star H goes through another activation， etca。

 et cetera， et cetera。 Okay， so even with convolutional networks。

 we still need an activation function， a nonlinear activation function。

 in between each of the in between each of the even each of the layers。 Okay。

 still same idea because if you don't have this activation function， the， I mean， it is a filter。

 but the filters are like a physical thing， right， so it's still like a matrix， these matrices。

 these constant matrices will combine together to form just another constant matrix and then you'll get a linear network again。

 which isn't what you want。😊，And。Yeah。What I think that covers most of it。嗯Oh呃。哎喂喂。So。

Figure below just the example of a convolution narrow network。 Again， remember with images。

 typically we have multiple input channels。 So when you have a convolution， you typically have。

 you define the number of channels for the for the convolution。And you have。Any number。

 you stack any number of filters on top of each other to get a new feature map。

 and then you could combine the feature maps together using whatever you want。

 typically like value or or some other function like using just like a normal multi just using a normal。

A normal linear layer or a logistic layer to get some sort of output。

So that's that's how convolution layer layers work。To make in addition， oh， so for an example。

 an example of what convolution does， so。I wrote this nice little function。

ThatSo that we could look at some convolutions。And so。For instance。

You have a picture of an adorable little golden retriever puppy， and we passed this image。Through a。

Filter， and this filter， and there are different。If you look online。

 you will find all sorts of filter filters that will produce all sorts of different effects。

These are these are kind of famous ones。 So if you have a filter that's basically all ones with the middle one。

 basically a negative large value， it it tries to it outputs passing that passing image through this filter。

 outputs a outline of the image， it basically looks for areas where。Do have a edge。

 That's all it's doing。 It's looking for areas where you have edge。 So， for instance。

 in this cute dog with this cute dog， your the edges basically appear where it's his fur is super。

 is super distinct。 And you can see that here。 It's basically capturing it the lines of his fur here for the convolution。

 There are all sorts of other filters。 I think。The other one。The other 1， I。Mess around with。

Was the raised effect。 So this one。Yeah。This one will take a minute because open。

 open CV image takes always takes a minute。 Oh， there we go。 Oh， wow， that's dark。😊。

I got a little demonic。 But if you pass it through to sit filter， it raises。 it looks for edges。

 and it basically does， it does a weird contrast thing to the edges so that effectively。

 the image looks a little bit more3 3D。 Basically， all it's doing is finding those edges and making them darker。

 So it's pronouncing the pronouncing the lines a bit。So very subtle difference。

 but it is a difference。 So that's what convolution does。

 It simply highlights certain parts of the image and creates a new image。 Okay。

 that's all the convolution area is doing。 It's looking for something and just creating something new out of it。

😊，嗯。Yeah， so feel free to mess around with that。 I made the you could。

 you could put any image as you want through this。 So， and， and use any sort of any， any filter。

 A lot of lot of interesting。😊，And and what the filters do。

 like the effects get more pronounced depending on the pictures。

 So this outline because this outline filter is very pronounced if you're passing a comic book through。

 if you're passing a comic book image through it， because， you know。

 there's very distinct edges in a comic book， there's less distinct edges in a life a picture of a puppy。

 but。I like the picture of a puppy。 So that's why I did that。 Okay， okay， so。

So neural networks neural networks that use convolution convolutional layers are known as convolutional neural networks。

 Some attributes that you should define with the convolution neural networks。

 before we were we were basically all the examples I showed you or basically when the filter moves one pixel right or down at a time。

 You don't necessarily have to do that， For instance， if your filter is 9 by 9。 You know。

 it would be a bit redundant to move one at a time。 You could。

 you could afford to move two or three pixels at a time。 You probably wouldn't lose much。

 So so that is what's so the movement of the filter through the image is what's called the stride。

 as。😊，As we， as Dominic expertly pointed out before， padding is when you add zeros around。

 around the image， around the input so that you can have a partial overlap of the filter in the image。

You could you could do it， you could not do it depends on your data， kernel size。

 so you could choose the size of the convolutional kernels at each layer and again。

 size maybe rectangle or square， relative but usually the choices are 3 by three，5 by5，7 by7。

 that sort。I I don't think I don't remember it when the last。

 I don't think I've ever seen a rectangular filter， although it doesn't mean it doesn't exist。O。Okay。

 and of course， you could calculate for a particular input number of channels。

 height and width for a particular image input。 you could calculate the actual convolutional the convolutional image output based off the size and kernel the kernel size and etc okay So just running through there are a couple other layers that you should be aware of that mesh well with convolutional layers。

 that's that's why you discuss them usually at once there's this there is this pooling layer。

 which is simply the idea that we want to reduce the number of pixels。

 we want to reduce the complexity right same thing as with a multilayer perceptron。

 typically what we want to do we come out we go out with a huge image like  784 784 dimension input and we want to bring it we want to compress it。

 we want to keep going through multiple layers making each layer smaller and smaller and smaller。

 getting to a output that is 10 values right and each。

Those10 values is a probability that the input belongs to a particular class。

Same we have the same desire with images， right， We want to take some big input。

 and we want to compress them to smaller inputs。 So we could do that with convolutional layers。

 right， if the filter is very large and the stride is large。 Let's say we have a 9 by a 9 filter。

 We have a 9 pixel stride that would compress the number of features for the next layer greatly。😊。

So that's one option。 The other option is simply what's called a pooling layer。

 which is simply look at a local group of pixels and then output either the mean of those pixels or the。

 or the max of those pixels。 Those are the two。 those are the two major options that people use。

 So this is what's called a pooling。 Simply it's because you're pooling a group of data together。😊。

that's where it makes sense。 Hopefully that makes sense。 So for instance， this。

 this example is for a two by2，2 by2 max pool operation。 and you're gonna use it。

 You're gonna eventually use it because you have to go from huge input to small output。

 So you have to eventually do this。 So once you go through a bunch of convolutional layers and you get a bunch of feature。

 like you extract the information you need from the input。

 You need to just compress that input down to the output layer。

 That's down to the size of the output layer to make it usable。

And then you have the number of classification heads。

 So remember the classification heads is just the number of classes that you have to decide between。

 right， So in the case of fashion and this， the number of classes is 10。

 So you have to eventually get。A 784 pixel image down to 10 values。Right， so those are the class。

 So those are， that's the classification layer classification heads。 And so sort of sort of a last。

 like sort of a last last dish effort to get whatever。

 however many features you have down to however many classifications you have。😊，You basically。

 it's basically like。Like whatever， just make it fit function。

 This what you have what's called global pooling。 So before you had something。

 you had normal pooling， which was like pooling two by two pixel groups together。

 This is just pooling。😊，All the group together into， into 10， right， This is just pooling。 You have。

 you have 800 features and you want to pool it into 10 and 10 values。 You just say， all right。

 times you just pool 80，80 features together。 Max pool them and put it into a particular output。😊。

Wash your hands of it， right。You should be careful。 I mean， if you start， if you still like， I mean。

 you should design your network to slowly taper， like you can't just like， you know， be like， oh。

 go from 10000。 well， I have 10000 features， but I really don't want to do any more layers。

 I'm just gonna do global pool and get 10 outputs。 that's not gonna work super well。

 You should sort of design your network to not taper too suddenly， But usually that's。

 that's your last layer is a global pool layer。 That's just whatever the number of features you have left。

 You don't want to do the math。 You don't want to go through all that debugging。

 You just say global pool。 This into 10 into 10 classification heads。 that takes care of that。😊。

So that's why， so that's why we're mentioning it because you'll see it very， very frequently。 Okay。

 so summary。For example， summary， could we could so a common CNN structure。

 a common convolution linear I， the example that is at the end of this lecture。

 you start off with a particular image， a three channel image that has a height and weight。

 you have a convolutional layer。 that's a three by three convolutional layer with a one stride one pad1。

 16 output channels， then you pass it through a re activation function， you do another convolution。

 another activation function， you do some pooling， you go through this。

 you're left with some feature space that is some height and width in one channel。

And then you do it again。 another convolution， larger， larger convolution sizes。

 get that input smaller， more activation functions， larger convolution size。

 get the input even smaller。 So on and so forth。 until you're left。 And then finally。

 you do a global average pooling。 And then finally。

 you are left with the number of classification heads。Okay。So。You have two， you have in， in torch。

 They give you 2D convolutions。 They give you 3D convolutions。 They give you 1D convolutions。

 These are separate functions。 You do have to， you do have to define them separately。

I don't know if there's aified。 there's a unified raper for them。

 but I do know each of them have suffered implementations。Okay。

 so before we leave and before we leave， let's see an example of a small convolutional layer。

 So right here is an example of a convolutional neural network。 We have five convolutional layers。

 And so again， convolutional layer。 We simply define it when we define the actual network using the torch N N a library。

 So torch that N N library， it makes our job very， very easy。 We simply define each layer。

 we got to actually reserve the memory for each layer。 So we define the layer。 for instance。

 we have the number of in channels。 We have the number out channels。

 We have kernel size padding stride and so on。😊，And。We have again， these kernels are all square。

 but if you wanted a non squared kernel size， you could get past tuple into this。

 you have certain you have certain number of paddings。 You have certain number of strides。

 You're not we're not including bias here， although you could include a bias。

 I don't see a bias included very often in convolutional layers。

 although if someone finds a paper that discusses if it's useful or not I would be very interested。

 but I don't typically see it。But yeah， we define the layers， including convolution layers。

 pooling layers， global pooling layers。 And then simply we define the forward the forward pass。

 So forward pass is simply we get a input size。We get an input to size x。

Then we pass it through the first convolutional network。

 pass it that through the second convolutional network， then we pass that through a pooling layer。

 then a third convolutional layer， fourth convolutional layer， another pooling layer。

 fifth convolutional layer， a global pooling layer， and then the output， a classification head layer。

 in which case this is just the number of classes like so。Okay， so fairly simple。

 you've done this all before is this is just， I mean， you know the concepts。

 But the good thing is you don't have to do a bunch of math。 Imagine doing this in nuy。

 That would not be fun。 But one thing to emphasize。

 I want to emphasize here is that according by the by the numbers that we chosen that example。

 the total number of parameters comes out to about 60000。 Okay， so remember with the with the。😊。

With the multilay network earlier， we had， we came out to about 1 hundred10000 parameters。

 So this is considerably less。 These are considerably less parameters。So convolutional network。No。

 sorry。There we go。We could revisit the fashion Mnes data sets， and。Simply define。

Define the convolutional network neural network model， define a define a fashion Ms data set。

 What's important here is that before we were flattening the images because the layers took in a 1D vector of pixels over here。

 The convolutional layers take a 2D vector take a 2D 2D matrix of 2D matrix of pixel so we don't need to flatten the image anymore。

 we just simply leave the image as 2D So that little flattened flattened function is omitted。

 but otherwise that's the only difference between this fashion Ms data set and the one earlier。

And we simply do the same thing that we did 100 different times。

 I think this is almost exactly copied from the earlier values， simply。Simply calculate indices。

 train the data load loaders to get the model and then pass the model and the data load loaders through the training loop and then get some plots。

 And if we get the plots。We find that。We get similarly。

 we get our training accuracy up to 100% and our validation accuracy roughly around 78%， right。

 So slightly， slightly。Lower than the multi layer perceptron network。Which makes sense， right。

 There is no free lunch in neural networks。 and so。We have a smaller model。 At the end of the day。

 our model is smaller than the multi layerer network。 You know， at the end of the day。

 more weights is almost always better， but。We have a network that is almost half the size of our earlier network。

 and we only lose 3% accuracy。That's sort of worth it， right， Yeah， please。对。い間。Yeah。Pio with79。No。

 I mean yeah， it doesn't have to be perfect it'll adjust。Would it be beneficial。他们。

Which back to the other way to with the other。Yeah like。I guess。She make your。Sler。Yeah， so yeah。

's that's exactly。 yeah。 So that's it's very beneficial。 So that's actually with this network。

 So generally what people do is we have a bunch of convolutional layers and then Maxpool。

 and then you have well I didn't do。 Oh， well， you have well， there's one sort of linear layer here。

 But a lot of people do do multiple linear layers after that。

 And you could do multiple branches of linear layers after that。 And then which comes back。😊。

Comes back together。 So yeah， that's that's very， that's that's what Alex and that pretty much did。

 right， That's basically， he started off with huge convolutional networks。 He with not a huge one。

 He started the large convolution network。 And then a bunch of linear layers。

 And then he got to the output。 So yeah， that's exactly what you should do。

 And so and you're gonna end up doing it very soon， Too。 Yeah。😊，Oh， anything else or no， okay， So。

 so yeah。 so， so again， there's the trade， the accuracy is the validation accuracy is slightly lower 78%。

 again， So one thing that's always true。 And the reason why large language models are like on the order of trillion parameters is that。

 you know， you could be as clever as you want。 But you can't really overtake brute force。

 You know what I mean， brute force is still if you have infinite amount of time。

 and on the if you have just infinite amount of time in the world。

 then there's really no better option than brute force。

 right just throwing wave after wave of weights at a problem， there's no better option。

 But the thing is we want to be， we want to be efficient， right， we want to。

 we want to make every parameter count。 So in this case。

 we we eliminate it half the network and we only lost 3% accuracy。 that's pretty good。

 The other benefit。😊，The other benefit that you might remember。One day。

 I'll enable the spell checker for Jupiter。So the other benefit is the shifted is the shifted is the shifted issue。

 right， So again， I define I define the shifted fashion M this data set。 I shifted by two parameters。

 Again， I have to do a 2D because convolutional layer seek a 2D image。

 So I had to redefine the data set。 But it uses the exact same in is exact same test set。

 So if we pass this shifted data set through the convolutional neural network。 that was trained on。😊。

The normal that was trained on the standard Mni data set， not the shift the data。

 the model was trained on the standard M this data set。

 And all I'm doing is evaluating how much that standard CNN model。

 how well it performs on the shift data。 I get a accuracy of 75%。So on the standard data。

 the standard model， the standard CNN gets accuracy is 78%。 When the data is shifted a bit。

 you get 75%。 Not too bad。 So what does this show you。

 This shows you that convolutional networks are generalized， far， far better than。

Then the multilayer perceptron that you that we saw earlier。

 And that makes sense because all the because basically you're putting the image first through a first through a bunch of filters identify a bunch of features。

 And then you're passing it through a bunch of linear activation functions and like activation functions and layers and stuff So because of that。

 you're really blocking the network from viewing the absolute position of an image。

 You're sort of you're sort of giving the network some。

 it could probably tell roughly where a feature is。 But you' can't tell， this pixel。

 this center pixel is definitely white。 What the network is looking at with the filters is there's an edge here。

 roughly in this position。 And then there's another edge roughly in that position。

 So those two things together， tell me that this thing is a or a jacket。 right So because of that。

 the whole thing， the whole network generalizes far better and is more robust against。

Against like the image being shifted a little or worked in some way。Okay， so that's it for today。

 I promise I'll release the midterm grades today。 I got I got delayed， but I will release it today。

 Office My office hours today will be online instead of in person。 I posted the link on Piazza。😊。

Project descriptions will be posted early next week。 He work on will will be posted tomorrow。

 and most importantly， have a good weekend。 Allright， thank you guys。😊。



![](img/0891498281beffa7524141aac7acf1d5_6.png)