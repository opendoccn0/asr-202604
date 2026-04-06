# 【全集】华盛顿大学-生成式AI的应用-中英字幕-1080P-p28-Lecture-28---词嵌入--BV1iyPDzFENA_p28-

Now， we're going to look at embeddings。 embeddings are very important for large language models。

 This is a way to convert your your text into a vector that we can then use to compare it。

 So if you want to compare two strings， that becomes very difficult。

 you can check to see if the two strings match exactly。

 But how do you really capture if the two strings are talking about the same thing。

 embeddings let you be able to do that。 So you can convert each of these two strings into an embedding and then check to see how close those two vectors actually are。

 And we have a whole host of ways that we use to compare which vectors are closer to to each other。

So let's go ahead and take a look at what we have here。



![](img/b95a1272b3979f7081f949e084c8e015_1.png)

You'll see we have this code at the beginning that will install the necessary things。

 We're installing ChromaDB。 We're going to use open AI actually to perform the embeddings for us。

You need a API key to be able to do this with open AI。

 So I show you earlier in this course how to get one of those keys。

 you should put it into the key section of your Google Coab so that it can get access to it。



![](img/b95a1272b3979f7081f949e084c8e015_3.png)

So then we go ahead and we install all of the needed packages。



![](img/b95a1272b3979f7081f949e084c8e015_5.png)

So when you're using open AI and this will be different for other providers that you might be using。

 this course focuses on open AI， but we are using Lcha。 So there is some commonality there， at least。

 but there's two text embeddings that I'm recommending on this point now。

 this may change in the course， as we go into the future。

 because newer and less expensive ones will come on。

 So you may see that I have two different ones here， just depending on as these are added to it。

 if it's just minor changes， I'm probably not going to update the actual video。

 but I will update the code in here so that everything remains current。



![](img/b95a1272b3979f7081f949e084c8e015_7.png)

![](img/b95a1272b3979f7081f949e084c8e015_8.png)

But the two that we currently have are the little large and the small。

 this gets into performance and accuracy and cost。

![](img/b95a1272b3979f7081f949e084c8e015_10.png)

So in an ideal world， maybe you always would use large， but large takes longer。

To generate those embedding。 So if you're trying to do something real time。

 largerge is probably not a good idea。 Lage will give。

More highly accurate of embeddings so that if two things are really two sentences are really pretty similar。

 they will have a very similar embedding。

![](img/b95a1272b3979f7081f949e084c8e015_12.png)

Computational resources， So large will definitely cost you more money than small。

 and then just latency and and throughput。 And I have some general recommendations here。

 But for this course， I recommend we always use the text embedding small And to make use of it through Lang chain。

 And again， we're using Lang chain just so that the stuff stays at least reasonably compatible if we were to switch。

 say to from open AI to maybe bedrock or Gemini for Google。😊。



![](img/b95a1272b3979f7081f949e084c8e015_14.png)

![](img/b95a1272b3979f7081f949e084c8e015_15.png)

![](img/b95a1272b3979f7081f949e084c8e015_16.png)

![](img/b95a1272b3979f7081f949e084c8e015_17.png)

![](img/b95a1272b3979f7081f949e084c8e015_18.png)

This creates it， and then we can basically begin this。 So I am going to create two of these。

 You can see that I am creating L1， which is just just a dog， just a three letter word。😊。

And then something longer than a three letter word， so we're going to have both of those。



![](img/b95a1272b3979f7081f949e084c8e015_20.png)

And then I perform the embedding。 And then I'm going to print out the length。 And， oh my gosh。

 look at the length。 First of all， these two things are exactly the same。 Now。

 if you've worked with vector comparisons that shouldn't surprise you a whole lot because。

If they were different lengths， it becomes much harder to compare them。 But that's the idea of it。

 No matter how large or how small is something that you're putting into this。

 it's going to be that 1536 for this particular embedding model。

 Other models may very well have a different length。 So be aware of that。



![](img/b95a1272b3979f7081f949e084c8e015_22.png)

But what does that actually look like， It's a list， but inside of this list。

 you can see if I print out L1， which is just dog， you can see。

That it's just a vector of very precise numbers， usually pretty close to zero。

So that is at least what this particular embedding model looks like。



![](img/b95a1272b3979f7081f949e084c8e015_24.png)

But now maybe you want to compare them。

![](img/b95a1272b3979f7081f949e084c8e015_26.png)

There's a whole bunch of ways that you can compare them。



![](img/b95a1272b3979f7081f949e084c8e015_28.png)

I'll tell you right now that the recommended one from Open AI's cosine product。

 which is our cosine similarity， I guess I should say， they're related， but different。

 So use cosine similarity。And it's basically looking at the angle between the two， the two vectors。

 But there's other ones that you certainly might see as well。 Euclidean distance is quite popular。

 as well as our。

![](img/b95a1272b3979f7081f949e084c8e015_30.png)

Some of the some of the others。 So now we're going to go ahead and create both turn both of these to vectors。

 the， the two that we had before， the， the dog and then the sentence。



![](img/b95a1272b3979f7081f949e084c8e015_32.png)

And now we're going to run it and it can print out some things so we can。

 we can print out the vector， see what the length is， those， those kind of things。

 when we run this function。

![](img/b95a1272b3979f7081f949e084c8e015_34.png)

So here you'll see it prints out the vector。 It says the the length of the vector that should always be around1。

 I mean， that's the linear algebra kind of concept of， of length and。



![](img/b95a1272b3979f7081f949e084c8e015_36.png)

It， it basically gives you kind of the statistical。



![](img/b95a1272b3979f7081f949e084c8e015_38.png)

Linear algebra， more so sort of statistics on those。And then we can compute the cosine similarity。

 which is this。 Those two sentences are the word dog in that other sentence。

 they're not really all that， all that similar。 So let's evaluate some of the similarities of strings。

 So I'm providing this compare string。It needs to have an embeddings model given to it。

 That's the embeddings model that we're going to use for the two strings。

 And you can see what it's doing here is it is turning those two strings into embeddings。



![](img/b95a1272b3979f7081f949e084c8e015_40.png)

![](img/b95a1272b3979f7081f949e084c8e015_41.png)

And then we convert them into Numpy arrays， and then we can calculate the dot product on those that return the dot product。



![](img/b95a1272b3979f7081f949e084c8e015_43.png)

![](img/b95a1272b3979f7081f949e084c8e015_44.png)

So here you can see a machine that helps people cut grass， device with blades to cut plants under it。

 yeah lawn more， and you can see basically where that similarity was。

 a high similarity is closer to one。

![](img/b95a1272b3979f7081f949e084c8e015_46.png)

Negative  one is a very low similarity。 So its it's a higher， higher ish 1。 I could see maybe a tmor。



![](img/b95a1272b3979f7081f949e084c8e015_48.png)

Could could trip that up， but that is just the two。



![](img/b95a1272b3979f7081f949e084c8e015_50.png)

The two things that I was comparing。 and you can see you can compare other things as as well。

 like I compare an airplane and a grass mower and。It doesn't give nearly as high of a value。

 So that's a quick introduction into embedding。 We will certainly make use of these as we continue with large language models。

And in particular， retrieval augmented generation are Ra。

 so thank you for watching this video and please subscribe so that you don't miss any other part of this course and。



![](img/b95a1272b3979f7081f949e084c8e015_52.png)

Give the video a like if it was helpful to you， thank you very much。

