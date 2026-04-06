# 【全集】华盛顿大学-生成式AI的应用-中英字幕-1080P-p21-Lecture-21---结构化输出解析器--BV1iyPDzFENA_p21-

Now we're going to take a look at how to use Lang chain to actually parse some of this data that comes back from the queries that you submit to it。

So you can ask the large language model all sorts of things。

 You could ask it for the capitals of all 50 US states。

 And it's going to return this to you in some sort of a form。 You can tell it。

 Do you want this as a CSV， Do you want this as Json。

And different models are certainly better at different data formats。



![](img/45c4163eb91d4d3d2bea901415075ca4_1.png)

We're going to see that Lang chain has a bunch of utilities built into it to help you parse this data out because the data coming back from the large language model is really going to be just a bunch of unstructured text and you're going to need to parse it just like you would any other text。

So the examples here make use of Open AI， you can use other models certainly。

 but you'll see the open AI API key here。

![](img/45c4163eb91d4d3d2bea901415075ca4_3.png)

I get that from an environmental variable or from a secret， if you are using Google Colt Pro。

 the little key here lets you define what the actual value of open AI key is。



![](img/45c4163eb91d4d3d2bea901415075ca4_5.png)

Okay， that installs everything that we need。

![](img/45c4163eb91d4d3d2bea901415075ca4_7.png)

There is an entire sort of expression value or language that you can use the Lng chain expression language。

 This has first class streaming support。 So if you're streaming your results back。

 it can also be done asynchronous and it's optimized for parallel execution。

 and we will see how this is made use of as we go through these parsers that are all built for lang chain use。

 Here I am creating what's called a response schema。 This is basically。



![](img/45c4163eb91d4d3d2bea901415075ca4_9.png)

![](img/45c4163eb91d4d3d2bea901415075ca4_10.png)

![](img/45c4163eb91d4d3d2bea901415075ca4_11.png)

Says that we are going to expect something called answer。

 and that is an answer to the user's question。And then we also。May want a source， a citation。

 So where did this information actually come from， and then we can get the structured output parser and get the response right from it。



![](img/45c4163eb91d4d3d2bea901415075ca4_13.png)

So here I am then setting up the prompt template， telling it the instructions which are answer the question as best as possible。

Format instructions get put right in here。 is this will be added later by Lang chain。

 and that specifies if you want it as JSON， I mean how you want it。



![](img/45c4163eb91d4d3d2bea901415075ca4_15.png)

Foratted， and then I'm going to actually hit it with some questions。 So I'm going to say。

 when was the Python programming language introduced。



![](img/45c4163eb91d4d3d2bea901415075ca4_17.png)

And it gives me the answer。But before it gives me the answer， lets， let's dissect this prop。

 So we're going to take this question， and we're going to see here that it fills in all of that information that we had before。

 So it's telling me that the output should be format is marked on snippet。

 including leading and trailing。Json。And it gives us the JSON format that we expect the output to be in。

 which is going to be answer string and source string。

 So this is telling length chain really what we expect the output from this question to actually be in the format。



![](img/45c4163eb91d4d3d2bea901415075ca4_19.png)

![](img/45c4163eb91d4d3d2bea901415075ca4_20.png)

![](img/45c4163eb91d4d3d2bea901415075ca4_21.png)

And now we're going to go ahead and use G 40。 If you're using a different model。

 if it's a model supported by Open AI， you just change。The string here。

But if you want to use something outside of Open AI。

 then you'll probably replace this chat Open AI with something else。

And then you can see we build the chain。We have the prompt， which is what we saw earlier。

 then that goes into the LLM， and then we have an output parser and the output parser is what breaks apart that JSson that it's going to give us。



![](img/45c4163eb91d4d3d2bea901415075ca4_23.png)

And then you can see when we run the chain and we ask it when was the Python language introduced？

It tells us Python programming language was introduced in 1991。

And then the source of this is Wikipedia。And there you can see not just Wikipedia， but the Python。

And Python， the programming language， not the snake is the source of this information。

 I also give it another one that I， I kind of made up here。 So I am telling it multiple。



![](img/45c4163eb91d4d3d2bea901415075ca4_25.png)

Schemas that it might detect， and I am telling it to detect the input language and then translate it to multiple languages。

So detected is going to be what we detected the language that the user used to be。

 and then we're going to give Spanish， French and Chinese translations of it。



![](img/45c4163eb91d4d3d2bea901415075ca4_27.png)

You can see that we are giving it the instructions form translate into the requested languages。



![](img/45c4163eb91d4d3d2bea901415075ca4_29.png)

And it should also detect the language。 It uses a typical sort of a chain that we have here。



![](img/45c4163eb91d4d3d2bea901415075ca4_31.png)

And then I am going to。I am going to give it when was the Python programming language invoked a。

Introduced。And it detects that that。Sentence that I gave it was in English。

 and then it gives it to me in all these other languages that I asked for。



![](img/45c4163eb91d4d3d2bea901415075ca4_33.png)

Then I give it something in。Not too common of a language， I guess for technology， but it is Swwahili。

 and I'm not even going to try to pronounce that and it takes that and it translates it into the requested languages。



![](img/45c4163eb91d4d3d2bea901415075ca4_35.png)

Okay， thank you for watching this video that shows you how you can start to parse some of the data that comes back from the large language models using L chain。

If this video is helpful， please give me a like and subscribe to the channel so that you don't miss any of my other AI related projects。

