# 【全集】伊利诺伊大学-机器学习中的编程方法-中英字幕-1080P-p20-Lecture-19---深度学习与图像任务--BV1Rww4zXE9a_p20-

And so on to today's lecture。Okay， so today's lecture is the 21st。Lure of， of this course。

 we have only。It's 26 lectures okay so we're almost we're getting near to a finish point。

 so I have to pick and choose the things that I feel will be most beneficial to you。

 so it's gonna to be sort of an assortment of topics in machine learning specifically I'm trying to pick the things that I think would be most beneficial to you guys in the future basically the these last couple lectures I just want to leave you guys with sort of an idea of what。

What exists， what each of what a bunch of different fields exist。 So today， we're going talk about。

Deep learning， specifically in the context of image。Image tasks on。On Tuesday， I mean， on Thursday。

 my apologies on Thursday and Tuesday of next week， I'm gonna go into transformer models in LO Ms。

 which， you know， everything is a transformer nowadays。 So I think thatll be useful。

 Then on that Thursday。I think I'm gonna go into a bunch more L Ms。 And at some points。

I do want to discuss reinforcement learning。 So I'm either going to do that on next week。

 Thursday or the Tuesday after next。And again， I'm not doing these fields at all justice。

 Each of these things， for instance， vision， machine learning for vision has a whole。

Like is a whole field， you know， colleges have whole departments dedicated to vision tasks。

 samee thing with reinforcement learning。 Could anyone tell me the the best like the best university。

 like the top university program and reinforcement learning。University of Alberta。Yeah。

 I always find that they have one of the best reinforcement learning programs。

And so I always find that interesting， especially when you don't think about Canadian schools all that much。

 but you know， Waterloo， Alberta， these places are on top are on par with the best of the US schools。

Anyway， so I do want to get into that。 So I think it's good that we're we're gonna discuss image tasks today。

 especially since one of the project topics are on image tasks。

 Then I know the natural language project， I'm going sort of briefly touch upon it next week when we discuss transformers because。

😊，You know， transformers are basically all and all about natural language processing。 And again。

 either Thursday of next week or the Tuesday following， I'm going try to I'm gonna touch upon。

Reinforcement learning， because。That could be helpful for the， for the markets task。 The markets。

 the markets the markets topic is very。Is very open ended。

 I will tell you that if you want to get into financial engineering， there's no sort of one。

 like financial machine learning。Thing like there's no sort of one like transformer model for financial engineering。

 There is like a bunch of different things that you can do that sort of help you process market data。

 so。A lot of it sort of relates to reinforcement learning。

 So that's why I'll get into it Thursday or Tuesday。 Yeah， so， so all that is a long way of saying。

 you know， I'm brushing over a lot， a lot， a lot a lot。

 like there is this I'm not doing justice at all to any of these fields。

 my only goal right now is sort of to make you guys aware enough of the different fields。

 aware enough of sort of some of the different languages So you could go on and search for these things yourself。

 especially when you're doing their projects。 Okay， so as I said。We're gonna discuss deep learning。

Tips and tricks， and then we're going to discuss two different image tasks。

 specifically semantic segmentation， which we viewed before and object detection。

 a measurement which which you haven't viewed before。

 but is is going to be important for your important for the visual project topic。Okay。Yeah， okay。

 everyone good with that plan。 Okay， yeah， and if there's something that you that you're really interested in and you think I should cover。

 please let me know。 I'm happy to alter the schedule。 It's not set in stone。 Okay。

 so deep learning tips and tricks。 And the really， there's only one thing that I wanted to get into。

😊，Get into， I mean， I was planning to do multiple literal things but I think I'll save some of the other stuff for the transformer model lectures。

 but the big thing I wanted to sort of discuss is this thing called batch normalization which because you'll see batch normalization layers in many。

 many and pretty much most most deep learning models you'll get you most much deep learning models youll you'll see online so。

Let's discuss balor learning， ba or bachelor organization。 sorry。

 and bachelor Orization really comes up from this。This paper ba organization。

 accelerating deep network training by。Reducing inter internal covariate shift。So。

I must confess that。I can't give you a really good reason why this works so well。

 It's one of those things that you have to just try it in your own models and get it working。

 And then you'll see that it's really， really useful。 But we're going to try to give。

 I'm going to try to give some justification anyway。 And directly from the abstract of the paper。

They。They discussed that。 they talk about how training in a deep neural network is complicated by the fact that the distribution of each layer input changes during training。

As the parameters of the previous layers change。 So this isn't something that we've seen a lot because we haven't really analyzed a lot of the models。

 but。You know， when you have a deep model， you have something that is， let's say，10 layers deep。

 right， and it starts off。Okay， you start off with random weights the entire。

 the entire wait through。So what happens in that case is that as you start training。

 you have a particular output。 you fix the output to， right。

 you that you have output for a particular input。 That's way at the beginning。 Okay。

 so what's happens basically， as you start training is that the， you have an output。

 It's gonna start off with the input。 It's gonna。It's gonna the input is gonna to go through a bunch of weights and values and activation functions。

 And then you're gonna to get some random garbage at the output。

 Then you're going compare that random garbage to the ground truth。 You're going calculate the。

 you're going to calculate the loss。 then you're going back propagate through the network。 right。

 So as you back propagate through the network。The thing is that the layers will change the outputs of each layers will change。

 right， that makes sense。 You're changing the weights。

 The outputs of each layer will change and the distribution of these outputs will change。

 So why is that a bad thing。It's a bad thing because if you have a very deep network， right。

 if you have a very deep network， let's say the layer in the middle。

 layer5 is looking and it's looking at a particular set of inputs and it's seeing okay for this distribution of inputs。

 I could change my weights like so in order to get closer to the ground truth output。

 which is how how bad propag works， right now the issue is that that distribution of inputs at every stage changes because you're changing the weights of every layer。

So you have this very complex， complex loop。That basically。

 the distributions of each layer are changing， and the layers are changing to Machos distributions。

 and especially the layers towards the end of the network。

 the distributions of their inputs of those layers are changing far。

 far more than the distributions of the layers towards the beginning of the network。

The distribution of the of the the distribution of the。

 the distribution of the inputs to each layer towards the beginning aren't changing that much because it's just the distribution of the inputs。

 right， the data set distribution that's。That's set and stone。But the distribution of the layer。

 of the inputs of the layers towards the end of the network。That vary greatly， right， because the。

 because depending on what the weights of the layers in the beginning of the network are。

 it will greatly change the distribution of their outputs。

 And then those outputs will propagate through。 right， So this is， this is a thing。

 This is a hard thing about about deep learning， right， that basically。

 you have these layers that are dependent on each other。

 And you have this beautiful back propagation output。 But as we have seen in a couple of other cases。

It's not always what it works。 You， we have a beautiful back propagation algorithm。 And in theory。

 in theory， if we keep computing the gradient and if we keep going and if we keep computing the gradient。

 doing more and more in more in E， we'll get to a maximum minimum， hopefully。

But it might take It might just take an unbelievably long amount of time， right。

 Machine learning is not， is really not about finding a truth or anything。

 It's about finding something that works good enough in as little a time as possible。

So this is what the authors are talking about when they say that training deep neural networks is complicated by the fact that the distribution of each layer is input changes during the training as the parameters of each layer change。

 So the question is。What do we do about that。Oh， and I would say this so the second part is this slows down learning。

 And as we saw that there's ways to battle against this。 If you change the learning rates。 I mean。

 you could have sort of a learning rate decay， right， we saw that。 we talked about that before。

 You could start off with a very high learning rate and decrease the learning rate as time goes on。

 You could have momentum。 You could all have all these gradient You could have all these training training improvements。

 but。It doesn't。 It doesn't， It doesn't change this phenomenon that the the authors that the authors of internal covariate shifts。

This is this is the term that they have assigned to this phenomena。

 that whenre when you're training deep models， especially the layers towards endonal models。

 could be harder to train because the their input distributions are less certain。Okay。

 internal covariate shift。Okay。So you now， you know。

 if you you're in a job interview and they ask about that。 now you know what that means。

 So how do you fix this well。The authors of this paper proposed a very direct fix， which was simply。

Taking a batch， right， Remember batching。 We take a segment of the data， and we batch。

 We put that segment together to calculate the gradient well。Why don't we normalize that。

Why don't we calculate the norm at each layer。Right。

 why don't we normalize that to be a distribution around ata 0 and a standard deviation of whatever。

Right， so that's the idea behind bachelorization that。As much as we want， we could put these layers。

Into our network。You could put layers into our network。

 And all these layers are doing is normalizing the。The output of layer n -1。

 normalizing that output of layer n -1， and then feeding that normalized input to the input of layer N。

Okay， so as far as normalization goes， we touch upon normalization a couple times。

 When was the last time we talked about normalization。I know I've said this。

 I know I said maybe last week。Oh， man， I'm blanking on the topic， though。嗯，I am blanking on the top。

 Oh， with， with the Gaussian with the， with the G models when we were talking about。

When we were talking about the Gaussian mixture models and， and。Yeah。

 when we're talking about the Gaussian mixture models and basically the inputs to the discriminator。

 Now remember， right， So normalization agree， normalization comes up in a lot。

 like it just comes up everywhere in machine learning。 It comes up everywhere in science， right。

 everywhere in science， it like physics and stuff。 we're always instructed。

 normalize our data make it easier to compute。😊，Right， so that's what this is doing right here。

 all this， all this function is doing。 This is a batch normalization。Function。

 and you could think of this as a layer， right， Same way。

 A linear layer is simply like a W times W times X。 You could think of this as just another layer。

 fashion normalization。 And all the ba normal is doing is it's calculating the mean。

And then it's calculating the variance of the batch that you have。And then。You normalize it。

 you normalize it you normalize the data to some new value， basically， you subtract the mean。

 you divide that by the variance， and you have the output， subtract the mean divided by variance。

 running through that scaling shift。哎。So important important thing right here is that there are two。

 there are two learned parameters here， Gammo X， which changes the stretch of the input。

 basically it changes the stretch and beta that just simply moves the mean around Okay。

 why does this why why is this important。 Well， you want to still have a little bit you want to still give the networks a little bit of control over。

The absolute values， right， You don't want to force them。

 Then you don't want to force each layer to use the actual normalized values。

 So you don't want to say each layer has to only operate on data that has a mean of 0 or whatever。

 So you want to give the you want to give the model the opportunity to。Allter。

 iss all to change this distribution。 But you want to basically just normalize the distribution， so。

A way to look at this is just with a little bit of Python code that， for instance。

If you have a particular， if you have a particular distribution of values that are coming out of one layer。

 then you run the batch normalization and it gives you a distribution that's centered around zero and has some standard deviation thats。

That is determined by the gamma here。 Okay， the gamma is， is， I just said it equal to one。

So that's all the batch normalization is doing。 It's literally just taking inputs and just normalizing them to some more standard space right so why does it supported again。

 Because as your training since you have a batch normalization layer as you're training the layer each layer will has control and will see a more consistent input space。

嗯。So。Just an example of where you might see this。Why aren't you。有。又不是。😔，2。Oh， actually， yeah。

 just an example of where you might see this。 There is a very famous。 I mean。

 this is one of the O G image image processing， image processing。Sorry， image。Yeah。

 image processing models called Resonant。 It's like a default model in Pytorrch that you could load。

 I mean， I just copy， I just got I just got a from scratch from scratch。

Visualization from this website here。But you will see。You will see。Oh， so we have convolutional nets。

2D convolution and we have a bache normalization， we have a bachelor normalization layers here。

 and then if we go to the forward， we see that we include the bache normalization between certain layers。

And， I think it's。不。Layers  one，2， three。So if I may clear， oh， it's right here。 and I think。

It's right。Why didn't I， oh， there we go。And think it's right there。

 right So what this network is all， all they're doing basically。

 is that they wrote a function to make different different network layers。

 And one thing that they're doing is basically shoving in a batch normalization layer in between every other layer。

Which， you know。It's fine。 It can't hurt。 It can't hurt。 It's computationally relatively inexpensive。

 You know， you're just adding two extra parameters into the model， which given。You know。

 your model has like millions of parameters or whatever， right。

 So adding a couple extra parameters for each layer isn't gonna， isn't gonna make or break you。

 So you'll see this basically in a lot of difference in a lot of different machine learning models。

 specifically， this is very common in。In image， an image and signal processing。

 machine learning models just to put the baal realization layer in there， just to normalize things。

 And itll make training。 It just makes， it doesn't really。

 I don't think I've seen anyone say it improves。Well， actually， let me。

 let me go to the previous results。 So the previous results of the paper here。

If you look into that paper。 So by the way， that's like a seminal work。

 So if you know the title of that work， it's an easy way to impress your interviewer。

 the results here is simply to show that。If you do。Use ba normal。

 They constructed a simple M Ms network。 and specifically the Ms network they constructed is like multilayer。

 I mean， the ones we constructed in the lectures are all like one or two layers because M this is simple。

 right， But just to prove their point。 they constructed a multilayer Ms network。

 And then they tested the accuracy of the M network with and without ba organizationization。

 And you see that with ba normalization， everything is much， much， much more stable。Then。

 then without it， okay so。Yeah， I don't think it， I don't。I mean， this is a hard thing to say。

 does it improve accuracy。 I mean， it's one of those things that， you know， you could get over。

 you could find the same accuracy， like in theory。Like if we didn't use ba Orization。

 then if we just train for more epochs we could probably match that accuracy right so not I don't think I would say that I would be comfortable saying ba normalization improves accuracy。

 ba organizationization is mainly for making your life significantly easier。

 making your training significantly easier。And in a way。

 that improves accuracy because with less time， it gets you get a more accurate result。Okay。

Does that make sense。Okay， so， yeah， so， I mean， I know， I know you guys。

 especially with the projects that are probably gonna go online and look at a bunch of different models and。

You're gonna see this batch normalization thing in a lot of models。

 people just shoving it in pretty much between every layer。So I wanted to really emphasize。

It's not anything special。 like it's not anything too complicated。

 It's literally just normalizing the inputs between each layer。

 and it's specifically just to make training easier。 And， you know， I mean。

 given that we're all on sort of constrained resources， that's not a bad thing。Okay， oh。

 before we leave any， any questions。Okay， so bachelor organization。Okay， so next。

 let's look at semantic segmentation。 Okay， so semantic segmentation。

 we brought this up in prior in the convolutional network lecture， so。😊。

What is se segment segmentation is simply the idea that we want to。Separate objects in a picture。

Okay， we want to know which objects is like which group of pixels belongs to what object and which group of pixels belong to another object。

So the way to do that is really just， well， the common way to do that， I should say。

 is simply you have a picture that is a end by end resolution。

And then you output another picture that is the same resolution。

 And the only difference between the two is that whereas before the input was the actual picture。

 the way we would see it。 The output is simply each pixel， each pixel in one of several categories。



![](img/44099f4caa69444ab5798ecd41a207ef_1.png)

So， you see the。We see the picture here， for instance。

 we see the car and the car is like we just color color a car related pixels as red and then we so over here this car is colored as red。

 I mean all these cars are colored as red and this car is colored as red and for instance all the green foliage。

 vegetation is colored as green， the buildings are colored as yellow and so on。



![](img/44099f4caa69444ab5798ecd41a207ef_3.png)

So。This is a very useful。Preprocess stuff for a lot of different image tasks， right， I mean。

 if we wanted to locate a car， all we need to do is basically run our image segmentation algorithm and then sort of just run a simple a simple Python script that clusters these that clusters these pixels together。

 right， and we could get a location， a location of a car。



![](img/44099f4caa69444ab5798ecd41a207ef_5.png)

![](img/44099f4caa69444ab5798ecd41a207ef_6.png)

Okay， so。

![](img/44099f4caa69444ab5798ecd41a207ef_8.png)

Yeah， so that's， so that's a so that's semantic segmentation。 That's a problem。 I should say。

 So what do we do， How do we achieve this setic segmentation And a， we need a good data set that。

 you know， has input like this and has output like this， right， Thats。Those are hard to get。

 a good data set。 Those are， those are actually pretty hard to do because someone has to label them。

 But， they do exist。 So we need a good data set。 And as far as the model is concerned。

 we simply use a convolutional encoder decoder model。



![](img/44099f4caa69444ab5798ecd41a207ef_10.png)

Which is simply。We have a bunch of convolutional layers， a bunch of linear layers。

 it goes to a bunch of convolutional layers here， a bunch of convolutional layers。

 so slowly convolutional pooling layers， convolutional pooling layers， convolutional pooling layers。

 so slowly we compress the image down to get only the most necessary features from that image。

And then we need to reconser the image in。The color and the classifications we want。 So we go。

 and from the， from the necessary features， we go and basically blow up image。Go up， go back to the。

 go back to the correct resolution。嗯。Yes， does that make sense。 We talked about this before。

 convolutional network， right？ Okay， so that is what segmentation is worth。 But this is a sort of a。

This is sort of basically a hello world。Hello world version of， of。

Convolutional encoder decoder networks。 There are many， many， oh。

 so many optimizations you can make to this。 Okay， so one of the optimizations that we can make。

 for instance， is observation that， you know。We are putting a lot of。

 we are putting a lot of pressure on preserving all the features from all the previous layers into this little space here。

Right。We are basically asking the model to go from a image like this。

 get all the information and compress that information， compress that information。

 compress that information and lose none of it。And lose none of it。Through multiple layers。 Okay。

 so every time you have a network that。A network that basically has to maintain information through。

You know， many， many layers， that's what deep deep deep networks are。You're gonna。

 it's gonna be tough。It's gonna be tough。 Basically， the network has I mean。

 there is just a natural tendency to lose information every time you perform some computation， right。

 So if you have multiple layers and you're and you have multiple layers and you're going through and doing an activation function。

 a convolutional， a pooling layer at every like you're doing a convolution， pooling。

 activation function。1020 times， who。This is gonna。

 this is gonna decay the information from your input， right， The further away you get from it。

 So how do we fix this。

![](img/44099f4caa69444ab5798ecd41a207ef_12.png)

Well， one way is Unt。 So Unit was published in 2015，10 years ago。



![](img/44099f4caa69444ab5798ecd41a207ef_14.png)

And the idea behind unit is simply to allow the。To allow the network。

To allow the encoder decoder network to retrieve information from earlier layers。

 basically give shortcuts to the information to， to give shortcuts to the information between the encoder and decoder。

So it specifically does that。By。Taking， for instance， the information at layer。 in this case。

 I guess it would be layer 3。And taking that and copying it。Over here。

 to the information in the decoder at layer。Layer 3， it will be layer5 this year。Okay。

 so all we're doing here is appending the information from a later encoder layer to a earlier decoder layer。

Okay。And similarly here， we append the information from a early encoder layer to a layer a later decoder layer right so this whole thing is basically forms a basically this whole thing forms a shortcut for the early the early image information going getting copied to the later decoder layers So how does this help well it helps because the a。

 we have to keep the resolution size is consistent right over here。

 the actual resolution of these features is kind of small， So appending it to like over here。

 appending it to later in the decoder doesn't make much sense because there are two different resolutions there so you sort of have to keep you have to add this information。

 you have to keep the information with similar resolutions together。Okay。So just from。

 for the sake of programming simplicity， that's why you get this sort of。You right， nested U shape。

But also that there is an important conceptual idea here， which is simply that， you know。

 the closer we are to outputting the final segmented image， the more we need the original image。So。

 this is actually。This is actually。呃呃。Very。Well known。 this is a very well known technique。

 and it did。 it was published in 2015。 but I think a lot of a lot of， a lot of vision， sorry。

 a lot of models since then have used these basically fast forwarding channels to help prevent the prevent the issue of catastrophic forgetting。

嗯。Yeah， does that make sense。Does intuition make sense behind it。嗯。

I think I forgot to output the actual results。 I should have。



![](img/44099f4caa69444ab5798ecd41a207ef_16.png)

Oh， you could go through the actual paper。Another way to visualize this， again， we have。

You have the architecture and all we're doing is basically taking a layer from the output of an encoder layer andending it to the input of one of the corresponding decoder layer okay so you have the symmetry going on。

It's kind of beautiful。 when you visual visualize it， correctly。嗯。Yeah。

But I just wanted to go to the actual。Where did the actual results graph flow。嗯。And you had。

Seell tracking wasn't the only。But of sworn or was。 maybe， maybe I'm thinking of a follow up paper。

 Yeah， I'm probably thinking of follow up paper。 O， anyway。So there are multiple challenges。

 but you could see in various different challenges that UN performs。Performs on par or better Oh。

 performs better than or on par or better than a lot of other models。 This is especially true with。

 Oh there you go。 This is especially true with。The cell tracking challenge。

 This is literally just an image segmentation task for cells。This， actually。

 I haven't seen this in a long time。 I think it's because it's it's become too easy for v models。

 But you see that you achieves a significantly improved performance over other。

Image models from that time。嗯。Makes sense。

![](img/44099f4caa69444ab5798ecd41a207ef_18.png)

Good， so this fast forwarding will come up basically with， I mean。

 this is because this will come up with with transformers， which we'll discuss on Thursday。

 Basically， all we're trying to do is。Get information from earlier in the model， and。

Put it in and append it to information later in the model。 right， So what's this idea。 I mean。

 this idea is very， very analogous to the idea of attention。That we will see on Thursday， Okay。

 so keep it in mind。

![](img/44099f4caa69444ab5798ecd41a207ef_20.png)

O。So， that's， so that's， so that's all I wanted to talk about for image segmentation， the more。



![](img/44099f4caa69444ab5798ecd41a207ef_22.png)

![](img/44099f4caa69444ab5798ecd41a207ef_23.png)

The harder image task。Is object detection。 And I'm sure everyone we've all seen these sorts of visualizations。

These sorts of AI visualizations where basically we have an image or a video。

 and the model tracks a particular object and labels it as。Whatever。Right。So。

For whether whether you're doing a video or a single still frame image。

 the concept is pretty much the same。嗯。You have a RGB image， which has typically three channels。

 a height and a width。And some k annotations。AndThen so we have the data set。 Ily。

 we have a ground truth data set that annotates what's， this is what's called a bounding box。

 And the bounding box is simply a。Collection of coordinates， the X， the origin coordinates。

 which are X min and Y men right here。 and then the。Stretch。

 I don't know what to call it the the other， the other side， the other side of the coordinates。

 which is simply X max and Y max。 So you need four values really to denote this bounding box。

And just for the sake of， just for the sake of。Here的。嗯。Just for the sake of， no。

 not not for the sake of， you know， simplicity。 sorry， just for the sake of simplicity。

 typically when we define these X and Y coordinates， we define them from the range of 0 to 1。嗯。

And where， you know，0 is like where0 is。ThisThis little corner of the image。

Basically0 height or 0 width。 I mean，0 x or 0 y is this little corner of the image and 1 x or 1 y is this little corner of the image。

 right， We just normalize everything between0 and1。 Y， I mean。

 and it works out work pretty well because we have we have a nice little function that always outputs and a value between 0 and1。

 which is sigmoid， right。So everything works out well。So。Yeah。

 so one thing important thing to note is that we have a image and the image may contain。

More multiple annotations， right， not necessarily a single bounding box， but it may contain multiple。

 multiple bounding boxes。 So we have to create models that can handle multiple bounding boxes， but。



![](img/44099f4caa69444ab5798ecd41a207ef_25.png)

Yeah， so we has to create so we has to create models that create that handle multiple bounding boxes。

 So there are multiple， there are so many different models now that afford this bounding box problem。

 But there's， there the same general ideas permeate through。 Okay， so when we want to。

 when we want to。😊。

![](img/44099f4caa69444ab5798ecd41a207ef_27.png)

When we wants to。

![](img/44099f4caa69444ab5798ecd41a207ef_29.png)

Sorry， we move in， yep。Yeah， so we want to actually create a， we want to denote a bounding box。 Okay。

 one one method to， you know， be able to define multiple bounding boxes。I mean。

There are there are multiple there are multiple methods。

 but one of them is simply to divide up the image into a certain series of squares。

 a certain grid pattern。Okay， this query pattern is going to be a lower resolution than the original image。

 It's going to be much lower resolution than original image。But it's good。

 the squared pound will allow us to specify。You know， possible bounding lock box locations。Okay。

 so these little grid， these little grids are what's known as anchors。 Okay。

 these little anchors define possible bounding boxes that you， that you could。



![](img/44099f4caa69444ab5798ecd41a207ef_31.png)

Specify。Okay。And then you could adjust these little， you could adjust the。

 the location of these anchors， and you could adjust the。

You could adjust the height and width of these angles， so。What do we do with these anchors well。

In the。In the for each of these anchors。If we， if we want。

 if we want to define a bounding box that is centered at this anchor。

 all we really need to do is define the I and J for that anchor。We， we define， we know that anchor。

 the position of that anchor。 We could adjust the center of that bounding box using a separate I and J。

And then， we simply denote。We need to find a way to denote。The shape of the bounding box。 Okay。

 so instead of denoting basically X， Y to X， Y1 to X， Y 2， denoting that four values。One in。

 one way is simply that we could simply say the bounding box has a center。

And then the bounding box has a particular shape and a particular aspect ratio。

 I shouldn as say shape。 They're all rectangles。 Okay， but we could simplify this problem by saying。

The bounding box has a particular center， and the bounding box has a particular aspect for ratio。

 Okay， and we'll just predefinine a bunch of aspect ratios for our own sanity。Okay。

So instance in this for instance， we could say that the bounding box aspect ratios are one to1，1 to2。

3 to one for the for the width to height， so we have a different we have a bunch of different bounding boxes like so。



![](img/44099f4caa69444ab5798ecd41a207ef_33.png)

And then。We define these aspect ratios that are one of these set values。

 And so the height and width we could， we could calculate using the bound using the aspect ratio and the location of the center location of the bounding box okay and S K is simply the scale feature of the of the image。

 So if， for instance， we we could scale a。What is a 200 by 200 image or 300 by 300 image down to 8 by image。

So each of these each of these little squares， again。

 we call them anchors because they could each define a separate bounding box and。Yeah。

 we just really need three values for each of these little anchors。

 We try to optimize models So it sps out three values， a input， a pixel location。

 center point at each pixel location and aspect ratio。Okay， so。

We need to discuss what makes a good or bad bounding box。 Okay。

 how do we measure what is or what is a good bound box or a bad bounding box。 So， for instance。

 in the image here。Cute little kid。We have。The ground truth bounding box in green here。

And then we have estimates that we got from the model， Okay， so。For instance， here。

 this bounding box captures part of the hidden， but not all of it。嗯。But。We need an actual。

 We need an actual measure to see how good the bounding box is。 because， for instance。

 if the bounding box is gigantic， if the bounding box is the entire， is the entire image。

That's not what we want。 It's the bounding box is just the little part of the image。

 That's not what we want either， right， So so the metric that people would typically use is's what's called intersection over union。

 Basically， we calculate the intersection of the two bounding boxes in simple math。 You guys。

 the simple geometry。 you could do it very easily。And then we calculate the union。

 the area of the two bound boxes。 Okay， so intersection over union is maximized when both boxes are equal。

 right， If both boxes are equal， their intersections are equal to their unions。可以。

And the intersection over union is minimized。When let's say both boxes aren't overlapping at all。

That's one option。 We could also say that the intersection over union is minimized when one box is tiny。

 they are overlapping， but one box is tiny and the other back box is huge。

 The intersection will be small， and the union would be just a big box， right。

 So that will be very small。嗯。So that's why people use the intersection over union metric。 Okay。

 because it couldnt because the extremes， you know， when you have two boxes that are different sizes。

 but are overlapping， when you have two boxes that are not overlapping。

 that accounts for a small value， And when you have two boxes that are overlapping greatly。

 that accounts for a large value。So nice little way to calculate how， how well a bounding box works。



![](img/44099f4caa69444ab5798ecd41a207ef_35.png)

So what do we do with this intersection over union well。We need to be able to。

We need to be able to output a bunch of bound boxes。

So one way to output a bunch of bound boxes is simply， you know， we could have。

 we could for each of those， for each of those little anchors。

 we have a bunch of different aspect ratios。We could we need to still classify those boxes。

 so we have to have each of those anchors output a particular classification。And we have to。

We have to have the bounding boxes。Output a set of real values corresponding to the center position and the width and height。

 And we could adjust it further by just having some， yeah， but yeah， we could。Yeah， that wakes us。

So if we look at a particular。

![](img/44099f4caa69444ab5798ecd41a207ef_37.png)

At a particular convolutional network。

![](img/44099f4caa69444ab5798ecd41a207ef_39.png)

There we go。 We have the image。That goes in convol through a bunch of different convolutional layers。

 we at one point we take out the classification。Then we outputs for。If yes， why。Directions， Oh， yeah。

 detections。 So I at some point， we outputs for each of the different anchors。 We output the values。



![](img/44099f4caa69444ab5798ecd41a207ef_41.png)

The classification and the different centers。 and with the。

And these centers and whichitz their heights are determined in in。



![](img/44099f4caa69444ab5798ecd41a207ef_43.png)

In in relative terms to the actual anchors at these points。Okay。

 so each of these anchors is like a separate output。



![](img/44099f4caa69444ab5798ecd41a207ef_45.png)

Okay， so is， does this allow you to outputs basically an infinite number of boundly boxes in an image。

 No， there's a finite number of bound boxes for any model that you could output。



![](img/44099f4caa69444ab5798ecd41a207ef_47.png)

This is a recurrent neural network where you can just keep like throwing out boing boxes。

 I'm sure someone has tried that but from what I could tell there's no real mainstream model that does that that basically just outputs a variable number of boing boxes like that in a recurrent manner。

All this network does is it simply says that。

![](img/44099f4caa69444ab5798ecd41a207ef_49.png)

Yeah， I'm just gonna put a bunch of outputs and align them along align them in a grid along the image。

 And then for each of those boxes， I'm gonna need， I'm gonna output some adjustments to the center point。

 I'm gonna output some adjustments to the width and height。 I'm gonna output the classification。

 And then I will use the normal classification I will optimize the model for classification loss and bounding box intersection over union。

😊。

![](img/44099f4caa69444ab5798ecd41a207ef_51.png)

So that's， that's how that works。 As far as training goes， again， we could use a loss function。

 same as before。All we need to do， really， is。Have the loss function for the actual classification loss and have a loss function for the location。

 the bound box location and overlap。Loss okay。Does all that make sense。

So multiple different loss functions。 this formulation is， I mean。

 I'm gonna sort of leave leave it to you guys because I don't want to get bogged down too much。

 we have a couple more slides to get through。 So I'm gonna leave the actual sort of analysis of this loss function into you guys。

 This is what's called smooth L1 loss， very popular image processing。

 but there are multiple different loss functions。If you remember the L2， the L2。

 we discussed L2 loss when we discussed support vector machines。

 how to how to derive L2 loss with support vector machines， like the L2 loss was simply the。

 the square of the difference between the， between the。As the predictive value and the true value。嗯。

呃。L2 loss is calculated using primal optimization。 I know you guys thought you wouldn't hear that again。

 but primal optimization was L2 loss。 L1 loss is simply calculated using dual optimization。

 So remember， with dual optimization， the idea behind dual optimization is simply that you encode certain constraints into into the loss function。

Yeah， and we discussed that general with Gs also。Okay。

 so you guys could explore that a bit more or ping on piazza if you need a bit more explanation here。

Okay， so。When so now there it comes up an issue with inference， right。

 If we have a model that could seemingly spew out just a ton of bounding boxes。



![](img/44099f4caa69444ab5798ecd41a207ef_53.png)

Right。I mean， we could run an image through the model。 We'll get a bunch of bounding boxes out。

And it will give out just if you know for each anchor， it will give out lots of bounding boxes。

 Okay so what do we want to， what do we want to， how do we get the actual bound boxes from the model right。

 How do we actually finally take all those possible bound boxes that the model spews out and get the few bound boxes that we think are relevant to us that are relevant to the image。

So。First thing we gotta do is each box will have a associated confidence。Right。

 the confidence is simply the loss function。 So each bounding box will have a associated confidence。

 So we're just gonna sort of ideally， the bounding boxes that the model is most confident in are the bounding boxes we should use。

 right， that's that's like the first， the first thing that each bounding box will have a certain confidence score。

 a certain loss for the model。 So。Yeah， so that bound box is the thing that we're gonna use。 Okay。

 third a confidence score。 So the bound box with the greatest confidence score。😊，How do we。

 if we just take that one bound box。I mean。What if two balloting boxes have to like are like overlapping。

Right， what if we have one value box that has a really high confidence score of like 09 and we have another value box that has a low bound low confidence。

 like a lower confidence score， like  point5， But they're not overlapping。 like， are they。Are they。

 Are they segmenting the same thing， Are they， are they bounding to different things。

 Those are things we need to consider， right， So how as far as how we do this。

There are multiple different techniques， as always。

 I know you guys are getting tired of me hearing me say that。 But， but multiple different techniques。

 But if we look at。

![](img/44099f4caa69444ab5798ecd41a207ef_55.png)

![](img/44099f4caa69444ab5798ecd41a207ef_56.png)

we， the， the most important technique is what's called non maximum suppression。 Okay。

 so the idea behind non maximum suppression is that we simply want to。



![](img/44099f4caa69444ab5798ecd41a207ef_58.png)

Take the bound box with the highest confidence and suppress the other bound boxes that overlap it that have lower confidence scores。

That's the thought process。 Our thought process is that， you know。

The bounding boxes that overlap this are probably say， are probably identifying the same objects。

 especially if they have the same class， I should say。

So if they have the same class and they're overlapping each other， then they're probably all bound。

 or at least attempting to bound the same object。So what we should do is find the box that has a highest confidence score。

And then all we need to do is find the boxes that are overlapping with this box that have the same classification。

 and then just。Get rid of them。So if we do that， it ends up working pretty well。 It ends up。

 for instance， we have a box that is the actual one that we want with the dog。

 and then we have a bunch of other boxes that some of them are actually trying to bound the dog。

 There are other ones that could， I mean， aren't terrible， especially like。

 the yellow one is the truth。 So you have this green one here。The screen one here。

 a lot of the other ones aren't terrible。 They're not great， but they're not terrible。

 but they have lower confidence scores than this yellow one， right， So we just take the maximum。

 the maximum， the most confident bowling box。 And then we look at all the other bowling boxes。

All the other bounding boxes overlapping it and with the same classification and just get rid of them。

 and if we do that， if we iterate through that， we'll hopefully be left with only the bounding boxes for the objects that only the bounding boxes that actually bound the objects well or the bounding box that the model thinks best bound the objects。



![](img/44099f4caa69444ab5798ecd41a207ef_60.png)

Okay， in another way， just to visualize that。 I mean， this is just some code to visualize that。

 You have a boundty box。 You have some of them that are overlapping。

 You have some of them that are not overlapping。 You just take the ones that are。

 You just look to see which ones。Have the highest confidence score。 So right here。

 this bounding box here has a highest confidence score。

 Then you just get rid of the rest of the bounding boxes that overlap with it。

 And if the bounding boxes are not overlapping， then you just sort of let it go as well。Okay。

 so is it perfect， No， it's not perfect because， you know， you could always have objects that。

You know， if you have two dogs that are almost on top of each other， then it could lead to issues。

 but。

![](img/44099f4caa69444ab5798ecd41a207ef_62.png)

Hopefully， if you， I mean， even in that case， if you have two dogs that are very close together。

 I mean， either your classifications will be different or， you know。

 the bounding boxes there could be two bounding boxes that are neighboring each other that way and then you have to and then you will have different confidence scores for that in that case。

嗯。Does that make sense？Okay， so non maximum suppression。 You'll see that yeah。

 non maximum suppression。 You'll see that a lot。

![](img/44099f4caa69444ab5798ecd41a207ef_64.png)

![](img/44099f4caa69444ab5798ecd41a207ef_65.png)

嗯。And then， as always。The， the last thing we need to determine is our accuracy metric。

 So not necessarily our loss function。 Our loss function simply tries to。Train the model， right。

 But just a single numeric value doesn't mean a whole lot to us。

 especially in the case of image processing。 So in the， in the a case of image processing。

 we could have。Something that's。Very， we could have something that if。



![](img/44099f4caa69444ab5798ecd41a207ef_67.png)

There is something there。

![](img/44099f4caa69444ab5798ecd41a207ef_69.png)

We could have something that if there is something there。

 identifies that thing there very frequently。But it would also give us a whole bunch of false positives。

 Basically， it finds a lot of objects that and it draws bounds behind a lot of objects。 when。

 in reality， we just wanted all the。Pictures of dogs， you know， so。We could have a situation that。

 you know， if we draw a bounding box around every object， I mean。

 we're guaranteed to get the correct we're guaranteed to get the objects we want。

 but we're also guaranteed to get the objects that we don't want。

So in order to discriminate between that。We want， we want to know how many of， if we。

 how many of the objects that we retrieve are the actual objects we want。

 That's what's called precision。Okay， how many of the objects that， Yeah。

 how many of the objects that the model outputs are actually objects that we want。

 That's the precision of the model。 But then there's another aspect to this， which is， well。

 our false positive is so bad， really。What we're more concerned with is finding all the true objects we want。

 If we have， if this is a picture of dogs， what if we。

 we are more concerned with finding all the picture of dogs rather than just。

Finding not like some of the pictures of dogs， right， So that's what's called recall。

 The idea that if you have a bunch of。Ground truth， positive ground truths。

 that you retrieve all the positive ground truths。Okay， so you have these two， sometimes competing。

Measures of accuracy。 you have， if you have a ground truth。

 how likely are you to retrieve that ground truth。Or if you are retrieved。if you retrieve something。

 how likely is it to be a ground truth。These are two very different ideas。

So this is just sort of a visual representation of these ideas。嗯。So what do we do in this case。Well。

There are a lot of different metrics。

![](img/44099f4caa69444ab5798ecd41a207ef_71.png)

That go into this。 But the idea is。

![](img/44099f4caa69444ab5798ecd41a207ef_73.png)

Come on， there we go， Oh there we go。There are multiple different I。

 There are multiple different aspects that go into this， but。We need to。 We need to determine。

There are also of different aspects that go into this， But we had two two。

 but we have this like issue right now， which is the more stuff our model outputs。

The more the higher our recall will go。But also， the lower our precision will be。Right， the more the。

 more results we retrieve from our model， basically， the more results we retrieve from our model。

 the more likelihood we are to get the ground truths， all the ground truths。That's true。

 Our recall will go。Bger。多少次。Our precision will go smaller because the more results we retrieve。

 the more likelihood that we are to retrieve a negative ground。So when we have these two competing。

When we have these two competing， the competing metrics， I mean。

 the thing that we could best do is simply to create a graph。Okay。So。What do we do with this graph？

I'm going to make it a little bigger。There we go。So what do we do with this graph。



![](img/44099f4caa69444ab5798ecd41a207ef_75.png)

Again， we have our model that outputs that can outputs 100 difference， that can output 100 different。

B bounding boxes。 I， it's just guessing， right， The model doesn't really know what's the ground truth。

 The model doesn't know what's the dog。 It's just like， you know， if I have to pick something。

 I'm gonna pick this。So it outputs 100，100，1000 different ps。 And then we suppress a lot of those。

Ps using maximum suppression。 So we have more of those pigs。 But again。

 even with even after we run maximum suppression， some of those bounding boxes are going to be more confident than others。

So we could tell ourselves we could set a threshold。

 Well only accepted balloting boxes with a confidence score of point。Of 05 or higher。 Well。

 that's fine or。We could just go down the list。 We could go down the list and accept all of those。

 accept all of those bounding boxes， accept all of those bounding boxes。

 But we want to measure the bounding boxes with the highest confidence。

Are we want to measure how accurate they are more in the bounding boxes， with the lowest confidence。

Okay， so what we'll do is we'll order all the rounding boxes。

 We'll rank them according to their confidence， According to the confidence that the model gives。

And then， if。The model is true。Then will adjust the precision。And will adjust the recall。So。

 for instance， if there is one， if there is simply one， one boty box and。Oh， in this case。

 so suppose we have a model and the image contains five apples。

 and we need to detect all five of those apples， right。So what we do is， for instance， we。

 if we go with the top result， the result， the bound box the model is most confident in。

The precision will be one because， you know， it gets one it gets it as one bounding box and that bounding box is a ground truth。

 right， and we're going to assume that we say that bounding box is positive if the image over if the intersection over union is above a certain threshold in this case。

 0。5。So。We're gonna say， we're gonna， So if we get that。

 if we get that out bounding box and we're like， okay。

 this overlaps with the ground truth boundty box， at least， at least half of it does。

Then we are gonna calculate our precision， which will be one because we've only retrieved one bounding box。

 and it's a truth。And or， and then we're gonna calculate a recall， which is 02。

 because there are five ground truths， and we only retrieved one so far。Similarly。We。

Take the next one， right， The next one， our precision will be one。

 And then our recall will be 04 because we calculated bounding box。

 we we because both of the because both of the bounding boxes， we got our ground truth。

 So they're both precision。 they're both the precision will be one and their recall will be 0。4。

 because we retrieve two of the five apples and the image， right。And then if we， for instance。

 the third bounding box， we get that the model is very confident in， not as confident as one or two。

 but it's still very confident in this bound box。 But it turns out this bounding box doesn't overlap with a ground truth bounding box。

 at least not by enough。Well， then our precision goes down because that counts as a false。

 false positive。And our recall stays the same， because while we。We retrieved another rounding box。

 It wasn't a true rounding box。 So， again， recall is simply a measure of。True of。

 of the number of ground truth of the number of ground truth we have。

 we have retrieved over the top number of ground truths。So if we do， if we plot this， Okay。

 so we could go down all of these， all of these values， and we could actually plot this。Okay。

 if we plot this， we， we could plot this on a curve that is called the precision recall curve。

And so if we plot this on a precision recall curve， we see that， you know， depending on the recall。

 we either get a higher precision。 The general sh is the lower the recall， the higher precision。

 that makes sense so。We have this curve。We have this curve， And so。

Metric that most people use is called mean average precision。 Okay。

 so the mean average precision is simply the area under this curve。Okay， so if。

There are if our model is absolutely perfect， if， for instance。The model， the first。

 all the first five values are all one， are all one and one。Then this would。

 like the first values are then basically at every value of the recall。 we would have a one。And then。

I mean， what we do in this case。 And then the map， the mean average precision。

 the area under this curve would simply be one。Okay， but。If， for instance。

 our precision greatly decreases where， as our recall increases， then what does this tell us？

This tells us that。As we get more values that that the， as we get more values。

 the more values we get， the less likely those values are to be related to a ground truth。And so。

That means that so the area under that curve will be much smaller。 So the map。

 the mean adverse precision score would be smaller。

 so the mean average precision is a way to relate these two values into a single man。

And this is how most image， this is how most image models are。Or。

Evaluated this one metric called the map score。 And there's a lot of。

 there's a lot of nuance with this because a lot of nuance with this。 this curve is often normalized。

 So very often timess， you take the maximum values at any point in the iteration or you normalize it to or you take you normalize it to eliminate theigzaax。

 The map score in general。Has a bunch of different variations。 I think has anyone in this。

 has anyone dealt with information retrieval。No， okay。

 So there is a very like this map score comes up in information tree retrieval a lot。 And basically。

 you will see this。 if you look at map， if you look at IR papers。

 you will see something to the effect of map at 10， map at 20。

 And so map at 10 simply means of the first 10 retrieved results。

Then which of those results are relevant to order query。

 which of those relevant results are not relevant to order query。

 And then you calculate the map score that way。You know， you could see the analog here。

 So this is a very I thing。 But you， but it's also， there's a lot of image specific。 The Coco。

 the coco evaluation is image specific and it's， and it's。

And the coco evaluation actually averages the mean average precision over multiple intersection over union values。

 This was for only one intersection over union value， you could imagine if for instance。

 I adjusted this threshold to be like 0。1 then maybe the recall would go up。

 the precision would go up， if I adjusted the threshold higher， like 0。9。

 you could imagine this curve would be even smaller。So different and multiple different aspects。

 your projects， your vision project topic will contains code to calculate the map score。

So it's important you know what it is。Okay。Alright， so last stretch。

 multiple little things that I'll just run through as we saw before。

 we saw we saw with our bounding box with our bounding box model that you had that sort of grid that you had those grid anchors one issue with that model is if you you know you use a fixed grid。

 it makes detecting bounding boxes of different sizes more difficult。 So modern image。

 so modern image models typically have multiple what's called heads of different resolutions。

 So each of these heads， each of these heads outputs different bounding boxes and then you run through the same you know maximal suppression。

 non-max suppression and all all of that other good stuff to get the bounding boxes of different sizes。

 That's just one thing that， you know this is one of those things in practice that you need to fix。

Yeah， and then last thing I want to put out there is that the whole point。

 a lot of this is a lot of encoder decoder models are especially important because of transfer learning。

 transfer learnings idea that you could train a model on one task and then use information gained gained from that task on another task So for instance。

 with the segmentation class or with a classification task。

 we could train a image model where we have an encoder and then we have a decor that takes the features at the end of this encoder and then converts it to some n dimensionmenal vector right So the nice little thing is that。

 you know we could take this model， this is what if we do this for one or more task。

 if we do this train it for one or more task， this model here。

 this encoder here becomes a pretrained model。And so having a pretrain model。

 like having a pretrain model is useful because again。

 we don't all have the resources of Google to train a model on millions of images。

 probably billions of images so what you know Google or large language models do is that what these big companies do is that they train their models on a bunch of different tasks and so we get these encoders and then they release these encoders online。

 So what we do is we freeze the weights of these encoders， we attach a network to their outputs。

 and then we adjust we adjust the decoder for a specific task。Okay， so。

This is probably the what you're gonna end up doing for your project。 Again， that's why we have the。

 we have the， we have the。The parameter limit is because。

 you know a lot of you are going go online Pytorrch has a lot of default default models。

 default image models that were trained on very large image data sets much larger than we could do on our own so the smart thing to do would be to simply get those pre-train models。

 load them into Pytorch and then attach a like do augment them however you need to output whatever you need to output。

Okay， so this is the idea behind encoder decoder models。

 We're gonna talk more about encoder decoder architecture in the。In the context of NLP。

 in the context of language modeling on Thursday。 So Thursday。

 we're going to discuss transformers and begin to discuss LMs。

 And as far as the project is on the capital infrastructure is done。

 we're just updating the updating the general。Topic pages and we'll release it。

 we'll release updates on how to submit models for to CaL later this week， so stay tuned for that。

Okay， any questions？All right， thanks guys for coming， and I'll see you Thursday。



![](img/44099f4caa69444ab5798ecd41a207ef_77.png)