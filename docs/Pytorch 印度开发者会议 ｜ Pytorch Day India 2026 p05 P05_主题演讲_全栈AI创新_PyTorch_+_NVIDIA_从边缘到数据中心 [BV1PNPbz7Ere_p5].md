# Pytorch 印度开发者会议 ｜ Pytorch Day India 2026 p05 P05_主题演讲_全栈AI创新_PyTorch_+_NVIDIA_从边缘到数据中心 [BV1PNPbz7Ere_p5]

![](img/b22f7fab4971b2b7cea22608c73ba4f0_0.png)

Hello， everyone myself， Nikita Gal。 I'm from Nvidia。 Today。

 I'm going to talk about how Pytch and NviDdia together enable full stack AI innovation from edge all the way to cloud。

 I know I'm between lunch and you guys。 So I'm trying to make it effective。 I'll start by。

 I know it's obvious。 But how many you write code in Pytorch in this room。😊。



![](img/b22f7fab4971b2b7cea22608c73ba4f0_2.png)

Okay，00%。 Okay， How many of you do it on Nvidia GPUus。All right， I'm at the right place。诶。

So briefly I'm going to start with the agenda of the talk today so I'm going to recap the state of AI it's important to understand where we are at in this AI journey second one should be obvious to you guys why Pytorch it's one the developer kind of heartened brains but we're going to quickly recap that with that next the most important part of the talk is going to be how NV's deep integration with Pytorch enables accelerated computing NV is an a computing company and we'll talk about how we make Pytch developer ecosystem accelerated on GPP and finally we're going to address the entire AI stack。

So recapping the state of AI， a quick tripdown memory La。

 this new era of AI started with 2012 Alex Net， most of you might have heard of that a bunch of researchers in University of Toronto went and competed in the Inet competition。

 use GPUs without even Nvidia knowing them and then kind of showcase that they're able to kind of beat humans and win the competition by huge margin。

That ushered an era of a lot of what we call perception AI speech models， vision models。

 a bunch of recommendation models came about。 and the entire consumer community started interacting with AI without even knowing it。

 right， So all of us have used e-commerce social network search engines。

 and they were all powered by these powerful recommendation models in the 2012 to 2020 era。😊。

Now next which is the kind of starting point of the current era of AI we are in was generative AI。

 This was pioneer 2022 with the advent of C GT they invented kind of the practical use of G and all of us now are kind of living in a very different world and I can't live without AI I am sure you guys cannot as well So finally what era areDN we are in the era agent AI and physical AI what' agent AI is AI actually not just helping us as a tool but AI acting as a user of tools to accomplish tasks So it's really transformed。

 we have agents now writing code for us we have agents doing financial analysis and things like that and they are even talking to each other in their own social network that they've developed so really I think we are in a kind of amazing time right now and in parallel we are also living in this era of physical AI so I don't know how many youve been to San Francisco。

placesces like that in US， you'll see cars driving around without any human in them。

 It's actually very surreal。 I was there last week。 And in a parking lot。

 there are like tenns of cars coming and parking themselves at night。

 Its kind of again science fiction。 but it's happening in real time right now。

 And same thing is being extended to robotics。 So you'll see a lot of robots now coming in and solving domain specific task and world would be in a future where we all have physical robots with each other talking to each other very soon。

 So how did we get here。 we got here with the evolution of AI models。

 So AlexNe 2012 was convol neural networks solving really important domainspec task。

 but it was not generate， meaning every domain problem had to be gone research that right But 2022 with G chat G advent。

 It started using these models called general purposepo transformers。

 which is a next token protection model or algorithm。 it started。😊。

all problems using the same backbone and really kind of out people that you can throw a lot of data at a generic transformer it's able to learn about patterns and then predict the future。

 pretraining started 2022 we saw Cha GT and a bunch of other models come out and do great。

 It started kind of plateauing and then the era of reasoning came about last year where deepse in others and Cha GT4 showed us that after pretraining。

 you can do RL and test time scaling to actually solve more problems and scaling has in stopped and that's what kind of enabled the next era of AI that we are in right now。

So what's the result of all of these things， you see the Y axis here is human level intelligence and X axis is time and a bunch of open source and close models now are able to hit human level intelligence and really a lot of times it's indistinguishable what we are whether we are a human or AI bo in the kind of online community now。

😊，So this is all great。 How can you guys help our research kind of tackling with this So the problem statement really is we want a framework that can help us from experimental research all the way to production systems and that's where Pytorch has kind of one here and we can see kind of the room is household here Pytorch allows us to really go and experiment and build research models and then the entire AI open ecosystem takes those and enables production use cases out of it so a lot of it is enabled both by research and production community Pytorch is the center of it but I'm going to talk about where just PyTch is not enough and all of us have to come together to augment it to make it production worthy。

😊，So why Pytch， I think this is going to be very quick if you know and love and develop on Pytch。

 you guys all raised your hands here。 a lot of the reasons why Pytch it was not clear in the 2015。

2016 timeframe there were other kind of frameworks out there as well as I would say the ease of experimentation and development to me was the reason why I got attracted to Pytch especially in eager mode it's very easy to step through your code debu what's going on。

 you don't get ultimate performance out of it， but you're able to build new things very quickly and try it out。

 and then the ecosystem came about with draft mode。

 all the support with the ecosystem that IBM and Red Ha and others have kind of pioneered along with NVDdia and now this large ecosystems taking that Pytch code and making it fast and really reliable at production scale It's a testament that even now it's like 200000 downloads per month。

 so very pervasively used right now for development and where we come in as NviDdia being in isolated computing。

Company is we going take pythage， to do deep integration and then make it really performant at scale。

So how do we do that？ So we think of Pytch in Nvidia as follows。

 We think Pytch is the language for developers and NVD is the engine to take that development and make it run really fast at large scale。

 And together we address every layer of the stack。 You can write your code in high level Python and then NVD and the ecosystem provides a lot of frameworks and deep level kernels to make them performant。

 And we do a lot of seamless integration。 I'm going to show you some code examples today of how we enable that。

😊，So to recapat the Pytch ecosystem lookcl， again PyTch is the center of the entire developer ecosystem。

 the first thing if anyone does is you need to create your models。

 there's a lot of open source frameworks out there like hugging face transformer Torch visionion。

 Torch audio and others where as a developer you can decide I need to build a model in a particular domain and then go take these model libraries and then create your models very easily。

Once you have your models， you want to train them。 there are a lot of great open source libraries and frameworks like megaron from Nvidia or Toch Titan and others。

 where you can take them and then train your models seamlessly。 Once you have your models。

 you want to infer them again， great set of open libraries like S G Lang V LM you're talking about a lot today in others。

 which help you then infer at scale。😊，Now all of this is pioneered and supported on the NVDdia ecosystem by what we call as a KUDa X libraries。

 these are fast math and communication libraries that NVDA builds open sources and then integrates them into various frameworks as well to make the most out of the GPUs that we are building。

And we do this not just in the cloud， we do it right from edgedge to the data center。

 including the desktop， because we believe the power of QudDa is that you can take some code。

 develop on it locally and then launch it at scale on cloud you don't need to go around GPUs in cloud which are very scarce nowadays to even do your development and a lot of edge applications especially on pre and secure places where you don't want to touch the cloud。

 so we want to enable the same experience in the same capability in edge environments as well。

And finally， the magic is this is no longer just an IT application that we are a consumer application that is enabled by this。

 this is enabling bunch of industries about finance， healthcare， robotics and others。

 so really the impact of AI has been felt by everyone。

 not just like people who are in the high tech industry， so that's pretty exciting。😊。

So with that this is high level， I told you NV integrates into the Pyarch ecosystem。

 This is a developer conference， So I'm going to show you some examples of how you can think about NVdia integrating inside the Pytorch ecosystem。

😊，So this should be familiar to most of you this is a very simple implementation of the GPT model if you really assumeoom GPT is really just two hot loops it's the attention layer which is memory bandwidth bound and is the MLP layer which is compute boundary and kernel bound typically right so again you can make really complex models it comes down to two hot loops which people have been optimizing for the last few years。

😊，As you can see， defining it in Pytorch is pretty straightforward。 This looks like Python code。

 It is Python code。 You define it。 You can reason through this very easy。

 That's why kind of developers really love this interface。😊，But how do you make it performant。

The first lever we do offer to the ecosystem is our accelerated gem kernel libraries。

 We have things like Kla Scti and and others， which takes these gem kernels and optimizes them on the hardware that you're running act。

 We have a plethora of hardware across generations across various deployments where we want these gem kernels to really run optimally。

 So that's the first thing we do。 Now， how do you go and use it。😊。

Same code example using a couple of lines of code。 What you can do is you can ask this Pytorch code to use tensor code using our coubla library in this particular example。

 What did you get out of that， All these gems that are there。

 You can see the linear layers in the code。You can see the linear layers in the code here。

 All of these will be aated automatically。 The hardware will be detected and then aated by a kernel。

😊，What's the result， You had a nice Pyt code that you wrote。 You enabled this Googlela library。

 You can get to X speed up just by doing that， right So pretty amazing。😊，Next。

 we talk about the gem libraries。 The other code piece is the attention kernels。

 they happen to be memory bandwidth bound。 knifeive Pytch implementation is going to take these big mates and then materialize them and requires a lot of back and forth between the compute and the memory that's on the system and we end up being memory bandwidth bound。

 The library that accelerate this。 one of them is Pytoch is DPA or scale dot product attention。

 It uses tricks like flash attention to not materialize the entire matrix。

 but stream it back and forth in a more efficient manner。 And this really goes after again。

 very simple code change goes after the attention part and optimizes the memory back and forth。

 you can get almost 5x memory reduction。 if you end up using this library as opposed to a na Pytch implementation。

😊，The result is another couple of X improvement over your baseline that you had。

Next we've optimized the gem kernels， we've optimized the attention matrices。

 but there's still a lot of kernel call that happens。 so typically when you write Ptorrch code。

 when you use the GPU， there's a concept of a kernel which is prepared and then launch on the GPU to execute if you're doing a lot of small kernels what ends up happening is you set up the kernel the kernel execute get the results back you set it up again then you get some results back so imagining the setup overhead being large and then only aating a portion of the code that hits amidol's law and you're not able to scale so torch compile actually fuses a bunch of small kernels automatically so again you can see just a single command line change and what you get is it automatically goes and finds small kernels that can be fused and the result of that is another 50% speed up typically on top of what you got from the other stuff。

Alright， so we did all of that。 We are inventing newer and newer precision going lower and lower。

 So we were at F8 in the Hopper generation。 Now Blackwell introduces Fp4。

 How do you do mixed precision inference and training。 How do you find kernels to go optimize it。

 It's a lot of work manually。 So at Nvidia does is enables them to automatically be optimized to the transformer engine library。

 So in this example， youll see we are still using the attention in the MP layers。

 But we use it transform engine version of it。 One thing it does is it does and automatically scale precision on the hardware that you have So you don't have to go worry about it as a developer。

 And as a result， you get another two X speed out of it right again， you can look at this and say。

 hey， do I actually get this10 x speed when I go do that。

 So to prove that actually last night I act up the same implementation You can go to this Github link that I wrote last night。

 And this。😊，Speedups are there from the baseline to all the four techniques。

 I was able to get 16 x speed up。 So don't trust me， go download this try out on your GP。

 depending on the GP you get different speedups。 But you should be able to get an order of magnitude speed up from the baseline implementation that you had。

 again， single GPU of your choice。😊，Next， we optimize the model on a single GPU sofa using kernel libraries from Nvidia and some of the Pytch libraries。

We are now training models with trillions and trillions of tokens。 They are not just text tokens。

 They are video and other tokens as well， really expensive to train。

 We are training really large billions of parameters of model。

 So we don't have time to wait for a single GPU to complete training It'll take years for a model to get train。

 So how do we scale out training So we complete that task faster， we use parallelism。

 So we scale out the model to run on multiple GPus。 The first way we do that is break the model。

 This is tensor parallelism。 It's been around for a while you take the model and break out the linear layers and the attention layers across multiple GPpus on a single system。

 So typically on an Nvidia Agx Dgx box， you'll have8 GPus on that system。

 you can break the model out eight ways。 right so this is an example of how do you do that。

 Now once you break this out again， not very complicated to code in Pytor。 so that's nice。

 you have to do a reduction step at the end where everyone goes and shares their answers。

 and then we come up with the right answer。So there is a reduction step that happens whenever you do multi GPpU training。

It it becomes a bottleneck if you don't optimize that NviR nickel is a library that we develop。

 which accelerates this entire communication step。 Again。

 it's doing it as you see as a Pythage developer， you don't even know it exists。

 but underneath the library figures out how to optimize the communication。 In fact。

 the complexities or such so that you might be on a system which has Nvy link on a system that doesn't have Nvy link you might be on a scale out system and nickel automatically finds the right algorithm to go do all these reductions。

 So you get multi GPpU and then NviR niel library goes in optimizes that。Now。

8 GPUs or multi GP is not enough。 as I said， we are training lots of tokens here。

 So the next thing we need is how do you train at data center scale。

 I have thousands of GPs now people are going to million GPUs in data center at some point。

 How do you scale out to the data center。 So N mega megaron is a production scale framework we have developed to train models at data center scale。

 And what do I mean by that is you can take a model and not just shard it across the tensor dimension。

 you can actually use tricks like pipeline parallelism where certain layers are going run certain GPUus。

 the results will be given to the next layer Then the results we will give to next layer we can pipeline your model computation。

 You can run multiple versions of your model and give them different data to work on right imagine we are working with trillions of tokens you can parallel do it。

 That's called data parallel。 And finally now with long context we have these million context tokens that we are training。

 You can do things like sequence parallelism as well。 we can break down the input。

Across various models as well， model replicas as well。

 So megatron allows you to do it very seamlessly。 It's handling all the kind of sharding and things like that checkpointing underneath。

 so the developer doesn't get to kind of deal with all the complexities。 And again。

 nickel will take care of all the communication underneath。

 So doing that will allow a model to scale not just across a few GP。

 but across the entire data center。Alright， so megatron is that library。Now。

 we don't stop at the software layer as well。 So what we realize is this is great。

 You can keep scaling out。 And at some point what happens is the network becomes a bottleneck。

 So if we have 8 GPUus in a particular system called AGx or Dgx it has very high bandwidth with Nvylink communication terabytes a second between them。

 But when you scale out between multiple nodes it drops to gigyte a second。

 so you can't get the same scale out performance if you go from one node to another node。

 So we codesigned the hardware and the software in the latest generation which is blackwell。

 we invented the technology called Nvylink 72， where the rack is a computer to a node being a computer。

 So now we have 72 GPUus connected through 130 TBtes a second between each one of them。

 so we can now break the model across 72 GPUus in tensor parallelism as opposed to just8 GPUs。

 and again nickel library takes care of the communication abstraction between them。😊。

So I do get a result of all these layers， so we accelerated the math libraries。

 we accelerated the communication， we accelerated the attention。

 we are scaling out across Nl 72 so this is an illustrated chart where now bio axises aggregate throughput of training betterfls per second and the X axis is number of GPUs as you scale out so you can see as a combination of all of these things we can scale out the model almost linearly to thousands of thousands of GPUus so everything comes together and you're able to continue turning and this is why people keep on building more GPUs in a data center as opposed to just scaling them out because they're able to use all these GPUs to train these models faster and faster。

😊，So quick recap， I said Pytch is the language and VD is the engine so together you can establish and get all your AI goals Pytch will express the model you're able to develop it very quickly we have NVDL libraries which will accelerate them and then the nickel megatron and the Blackwell in W 72 architecture helps you hardware software code design so you get peak training throughput across your entire data center for your models now I give you a training example。

 the same approach applies to inference， the same approach applies to RL now so we have all our libraries being because we have different libraries sometimes for different frameworks for inference we have dynamo and Nixel that we have developed so we partner very closely with VLLM and AGLang and others we want to enable the same experience across all open ecosystems here。

And so to conclude， I showed you all these examples。

 of course you can try out the to example I showed you in that link all these deep learning frameworks we believe in open source。

 So we contribute to all these open source ecosystems。

 You can go and check all of our support in these open source Github repos。

 but also a lot of people want just quality tested containers。

 They want something running and start to work with it。

 So we also put these optimized containers which are tested and supported into our Nvidia NGC repositorory。

 So you can also go and download packages or containers from them with that thank you for the time。

 and I hope you have a good rest of the day。😊。

![](img/b22f7fab4971b2b7cea22608c73ba4f0_4.png)