# Pytorch 印度开发者会议 ｜ Pytorch Day India 2026 p03 P03_主题演讲_任何模型__任何加速器__任何云__开源AI如何解锁_t [BV1PNPbz7Ere_p3]

![](img/ca33506b9aa43c6565f274fb232956ca_0.png)

So Steve is a vice president and distinguished engineer from the Office of C or Red Hat。 And today。

 he' is going to talk about the potential of open source AI in this world。😊，So yeah， Steve， Thanks。

 Ruy。 Hi， everyone。Glad to be here。 It's really exciting to see this conference come together and see it sold out。

 So my name is Steve Watt。 I am a Pytorch ambassador。

 I also lead Red Hats AI research and emerging technology organizations。

 And here I'm here to talk to you about the fact that you know。

 open source AI unlocks the world's potential。 And I want to talk a little bit about how we can get there together through this mission of like。

😊。

![](img/ca33506b9aa43c6565f274fb232956ca_2.png)

Accessibility around any model， any accelerator in any cloud。So for some of you。

 you may not know Red Hat。 So I just wanted to sort of provide an introduction。

 So Red Hat is an enterprise software company with an open source development model。

 So what does that mean basically means that we do most of our software development upstream in projects like Pytor or the Pytorch Foundation ecosystem projects。

 and then we add the enterprise hardening and reliability。

 and then we remix these into distributions， which we turn into products。

 and our customers and our target market is typically other companies， which we call the enterprise。

 and it's a pretty successful model， We were one of the first to do this。

 And we've had quite a lot of success rather than the revenue。

 I would just say that like more than 90% of the Fortune 500 run our platforms。😊。

So some examples of these platforms as Red Hat Ense Linux。

 So the way that we work is that we contribute to the Linux kernel。

 both in the kernel space and the user space， we take that and we put it into a distribution called fedora。

 And from that we produce this Red Hat En Linux operating system。

 which is the most prevalent and popular operating system in enterprise data centers today。

The world has sort of moved from scale up to scale out。 And as part of that。

 there was the advent of Kubernetes and the Cloud Ning computinguting Foundation。

 which we co-cated with Google and the Kubernetes project effectively resulted in our enterprise Kubernetes distribution。

 which was Red Ha Openshift for enterprise Cloud native applications。

 And so one thing I just want to talk about around our open source values is making open source accessible to everybody。

 And that sort of means that when we produce these products， we want to make sure that their。😊。

Husable where people need to deploy them。 And so Redhat will use this term the hybrid cloud platforms。

 But essentially， what it means is that for any of these platform products。

 you can deploy them in the public cloud or you can deploy them in your data center or servers that are virtualized and。

What this allows you to do is have one abstraction that you can basically develop against and learn to operate that can run anywhere。

 right， which is pretty useful as far as like skills and learning how to develop and operate。

 that's widely applicable。And so I want to just talk a little bit about how this translates to AI。

 So open source innovation is highly prevalent in enterprise software。

 I would say the principles of access agency and freedom。

 which means that we can create open source projects， publish them on Github， you can discover them。

 fork them， build them， add your own ideas I can discover them， I can build on these。

 you have the sort of meritocracy of ideas which allows us to share things and build cool new things and innovate on top of each other and that's the agency the ability to do that。

 nobody holding us back and the freedom of the licenses that are very permissive that don't discriminate against people or groups。

 and that allow you to know sometimes commercialize them or build your own open source projects on top of them。

 And so this is sort of the premise of what unlocks the world's potential about being able to innovate。

It's， if you look at sort of proprietary software versus。Open source software in the enterprise。

 open source is won， right and it wasn't always a foregone conclusion。

 right when we were first creating enterprise Linux。

 there was solarlaris and AIX and these things ran incredibly critical businesses。

 and then people were skeptical where there's something that was open source could actually do this provide those same kinds of guarantees。

 you know， but over time， the open source projects evolved and matured and showed that they could。

 And I think this potential is set there as well for AI because with AI， some of it open。

 but a lot of its not， right So there's still some way to get there to be able to make AI as accessible as it is in open source software。

 And so I would like to talk about our vision to get open source AI to have you know the future possibility of open data sets。

 open infrastructure pipelines for pretraining and posttraining。😊。

O software components and platforms for inference， and I want to tell you how we're going to get there and working with the PyTtororch Foundation to bring our vision of any model。

 any accelerator， any cloud to life。😊，So the first layer I want to talk to you about is actually on inference routing and how to deal with models themselves。

 So today， a lot of the state of the art models are these very large frontier models right and they kind of work the way they do。

 and a little unwieldy to you know， serve yourself selfmanned。

 you need pretty nascent GPUs that are very power hungryung。 They're expensive。

 They're hard to get hold of。 And so as far as flexibility and customization。

 they can be a little tricky to work with。 And in that sense， it's sort of。嗯。

Makes it a little harder to be productive with those things。

 So I wanted to just talk about a different idea， which is composable intelligence。

 So imagine that you had a model that was a smaller language model that knew a lot about philosophy and one about history and one about physics and one about sports。

 And you had a component that could look at inference requests and decide where to route them So you could have static routing rules to different models or you could have dynamic routing rules of semantic analysis and says what's this question about It's a question about Saashton Ber should that go to the physics model or sports model right？

 And so the semantic router will basically analyze， decide and route， where to go。

 But it gives you the opportunity to have a list of curated models。And then。

Compose what goes where and build that same level of reasoning capability yourself。

 And it's pretty important that the fact that these are smaller language models because they're a lot easier to serve and you can serve them on more accessible infrastructure。

 And this is about the principles of helping open source users be able to do more with what's out there。

The next aspect I want to talk about is the next step down from the models in the layer。

 which is the inference server， right， And this is the ability to serve those models after you've made them。

 So we work in the VLLM project， and the VLLM is， you know。

 arguably the the world's most popular open source inference server。 It's in the Pytorch Foundation。

We're the largest entity contributing to VLLM。 And beyond VLL M。

 we've also cocated this IBM research， the LLMD project。 And this is。

 you can just think of it as scale out VLLM or distributed VLLM。

 where you take the core components of prefill and decode and KV cash and disaggregate those onto different components to be able to provide more scalable performance doing inference serving。

 And these projects in the same way that I talked about before are rolled into our red hat AI product portfolio。

 So what's。😊，Interesting about this is what VolLM does is when there's a new model release。

 they do day 0 enablement。 So essentially when a lab is about to release a new model。

 if it's IBM granite or it's a commercial lab， they work with that so that the day it's released。

 it's downloadable from hugging face and working in VolLM。😊。

And it has this huge plethora of models that it supports。 as you as a user。

 you get access to all the different stuff you need。

 So that previous slide of all the different models that you could use， VLLM helps make that real。

And the other piece that it does is， you know， the enablement of the models is actually the creation of the GPU kernels themselves。

 And so that is sort of where a lot of the work is。

 right And there's a whole plethora of different accelerators that VLLM supports。

 So whatever hardware that you have， it will enable that hardware， give you choice to use it， right？

 And so it provides that mediator between all the different models and all the different hardware。

 And then it can run on any cloud。 So whether you want to run it in the public cloud or on premise。

 that software provides you that choice。😊，Okay。The next aspect that I want to talk about is a little further down in the stack and。

The， so。The most important piece， I would think， you know， as far as。

Inferent serving and making it accessible is you know writing GPU kernels that can address as much different kinds of infrastructure as possible。

 And part of that is like this is a pretty complex thing to write GPU kernels。

 it's a pretty niche skill。 So if we can do things like leverage DSLs and compiler technologies to be able to compile to different targets and the DSL can make these things simpler and more accessible to write。

 it's a good investment in accessibility and making the technology available to more people。

 And so the Triton project， which it provides that as well as the newer helion project and Torch compiler areas that we're providing there。

The next aspect is actually enabling the accelerators themselves right so often when we talk to our customers。

 you know， they're dealing with some issues around GPU scarcity or maybe perhaps the costs around GPus。

 And they always say to us， look， I've got all of these CPUs Can I not use them。

 and the answer is actually， yes， you can。 You just have to set expectations accordingly with what you can do with CPUs versus what you can do with GPs。

 But we're working in the VLLM CPU project to bring that same sort of general abstraction around inference。

 but also be able to run those on your CPUus where those are Intels Zon 5s or6es from the MD portfolio。

 And we're also working inside the X86 ecosystem advisory group。

 which is where the X 86 instruction set architecture gets discussed among an。😊。

System and decides you know what features we need for the future。

 And so the actual CPU itself is evolving to be able to cater better to inference needs。

 So there's a new set of standards called ace that have come out and these are available in the newer CPU architectures。

 and we're surfacing these up inside the VlM CPU project。 And this is pretty interesting。

 like I would to say， one way to think about this is your power footprint and your power budget and what you can actually deliver within that power budget。

 So you know actually as far as inference serving， you've got to not only think about the models and the software。

 But then you've also got to figure out how you're going to power the thing right And then how much power you actually have。

 And then that might dictate your full stack。The next thing I'd like to talk about is。

Where we're going beyond the CPU， you know， I've talked about things that we have today。

 but I also want to talk about where pieytorrch is going in the future， right， which is that。

The world is moving towards。Inference focused accelerators that are power optimized for inference。

 as far as one particular example would be IBM spire。

 which I think you might hear a little bit more about。 But to do that。

 we've actually got to find an easy and effective way for people that are innovating in this area to be able to add those to pytorch without doing deep surgery within the code。

 which is complicated from a community standpoint。 And so one thing that I'm particularly excited about that that red hat is driving is the open Ridge project or open registry。

 which actually creates this framework to move accelerators out of tree。

 And that typically means they're not in the mainline code base。

 that allows people to sort of  use a plug type architecture。

 to enable a new accelerators and then run test to validate that they work and they're compliant and there's sort of some basic interface compatibility across all of these。

😊，Cl citizens， so I think that's pretty exciting。 And Spre is going to be one of the first embodiments of this new project。

😊，All right， the next thing I want to talk about is enterprise reliability right So in order for open source to be used pervasively。

 it's got to be trusted and secure。 Matt talked about it a little bit in his keynes there。

 So the way to think about this like secure software supply chain。

 How do we know that your software doesn't include exploits in it。

 How do we know that you know it's not full of bugs and won't crash when you try and run your production workload on it。

 know So these are all things that are really important as Pytorch itself matures。

 that it's trusted by companies when they run their apps in production right And so you know。

 around reliability， we have our Benalluru Pytorch team laid by Suhir。

 And this team is focused a lot on reliability。 They fix 60 plus issues and Torch compile。

 a lot of this work is also not just like fixing bugs。 It's improving the。The CI， right。

 So as new things are tested， you can make sure that your one component doesn't break someone else's component because the changes are incompatible。

 And so REL is integrated into the upstream C is a target to test against and likewise with with Rockham。

 the AM D interface， they've done the same thing。 And if you。

 one way I like to just reason about like。How much work Red Hat is putting into。

Improve and harden Pytorch itself I that just if you look across the last three months。

 this team in Benallu has become as a single entity， the top three contributor in Pytororch。

 which is is pretty cool。 So congrats on that yeah。😊，So I just wanted to， to bring it all together。

 which is that， you know， I feel that open source A I really unlocks the world's potential。

There's still some work to do to get there， to get there， we really need to see more open， you know。

 infrastructure pipelines， data sets。 and the full inference ecosystem that includes open models with permissible licenses that don't。

Inhibit people from， from using them wherever they live。

wayay to get there is if you reason about the world through any model， any accelerator or any cloud。

 that means that whoever' is trying to access it， there's a way for them to access it to get to do what they need to。

 and run the applications they need。 And so if you're excited about this mission。

 and driving more optionality and choice in the Ptorch ecosystem。

 I'd love for you to come jump in on some of these projects with us。

 And also check out our session with Nvidia later at 2 PMm today on optimizing mixture of experts inference on the NviIdia Blackwell with VLM and FP4 And check out that URL。

 And then also， you know， I'm really excited for everybody to be here I hope this conference is even bigger next year。

 And so tell your friends。 And looking forward to spending the rest of the day with you。 Thank you。

 everybody。😊。

![](img/ca33506b9aa43c6565f274fb232956ca_4.png)