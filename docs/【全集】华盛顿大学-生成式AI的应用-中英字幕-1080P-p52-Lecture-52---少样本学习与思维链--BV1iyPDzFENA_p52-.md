# 【全集】华盛顿大学-生成式AI的应用-中英字幕-1080P-p52-Lecture-52---少样本学习与思维链--BV1iyPDzFENA_p52-

Continuing on with prompt engineering， we're going to deal with patterns。 In fact。

 the rest of the parts of this module on generative AI。

And prompt engineering for generative AI are going to be on patterns。



![](img/d76fcb586e4f5ad42f40007b9ca3129e_1.png)

In the second part， we're going to deal with two of。

 I don't know what I would almost consider super patterns because they are used a lot and they're so powerful。

We'll talk about flu shot and chain of thought not to be confused with flu shot。

There' there's a lot of shots， though， there's one shot。 There is few shot and there's no shot。

 so we'll talk about all of those because those are all quite common。 So few shot。

 what this means is for the prompt you are giving it a couple of examples， a shot is an example。

 if you talk about no shot， then that means you're giving it no examples。



![](img/d76fcb586e4f5ad42f40007b9ca3129e_3.png)

![](img/d76fcb586e4f5ad42f40007b9ca3129e_4.png)

But or one shot means you're giving it just one example， usually three shot， usually few shot。

 I should say means you're giving it around three or so。But it could be just two。

So if we look at this， we are basically having to do sort of a life insurance。 And again。

 I work for insurance companies so you get a lot of insurance examples like you。

 So here we here we go through and I'll say applicant one。

 So somebody applying for insurance or age 45。 they have a history of smoking and mild hypertension。

 hypertension is high blood pressure。And we say that we classify this as moderate risk。

The AI didn't say moderate at risk for this。 We did。 It's sort of like we're training it。

 And this is very much what your training data looks like when you do a fine tuning and other things。

 But then we have another one， age 30 nonsmoker， no significant medical history， obviously low risk。

 age 55 history of diabetes and heart disease， obviously high risk。

 But then you get to the one where you're asking it。 So when you're doing few shot or one shot。

 depending on how many shots you have。So you give it the same information in the same format on this last one。

 But this is the one that you wanted to fill in。 And by including really several examples with with。



![](img/d76fcb586e4f5ad42f40007b9ca3129e_6.png)

It just helps it to be able to。

![](img/d76fcb586e4f5ad42f40007b9ca3129e_8.png)

To do this。 So here we're teaching it to give us summaries of these policies。 So we give it kind of。

 and this is very much unstructured data that we're giving it here。 But you。

 you can really do that anyway。 So we're saying policy A。

 we're giving it the face amount in US dollars。 And then we're having to give us a summary。

 And you can see that for each of these， it is giving us a summary on these。

 But then that last one policy C， that is the one that we actually want information on。

 And that is the one。That it's going to give us the final， the final answer on。

So this is few shot prompting。

![](img/d76fcb586e4f5ad42f40007b9ca3129e_10.png)

And I give you a third example， too， where we're guessing the life expectancy So we're。

We're giving it person A， person B， person C， and C is the one that we wanted to guess。

 the life expectancy。 Now， in the insurance industry， we do。

We don't often calculate the life expectancy of an individual。

 We're not very good at calculating the life expectancy of one person。

 but we're really good at taking some block of 1000 or 10000 people who have similar health characteristics。

 and guessing how many of them will still be alive。 at the end of a year。

 That's kind of more how we think about it。 then individual lifepans。 But this is an example。

 And we teach it based on these。 So it would， in theory， learn to， I suppose。

 extrapolate that to or interpolate that to a certain to certain degree。 And then chain of thought。

 This gets into kind of some low grade reasoning。 So chain of thought。

 this gets into some sort of low grade reasoning。 What you're doing is you're giving it these prompts。

 and you're saying you're doing it something complicated。

 like assess the risk for a 52 year old applicant non smoker。



![](img/d76fcb586e4f5ad42f40007b9ca3129e_12.png)

![](img/d76fcb586e4f5ad42f40007b9ca3129e_13.png)

![](img/d76fcb586e4f5ad42f40007b9ca3129e_14.png)

![](img/d76fcb586e4f5ad42f40007b9ca3129e_15.png)

Family history， all of this kind of stuff。 But this is the part that makes it chain of thought。

 Please explain your reasoning step by step。 And some of the training on these later models really does。



![](img/d76fcb586e4f5ad42f40007b9ca3129e_17.png)

Take that into account and that way it'll explain it and by making it go through each of those steps。

 it's not just that it's explaining it， it's that it is actually forming a plan。

 and if you look at the model results that it gives you。

 you can see that it does form this entire sort of step by step process where it finds out what it reasons through it。



![](img/d76fcb586e4f5ad42f40007b9ca3129e_19.png)

Now， if you use GP01， it has some of this sort of built into it where it really does try to come up with a plan for what you're giving it and work through that kind of step by step by step。

 a chain of thought is very， very important in prompt engineering。

 So thank you for watching this video and if please subscribe to the channel。

 give this a like if it was useful， thank you for watching。



![](img/d76fcb586e4f5ad42f40007b9ca3129e_21.png)