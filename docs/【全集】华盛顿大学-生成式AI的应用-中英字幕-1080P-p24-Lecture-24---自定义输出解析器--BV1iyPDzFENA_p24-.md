# 【全集】华盛顿大学-生成式AI的应用-中英字幕-1080P-p24-Lecture-24---自定义输出解析器--BV1iyPDzFENA_p24-

Now let's see how we can create a custom output parser for lanching。

 This will allow us to strip out other data in a chain that we want to extract from the output from the unstructured output that large language models typically produce when you prompt them。

We are assuming that you use Open AI， and I have the environmental variable here。

 it also tries to grab it from the secrets that you can store inside of Google Coab if you're using Google CoAab。



![](img/d44e8adbfaf152964f41b7017956bdf9_1.png)

![](img/d44e8adbfaf152964f41b7017956bdf9_2.png)

So custom output parsers， are a variety there are two ways that you can create one。

 you can use the runnable Lambda in the Lng chain environment expression language。And you can。

You can also insert one from the base class for output parsing。

 so you either extend the base class or you use a Lambda。

The following and a lambmbda is just basically a kind of anonymous function that you pass around in Python。



![](img/d44e8adbfaf152964f41b7017956bdf9_4.png)

![](img/d44e8adbfaf152964f41b7017956bdf9_5.png)

So the following code creates the basic L LM to use。 You can see I am using and assuming open AI。

 You can swap that out for really any large language model that you want。

 And Langcha will take care of the differences Here。

 I am creating an output parser that basically just sort of flips the case。

 So hello world like that would become hello world like this。😊。



![](img/d44e8adbfaf152964f41b7017956bdf9_7.png)

![](img/d44e8adbfaf152964f41b7017956bdf9_8.png)

And。Basically， I just create the parse for it， and then I call a swap case。

 which is a standard Python function。And then you can see that I simply can put my output because it's essentially。

 I'm passing the lambda of it， the name is parse， but then I fast basically the lambda。

 which is the function body。And then the large language model can we invoke it with hello。

 and then it's going to。It's going to take not the word hello that I gave it。

 but what the LOM response to Ho would have been， and it flips the case， as you can see there。



![](img/d44e8adbfaf152964f41b7017956bdf9_10.png)

That's using sort of the Lambda approach。 If you want to inherit from the base class。

 you can certainly do that as well。 Here I am creating something called a Boolean output parser。

 and I am extending from the base output parser that is built into length chain and that I'm telling it to expect a boolean or that we're going to be doing Booleans。



![](img/d44e8adbfaf152964f41b7017956bdf9_12.png)

![](img/d44e8adbfaf152964f41b7017956bdf9_13.png)

![](img/d44e8adbfaf152964f41b7017956bdf9_14.png)

And it's a custom parser to interpret， yes， no strings in Boolean values。



![](img/d44e8adbfaf152964f41b7017956bdf9_16.png)

And we get to see really how adaptable these large language models are。

 actually for these kind of things。

![](img/d44e8adbfaf152964f41b7017956bdf9_18.png)

And I define the true and false values。It cleans the text by stripping， stripping it and then。

So it strips the value and then it makes sure that the values are as expected。

So you can see the flexibility that it has here andvoke with yes， it's going to say true。

Andvoke with， okay， it's also going to say true。

![](img/d44e8adbfaf152964f41b7017956bdf9_20.png)

Invoke with O and no， true， but false。

![](img/d44e8adbfaf152964f41b7017956bdf9_22.png)

And it's quite so it's quite quite adaptable。

![](img/d44e8adbfaf152964f41b7017956bdf9_24.png)

It can。Continue to。 it can deal with all the different。



![](img/d44e8adbfaf152964f41b7017956bdf9_26.png)

Types of values that could signify true or false。

![](img/d44e8adbfaf152964f41b7017956bdf9_28.png)

Next， we're going to see something that strips non Python text。 so this can be useful。

 Sometimes very often you will get a result like this Like if I asked it to calculate the value of pi using Monte Carlo。



![](img/d44e8adbfaf152964f41b7017956bdf9_30.png)

![](img/d44e8adbfaf152964f41b7017956bdf9_31.png)

It or using other methods as well， it'll often put in a bunch of preamble。

 and then it gets into the Python。

![](img/d44e8adbfaf152964f41b7017956bdf9_33.png)

You might want a way to strip off that preamble， sort of a text。



![](img/d44e8adbfaf152964f41b7017956bdf9_35.png)

So here we。We basically find all of the Python blocks in there and rip off everything else that is there。



![](img/d44e8adbfaf152964f41b7017956bdf9_37.png)

And then you can see the example that we have here。

 it only grabs the embedded Python text and removes。



![](img/d44e8adbfaf152964f41b7017956bdf9_39.png)

Everything else。 And then using that， we can create the code output parser that is going to use that remover that we just built。

 And then when I asked it this kind of thing， you get just text code back from it。



![](img/d44e8adbfaf152964f41b7017956bdf9_41.png)

![](img/d44e8adbfaf152964f41b7017956bdf9_42.png)

All right， thank you for watching this video and please subscribe to the channel so that you don't miss any other AI projects or more information from this class。

 Thank you very much。