# 【全集】华盛顿大学-生成式AI的应用-中英字幕-1080P-p04-Lecture-4---LangChain入门--BV1iyPDzFENA_p4-

Welcome to applications of generative AI with Washington University。 Let's look at Langcha。

 So Langcha is a Python library， also a jascript library that you can use to。😊。



![](img/2c6443cb0cc17de9e47e3d2e85086a2e_1.png)

Utilize large language or models。 So it has a lot of common constructs in there。

 like chains where you will。Just have the input prom flow through a number of steps。

 hit the large language model， and then the output flows through another step。

 So it's a chain of operations。 We'll see examples of that in this video。

 You will need to use open AI for this。 you'll need the open AI key。 Your keys should be here。

 It's the open open Underbririy AI key。 I showed you in the last part how to actually obtain one of those。

 So review that if you want to。 But that's this is how Google coab manages secrets。

 So when you run this section of it。 It should。

![](img/2c6443cb0cc17de9e47e3d2e85086a2e_3.png)

![](img/2c6443cb0cc17de9e47e3d2e85086a2e_4.png)

![](img/2c6443cb0cc17de9e47e3d2e85086a2e_5.png)

![](img/2c6443cb0cc17de9e47e3d2e85086a2e_6.png)

Access the Open AI key， it prompted me there and it already has access to it if it doesn't。

 it'll ask you for access。This is installing also Lcha and L chain open AI， which we both need to。

Make use of the open AI API in in lyning。 So it's important to understand the conversation format that is。



![](img/2c6443cb0cc17de9e47e3d2e85086a2e_8.png)

Defined really in a lot of these large language model。 We'll see that we have human messages。

 system messages， and then AI message。 The system message the system prompt。

 That is the prompt that defines。Kind of the theme of the entire conversation。

 it establishes the ground rules， that's where you'll say you are a helpful assistant sort of sort of thing and tell it really what it's supposed to be doing。



![](img/2c6443cb0cc17de9e47e3d2e85086a2e_10.png)

![](img/2c6443cb0cc17de9e47e3d2e85086a2e_11.png)

And I give you the definitions of all three of these here。



![](img/2c6443cb0cc17de9e47e3d2e85086a2e_13.png)

And this is really what a conversation flow actually looks like you'll have the system message。

 you are a helpful assistant that concisely and accurately does something， okay。

 I gave it bad instructions there， but it probably knows what I mean and then I ask it what is the capital of France and it will answer if I had said you are a helpful assistant that all these answers in French it would then answer this in French it would still understand it because it was English。

If I told it that it only that it only understands French， it would understand that that was English。

 but then it would it would complain Notice here I am defining the model that we're going to use We'll look more atmp models when we get to module3。



![](img/2c6443cb0cc17de9e47e3d2e85086a2e_15.png)

But there's really only two that we're going to deal with in this class， really only one。

 you're going to use GP for0 many most of the time。

 it's extremely cost effective compared to just GP for0。 so if you remove that hyphen mini on there。

 it's going to start charging you a lot more money， not a whole lot more， but。Youll。

You'll get through the class just fine on G 40 many There's a few cases where we will use GP 40 and don't use GP4。

 That's just an old comment from before when I when I edited the class and it'll show you the model response and it'll tell you how many how many tokens that it made use of。

 so this becomes quite important， I needed to run a few of these first。



![](img/2c6443cb0cc17de9e47e3d2e85086a2e_17.png)

![](img/2c6443cb0cc17de9e47e3d2e85086a2e_18.png)

![](img/2c6443cb0cc17de9e47e3d2e85086a2e_19.png)

Run this。And then run this。

![](img/2c6443cb0cc17de9e47e3d2e85086a2e_21.png)

Capital of France is Paris。You can see that we used。Total of 37 tokens， which is， which is not many。

 We'll see how those are billed for soon。 And then I'm going to go ahead and and add some more。

 So I am going to do messages append output。 So the output that chat。



![](img/2c6443cb0cc17de9e47e3d2e85086a2e_23.png)

![](img/2c6443cb0cc17de9e47e3d2e85086a2e_24.png)

![](img/2c6443cb0cc17de9e47e3d2e85086a2e_25.png)

![](img/2c6443cb0cc17de9e47e3d2e85086a2e_26.png)

GP T for0， gave me。 I'm going to go ahead and append that。 And then I'm going toend another message。

 So this is how you get those flow of conversations going that you see where you。

 you talk back and forth with it。 There's many， many other ways to do this。 This is the most simple。

 But here we're just building a list of all of the。😊。



![](img/2c6443cb0cc17de9e47e3d2e85086a2e_28.png)

![](img/2c6443cb0cc17de9e47e3d2e85086a2e_29.png)

![](img/2c6443cb0cc17de9e47e3d2e85086a2e_30.png)

![](img/2c6443cb0cc17de9e47e3d2e85086a2e_31.png)

The messages。So here I'm going to say， are you sure I think it was renamed for some reason？

What do they do with cities， I mean， Istanbul， Constantinople， there's even a song about that。

So I run this and。

![](img/2c6443cb0cc17de9e47e3d2e85086a2e_33.png)

You can see now the whole flow conversation， there's the system prompt， I said this， it said this。



![](img/2c6443cb0cc17de9e47e3d2e85086a2e_35.png)

![](img/2c6443cb0cc17de9e47e3d2e85086a2e_36.png)

And then I ask at this。 And， and it says no， Paris has not been renamed。 It's， it's capital。

 It is the capital of France。 There are any specific things。

 So you can't completely gaslight these things all the time。 you can and often in some ways。

 And that's some of the security as you。

![](img/2c6443cb0cc17de9e47e3d2e85086a2e_38.png)

![](img/2c6443cb0cc17de9e47e3d2e85086a2e_39.png)

You talk to it and you try to convince it of something else so here we'll see if we just want to ask a single question we don't want this whole flow of conversation going if we want to do that。

 then we can simply pass in one are the five largest cities in the US by population and it gets them all to me it's not formatted nicely but there you go。



![](img/2c6443cb0cc17de9e47e3d2e85086a2e_41.png)

![](img/2c6443cb0cc17de9e47e3d2e85086a2e_42.png)

![](img/2c6443cb0cc17de9e47e3d2e85086a2e_43.png)

You can fix formatting more with prompt engineering。



![](img/2c6443cb0cc17de9e47e3d2e85086a2e_45.png)

Prompt templates。So here we can use a template， so the template lets you basically fill in。

 so return only the title of a blog post article for a topic of topic in language。

 so I am basically setting up this prompt template that we're going to pass in two things topic in language。

And。Basically， we can then run it with that topic and language filled in。



![](img/2c6443cb0cc17de9e47e3d2e85086a2e_47.png)

So if we， if we run it and then we I also I ask for for both。

 so it gives me a lot of information there。

![](img/2c6443cb0cc17de9e47e3d2e85086a2e_49.png)

![](img/2c6443cb0cc17de9e47e3d2e85086a2e_50.png)

So I am basically asking for a topic of pets for data scientists in English。



![](img/2c6443cb0cc17de9e47e3d2e85086a2e_52.png)

And it suggests a title for that， pause and Data， How Pets can In data science， innovators。



![](img/2c6443cb0cc17de9e47e3d2e85086a2e_54.png)

![](img/2c6443cb0cc17de9e47e3d2e85086a2e_55.png)

So that's something I came up with。And now we can create a chain。

 so I'm going to take this and make a chain out of it so I can basically use the prompt template。

With a topic。Give me a give me the title。 That's what we had before。

 We're also creating another prompt template right now you gave me the title。

 Now write the actual v post and we use 40 many。 and we basically create the chain。

 So the chain is gonna have that large language model and the title prompt and we can run it that just creates the chain that doesn't actually do anything。

 I didn't run that。 So all you to run all yourselves。 We run that。 Now we've got the chain created。😊。



![](img/2c6443cb0cc17de9e47e3d2e85086a2e_57.png)

![](img/2c6443cb0cc17de9e47e3d2e85086a2e_58.png)

![](img/2c6443cb0cc17de9e47e3d2e85086a2e_59.png)

![](img/2c6443cb0cc17de9e47e3d2e85086a2e_60.png)

![](img/2c6443cb0cc17de9e47e3d2e85086a2e_61.png)

Alright， I forgot to run a cell again， so I got that working and now it is running。

 I am telling it basically to now create create a whole I'm running the whole chain where I'm asking now for a blog post where it'll create the title and then the actual blog post on photography and you can see it gives you the title capturing the moments the art and science of photography and it basically goes on to write an entire blog post about that。

😊。

![](img/2c6443cb0cc17de9e47e3d2e85086a2e_63.png)

![](img/2c6443cb0cc17de9e47e3d2e85086a2e_64.png)

![](img/2c6443cb0cc17de9e47e3d2e85086a2e_65.png)

![](img/2c6443cb0cc17de9e47e3d2e85086a2e_66.png)

![](img/2c6443cb0cc17de9e47e3d2e85086a2e_67.png)

![](img/2c6443cb0cc17de9e47e3d2e85086a2e_68.png)

And if we want to see it actually properly formatted here here it is。

 Now this is not a great blog post。 I would need to give it better details。 I mean。

 most of these are pretty short。😊。

![](img/2c6443cb0cc17de9e47e3d2e85086a2e_70.png)

![](img/2c6443cb0cc17de9e47e3d2e85086a2e_71.png)

But we'll see that we can actually have it write an entire book and we use better props to do that so that's a quick introduction into Lang you can see that it forms chains of these things where you'll have basically the first thing we did was generate a random title。

 then generate the rest of the post， then actually invoke the large language models at each of those steps and then generate the entire blog post。



![](img/2c6443cb0cc17de9e47e3d2e85086a2e_73.png)

Thank you for watching this video and please subscribe to the channel so that you stay up to date on the other things that I do in the area of artificial intelligence。

