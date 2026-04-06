# 【全集】华盛顿大学-生成式AI的应用-中英字幕-1080P-p37-Lecture-37---多模态与文生图入门--BV1iyPDzFENA_p37-

So far we've looked primarily at text to text models。

 and that is probably the part of generative AI that gets the most attention。However。

 text to image is what we're going to look at now， not just text to image。

 but something somewhat related， which is multimodal。 So text to image。

 it's not necessarily an LLM that you're dealing with at that point。

 it could be stable diffusion or something else like Dolly， you are giving it a text prompt， though。

 to describe an image， and then it gives you something back。 So for example。

 you could give chatt Ept。Wide image usually want to say wider square of a cute bulldog。 Now。

 it will generate this for you。 This is really actually working more in multimodal sort of mode because I could even give it a picture of myself and say。

 render as a cartoon。 But here we we're using Dolly。

 And it tells you that it created an image of of a bulldog。



![](img/495d8119c4396a0ee45b5365d76a02a9_1.png)

And if we look at this， we'll see that theres， there's the bulldog。

 and then it does massage my prompt a little bit to make it， to make it better。 So I gave it a very。

 very nondescript prompt， and it attempts to make it better。 That's something that Dolly does。

 This also help you to stay within its acceptable guideline so that you're not generating obscene images。

If you want to generate obscene images， you need to use a uncensored model。

 and there are certainly ones of those available。So let's look first at the text to image models。

 Now there I just used it in chatt EptT， but we're going to see how we can do this through the API of Open AI。

So there's a variety of ways that you can go about this。 stable diffusion。

 If you want to generate images right on your own computer， stable diffusion can be a way on Mac。

 there's something called diffusion B。And on both platforms， there is something called Dreambooth。

 and you can download custom models。 and by the way。

 you can go completely uncensored there and generate whatever you can think of。

So here I use stable diffusion， diffusion B actually on the Mac。

 and I said generate a cat in a windowill。Stable diffusion does exactly what you ask it to do and nothing more really。

 So it's generated the cat and that that is the cat。 If you want to use dolly。Dolly does a bit more。

 So Dolly will take that prompt， and it will。Enhance it for you。

 So a cozy scene of a cat sitting on a window sill with soft。

 natural light streaming in from the outside。 The cat is sitting gracefully。

 looking outside with its tail curled around its paws。

 The window sills decorated with a few potted plants。

 and the outside view shows a peaceful garden with green foliage。

 The room inside is warm and inviting with subtle shadows。

 but I light the cat is sleek fur and a relaxed posture。

 So it took it took my simple prompt cat on a windowill， and it absolutely ran with it。

 So here is what it comes up with。 And you can see that is。😊，Essentially what was described。

 so you can take that and then feed that back into Dolly and modify it so that you can say things like maybe you don't want a warm。

 peaceful room。 Maybe you want a sleek， modern looking room。 I don't know。But there， there's the cat。

Multtimodal models are quite important as well， and this is really taking the world based arms。

For example， you might have a medical record in the United States， we use something called E。

And it has a program called My chart。 So I had my mother who was asking， she sent me a screenshot of。

Her iPhone app epic my chart， and she just sent it to me。

 and I just pasted the screenshot right into。Right into GP 40。

 which is a multimodal model and I asked it okay' what's going on with this and I gave it the questions that my mother had of me and it answered them really quite well so it's able to look at just screenshots of things and answer that。

I'll give you an example here that I did in a multimodal is I created this image here。

 this is my own image， I hand drew it， which you can certainly tell by the sloppiness of the lines。

And basically play tic ta toe against myself。 So the thing that's cool about playing tic ta toe against yourself is you won't always win。

 Sometimes you'll you'll draw yourself， I guess。 But this was a win，0，1。

But I was able to ask at who won this game of T Tk toe。

And it basically comes back and it tells you that01。So that is an example of multimodal。

You can also give it an image of， say， just a normal person。 And it will come back with a cartoon。

 if you tell it to make that person a cartoon。 So this is the beginnings of what we're going to look at with。

Image based neural network， so text to image。And also multimodal。

 We're going to look at a number of interesting things We will look at first。

 just using Dolly on generating brand new images， generating changes to existing images。

 Then we're going to look at multimodal， where we can do。

Things where we send an image into it and it processes it and tells you something about the image。

Then we're going to look at the previous example that I gave you where I use LLMs to create a full length book。

 but we're going to let it add illustrations as well。

 so thank you for watching this video and if it's just useful please subscribe to my channel so that you don't miss anything else on this class。



![](img/495d8119c4396a0ee45b5365d76a02a9_3.png)

And thank you for watching。