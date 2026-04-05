# Pytorch 印度开发者会议 ｜ Pytorch Day India 2026 p11 P11_超越Brrr_为优化内核构建统一生态系统_Aritra_Ro [BV1PNPbz7Ere_p11]

![](img/bc92a34d039a55b447a5753d6d0dabb1_0.png)

![](img/bc92a34d039a55b447a5753d6d0dabb1_1.png)

Hi， everyone。 Thanks for attending our session。 It's not good to be standing in the way of something that gives you energy。

 so we'll try to make it worthwhile。😊。

![](img/bc92a34d039a55b447a5753d6d0dabb1_3.png)

My name is Shiok， I work on diffuses image generation and video generation。

 I also do a lot of applied research now I would like Orro to introduce himself and take it away。

Hello everybody， I'm Aro， I'm a developer advocate at HugingF and I work closely with the Transer team and today what we are going to do is how Huging F is building a unified ecosystem around optimized kernels。

😊，But before that what we want to come to is what is the efficiency in deep learning regime consists of so there are three parts one is compute that is the actual time that the accelerators take to compute the flops the second is the memory axis the time to communicate tenses to end from and all the overheads that are the excess things that in latency is termed as overhead。

The big part of the tax that we pay for efficiency in deep learning almost always comes from memory access so how do we take care of that one way is optimized kernels to make the GPUs go the first thing that it does is it converts your memory bound algorithms into more compute bound per se it increases the arithmetic intensity it also helps in spending lesser time for the communication and it generally keeps the accelerators warm is what we are trying to say and two python packages that already give you these optimized kernels are customized kernels are flash attention and thunder kittens。

😊，With that we have a preconext of what I and Shack are going to present optimizeized kernels customized kernels good now what Huging face is doing is exactly the agenda we are trying to build a kernel hub ecosystem around these customized kernels and the second part which I am going to take is kernels with transformers so hugging face kernels a product Huging face transformers another product and how do we married them together and with that I hand it off to Shack who will take you through the kernel hub ecosystem。

😊。

![](img/bc92a34d039a55b447a5753d6d0dabb1_5.png)

I'm for my part I'm going to talk about how do we build and ship kernels。

 how do what's our thought process like and I also want to tell that we are going to share the slides link so that you can focus on the discussion so yeah。



![](img/bc92a34d039a55b447a5753d6d0dabb1_7.png)

Custom kernels are fun， it's great to you know earn a raise just by optimizing a model。

 I think that's a great thing， but building kernels the ones that have already tried that。

 building custom kernels isn't so much fun as using them。😊。



![](img/bc92a34d039a55b447a5753d6d0dabb1_9.png)

Because there's a like lack of unified and predictable structure。

 especially when you are working on custom kernels， when you are authoring them。

 you have to think about how to structure the source code and also the Python bindings。

 the torch trappers and so on。And then the build tools are like scattered all over the place。

 you might be using basil， you might be using CM， we use Ns。

 So there's like a hole scattering around around build tools。And then there's endless build times。

 of course， like if you have tried building flash attention 3， you will know how build times can be。

 how long can then be。 and it's not good。And then we have to also maintain different support matrices like Py or 2 do9。

 Py or 2 do10 across different， you know Qa runtimes and whatever accelator backend that you are interested in。

 So maintaining that large support matrix is also a very painful thing。😊。

And then also like after the kernels build， the story probably doesn't end there。

 like you have to also you know think about distribution and you also have to think about how you want to ship the preview binaries like how do you want to you know version control the kernels。

 do how do you want to lock the kernels， basically how do you you know make the developer experience a little more seamless than it is currently。



![](img/bc92a34d039a55b447a5753d6d0dabb1_11.png)

I hope this meme sets the context of what's coming again the ones that have tried building flash attention 3 from source you probably exactly know what I'm talking about and you would probably want to you know be done with a prebuilt binary that just works right out of the gate for your environment like let's say you tried building flash attention 3 from source maybe on Pytor 2。

9 maybe with Kuda 12 do8 it was working and then you suddenly thought of upgrading your couda on time and you thought of upgrading to Pyth 2。

10 and then again you have to start the whole building process now would it wouldn't it be nice if we provided you with the pre- build binaries and that's exactly what I am gonna you know talk to you about and I let this meme set the context of what's coming。

😊。

![](img/bc92a34d039a55b447a5753d6d0dabb1_13.png)

Enter kernels， I think this is a good opportunity for me to introduce the kernels package。😊。

So what we are trying to do is we want to unify the whole you know。

 tooling ecosystem around building compute kernels。

EWe want to enforce a unified and predictable build structure。

We want to enable reproducible and flexible builds。We want to also， of course。

 native Pyt compatibility。 That's why we are here today。 Otherwise， it wouldn't have make sense。

And then we also like after building the kernels， we want to be able to find a way to share the pre build binaries with the community as easily as possible。

 So that's what we are after with the kernels ecosystem and also with the package。😊。

So kernels broadly is divided into two things。 kernel builder。 that's one of the primary components。

 Then there's kernels also like we couldn't have come up with a better name for the lack of a better name。

 it's also called kernels。 So kernel builder。Is basically a NI based build system which takes care of all the tooling around building and also the structuralization stuff。

And we support multiple accelator backendens， Kuda metal， ROCM， XPU and so on。

 of course we provide you with the tooling to you know generate builds for different pyt versions and if are specifically if you are specifically working with KudDa。

 then of course you will have to compile it for multiple kuda capabilities as well。

And now I kept mentioning about you know unified and predictable bill structures andss that's how we are we are trying to enforce that。

 So all the all the kernels that we ship through the kernels package they all follow this unified structure here I'm taking an example of a grayscale kernel and that's how we have planned the structure if you wanted to you know add support for another non-kuuda backend it's absolutely possible so you you know how how to structure this how you would have gone about adding that support So this is the structure。

And I also mentioned multiple you Pyage versions， multiple ka capabilities and so on。

 and for that particular kernel， we were able to obtain like preview binaries for across different pytage versions。

😊，And we support a bunch， CPU， ROCM， metal， kuda， and so on， like the support matrix is really。

 really large so yeah。And。So let's say you already have you know some kernels that you have written now you are thinking of putting those kernels or writing them in a way so that it becomes compatible with the kernels ecosystem within hugging face that's a process I'm not gonna say it's a very involved process but it's a process nonetheless and if you are looking for some references for you very popular kernels like flash attention to flash attention 3 the GPOSis metal kernels。

 we maintain this monorepo where we have like standardized kernel compatible source code that we have restructured this is a very good resource for you to look into and we of course have thorough tests to ensure there's no divergence in the outputs we also have benchmarks for you to make you trust us that there's no regression in the performance and of course we keep on you syncing this source codes with the upstream repositories so if if some kernel added support with。

You know，Compatibility support for torch compile， we will absolutely sync it up。

Now we have this kernel hub and I would like to believe that many of the stalwarts that are known for working on customized kernels are already here red hat for example。

 it would be great if we could you know focus much more on maintaining the bills themselves like we have got a bunch of other companies who are you know maintaining their own pre bill binaries as well So this is the little kernel hub that we are currently working on。

😊，And if you are already feeling inspired， if you are thinking of making some of your pre-built kernels compatible with the kernel's hub ecosystem that we are building。

 I have linked a couple of resources here again， we will be sharing the slides so you do not have to fret so that we can focus on the discussion with with that I' am going to switch it off to Orrow who is going take you through an entire journey of using this kernels to optimize a very popular model。

😊，Hi again。 So with that， we now have built our kernels， we have uploaded it to Hub。

 and how do we use it。😊。

![](img/bc92a34d039a55b447a5753d6d0dabb1_15.png)

First， as you would do with any hugging face models or data sets， you go to the hub。

 look for kernels， and then select one for our use case。

 let's suppose we use the kernel's community's activation。



![](img/bc92a34d039a55b447a5753d6d0dabb1_17.png)

And then we verify compatibility， this is very important because as Shaik said。

 we also maintain a lot of mattresses， we need to know which kernel is compatible with the system we are working on so the green check around the one that is compatible lets you know that hey this is compatible we are good to go。

😊，And it's as easy as importing get kernels from our library and using it using the kernel or downloading the kernel and using it as a Python function that's about it so if I'll let this sit for like10 seconds and this is the entire pipeline of kernels。

 you don't have to compile it， you don't have to think about anything。

 you just download it from the hub leave however you want to work with it and it just works。😊。



![](img/bc92a34d039a55b447a5753d6d0dabb1_19.png)

But I sense a trust issue between us did we actually use it I don't know so what we did is we also have this H of cache the models get cached into wherever you want and when we do a cache LS it also kind of gives you the activation kernel that we have just download it so indeed we did download the kernel not the model not the data set but the kernel that we are trying to use and we do use it。

😊。

![](img/bc92a34d039a55b447a5753d6d0dabb1_21.png)

Now， it's all good。 We know how to download a kernel。 We know how to use it， but。Orittro， tell me。

 how would that be interesting if we could not replace the forward call of a layer of a Pyth layer。

It's as easy as decorating the layer that we want to replace the forward off with the kernel。😊。

Mapping the actual kernel hub repository name with the layer that you want to use。And kernelizing it。

 This is the crux of the entire slideshow。 So the kernelized function。

 what it does is it iterates over the torch graph and knows which layer to， you know。

 kind of replace the kernel width。😊，And this takes care of everything。 The layer of x。

 like the forward call of the layer will be using the kernel that you have used。😊，And together。

 what we do is we decorate it。😊，Weize we map the kernel， and then we kernelize it。😊，でリく。

Did we again use our kernels So it through again， a sense of mistrust。

 So what we do is we log the kernel usage at the launch of the kernels with infots。

 So you just have to initiate your logging in your Python script and you will be able to see something like this。

😊，But having talked about how to use a kernel then how to use a layer with the forward call as replaced with the kernel。

 we come to the final phase of the talk， how do we actually use an entire model with kernels and I'm pretty sure you have all heard of a humble organization called OpenAI。

 they have their suite of model called GTOSS， which uses a bunch of kernels from whatever we have shown。

😊，So the case study is going to be just that。We activate kernels like so the from pre-trained API is going nowhere。

 we just have a flag or a parameter of use kernels。

 we turn it on and in the cache list you can see that the model open AI slash GP SS 20B the one that we are using has been logged along with it there are two kernels called Ler kernels and megablogs those are also downloaded and they are going to be used in the next slides。

Where are the layers decorated， just going back to my slides， we decorate。

 we map and we kernelize so the first bit is in modeling GTOS S dot Pi。

 This is from the Transers repository where we use the decorators to kind of decorate our layers that we want to replace the forward calls off。

😊。

![](img/bc92a34d039a55b447a5753d6d0dabb1_23.png)

We go to hub kernels and see that the kernel mapping is there。😊，And then we just go to modeling u。

 and you'll be able to find that the kernelizing logic is just there。 So， again， the three steps。

 One is decorated。 Next is map， and third is kernelized。 and you're good to go。😊，But talk is cheap。

 No， where's the benchmark， show me the benchmark， Does it really work。It does。

 So the red bars are without kernels。 The blue bars are with kernels。

 So this was done with an amre GPU。 The entire essence of this benchmark was。😊。

The x axis is the batch size of the prefil sequences， the time is in the y axis。

 so lower is better with the kernels we get a similar is kind of throughput of 256 new tokens but red just jams right？

😊，And Spe was always mentioning about flash attention because that's something which we use on a day to day basis with flash attention kernel。

 we also get a very good kind of benchmark where we see that prefi tokens on the X axis where it's kind of like 4K and 8K without kernels without the flash attention kernel you don't really get good throughputs。

 but with flash attention 3， it genuinely gives us good throughputs。😊，And what if I told you。

 you could just activate the flash attention 3 with another parameter inside of fromfr。

 you don't need anything else just add the attention implementation。

 you provide which kernel you are going to use for activation and it just works。With that。

 we come to the end of our talk。 We would like to acknowledge our colleagues who have reviewed。

 reviewed this if you are feeling。Very encouraged to work on kernels on hugging face。

 These are some resources that we have put put together。😊。

And I know for the shortage of time we could not have Q&A。

 but I'm going to keep this slide for around 10 seconds， please scan the QR。

 this leads you directly to the slides so feel free to use the slides feel free to know about us more know about kernelels kernelel Hub more。

And with that I'm going to also come to another slide Ill just perhaps a little bit we were we are very thankful to the Pyot community to host us host hugging face into this event and it was last moment so we could not have some swags for you so knows no cute emoji stickers or or hoodies but we have come with gifts if you scan this you get one month free HF pro so please do scan this I see all the phones good so please do scan this and with that I'll head off to Shack for some closing notes。

😊，Yeah， please。 burn now Star。Absolutely crash us。 we should be like putting to like a second long stop probably or crash our servers if you want。

 yeah， questions， we we will be around for a while。

 So feel free to grab us for any questions that you may have doesn't necessarily have to be on kernels。

 but we would love to engage with the community to figure out how we can sort of make this better。

 make this an enjoyable and more seamless experience because custom kernels are probably going to be all the rage they already are all the rage。

 But yeah， we want that to happen more and more。 And we want to figure out how we can enable that development better。

 We want to enable that excitement better。 So yeah。

 feel free to grab me or for any kernels related stuff or any any stuff in general that's on open source or anything really。

 with that， I think we completed just before time。 cool， That's all。 Thank you。😊。



![](img/bc92a34d039a55b447a5753d6d0dabb1_25.png)