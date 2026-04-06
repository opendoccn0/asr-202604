# 【全集】华盛顿大学-生成式AI的应用-中英字幕-1080P-p36-Lecture-36---在Kaggle笔记本中运行轻量级大语言模型--BV1iyPDzFENA_p36-

You can run small large language models entirely within Cale。

 and that's commonly done for many of these competitions。If you look through Kaggle。

 you'll see many notebooks that make use of this technique。

So let's take a look at how we can do this。 So notice here I have my notebook open in Github， just。

 just like all the others。 But notice how I have open in Cale。 instead of open in coab。

 like you normally see。 I don't know。 I'm tempted to put maybe both of those buttons across all of the。

😊，Notebooks for this course。I'm not sure if Kagle will be necessarily the ideal environment。

 but something I'm thinking about， let me know what do you think in the comments。

 so let's go ahead and push the button。

![](img/e25f687b71714a105f44b93ced17602b_1.png)

I'm pushing that， and you'll see that it pops open my notebook in Canle。 Now。

 one thing that is a little different。 You have to have your notebook already saved in。

Kagle and published， whereas coabab， it just， it just pulls it from Github and pops it open。

So anyway， here is my notebook， if anybody wants to give me an upvoat and kggle， that's ultra coolol。

So。Before we jump into the code。Let's go ahead。 I am going to you would probably want to do copy and edit。

 I think there's there'd be something。Like that for you。 But I actually own this one。

 So I can click edit， and then it takes me into this edited mode。 You'll see， say version is。

 is here。 I published one version so far。 I'll probably publish another version when I go through and link all the videos on these。

😊，I can't do it yet because they're not uploaded to YouTube yet。

But you'll see over here is some very important things， just like before。

You can also add models as input。 Now， I actually didn't add that model because Gema that I am using。

 it's smart enough。Are actually the。The， the framework that I'm using to load it is smart enough to actually add it for me。

 So you may or may not need to add these depending on what model you're doing。

 And you can add multiple models。 So if I do add input， it considers a model and input。And I。

Look on models。Here you can see all of the models that it supports， and there is。

 there's quite a few。 There's even more than than what you're seeing here。

 But these are the primary ones。 There's 6257 different models here。

So Gema is a very popular one that's from Google。 that's similar。

 it's like the small version of Gemini。They， they do have mystrel in here。

 The thing that you're going to be running into， though， is not。

You you might well need to make the model even even smaller when you're loading it in。

 just because you don't have infinite Ram here。And even with GPU。

So I'm going to close that because the modelss already added from when I ran it before。

I'm running this with no accelerator。 A GPU definitely makes this considerably faster and in some cases。

 can let you have low bigger models in。Kagle gives you the usual GPUs。And also a TPU。

Programming language is Python。I'm not using persistence。 That can be helpful sometimes。

 and the Internet is on。Some competitions require you to leave the internet off。

And leaving the internet on， you can then use the。Like Open AI。

 the API based large language models that are running entirely outside of Caggle， but here。

 let's see how to run one of these completely within Cagle。

So the usual stuff that I have up here to let， to let it work nicely with a coab。

 I've replaced with some。Kaggel specific instructions。 So we're going to run this。

 This is going to install the kle， the Kis and LP。That we're going to utilize you're going to use a variety of backends for this。

Let's go ahead and fast forward through this while it makes those necessary loads。Okay。

 that is loaded。 so now we're going to access， and this is more of the framework。

 This is not anything specific to Gema。 This will support multiple not all but multiple of those models。

You can read about the Gema LLM here， or certainly Google it。's it is a Google based。Model。

Somewhat along the Gemini line， but not nearly as powerful as Gemini。We're using JX as the back end。

 we could also use TensorFlow or torch。Multiple reasons you would pick that jackx seems to be。

 pretty decent。I'm going to go ahead and run this part。This takes a moment to run。

 and this is where you would see this pop up over here as it downloaded those weights。

We'll just fast forward through this， this is going to take a bit。All right。

Now we can actually prompt it， so let's use what is the meaning of life for some reason they like to use this on a lot of the gemmas。

They're the Gema examples。So this does take a moment you'd want to use GPU to certainly make this faster。

 but be aware the GPU is a limited resource on Kagggel。All right， it is complete。

 What is the meaning of life。Jma does tend to repeat the prompt。

 the question is one of the most important questions in the world。

 it's the question that has been asked by philosophers， theologians， scientists for centuries。

 and it's a question that has been asked by people who are looking， so it does not answer。



![](img/e25f687b71714a105f44b93ced17602b_3.png)

All right， thank you for watching this video and this is a technique you'll probably use in the Kaal competition for this class you may not use Gema you might want to certainly experiment with some of the others I'm very curious to see what you come up with there Thank you for watching this video and please。

Like and subscribe to the channel， thank you very much。

