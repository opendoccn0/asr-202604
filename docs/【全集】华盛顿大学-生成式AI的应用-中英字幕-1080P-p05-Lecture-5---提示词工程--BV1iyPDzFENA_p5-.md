# 【全集】华盛顿大学-生成式AI的应用-中英字幕-1080P-p05-Lecture-5---提示词工程--BV1iyPDzFENA_p5-

Welcome to applications of Deep neuralural Know with Washington University in this video we're going to take a look at prompt engineering for large language models this is just a quick introduction into it we're going to have an entire module about prompt engineering later in the semester。

So I've got to load it into Google Coab here。 I am going to run this。

 make sure that you have your open AI API key there。



![](img/a828cd27d0ae220c83ad75992aedd1fc_1.png)

If you're running it in coab。So this gets everything loaded that we need。



![](img/a828cd27d0ae220c83ad75992aedd1fc_3.png)

And we'll get into understanding the prompts。Most prompts you're going to have four key pieces of it。

 you're going to give instructions， so you're going to describe a task to the model。

You're going to give it some external information that might not be in its foundation model。

You're going to give it input data and by the way， context information is where Rag often comes in retrieval augmented generation where you're。



![](img/a828cd27d0ae220c83ad75992aedd1fc_5.png)

Basically providing your large language model with a database that it can query to get additional proprietary information that is not available elsewhere。



![](img/a828cd27d0ae220c83ad75992aedd1fc_7.png)

You'll have the input data， that's what you're wanting a response on， and then the output indicator。

 usually the PRm last part that specifies。

![](img/a828cd27d0ae220c83ad75992aedd1fc_9.png)

You can specify kind of how you expect the output to be now you can leave any of these parts off and if you leave any of these parts off。

 the model is going to attempt to fill in the blanks like they always do and this usually results in hallucinization so you want to try to come up with good prompts and by the way hallucinization is when the model just kind of makes things up without really any rhyme or reason necessarily usually it's from bad prompting。



![](img/a828cd27d0ae220c83ad75992aedd1fc_11.png)

So here we will see that not doesn't wrap this particularly well。

 but it says summarize the following product review in a single sentence。Product。

 smart digital bathroom scale for body weight， FMI， I actually own this product， by the way。

 so I kind of copied that and then I review the scale is fantastic and then you just tell it that you want a summary so that's really telling it what you want you want a summary。

😊。

![](img/a828cd27d0ae220c83ad75992aedd1fc_13.png)

![](img/a828cd27d0ae220c83ad75992aedd1fc_14.png)

And here you can see I really sort of tag that， you can see the instructions。

 summarize the following output， the context that's the product that we're trying to deal with and then the input data is the review that we're dealing with。

 and then the output is simply a summary。😊，So that's the usual format that we'll start with anyway for props in this course。

There's some other things that you should be aware of as you're doing this。

 you'll hear these a lot when you're working with people talking about。

Generative AI and how you train it。 So there's the zero shot training or the zero shot prompt pattern。

 This means you have not done anything to train it。 You've given it no training data。

 It just knows it from its foundation model from what it was trained on， probably from Wikipedia。

And you're just not giving it so here's an example of this。

 the sulfuric acid reacts with all of this， what are those two missing chemicals。

 so we're saying sulfuric acid and we're selling something about it。😊。



![](img/a828cd27d0ae220c83ad75992aedd1fc_16.png)

It would know this already from its foundation model。

 and it tells you the sodium sulfate and hydrochloric acid。



![](img/a828cd27d0ae220c83ad75992aedd1fc_18.png)

A few shot prompt pattern， this is where you give it a few examples， maybe just just one。



![](img/a828cd27d0ae220c83ad75992aedd1fc_20.png)

So you given some examples of positive and negative tweets。



![](img/a828cd27d0ae220c83ad75992aedd1fc_22.png)

And then you， you expect it to。

![](img/a828cd27d0ae220c83ad75992aedd1fc_24.png)

To know if it's positive or negative from its own knowledge that it has from the foundation model just like you did in the zero shot。

 but here you are giving us some examples and that should help it to clarify and tell you what type of input you had。



![](img/a828cd27d0ae220c83ad75992aedd1fc_26.png)

![](img/a828cd27d0ae220c83ad75992aedd1fc_27.png)

And then I give you some code here where you can basically just experiment with it。

 kind of like the playground in the open AI site that we looked at earlier。

 but this you can actually put it in and you can observe its results。



![](img/a828cd27d0ae220c83ad75992aedd1fc_29.png)

![](img/a828cd27d0ae220c83ad75992aedd1fc_30.png)

Thank you for watching the video this was the。Please subscribe to the channel and you'll get all the latest that I do on artificial intelligence and the rest of this course as I add the individual videos that make it up。

