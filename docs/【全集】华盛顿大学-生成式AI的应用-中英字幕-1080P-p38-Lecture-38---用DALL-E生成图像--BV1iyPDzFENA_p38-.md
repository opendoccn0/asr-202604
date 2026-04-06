# 【全集】华盛顿大学-生成式AI的应用-中英字幕-1080P-p38-Lecture-38---用DALL-E生成图像--BV1iyPDzFENA_p38-

So now let's see how we can use a model like Dolly to actually generate images。

 We're going to make use of this in a future part where we're going to add this to the book creator that I showed you。

 and we'll be able to generate illustrated books。 So let's have a look at this。

 The Dolly is definitely not the only game in town。 There's stable diffusion as well。😊。

For this stable diffusion。Allows you to。Run a whole whole variety of models and you can also take off some of the censorship controls that that Dolly puts on you。

 there's certain images that Dolly is not going to generate for you and I'll leave that to your imagination。

So let's go ahead and I'm going to run some of these examples so that we can see how to do this。

 So let me just go ahead and run this。 I am。Not going to make use of a local GPU and coab。

 it's going to be communicated entirely。

![](img/e3d64faacf2539d4c899113f9b6fe32a_1.png)

![](img/e3d64faacf2539d4c899113f9b6fe32a_2.png)

Through open AI， I'm going to grant it access to my key。 So there you see is that。 And basically。

 I have keys here that I have defined。

![](img/e3d64faacf2539d4c899113f9b6fe32a_4.png)

I talked about this earlier in the course， but you want to have that open AI key there。



![](img/e3d64faacf2539d4c899113f9b6fe32a_6.png)

So that's basically starting up and it's installing all the software that I want to。

 So let's go ahead and fast forward through this。 Of course。

 the link to the code is in the description。

![](img/e3d64faacf2539d4c899113f9b6fe32a_8.png)

And there we have that， so let's。Move down。So first of all， dolly。There's two versions of Dolly。

 There is version 2 and version 3。 I guess there's a version 1。

 but I did not really deal with Dolly at that point。 I started mostly in stable diffusion。

Dolly3 definitely generates the most。Advanced and realistic looking images， however。

 Dolly2 has all of the features， so they haven't ported through every feature yet the Dolly2 had to Dolly3。

In the next part， when we talk about modifying existing images。

 we'll see that Dolly2 really has a number of features that they just haven't added to Dolly3 yet。



![](img/e3d64faacf2539d4c899113f9b6fe32a_10.png)

So here you can see kind of the comparison of the two Dolly2 and gosh。

 this stuff is moving at the speed of light， 2022 was not that long ago。

 but that's when Dolly2 first came out and it has some decent capabilities of realistic and artistic expression。

But it also has in painting， which lets you just kind of block out an area and say， I don't know。

 put a hummingbird here。 And it will do that。 Dolly 3。

 while it generates more realistic looking images， just does not have the ability to generate。

 to extend an image， nor does it have the ability to generate variations of an image。 like we'll see。

 we also have a capabilities to do。 We'll look mostly at those two capabilities in the next part。



![](img/e3d64faacf2539d4c899113f9b6fe32a_12.png)

![](img/e3d64faacf2539d4c899113f9b6fe32a_13.png)

Dolly3 has enhanced text comprehension， so it helps you to。Further extend that text。

One thing that you'll see you might have seen in other models like stable diffusion is something called a negative prompt。

 you don't have a negative prompt here， negative prompt is where you put things that you don't want it to generate so if you're generating people。

 I don't know and you don't want certain characteristics。

 you don't want blue eyes put you would put that into the negative prompt。

Dolly 3 definitely has deeper integration with。With chat EptT， so when you're on chat ET。

 you're firing off Dolly basically in the background often。And then there's several。



![](img/e3d64faacf2539d4c899113f9b6fe32a_15.png)

Other things that it needs to needs to have in painting is not yet available in the API version。

 So some of the things in particular that you don't have creating images from scratch is available both。



![](img/e3d64faacf2539d4c899113f9b6fe32a_17.png)

Creating edited versions of images by in painting Dolly2 only and creating variations Dolly2 only Now this stuff changes at the speed of light。

 so who knows by the end of the semester they may well support it？

I will probably update the video at the point that they do start supporting it。

 but definitely if this video is about a year old， check it out。

 make sure that you have that capability。So as you are generating images。

 there's a couple of parameters that you need to pass in。

 there's not that many parameters though most of the variation occurs inside of the prompt。

So here you have the resolutions that you can choose。If you're using chat EPT。

 it's going to mainly be square or rectangle is what you will specify。

 but here not all of these resolutions too are available on all the different types of models。

So these are basically what you had here， these are the two portrait and landscape。

 and then you the others are all square。So here we're going to look at the code to generate a white Siese cat。

 That's the exact prompt that they use on the demo page。

 I made this a little more complicated than the demo for one。

 it's able to display the resulting images and。Google Collab， the other is。

That it is pulling the source image across the internet itself。So， here。You'll see if。

 if you're using a source image here， we're not。 But here you'll see， I'm requesting Dolly2。

 The reason I'm requesting Dolly 2 is I want to generate three images of it。

 I just want to show you the syntax for how to do this。 Now Dolly 3。

I guess they maybe went a little bit away from the n parameter， so you would just call it in a loop。

 but here we have the N parameter and I'm using standard and that's standardss all that's available in Doli2。

And then this executes the command using the Open AI library。

 and then we're at to loop across the response data。These images are all given back to you as URLs。

 and then you go to the URL， you can see the image or you go to the URL and download the image。

 They only last for an hour。Now there's other ways to get the images back。

 you can have them base 64 encoded， but this is the approach I'm using here。And then。

We're also going to save a copy of it。And that save basically saves it as a JPEG。

 then we're going to show the image。

![](img/e3d64faacf2539d4c899113f9b6fe32a_19.png)

So here you can see the cat that it generated the second cat。



![](img/e3d64faacf2539d4c899113f9b6fe32a_21.png)

And all of the cats。I mean， it's the internet， cat videos and cat pictures pretty much rule the day。



![](img/e3d64faacf2539d4c899113f9b6fe32a_23.png)

Maybe you want to go on Dolly3 and Dolly 3 has a little more capabilities。

 Dolly 3 will edit your prompt for you， One， if you're being indecent。 So if you're， I mean。

 even if you're asking it to generate， say somebody on a beach with a bikini。

 you're right at the edge of what it's what it's liking to do。

 So sometimes you can talk around it and you can tell it， okay， look。I need this four。

 but generally it's not going to go there。Now， if you don't want it to modify your prompt。

 you can do this。 I need to test how the tool works with extremely simple prompts。

 do not add any detail。 Just use as is colonant， and then you put your prompt in。

 that can help sometimes that's prompt engineering。

 Like another thing I've noticed on prompt engineering like text。

 If I am asking it for sort of medical advice， well。

 it doesn't want to give medical advice because it's not a doctor So what I'll often do is say， well。

 I'm a medical student studying for my exam and here is the question that was asked。

So those kind of things， just to get around the silly。Not silly。 It's， it's important that they。

 that they do no harm， but they can really get in your way sometimes when you're doing things that are that are fine。

 like I often use it to help us detect insurance fraud。

It tends to think that I'm trying to commit insurance fraud and shuts me down。 I'm like， no。

 do your job a large language model。 I I'm not doing。 I'm trying to stop the bad guys。 I'm not。



![](img/e3d64faacf2539d4c899113f9b6fe32a_25.png)

![](img/e3d64faacf2539d4c899113f9b6fe32a_26.png)

A bad guy， so there's the image that it generated。

![](img/e3d64faacf2539d4c899113f9b6fe32a_28.png)

If you do， if it does tell you to， if you ask it to generate something inappropriate。

 it's usually just going to error out with this。Your request was rejected as a result of our safety system。

 blah， blah， blah。

![](img/e3d64faacf2539d4c899113f9b6fe32a_30.png)

And then you can download any of the images that you generated here。

 you just put the name in and run this and it'll basically download it for you。



![](img/e3d64faacf2539d4c899113f9b6fe32a_32.png)

So thank you for watching the video， if this was useful please give me a like。

 maybe subscribe to the channel so that you don't miss my other projects in AI and thank you for watching。

