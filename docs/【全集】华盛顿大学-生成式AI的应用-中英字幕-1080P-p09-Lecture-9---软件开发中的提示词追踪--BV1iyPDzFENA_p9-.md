# 【全集】华盛顿大学-生成式AI的应用-中英字幕-1080P-p09-Lecture-9---软件开发中的提示词追踪--BV1iyPDzFENA_p9-

Now let's look at generated code kind of from a software development prospect。

 you're a software engineer in a large company and you're now using this tool。

 LOM be it through coppit or whatever。 How do you integrate this into your normal just software development lifecycl。

 SD DLC， as it's often called。 So you're probably dealing with。Code management， SCM。

 such as Github repository， something like that。 You're going to have these prompts。

 How do you capture these prompts as。Something that further developers who come after you on this particular project can make sense of what you've done and possibly change the generated code。

I really do think that at some point the tools like GitHub repository， these kind of things。

 they will provide a way that you can provide the prompt that was used to actually generate the underlying code。

But for now， you typically will put this in in some way， either as as a file。

 a text file that goes along with your source code or maybe。As comments in the actual code itself。

 let me know in the comments， what do you do with your prompts that generate all this marvelous code that you're now somewhat somewhat dependent on。

 you just lose them， I have to admit I've done that in some cases。

 but I usually put them somewhere in the comments。So we're going to continue from before and use the code that I have here。

 This code is basically it makes use of open AI and you could easily adapt it to other things because it's all using Langcha and Lcha easily lets you switch that out。

 but the open AI API comes from here。 So it's basically in your keys if you happen to be using Google coab。

 So right now it's installing everything that I need and I will simply scroll down below this。😊。

And these are the kinds of。If you if you're using this for something more than just an example or something to hand into your professor like like me。

 these are the kind of things that you'll want to put in I set it up here basically you'll want to load the system prompt down with your coding standards。

Little things you may not even think about like for computer vision。

 do you want to use openC or do you want to use something else like pill or other things like that for HttP request。

 Do you want to be using。The the URL of or do you want to be using requests because if you don't tell it。

 it's just going to kind of flipflop between these and you'll end up with all kinds of different Python libraries on a large software project。

And then you'll want to also put in things like PEP8 and probably like import sorting。

 things like that， just things that are important to a coding standard。

 so let's go ahead and run that and then if you're going to write a prompt for something substantial other than having all that baked into the system prompt you also want to be very specific here I am creating a clipping function。

Write a Python function named Safe clip using the PEP8 style guide。

 now that's redundant because I do have that in the system prompt， but nonetheless。

 this functions should accept five parameters is CV2 image， X， Y， width and height and background。

You might also want to specify the types for each of these and specify in the system prompt。

 want if you want to use Python typing， you know how you can do variable name colon and then the type。

 some companies really like that as part of it， and then I describe what the function should do。

And it describes this basically what I'm doing is I say that I want to clip a smaller rectangle in a bigger rectangle。

 but what happens if that rectangle overlaps the edge of it somewhere in that case it should still be able to to function this is an actual function that I made use of in a program and if it is at the edge。

 that's why that background color is there that is that is needed so it creates it it gives me really some nice comments describing what it's created and basically that is it。

Now， how do you test it， This is certainly an open an open question is should you let。

The large language model create your unit tests for you or should you do that as part of your specification just so that you really are sure that it's doing what you actually intended the interesting thing is if you write well enough unit tests you can actually for the most part。

 typically have the large language model regenerate the code just from the unit test that means that your unit test is truly exercising it correctly and thoroughly so we can try out the generatedrated code here is the code that it generated and you can basically run that and then I created。

And then I created some testing for it， so like this code here basically tests it so we take the original image。

 I just create a grayscale and then I we're specifying red as the background。

 so if we clip it within bounds， obviously it's just going to all be a part of this。

 you can tell that this this is zoomed in just a little bit to here。



![](img/ffac4e915eef8334a4abcd6dfd2df8fc_1.png)

If I clip at the edge， then you're going to have some edge area where basically it。

It has to fill something in， so Ive I've clipped it probably right about here and it needs to fill in this Now if you clip it completely outside of bounds like we're trying to clip。

Like if I say， let's clip a rectangle whack completely across there。

 then it's going to have background that it needs to fill in across the entire thing。

 like a picture frame。So these four were the cases that I could think of where it you needed a unit test。

 you might also want to try this little L shaped thing at each side is there's four different sides that that could come in。

Imagine rotating that L completely around and there's four different configurations there you may want to test all of those no pun intended。

 but that's truly an edge case and then you provide the unit test。

 this is where I wrote these unit tests。

![](img/ffac4e915eef8334a4abcd6dfd2df8fc_3.png)

![](img/ffac4e915eef8334a4abcd6dfd2df8fc_4.png)

And this is standard pi unit that would test all of these situations。And that basically is。

Kind of start to finish how I would create this function and I did create this function for a program that I'm working on and by specifying the names of the parameters。

 the name of the function if I make a change to this later and need to regenerate it most likely the large language model is not going to introduce what you call a breaking change。

 which is where it changes in the name of the function， the name of the parameters。

 something like that the breaking change is really what you want to try to limit that any changes that the large language model。

 these large language models， you give it just the prompt it's going to potentially change variable names change everything。

 you've got to lock it down so that you don't have a breaking change All right。

 thank you for watching this video and definitely subscribe to the channel if you want to stay up to date with everything that I do with artificial intelligence thank you for watching。



![](img/ffac4e915eef8334a4abcd6dfd2df8fc_6.png)