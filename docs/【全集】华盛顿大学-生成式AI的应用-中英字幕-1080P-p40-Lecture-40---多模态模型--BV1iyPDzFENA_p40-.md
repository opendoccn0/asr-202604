# 【全集】华盛顿大学-生成式AI的应用-中英字幕-1080P-p40-Lecture-40---多模态模型--BV1iyPDzFENA_p40-

Let's have a look at multimodal models， so multimodal model it's a text to text model so you're sending text in。

 but you can send an image in along with the text and ask questions about that image。

 and we'll see that we can also send output then even to Dolly and get images out from the multimodal network。

So here we have the instructions for this one， I do assume that you're using open AI for this and you can see the keys here。

 you need to put your open AI key into this into this model。So。Or into your coab。

Once you have that there， you are able to。Run this part。



![](img/1a70f07201e3af83396c535060fa7349_1.png)

And it'll install everything that you need， and you're going to grant access to that secret。

 That's the key that I just showed you。

![](img/1a70f07201e3af83396c535060fa7349_3.png)

Okay， with everything installed。We can go ahead， and。Start to take a look at this。

 so we're going to use L chain just like before。We are going to use this particular image。

 you can put really any URL that you want to in there。

And that's the image that is my dog on the deck。So we're going to use GP 40 mini。

 which is a multimodal model。And we're going to take that image data。

 and we're going to base 64 encode it。 That's the format that it wants it to be in as you send it to the。

To the neural network。And we build up the usual sort of messages here。

 but you can see we're putting the text prompt in just like we would before。

 but we're putting the image in as well。 So now the text can actually deal with the image and the text is saying describe this image。

 so it's going to describe it for us。You can see the image shows a dog lounging comfortably on a pair of blue chase lounges on a deck。

 very， very descriptive。 And it goes further into there， describing describing my yard。

Let's look at something else that we can do with these。Multimodal models。

 so there's all sorts of applications that you can potentially do with this。

 you'll see one of one such application in the assignment for this this class。

 you need to look over a series of images and detect certain things in them。

 It's described in greater detail in the assignment 9。But。

I've even done things where I've taken like atict toe。

 just drew atict toe board and put the X's and O's on， and I ask it， okay。

 who won thetict toe game so that's？That is basically an approach that you can use with many of these。

Let's look at image to art。 What we're going to do here is provide it with a image。

And I'm creating this modify image function。 What the modify image function does is it's using GT 40 many。

It takes the image that you're passing in and encodes it just like before。

But the difference is the prompt。 Well， the prompt is specified。

 but the prompt will do something like。Convert it to a cartoon or create a prompt that would render it as a cartoon。

We invoke the。Command the messages that we created up， and we get the cartoon prompt。

 So we're basically it makes more sense when you look down here。

 So this is the result that it's doing。We are passing a prompt output a prompt that would render this image as a cartoon。

 So whatever image you're going to pass into this thing， it's going to get rendered as a cartoon。

Because it's going to build up the full prompt。 So it's going to describe everything that's going on。

 Now， of course， large language models like to take liberties with what you pass into them。 So it's。

It's it。You can see elements of this have been kept， but it's taking obviously some liberties。

But what we end up doing then is we get the cartoon prompt because we're asking it to create a cartoon prompt based on the image that is passed in。

And with that cartoon prompt， what we do？Is we。Pass it into Dolly and we're going to generate a 1024 by 1024。

Ubtain that， we'll actually download it and you can see it here。If we run it。

 you will'll get a different version of Hickory， the Bulldog sitting on a deck on a chair。

And there you go。's that's really pretty cute。 It keeps wanting to give my yard a pool。

 which would certainly be nice。But we can change this up。So let's。

Change this up and we'll put in a different image we'll put in me。So this image。

 you can see that image there， that's one of my standard profile picture。

 it's the same bookshelf right there。Just using an F stop to blur the books。And then let's run it。

Okay， made me a little younger and a lot more hair， but。Sort of。

 you can see it sometimes you have to run these a few times。Little bit better， still too much hair。

 and you would I would probably run this in a loop， generate maybe。I don't know， 20 of them。

Pick the one that I like， you can also hand edit。 it would take some modification to the program。

 but you can also hand edit the prompt that it's generating for you。

And then if you want to download any of these， this code provides that capability。

Let's try a different prompt altogether。This prompt。W to create a。

Image in the style of Salvador Dolly， who。Draw some very abstract sort of things or painted them back when he was live。

So。Persistence of time is probably one of his most famous ones。

 that's where you see the clocks like literally just melting over branches。



![](img/1a70f07201e3af83396c535060fa7349_5.png)

Probably the most famous painting by Salvador Dlly。



![](img/1a70f07201e3af83396c535060fa7349_7.png)

And there's me apparently in kind of a persistence of time。Not quite a salvador deli style， but。

Maybe I can see it。And then we could also certainly do my Hckory， the Bulldog image。

Same sort of thing。That that is trippy。

![](img/1a70f07201e3af83396c535060fa7349_9.png)

All right， this is thank you for watching the video and please subscribe to the channel so you don't miss any other modules for this course and thank you for watching。

