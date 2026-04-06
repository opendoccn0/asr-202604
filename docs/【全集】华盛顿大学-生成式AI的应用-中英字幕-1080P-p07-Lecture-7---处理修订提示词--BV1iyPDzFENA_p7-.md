# 【全集】华盛顿大学-生成式AI的应用-中英字幕-1080P-p07-Lecture-7---处理修订提示词--BV1iyPDzFENA_p7-

Now we're going to look at how you can use multiple prompts to fine tune the ideas and code that you're getting from an LLM。

 such as Chat EBT or Copit or really any of them。Often when you're doing this kind of thing。

 you will give it a prompt and it will generate code for you。

 and then you can give it subsequent prompts to refine what is giving you。

There's a couple of different approaches here really first of all you sometimes want you might want to refine your original prompt and rerun it because you may want sort of one prompt to rule them all so that you can put that prompt with your code as a comment and not have this flow of conversation that ultimately resulted you can sometimes even ask the LLM to summarize that flow of conversation and basically ask it what would have been one prompt that I could have given you that would have gotten me to where we are here without having to make all these these changes I haven't found them always that effective at being able to roll that all back up but it's certainly something that you can try。

I'mGo going to go ahead and run this。This is a notebook that allows you to send these prompts and have a generate code for you。

You may very well want to just go to the playground at platformopenaiI。com。

 where you can just put in your prompt， you can put in kind of your coding requirements here in the system prompt。

 but if you want to do it directly through the notebook。



![](img/5406ac754b546999c0da5033771e77d5_1.png)

![](img/5406ac754b546999c0da5033771e77d5_2.png)

Certain works as well。 you start by defining this， so I give it a template which is effectively my system prompt。

The following is a friendly conversation between a human and an AI to generaterate Python code。

If you have notes about the code， place them before the code。

 any notes about the execution should follow the code。

 this prevents it from intermixing sometimes its notes about it in the middle。

 which will cause a noncompatible code。Do not mix any notes with the code。

 add proper comments to the code， sort imports， and follow PEP8 formatting。And there you， you can。

 you can see it。 And we're going to use G 40 many。 So let's go ahead and run this part。

There you have that。And I am going to have it create an XOR appximator for me。

 You don't see this as an example of neural networks as much anymore。

 but this used to always be a example you would teach the neural network to from data and there's only four pieces of data for this。

 it's the different the truth table essentially for the XOR。And that will。

That will train it to approximate that。 So we're going to say write Python code to learn the X O R function with pytorrch。

 So we're going to use a neural network to learn the X O R function。

 How granted this is massive overkill， but it it is often。Used as a hello world， sort of a。

Example for generating。Are for neural networks， So here we can see basically the Python code snippet import necessary libraries。

And pieytorrch， all of this， it creates the class。Forward and and all this kind of stuff。

 So sometimes I like to use a sequence rather than a class。

 because this is a very simple neural network。 We can basically have it and it defines it there。

 but we're gonna to say， could you make this a sequence rather than an N module class。 Now。

 if you want one prompt to rule them all， that's probably an important detail that I should have I should have told it。

 Sometimes it will pick a module class。 Sometimes it will pick a sequence for simple straightforward neural networks like this one。

 I really do prefer the sequence。This also illustrates another point that you'll see when you're using large language models to generate code for you。

 they will sometimes vary style， so've I've noticed that I will be doing some computer vision sort of stuff and it will be using pill for a bit to do the images then all of a sudden。

For no apparent reason， new modules it'll start doing openC and I really like open CV so that's the one that I would typically have it you so you need to really specify the primary libraries that it should be using otherwise you're going to end up potentially with every library under the sun to do something。

For data processing， it will tend to use pandas for most things， but I could certainly see it。

As it becomes more aware of other things like polars， possibly switching off to them。

The computer vision libraries， it does tend to switch quite a bit。

So here I requested this change and you can see now it's a sequence and there is no class。

 which is good， which is what I was asking it to do。We can test the generated code。

 so basically I just took that code there， pasted it into a new cell， and I can run it。

 and you will see this this is a typical problem with exclusive or aromators。 You can see that。It。

It basically gave me these predicted values， but they are。They're not right。

This is because it's such a small neural network， you're extremely sensitive to the initial random weights。

And。Basically， what I can then do is and this gets into what we talk a little bit more and the next one is debugging。

You can tell it， hm， I don't think your output was correct。Because if we look at this。

You can see that I basically tell it， are you sure this is correct？

And then it says something that it appears that the model has not learned it effectively。

 and it suggests some things to go about remedying that。

And usually it is kind enough to actually take its own advice and it makes some changes。

We can then test this improved， so it has more epochs what does it all do。

 it increases the number of epochs， just learning rate adds more neurons in the hidden layer。

A different optimizer， usually what you need to do with XOR is just realize， okay。

 if I've done 100 epochs and it's still not converging， I need to just reinitialize the weights。

 but it sort of gets that effect by just adding more weights。So here's the improved version。

And we can see， yeah， the loss quickly， quickly hits。Scientific notation and。

We can see that the results are good。You can see really， though， that the scientific notation here。

Is much smaller for this one and this one， which are the zeros。

 and these are much closer to the ones。The scientific notation， if you're not used to looking at it。

 might make it look like this didn't work as well， but these two are very close to one。

 these the top and bottom are very close to zero， which matches what we would want。

And then I do what I said before， I say， okay， okay， this is great。

Can you suggest a single prompt that would have resulted in the last code output。

 It basically gives you this。Which would probably get you closer。

 usually what I try to do is craft that props somewhat on my own。

 I've not found that this always works necessarily。The best。And then gives you the code again。

 and then we test that final prompt that it gave us that was supposed to result。

And you can see if you notice this， this can be annoying when you're dealing with large language models to generate your code。

 see how the epo， see how the output changed， look at the output is there。

 and then the output up here。Is different， going to a totally different format。So that is again。

 why you have to really， you'd probably even one shot it。

 provided an example so to speak and give it some example of what you want the output to look like。

 So you've got to tell this thing really everything or it is going to vary。

I notice this a lot with image generation， like if I have it generate something and I don't know generates a nice house on the hills and trees and I tell it。

 oh that is great。 Just put a little brook in front of it a little river and the whole image will shift'll be there'll be a river。

 but it's now it's now with a completely different different house and there's the final output。

From the prompt that it gave us so the prompt did accomplish really what I said。

 but it it is changing the output and just like if you hire a human contractor。

 if you don't necessarily specify what the output is it they're gonna pick their own but you would hope that they would at least stay consistent so this is one of the things that you certainly have to manage when you're using large language models like this。

 thank you for watching the video and please subscribe to the channel if so that you can watch all my AI projects and keep up with this class Thank you for watching。



![](img/5406ac754b546999c0da5033771e77d5_4.png)