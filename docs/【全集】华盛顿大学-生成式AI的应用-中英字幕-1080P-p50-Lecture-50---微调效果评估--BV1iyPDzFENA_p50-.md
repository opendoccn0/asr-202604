# 【全集】华盛顿大学-生成式AI的应用-中英字幕-1080P-p50-Lecture-50---微调效果评估--BV1iyPDzFENA_p50-

Continuing on with fine tuning， let's take a look at how we evaluate。If。

 if a fine tune model is any good， and then we also will look at some suggestions for improving your results。

 So here I have a lot of information。 I'm going to go ahead and just give you somewhat of a of a summary overview of this。

 The link is in the description for for this to give you even more information。

 So we're going to use cross entropy。 This is the this is the approach that we use for this。

 which is often used for classification type neural networks。 We're using。



![](img/171d233c4f585d1592bf5899fb9ed5ae_1.png)

![](img/171d233c4f585d1592bf5899fb9ed5ae_2.png)

![](img/171d233c4f585d1592bf5899fb9ed5ae_3.png)

Sort of almost a soft max for the， the possible tokens that can come back from this。 So we're seeing。

Is the model giving you the expected output。And if you look at the training data for one of these。

You'll see that it's basically the messages that would normally go to the large language model。

 so you have the chat the system prompt。Then you have the flow of messages， and you can have。

 you can certainly teach this through multiple flows。 Often you're training it just on a input。

 like what is the capital of France。 And here we're teaching it to be sarcastic。 Paris。

 as if everyone doesn't know that already。 So it's been a mean chat bot。

 So the the large language model works by really。Predicting that sequence and that sequence that it's giving you。

We're looking at just how correct it was for cross entropy and how confident it was across the whole thing。

So that is， that is basically the， the metric by which we're evaluating it。 this can， I mean。

 where this can get。Penalized a little bit， and there are more advanced ways to do this。Paris。

 as if everyone doesn't know that already， sayy it just drop the as。 Paris。

 if everyone doesn't know that already。 Okay， now every word through the rest of that is going to be out of sync。

 So even though。Those two responses were pretty similar， it's going to get penalized for。

For kind of knocking things out of out of sync there。

 So it it does require sort of an exact match is， is the way is the default way that most of these models are trained。

 There are more more advanced ways of doing that and we'll see like perplexity。

 which is something that we look at as well， not perplexity， the company。

 They probably named it after this this metric， but。



![](img/171d233c4f585d1592bf5899fb9ed5ae_5.png)

So that's the cross entropy。You're going to want to look at your training and your validation loss。

 so you'll probably want a validation set as well just just to mitigate over overfitting just like you see in a lot of。



![](img/171d233c4f585d1592bf5899fb9ed5ae_7.png)

A lot of training。

![](img/171d233c4f585d1592bf5899fb9ed5ae_9.png)

Both in deep learning and classical models like support vector machines and gradient boosting。

 all these kind of things。

![](img/171d233c4f585d1592bf5899fb9ed5ae_11.png)

Perplexity， like I mentioned， this is an evaluation metric。

 what this is basically looking at is the confidence。Token by token。

 So as it's constantly predicting that next token， how confident is it that。

When it does match the ground truth， how confident is it in its correct answer and this is where it gets penalized if it does give the correct answer。

 but it's not as confident as it should be， similarly if it's overconfident when it's wrong。

 perplexity will punish it kind of in the opposite direction。



![](img/171d233c4f585d1592bf5899fb9ed5ae_13.png)

![](img/171d233c4f585d1592bf5899fb9ed5ae_14.png)

So how can you improve your results with the large language model， really。

 it's the quality of your training data。

![](img/171d233c4f585d1592bf5899fb9ed5ae_16.png)

And this is where the big companies， the fanang companies and the Magnificence seven companies spend a lot of money developing these foundation models is really curating and building out that training data like it needs。



![](img/171d233c4f585d1592bf5899fb9ed5ae_18.png)

![](img/171d233c4f585d1592bf5899fb9ed5ae_19.png)

Sufficient quantity of data， make sure that you have enough。

 they recommend really around 100 training sets so and this is especially true if you're fine tuning these one by one where you're going through and building each of these prompts and expected responses。



![](img/171d233c4f585d1592bf5899fb9ed5ae_21.png)

Optimize your data formatting， make sure you have the system prompt and other things in there and you're using the JSON L format。



![](img/171d233c4f585d1592bf5899fb9ed5ae_23.png)

![](img/171d233c4f585d1592bf5899fb9ed5ae_24.png)

If you're doing instruction based prompting where it has more reasoning and you're telling it how to carry out things。

 make sure that you're giving it the explicit instructions that it would need。



![](img/171d233c4f585d1592bf5899fb9ed5ae_26.png)

You can also look at your training， adjusting your these three are the same three that you see in deep learning。

 so adjusting your epochs， maybe you want to give it more epochs with a smaller learning rate and then certainly your batch size。

 the smaller mini batches tend to deal better， but。



![](img/171d233c4f585d1592bf5899fb9ed5ae_28.png)

![](img/171d233c4f585d1592bf5899fb9ed5ae_29.png)

A larger batch size can do more， but it's， it's going to take more compute resources and might cost you more money。

 So this is just generally how you。

![](img/171d233c4f585d1592bf5899fb9ed5ae_31.png)

How you evaluate these types of models and some high levell suggestions for better results。

 so thank you for watching the video and please subscribe to the channel so that you don't miss the rest of the course and smash the like button if this was useful to you。

 thank you very much。