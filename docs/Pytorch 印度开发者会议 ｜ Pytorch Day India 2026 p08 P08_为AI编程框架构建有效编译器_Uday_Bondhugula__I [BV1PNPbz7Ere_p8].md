# Pytorch 印度开发者会议 ｜ Pytorch Day India 2026 p08 P08_为AI编程框架构建有效编译器_Uday_Bondhugula__I [BV1PNPbz7Ere_p8]

![](img/9d247fe59b06542b8c86ce18da9a50b4_0.png)

![](img/9d247fe59b06542b8c86ce18da9a50b4_1.png)

Okay， yeah， thank you， Ragu for the。For the introduction， I'm pleased to be here speaking to you。

 And so my talk is titled Building Effective compilers for AI programminging Fraworks。

 And if you look at what is。😊，What are compilers for AI typically hear the term AI compilers or compilers for AI。

 This really means we are trying to build compilers that go from AI programming frameworks like Ptorrch jacks to AI accelertor chips and as you can see。

 building compilers for such AI frameworks is incredibly hard。

 It's extremely hard simply because there is a big gap in the abstraction level that torch provides you let's say torch provides you a few hundred operators and you express your model using those operators from there to getting good performance on this hardware way have to exploit parallelism。

😊，You have to exploit memory hierarchies， you have to exploit the specialized units like tensor core。

 matrix units， and so on and lots of new features coming up in hardware。 and you want to compile。

 not just compile code， but you want to compile for performance all of these make the job of the compiler difficult。

 Now all of you are familiar with C plus plus compilers， you know how they work。

 you have programs in you compile。 similar， you want to compile these models。

 there is like lot more work for compilers to do。 And so as a result。

 building compilers that can bridge the whole gap is extremely hard。 However。

 you are not reinventing the wheel。 there is a lot of excellent open source infrastructure thats available in this space。

 like LLVM MR tor Chler， Triton you might have heard some of these terms also in earlier talks so。😊。

All of these make it easy to build a compiler。 So， for example， LLVM is not a compiler。

Elium is a compiler infrastructure， O。You can use Nlviium to build lots of compilers。

 So despite the availability of these infrastructures today is still very hard to build new compilers because these just provide you a toolkit to build compilers。

 you have to still write a lot of code。 you have to understand how to optimize for the hardware you have to understand how to take these torch operators and then sort of generate code for them。

 So still a lot of work is needed a lot of research is needed lot more understanding basically needed here to actually develop AI compilers using these infrastructure。

 Now， I mentioned high level AI compilers， there are already compilers do exist。 again。

 you saw inductor being mentioned。 So XL from Google and torch inductor from meta or examples of two AI compilers Trium compilers is another compiler。

 So all so both of these compilers。😊，Actually， can take high level frameworks and unmodified Pytoch code。

 For example， X serves Jx and previously Tensorflow， whereas a toch inductories for Pytoch。

 and they can compile those models， right， And what exactly does compile mean。

 But before we look at that， when I say high level， what does。😊，You have the question。

 what does mid level mean Now， using Pytch is not the only way to program AI models onto AI chips。

 There are other abstractions that are coming up。 Tri them。

 So this provides you a mid level of abstraction， which means。

The programming is slightly more difficult， it is more ver， but you can get more performance。

 If the compiler you're not getting good performance from just running Pythch。

 youll take some parts and then try to write it in Triton or Qile and so on。

 And so people are also building mid-level compilers。

 Now it's easier to build midleve compilers because not trasing that whole distance but starting from somewhere here and As a result。

 a programmer can potentially get more performance at the expense of。More effort。

 right So that's mid levelve。 And obviously， you know， low level compilers。

 which are used to compile all these libraries， which we see today， Q D N N， Q plus， M K and so on。

 These are all handwritten libraries that are compiled through Qa compiler or other CC plus compilers and so on。

 And now you can see this whole spectrum。😊，Highlevel compilers can use other frameworks that are sort of midlevel。

 and when you actually execute Pytoch models solely using precompiled libraries。

 we call it that's one way to call different eager execution right when you say eager execution it means for each of the operators you're executing the best library for each operator right so that's one extreme eager exc the other extreme is like full code generation which is basically for each operator actually generating code that is compiled through whatever it is a tighttan ML or LVm or typically going through all the way LVM Ptx and the assembly So that's what we call full compilation or code generator right so these are two extremes and what the approach that inductor and exc are taking somewhere in between which means for some part of your pytoch model they'll compile for the parts that they can't compile or they are not able to compile in a performant way。

 they' are going to use these libraries over here So basically。😊。

It is they are sort of semi compilers right it is not a full compiler because building a fully co generatingrating compiler is quite hard and I'm going to talk a little bit about it a little bit later I'm going to talk about it right so this is sort of the ecosystem that exist today the eager mode exeors are often built on top of these high performance libraries which are sort of delivering and exploiting the hardware delivering performance and exploiting hardware compilers exist but they're using a mix of libraries and full code generation and giving you better performance and here you can actually see that。

😊，The recent paper from Meta that was published at one of the premier console A S plus actually showed that compilers are working and how much improvement you can get from compiled code。

Over eager execution， right， So one of the key benefits here is that compiler is able to do cross operator fusion。

 optimization， specialization of the code for the specific problems size and so on。

 And just to quickly summarize the chart there is showing that。😊，They evaluated about 200 models。

 And they are saying that on about 100 models， compiler is giving you a speed up of2 x over noncompiled。

 That is eager execution just through optimizations like fusion and so on。

 So that shows how important compilers are auto parallelization is working。 samee results。

 Sam model just with one additional one sort of additional line like torch or compile。

 things are going two times faster， which is great on the same hardware。 So compilers are here。

 they are already working。 But then this is all torch for GPSus。 What about other AI chips。

 Everyone is trying to build their software stack。 Similarlyly。

 when we talk about compiler is not just pytorrch。 We are also thinking about building reusable compilers infrastructure that can serve jackx or Tritan or other the next Python DSl that may come up。

 right So it's all about sharing and reusing infrastructure over there when you think about compilers not a specific。

😊，Combination like Pytch and Nvidia So so these results are pretty strong that say that you do need compilation。

 you need these optimizations。 If you want to exploit the hardware sort of basically as much as possible closer to its peak performance now basically there are many things that weve learned over the last 2030 years and how to build compilers。

 LLBM taught us several things like static single assignment how to build principled compiler Is。

 but two key things that LLBM missed which we address about five or six years ago is that LBM did not provide a abstraction for multiple levels。

 is saw a list of basic blocks， which was not convenient to build AI compilers number two。

 LLBM was also not extensive if you want to add some new operations。

 new types and do domainspec compilation like compilation for AI frameworks。

 it was lacking many things with that in mind about seven years ago the MR project started as LLBM are project。

 which was designed。😊，Provide the next generation compiler infrastructure。

 which provided those two thing utter， those two limitations。 You had multiple levels。

 and you also had a way to basically。Extend operations， types， etc ce。

 And that made it easier for us to build new DSL compilers right And very quickly I'm going to say what that multilevel means。

 you can describe in MLR operations directly on tensor types tensors or first class concepts you can describe loops in MLR whereas in LV it will just become a list of basic blocks which is not a convenient representation And so it provides these representations at multiple levels that make it easier to build compilers。

 but despite this still lot more work is needed to actually build a real AI compiler。

 And that basically leads me to the next five minutes。

 I'm going to spend describinging what we did using MR right our goal was to build a compiler engine that could serve multiple AI frameworks and it should become sort of the goal was to make it easy to build new AI compilers for new AI chips you have a new AI chip very quickly like within a few months we want to build a compiler instead of spending several years So that led to the poly block。

😊，Project， which was from a startup that I founded at the Indian Institute of Science。

 I'm a faculty member there and this was incubated at IAC and very quickly polyblocks is a compiler engine that is based on top of MLIR and it can work across hardware work across basically programming frameworks very easy to build new compilers using this engine is what I'm going to say programming model its very straightforward it is registered as a pytorch backend for example so you can take your pytorch function that looks like that just add one line annotation like this and it will be J compiled using polyblock instead of going through the default torch thing or you can use torch do compile backend equal to polyblocks and basically it will now compile and then this code here for example。

 is three times as fast as inductor simply because the transformation and the fusion or approach to that is better than what is there an inductor。

😊，You get the same results， but its that time that many times fast on a Nvi GPU。

 So no changes needed to existing torch code。 And it can do both Jt or A O T compilation。

 and a little bit more detail。 Those are familiar with M。

 is This is how that is the part in between is the polyblock compiler engine and。😊。

Which is all the boxes there are Mr dialects。 I won't go into the details。

 but we were able to quickly build a compiler for the10 store and chip， for example。

 right So that is something works for CPUs GPus。 and overall it is structured as a longpa pipeline。

 anyone familiar with the clang which is built you have like1150 passes that are running。

 So even here it is just that these passes are doing higher order transformations like fusion tiling and we are able to basically take pytorch unmodified pytorch and do full code generation it means we do not rely on any of the C libraries for GPus entire code is generated。

 there's no handwritten kernels or anything that is used because we feel that is the way to build new compilers for new chips。

 which do not have of the ecosystem that Nvidia has So so this is a fully code generating compiler。

 It's not a half compiler and the same thing works for both Pytorch or jacks theres no reason for the compiler and all these transformations to be different。

😊，Across these frameworks， the operator sets are different。

 But once you go down like the compiler journey。 it's really， you want to reuse things。

 You don't want to yet another compiler for that Okay。

 so that's a little bit about polybs and results。 again， instead of just showing these numbers。

 I think this maybe not very readable， but what I'm saying here is that all the torch inductor uses libraries in many cases we are also faster than torch inductor or eager execution。

 we are also sometimes faster than tensority。 There many cases we are also slower than that because the code we are generating is not yet is not as fast as what those libraries are using。

 but one of our key strength is。😊，cross operator fusion right approached fusion and tiling exploits the hardware even better but so I think a compiler talks are usually boring if we just show numbers and results I'll do a demo which locally running on this laptop which will show basically the compiler in action。

 not just the compiler but a real Pytoch model and then basically execution on the GPU as well as with compiler and without compiler。

😊。

![](img/9d247fe59b06542b8c86ce18da9a50b4_3.png)

Okay， so this is a。This is a model that is called D。 And this is， I'm going to run it。

 I have not yet it。 This is from Me。 It's a transformer based vision model。

 So this is a video thats playing。😊，Okay， so this is one second。 Let me switch to first。Start here。

 right， So this is the original video。This is now pytorch eager mode。

 no compilation executing on this laptop CPU right now right So what you see there is the number of milliseconds it takes to process the frame。

 It's a transformer based workload So it's using the attention layer。

 It's all made its small applications and this model is written in pytorch and it is from the meta research group and you can see825 milliseconds for frame barely you can do one frame a second not very fast right and this is using all the course of this laptop CPU。

 Now we are going to switch to one second。😊。

![](img/9d247fe59b06542b8c86ce18da9a50b4_5.png)

I think the display just timed out。Switch。Yeah， now this is on the GPU。

So you can see 10 times faster。 that's we should thank all our architects and all the system engineers who have enabled this same model runs on CPU and GP。

 Anyone can download this model from hugging face with the 10 lines of Python code。

 You can sort of create this demo and 10 times faster。

 Now this is the GP1 is running on the tensor course of this laptop GPU， which is an Rt X 4，0。

80 laptop GP and everything is being used lower precision mixed precision tensor course。

 parallelism and everything。 and you get this kind of。 This is still all without any compilation。

 Now， I'm going to turn on basically the compiler， which is the inductor compiler first。😊。

So itll take。 so inductor takes about 10 to 20 seconds to compile this whole model。

 right And so the delay you're seeing now is the compiler actually running for the first frame。

 and then it's cached So you can see it's taking about。😊。

Let me make sure I have put this in the performance mode。 Yeah， so this is the。This is eager。

This is inductor。 I'm not sure you can clearly see， but eager is roughly 45 to 50 milliseconds。

 Inductor is 35 same results。 but with compiler turn on。

 you have 30% improvement in performance on this model， right just with one line added to your code。

 A lot of people sometimes don't know that this is a compiler that can be used on your model。

 And so this is like more like an Android telephone for inductor。 But now this is polyblocks。😊。

You can see our performance is very close to the inductor， although we are not using any。

Libraries under the hood no highly tuned libraries all the code is fully generated by the compiler。

 And within， let's say， 20% of the performance of the inductor。

 the difference is because the libraries here are far ahead of us， they were better。 So。

 but then what we are saying is that it's possible to build a fully code generating compiler for for example。

 any video hardware。😊，Then for other chiefs also， if you start early。

 you can actually build a compiler quickly。Okay， I'm going to now switch back one second。

I'll put it in performance mode。 Now said。 so quickly to recap here。



![](img/9d247fe59b06542b8c86ce18da9a50b4_7.png)

Yeah， so this was basically inductor GPU。 This is a polybs GPU， and this was。Er， right。

So you can see really like 30% improvement you're getting just by turning on compilation。

 and all this improvement is coming from。Mostly coming from a fusion of operators。

 which eager mode execution is going to miss because executing one operator or rather compiler is fusing them。

 And in this case， Inductor is using Titon。 And so it's all layer。 Triton goes through MLIR and Lium。

 So as you can see， polyblocks and Triton also share infrastructure。 both are using MLR。

 that's one example。 But we need more sort of infrastructure here so that AI compilers can basically be easily built。

😊。

![](img/9d247fe59b06542b8c86ce18da9a50b4_9.png)

Okay， getting back here to conclude what I'm going to say the message I had here is that okay。

 all building compilers for AI is hard。 it is with shared infrastructure， open source infrastructure。

 it can be done。 There is need for still a lot more work in terms of what are the best principles here。

 What is the sort best practices。 and principle in this area and for the message for the AI chip vendors is to start working on building compilers early。



![](img/9d247fe59b06542b8c86ce18da9a50b4_11.png)

Don't build a chip， build kernels and then think of okay。

 how do I build a compiler right Otherwise way， you would never catch up with Nvidia or AMD who have really got it working for I mean in terms of having unmodified pytoch models just work out of the box it takes a long time。

 So if you start on compilers early， then I think it's definitely achievable。

 Often libraries get a head start one or two years early start And then it's often important for hardware vendors to also keep multiple doors open。

 This basically means you want to build compiler Pytch at the same time Triton is popular。

 also want a midle abstractstruction programmers don't get good performance from that。

 then the next thing is like you go one step lower。 you use that。

 if Triton doesn't give you good performance， you go even lower， could cuts。

 And even if that doesn't give then you can do PTx and all the doors have to be open that is one more thing regardless of how you're building the compilers。

 And then poly blockslocks is providing the reusable compiler stack fully co generatingrating。😊。

Make it easy。 And if you enable sort of have a MLr based dialect。

 then Plos can target it and quickly build a compiler for new chips。

 And then obviously I've talked about AI compilers or compilers for AI。

 if you switch the terms Can you use AI in compiler construction。

 that is something it's also a very interesting。 I think next five years we'll see a lot of ideas here as to how you can use LLMs or generative AI to help with the compiler construction That is the cost models that I used in the process。

 etc。 Can you autogene and sort of build compilers even faster So that's a completely separate topic which is like AIfi compilers but what I've mostly talked about is how to properly build compilers for AI chips。

 and I thank you for your attention。

![](img/9d247fe59b06542b8c86ce18da9a50b4_13.png)