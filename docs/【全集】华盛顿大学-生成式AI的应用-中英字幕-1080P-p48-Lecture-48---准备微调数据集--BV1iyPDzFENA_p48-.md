# 【全集】华盛顿大学-生成式AI的应用-中英字幕-1080P-p48-Lecture-48---准备微调数据集--BV1iyPDzFENA_p48-

So continuing on with fine tuning of open AM models， let's。

Take a look first at the open AI dashboard。 So we're going to train this to。

To be a sarcastic chatbot， I'm using a data set that open AI provides at least the beginnings of。

 So I am going to download these two Json L files。 And what's a Json L file。 It's just a Json。

It's it's basically a file where a bunch of JSON is put line by line by line。

 so each line of this is potentially a entire valid JSON entity that would have normally been in a file by itself。

So I'm going to go ahead and download both of these two。And the validation set as well。

So here's the file。This is the training data。We saw this in the last one。

 but it's basically the messages that you will pass in and each of these lines is a separate JSON file。

 so to speak。And then we're going to。Also have the expected output， which is。hi is here。

 so the expected output is all built completely into these messages。So like the first line。

 system role， so this is the system prompt。It says that Merv is a sarcastic but factual agent。

 and then we see basically the expected flow。 What is the capital of France， If the user says that。

 then the existence is expected to make a sarcastic answer like Paris。 Well， I created 28 of these。

 The first three were provided by open AI， but I had I used a large language model to extend this this set so that we have enough data to。

To train it on， and then I also have a validation set which is similar to this。

 except there's only 10 and that is just something that you will see there。

And ignore what I'm also looking at here， this is actually some research that I'm doing for dynnaphase。

 you'll see that in the future for me。So in the notebook， you'll see。

 I give you the screenshots and I take you through the whole process。

 but what we're going to do is just go right to the OpenI platform。



![](img/adc610530744b6b53b464f4c941472f5_1.png)

And go right to dashashboard。And then you'll want to go to fine tuning。

 you'll need to open that maybe unless you have the icons memorized， which I do not。

So you'll see I have a bunch of fine tuning。Prompts or data sets， I'm sorry。

 these are actually models， fine tuning models that I've created。At least in the。

 since they change this interface， they used to make it used to be easier to delete these but。

Currently， once you get one of these， you really can't delete it and then there is an API command which we'll see in the next part where you can delete it。

 but they still show up in the user interface so I find that a little obnoxious。

 but that's how they do it。They don't charge you for storing them here。

 So I guess what do I have to complain about， So I am going to create1。 I need to pick a base model。

 Now， this is where cost gets very important。I suggest doing。GPT 40 many。

 and we're going to train it on the 78 version， so July 18th。718 version。

This is important and this is one of the headaches of this if you have fine tuned a model and then they come out with a new version of the foundation model。

 you've got to refine tune it。Whereas with rag， you just upgrade to the least one and it's augmenting your newer model Now that may not work as well as what you had before。

 you may have to adjust your rag。Cpailities， but for this， you will have to entirely re fine tune it。

You don't want to use the bigger one here， I mean， you could， but it's going to cost a lot more。

The size of your training set and the size of the underlying model。

 that is what determines a lot of your cost， so I've opened that there。I do have exist。

 I do have these already uploaded， but I'm just going go ahead and。Show you how to upload。

Those files， so sarcastic JO will' pick that one。And it uploads it。

And it's going to have to validate it and go through all that that fun stuff。

 So I'm going to upload a new one。This is why once you upload them。

 you don't you want to use the existing ones because they've already been validated and it won't take a longer amount of time。

 So there you see I've got the two files。You should give it a suffix。

 that's so you can tell it apart from the other one。 So I'm going to say sarcastic。Two。

 just because I've done others of these， I'm not going to specify a seed。

And I'm just going to let all of these be auto。And we will create the job。And it begins training。Now。

 when you just do everything auto like I did there。

 you definitely want to keep track of how long this is going because it auto is usually not going to do anything too expensive。

 but you do need to be aware of that if it starts to go a long time， you could potentially abort it。

So it's validating the files and we're going to fast forward through some of this because each of these does take some time。

Validating the files is really simply just making sure those files are in the right format for it to use。

All right， it's past that and that didn't take that long， it is now fine tuning。

And it will give you updates really as it as it goes， so if you go onto this one。

 you can see the training process here， you can also look at the metrics。

W whichch are not available yet， but that shows you kind of how the training and validation errors fall as it goes。

We'll fast forward through some more of this。You can see it's starting to give some statistics here as it's going through。

Using cross entropy is the metric。Now I will say this is a fairly。

Trivial example so that I don't incur too much costs as you bump up that training set size and bigger models that's definitely and more epochs。

 that's definitely how you start to spend more money。

I will admit I tend to use bigger props and rag over fine tuning。All right， it completed。

Once it's completed。

![](img/adc610530744b6b53b464f4c941472f5_3.png)

I'm going to need its system prompt so that we don't give it the very helpful。

System prompt that is built into these models by default。So here is the。New system prompt。

And we're just going to pop it open and playground。



![](img/adc610530744b6b53b464f4c941472f5_5.png)

Notice it does side by side， so this is the normal GPT 40 that you trained it on。

 and then this is your new one。So we're going to go ahead and put in。

 and we don't want it to sink because they're going to use different system props。And。That is it。

So now we can ask it a question， what？Is the capital？Of the USA。And both of them will tell you。

And the existing chat is quite nice， this one， Washington， DC， as if it is in common knowledge。



![](img/adc610530744b6b53b464f4c941472f5_7.png)

All right， that is。The beginnings of fine tuning now a definite devil's advocate question remember。

 this is a toy example is what would happen if I just put the system prompt over here in the main prompt just to overrule its built in system prompt。

The answer is you get results pretty similar to what you're seeing from the fine tune model。

 so this is not a perfect example。But it does show you how to go through the motions to to begin fine tuning。

 to really fine tune， to really see some results。 you'll need bigger training sets and you will possibly need。

Need more epochs。Certainly， I don't think you would need the bigger model that gets fairly expensive when you try to fine tune the bigger model。

All right， thank you for watching this video and please subscribe so that you don't miss out on anything related to this class and。

Smash the like button if this was useful to you， thank you very much。

