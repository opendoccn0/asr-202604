# 【全集】华盛顿大学-生成式AI的应用-中英字幕-1080P-p23-Lecture-23---Pydantic解析器--BV1iyPDzFENA_p23-

You probably heard of the panantic library or feature of the Python programming language。

 Lang chain has pretty extensive support for this。 This is a way to introduce validation and just some general structure and guidelines around objects that you define in the Python programming language。

So we're going to see how we can use these together that you can use pedantic to。

To really define what the， what the overall structure of objects coming back from the large language model should actually look like。

 So here you can see we have the open AI API key。

![](img/d3d72a45e5f0dcfab13442a615a3c11b_1.png)

And this is you either define that as an environmental variable， I assume you're using open AI。

 but you can certainly use others if you would like to。

 because Lnk does give you the concept of these LLN drivers。

That here we're just using the open AI one and Open AI does require you to have an authentication key。

 which I have defined over in my secrets here in Google Collab。



![](img/d3d72a45e5f0dcfab13442a615a3c11b_3.png)

So here is some of the so Potanic is a data validation and settingss management library。

Used in Python through type annotations。It is useful for our data validation。

 It has support for certain editors that will recognize code that is marked up with panantic。

Annotations， and then it's got error handling and settings management。

 If you want to use this with settings files， that's what I've used it for fairly extensively。

 And it's extensible。 You can extend it beyond just what you have。

 and it integrates with a lot of other libraries， like Lang chain。



![](img/d3d72a45e5f0dcfab13442a615a3c11b_5.png)

So here we're going to look at a simple example that makes use of the pedantic features of Python。



![](img/d3d72a45e5f0dcfab13442a615a3c11b_7.png)

In conjunction with。The pedantic library and Lanching。

So here we can see we're importing the panantic。Pyantic parser。And we are that way。

 the output is going to be pared from that。 We're using the G 40 many。

 You can change that to other models that are supported by open AI。

Or if you don't want to use Open AI， you would change this bit of code here。

 but the rest should work entirely correctly。

![](img/d3d72a45e5f0dcfab13442a615a3c11b_9.png)

And here we're going to tell it to。Give us a joke。And we are going to create the joke at we're extending the base model。

And the two methods that are defined in for panantic are the setup。So what is what is the setup。

 that is the question that sets up a joke， and then the punch line which is the answer to resolve the joke。

And then just to validate that these are correct， we go ahead and we create a question ends with question mark。

 and then we set we mention this is the validator setup。

All that we do there is we make sure that the setup does， in fact， end with a question mark， if not。

 then。I don't know what you're trying to do as far as a question or as far as a joke because they usually。

 in this case， start with a question。

![](img/d3d72a45e5f0dcfab13442a615a3c11b_11.png)

Tell me a joke about cats is what I'm going to do。 And it tells you。

 why was the cat sitting on the computer Because it wanted to keep an eye on the mouse。

Very lots of jokes and setups between cats and mice， certainly。

 and certainly the computer sort of a mouse。cept I need that。So we。



![](img/d3d72a45e5f0dcfab13442a615a3c11b_13.png)

We can then see that the cat was sitting by the computer there。

 if it would have not been a question mark， it would have thrown an error because it would say that that was not a properly formatted set up line。



![](img/d3d72a45e5f0dcfab13442a615a3c11b_15.png)

![](img/d3d72a45e5f0dcfab13442a615a3c11b_16.png)

Then we're going to set up a class for actors and actresses。The name is going to be a field。

As is the film names， so the films that they start in is also going to be a list of strings。

Taking fields， and it gives some clue to the large language model how to get those values。Validation。

 it tells。It really must contain at least two words， I just sort of put that in there。

Each word must start with a capital letter， so those seem reasonable。



![](img/d3d72a45e5f0dcfab13442a615a3c11b_18.png)

Generate the filmography of a random actor， it does that and it chooses Tom Hanks。

 and then it gives you a list of their films。So this is a way that you can define the object that is holding the list of films and then also the validation for it。



![](img/d3d72a45e5f0dcfab13442a615a3c11b_20.png)

Thank you for watching this video and if it's useful please give me a like。

 subscribe to the channel and subscribing to the channel allows you to see all the many AI projects that I work on。

