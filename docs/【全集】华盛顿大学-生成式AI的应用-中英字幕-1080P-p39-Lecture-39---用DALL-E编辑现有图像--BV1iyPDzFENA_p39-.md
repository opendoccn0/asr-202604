# 【全集】华盛顿大学-生成式AI的应用-中英字幕-1080P-p39-Lecture-39---用DALL-E编辑现有图像--BV1iyPDzFENA_p39-

Now， let's see how Dolly can modify existing images。 We looked at using Dolly to。

Generate images completely from scratch。 But now we're going to use it to make these modifications。

 Now， one thing that I'll point out is that。This is not a feature that is currently built into Dolly 3。

 so I am using Dolly 2。

![](img/68d7ef6b1daa30d369dd1e85b93232de_1.png)

You'll want to keep track。 And while I'm speaking， let's go ahead and run this。

 You'll want to keep track of。

![](img/68d7ef6b1daa30d369dd1e85b93232de_3.png)

Where Dolly3 is at and future version， certainly but。



![](img/68d7ef6b1daa30d369dd1e85b93232de_5.png)

Be aware that these features are not there。 now I'm granting access to it to it because I have my API key stored in Google Coab。



![](img/68d7ef6b1daa30d369dd1e85b93232de_7.png)

So there we get access to my Open AI API key because you do need open AI API to do this。

So we're going to see first how to extend an image。

 and then secondarily we're going to see how to generate variations on an image。So first。

 we need an image。And I am going to use this image。 This is on my deck。

I really need to get the power washer out there， but anyway， that's my deck， that's my dog， Hickory。

 he shows up in some of these videos。And we're going to do some extensions to this image。

Now what you need to do is， first of all， store these as PNGs because P and G images do have。

A concept of transparency。 So I need to make part of this image transparent。

 because that's going to be what you call the mask。

 That is the part of the image that your prompt is going to tell it to modify。

 So it's only going to modify the area inside of there。

 But it is aware of the rest of the image and what's going on。So here is the mask。

 So we're going to put something on the。Chair that is next to the dog。 And by the way。

 that is the dog's chair。 He always sits there。 But this is， we're going to put something。

 something there。 And oftentimes when I'm putting together the。The material for these， these classes。

 often I'm sitting there right next to him them， yeah， we like to hang out on the deck。

So here is what we're going to do。 this is where these two images are stored。

 I have the original one stored Hickory De 1， and then Hickory deck 2 is the mask。

We are going to call this function here that uses the requests。

Library and Python to basically load both of those two images in。 so we need to load the original。

 and then we need to load。The second one， the mask。 And here we can see that we are。

That we have those。I'm showing you tier2 how you can just save a copy of it。

 You probably don't want to save copies of both of those。 you'll probably save the generated one。

 but nonetheless that was some debugging。 I'll probably remove that later。But here。

We're going to basically do the edit on it。 We're passing in the image as the the first one。

 and then the second one， the mask。 And I'm requesting to put a lion in there。 Poor Hckory。

 He's going to be so scared。😰，But it's just a cat so he's。Actually， he's not R fondnda cats。

Big or little。So anyway， image URL， we get this one。

 this is probably the one that you'll want to save using that save command that I put up there。

I was debugging it earlier， and then it basically shows you it here。 and here's the lion。

 you see the lion there it's。It's kind of kind of a sneaky lion' it's even behind there。

 but if you wanted to create a different lion， you could just run this and it's going to send both of those off。

To open AI， and it'll generate a different type of a lion。

 but that lion will still show up in that area that I created the mask for。

So we'll go ahead and fast forward through this。And there you see the lion back there。

 And notice this this is quite interesting。 See the railing， the it。It respected the railing。

 It didn't just put the lion right there in front of the railing。 so that that's pretty cool。

Hickory feels a little bit better about the lion being out there， but， I mean， that lion could jump。

 that lion could probably jump from at rest and ruin Hickory's day。So next let's create variations。

Willll use an image that I generated from。From Dolly 3， using Chet Ept。

 you can see I've got a consistent theme here going for this， this particular one。

 Although they've got a pool。 I don't， I don't have a pool。 So there is Hckory sitting， sitting out。

 sunbathing in a very human like pose。And what it's going to do is generate three variations on it。

 And you can see them here。 Now， this is Dolly 2。 So they're not as realistic looking as Dolly 3。

 but Dolly 3 doesn't have this yet。So what we're going to do there is do the create variations。

I create the function to display the image， another function to load it from the URL。And then。

We will use the。The Hickckory cartoon will load that and then we'll basically save it。

We're going to loop through then because we asked for three variations。

And we extract them from the response that came back。

 and then these are our three variations that we got。So this is how you can use。Open AI。



![](img/68d7ef6b1daa30d369dd1e85b93232de_9.png)

Dolly to extend images Thank you for watching the video and this was useful， please give me a like。

 subscribe to the channel so that you don't miss any of my future videos。

