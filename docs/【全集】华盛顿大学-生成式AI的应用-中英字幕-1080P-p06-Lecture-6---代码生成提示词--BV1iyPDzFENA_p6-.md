# 【全集】华盛顿大学-生成式AI的应用-中英字幕-1080P-p06-Lecture-6---代码生成提示词--BV1iyPDzFENA_p6-

So one thing that we've got to get out of the way right away with this class is what is my policy on chat GT。

 can you use it with this class， is that cheating？Absolutely not。

 you are learning about how to program LLMs， if the LLMs can help you to solve your problems。

 then certainly go for it。When you work in the professional world。

 you'll certainly not be told not to use LLMs， at least not at first as the companies are getting。

At first they may have policies against it just as they come to understand it。

 but this is going to become an integral part of how you work as either a software engineered data scientist or really just about anyone now coding is in your native language and it can then take that and generate code for it Now that being said there's a lot of limitations to it。

 it has trouble bringing large programs sort of together。

 so it's really good at writing small pieces， but if you follow testtra driven development modern software developed methodology。

This is an amazing tool to me， this is one of the greatest promises of large language model。

 So we'll go through these parts for module 2 and we'll talk about some of the limits in 2。5。

 So for this， I have this notebook here and I show you how you can use a notebook for code generation。

😊，Probably you are going to want more so to use。An outside tool。

But certainly I just want to show you how you can access it all here。

So if you want to stay completely within Open AI。

![](img/ebbec26512ef590f9b1c0ea299d884a9_1.png)

And this is fundamentally the same as going to chat Ept。 So if I go to chat EptT and I say。

Please write a program that。Pulls a or that finds the eyes of a person in an image and then crops that image to 1024 by 1024 so that the so that any person is a consistent。

Crop。Okay， I spelled that wrong， but that's cool， it doesn't care。Of that person。

 this is similar to one of the assignments that I'm going to have you。Have it prompt。

 And if you press enter， chat EptT basically then gives you the Python code。 And it's interesting。

 I didn't even tell it what language to write it in。 And it pretty much just assumes Python。

 That is an example of a bias， certainly not necessarily a bad bias。

 but say I was an R programmer maybe that would annoy me。 so。You can take this prompt。

 you can do that in chat EptT if you want more control and if you do it this way。

 it's going to count towards your credit balance。But you can take it right here and put it into the。

Into the platform， openaiI dot com that you have access to when you signed up to open AI。

 and then you can。You you can run it here。 You can also put in a system prompt that gives it。

 say certain coding styles that you might be。Interested in doing。 So if you run it here。

 it's going to do largely the same thing。Except the markdown is not going to be formatted like it is nice in checked Chey Bt。

 Now， the notebooks， I do have at format the output。 So let's go ahead and run this。

 It is going to obtain。

![](img/ebbec26512ef590f9b1c0ea299d884a9_3.png)

Your。Open AI API key， which you should have stored in your secrets here。

 we talked about that earlier。And this takes a moment to start up it's installing all the necessary packages that I also want for this class session。

 all right， everything is all nice and installed， so like I was sort of saying there's multiple platforms that you can use for this。

If you want to do hardcore codegen and that's the main thing you're dealing with。

 you may want to buy a specialized product for it GiHub Copit really seems to be sort of the leader there ChatCBT is also an option and I have used it extensively for codegen it works quite well you'll be using GPT40 or 40 many。

And then there's also Amazon codeWhiser currently renamed to Amazon Q。

 so I'll have to update that in there， this stuff changes so fast。

And now we're going to go ahead and we're going to try some code generation。

I am creating all of this using L chain， we're going to use GPT 40 many just to keep costs down。

And I give it a system message， you are a helpful assistant that writes reliable computer code。

You could put some more of your coding standard sort of things in there。

 I'm doing a temperature of0 because I don't want to encourage any creativity much。

 You can experiment with that， but the higher the temperature， the more， I don't know。

 creative and whimsical。 Its it's going to be。 and then we'll print out the model response。

 and notice I do process markdown。 So I'm going to run this。 This just defines the function。

 It's not going to actually do any code generation just yet。

 Now I'm going to say rip Python code to return a Fiberacci sequence specified by the parameter。 So。

😊，We're going to run this and see it actually generate this code。And again。

 this is using GPT for mini。You would probably get better code if you took the mini off。

 but it costs more。 So it's it's a bit of a balance。

 And here it writes the Fibonaci sequence and it even gives you some description at the end。

 if you're running this kind of thing in an automated process。

The the stuff at the bottom there might be might be a problem and it's chirpy little certainly below as a Python function blah。

 blah， blah， this has already caused some embarrassment in the academic community where people had chat GT right parts of their。

Research paper and they did a bad copy and paste and they had things like。

 certainly here is an abstract for your paper。I don't know what's more embarrassing that they forgot to take that out or the fact that the peer reviewers in a few cases actually let the paper fly Now if you want to get very。

 you'll probably want to get a lot more precise because say you're generating just a method function that's going to fit into something much bigger。

 you need the large language model to be consistent on the name。On what the parameters are called。

 all this kind of stuff and not just consistent， you would like to really be the one saying what what all those names are。

 because that way， it's going to fit together with all the other methods that you're having the LLM generate for you。

 So here I show you a better form for a for codegen write a Python function named lom and amortization。

 So I'm telling it what to actually call it so that it doesn't just randomly pick some some name to call it。

And then I tell it all of。All of the parameters and everything。

 And I give it as clear of information as I can to stamp out any ambiguity。

 And this works somewhat better。 You might even want to tell it。

 don't put any preamble or other text only code， but for this one I' I don't care if I was doing it more in an automated sort of fashion。

 then I might tell it to not give me any explanation。 and here you can see the result。

 it creates the method just like I asked for。 I could have asked also for Python。

 you know the parameter sort of comments that it's capable of doing。

 but this is the lone amortization function。 I believe this is correct。

You would want to do a solid unit test with this as well so that you have。

A unitit test that checks it against some known mortgage amortization that you know is correct。

 And if we want to test this that it' generated， I'm not going to copy and paste the new code。

 but this is from the last time that I ran it and now it will actually test the loan amortization and you can see that's your typical loan amortization table。

At least the way mortgages are very common in the United States。

 there's a fixed 30 year or a fixed 15 and you have a you have a。Amount that you're paying。

 your loan payment amount that stays the same， that always stays the same。

 but the amount of that that's going to interest is initially very small or very large and very little is going to actually pay your house off and then it slowly flips where the older the loan gets。

 the less interest you're paying and the more of your principal that you're actually paying off。

And it's actually fair。 I mean， its it's when you're early in the loan。

 you're paying a lot of you're paying a lot of interest。

 The idea there is so that your monthly payment stays fixed， which is appreciated by many。

 So now if you try to generate something that's way too big for it just to show you create a Python GPU enabled neural network for now if you want to generate something bigger。

And you'll probably want to do this with your kle competition that we're going to have later I'm telling it that it's for kgel so that it'll do the right format I give it。

The location of where the images are for this this challenge that i'm giving it and where the data is so that way it's not going to go out and look at that I don't think it's I mean I know running it in here it's not that smart yet。

 but as we get more and more with multimodal and tools and agents。

It would it'll probably in the future actually go out there and look at those files and see what that looks like just just to help it be able to to do that bigger programs like this often you will need to tune it a bit Here we're doing just one one prompt straight through we're not conversing with it We'll see how to converse with it for code generation。

In a moment。And there is all of that。 All right， Thank you for watching the video。

 Def make sure that you use the LLMs to help you generate the assignment。

 You'll learn a lot about their strengths and their weaknesses。 I really did design the assignments。

 assuming that you would probably do that。 So that's really honestly part of the learning as well。

 You're learning to prompt and have it create those。😊。



![](img/ebbec26512ef590f9b1c0ea299d884a9_5.png)

So thank you for watching this video and please subscribe to the channel so that you see all my other projects related to AI and generative AI。

 particularly lately， thanks for watching。