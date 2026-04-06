# 【全集】华盛顿大学-生成式AI的应用-中英字幕-1080P-p25-Lecture-25---输出修复解析器--BV1iyPDzFENA_p25-

The output from large language models are not always perfect。

 and L chain provides you with something called an output fixing parser。

 This allows you to embed functionality that will potentially fix bad output for you。

 So let's have a look at this。

![](img/775ff88ec0578289eb43ae78c9698bc2_1.png)

![](img/775ff88ec0578289eb43ae78c9698bc2_2.png)

First of all， the code here that I present does assume that you are making use of the open。



![](img/775ff88ec0578289eb43ae78c9698bc2_4.png)

AI， large language model， family， so things like GP4。



![](img/775ff88ec0578289eb43ae78c9698bc2_6.png)

And 40。I assume that if you're using coab， you have the。Authentation key here， and。



![](img/775ff88ec0578289eb43ae78c9698bc2_8.png)

If you're not using it， you can certainly change the model here because these are using link chain drivers for these these models。

 and it can adjust to the rest of the code all the changes are abstracted in the driver。



![](img/775ff88ec0578289eb43ae78c9698bc2_10.png)

![](img/775ff88ec0578289eb43ae78c9698bc2_11.png)

![](img/775ff88ec0578289eb43ae78c9698bc2_12.png)

So what we're going to do here is we are going to ask it for。



![](img/775ff88ec0578289eb43ae78c9698bc2_14.png)

A。The name of an actor and a list of films that they started in。

 This is similar to an example that that I。That we looked at before。

And it's going to get a list of the films that they start in。



![](img/775ff88ec0578289eb43ae78c9698bc2_16.png)

What we're going to do here though， is create a misforatted。1。So that it。



![](img/775ff88ec0578289eb43ae78c9698bc2_18.png)

So that we can basically just simulate the error and when。



![](img/775ff88ec0578289eb43ae78c9698bc2_20.png)

We。When we run it， we can see that it does because it's not valid JSON。

 it gives you the JSON parsing error。

![](img/775ff88ec0578289eb43ae78c9698bc2_22.png)

We create the， we create the parser that is able to。



![](img/775ff88ec0578289eb43ae78c9698bc2_24.png)

Basically correct these kind of errors for it， and then we we pass it， first of all。

 the mal for formatted， and we can see that it comes back now in a proper format。



![](img/775ff88ec0578289eb43ae78c9698bc2_26.png)

![](img/775ff88ec0578289eb43ae78c9698bc2_27.png)

![](img/775ff88ec0578289eb43ae78c9698bc2_28.png)

And then。

![](img/775ff88ec0578289eb43ae78c9698bc2_30.png)

That can be used right into the chain to actually break those apart and and fix a lot of these。

 these kinds of errors。 So adding this in can certainly help you to get better results when you're getting。



![](img/775ff88ec0578289eb43ae78c9698bc2_32.png)

Jason back from the model。Thank you for watching this video and please subscribe so that you can see the rest of the course and other topics that we go through。

 thank you very much。