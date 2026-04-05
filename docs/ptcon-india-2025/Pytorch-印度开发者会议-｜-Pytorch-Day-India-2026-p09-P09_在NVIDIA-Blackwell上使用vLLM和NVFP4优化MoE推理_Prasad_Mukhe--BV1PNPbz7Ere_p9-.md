# Pytorch 印度开发者会议 ｜ Pytorch Day India 2026 p09 P09_在NVIDIA Blackwell上使用vLLM和NVFP4优化MoE推理_Prasad_Mukhe [BV1PNPbz7Ere_p9]

![](img/e80e3d7f6157565ac7ac49e27eda7d99_0.png)

Alright， so good afternoon， everyone at the outset。

 I would like to say thanks for joining the Pythage day being here to attend this session。 Man。

 I work for Red I'm a solution architect I work with a lot of customer to adopt the AI and we are here to specifically talk about how we can optimize mixture of expert model by using two key breakthrough technology I would call one is the VLLM which is the inference engine The second one is the N4 and VP4 is a low precision quantization using which you can save the lot of memory resources。

 This is a memory GP So Yeah so let me first I mean those who are not aware about VlLM let me first introduce what is the VLLM VLM is the open standard for high performance memory efficient low latency inference and solving engine for large language It is a quite famous popular。

😊。

![](img/e80e3d7f6157565ac7ac49e27eda7d99_2.png)

And why is because it is easy to use。 you can just do the VLM by installing the paper package。

 It is there in the paper poitory or you can do the docker pull and run。

 So it's very easy to get the VLL M。In a running state。

The second thing is that it supports wide variety of the model。

 There are 100 plus model architecture which are supported by the VLM。

 youll see the model namess like a state of the art model， you have the Lama， you have the myel。

 we also support a lot of regional model like a server model passionateni models。

 it supports wide range of large language model and those are available on the hugging phase you can just pull those model and start serving on the VLLM The second thing is the flexibility of parallelism you have the model when we talk about the mixture of expert model。

 these are the big model right in order to run this model you will required。Multiple GPs。

 you can have the scale in GP like you have envy link connected GP or you can have the scale out GPUs across multiple node。

 It does support multiple parallelism。 You can support run the tensor parallelism。

 You can run the pipeline parallelism。 We also support something called the。

Expert parallelism right and then it supports the wide variety of the hardware。

 You how the model model is coming from the state of the art model producer like a Lama。

 you got the model。 but now you want to run that model for that。

 you require the GP you need to install the GP driver and everything This is optimized across all the NviDdia GPU beat Rtx 390 or the high end B200。

 there are the kernel which are automatically detected according to the GPp that you're using and it will load those kernel and make those GPus available for inferencing the model at the same time。

 it also supports the other AI accelerator like you can use the AMd。

 you can use the spre that supportability that silicon diversity is there。

 it also has a lot of subproject Okay so we have the VL VLM is for the large language model。

 but let's say you want to run omni model so multimod capability model for that。

 there is a project called the VlLM only you can use that。 there is a guidem。

 if you want to do the performance testing。wantant to see how many GPUs I would require in order to meet certain number of concurrency for a certain number of input and output token for that there is a guide。

 you can use that guideM to run the performance test against the model that you want to run on certain number of the GPus。

 There is a speculator speculator is the optimization technique where we have the draft model and the main model using the speculators。

 you can save a lot on the GPU memory you can increase the throughput and reduce the latency by using the speculator。

 There are the deployment configuration we call them as a production deployment But at the end it's a community fly if you look at the community of VL。

 There are more than 2000 contributors or supporting this VLM community They are contributing to this VM project and there are 50 plus。

Major companies which are contributing to the VL。 So it is a Py Foundation host state project。

 you can see。 And there are， I mean。70000 plus stars available on the Gi up repository。

 We are here to talk about the。Mixture of expert model when we see a mixture of expert model。

 So in a mixture of expert model in the architecture。

 what you have is that instead of having one single A N artificial neural network。

 there are multiple A N N which are called the experts。

 And then inside that model you have small small experts which some are the routed experts。

 Some are the。Common expert。 And then on top of that， you have the router。 It is good。

 but mixture of expert model。Strugggles not because only of the compute。

 but because of the other challenges。 like you need to manage the memory very efficiently when it comes to the mixture of expert model。

 you have to do the scheduling properly。 even if you have bunch of GPSus。

 if you don't do the scheduling properly， you will not be able to optimize the inference。

 So scheduling plays very critical load， when it comes to the mixture of expert model， dense model。

 you can load those dense model like ama and older reence。

 But specifically when it comes to the mixture of expert model。

 you really need to focus on how you can schedule that properly。

 because whenever the token get inside the model， there are top K。

Experts gets activated and discre the spa。 I mean， the compute requirement， right So memory pressure。

 how do we address this memory problem in VL， The first thing is the schedule。

 When we talk about the scheduling， We talk about the batching。 Okay。

 you have the system where you want to process a multiple concurrent user。

 How do you process those concurrent user， the traditional way is that you create a static batch。

 maybe you say that this is the1 batch size that I have， you'll wait for that batch to fill。

 once the batch is filled， you will send that to process。

 But this is not efficient when it comes to the large language model。

To address this challenge in V M， we have something called continuous budget。 So here。

 the flow of your request are happening dynamically。

 Instead of it is waiting for the batch to complete。Orre filled， right？

 So you have the dynamic batching。 The request comes into the batch， and it will automatically。

Get processed immediately， right。 So that is a continuous batchging。

 The second challenge with the large language model when it comess to the serving is managing the K cache。

 large language models。 those are auto accuracy。 They generate the key value vectors when attention mechanism triggers This key value vectors。

 If you store them into the memory， you will。Save the compute process。 Otherwise。

 you have to use that compute process again for each token。

 So this is where kwi cacheache comes into the picture。 Kwi cache will increase the decoding phase。

 Okay， you have the pre field phase and there is a decoding phase。

 decoding phase is optimized when you use the cache。

 What Kv cache required something called memory and this memory is the GPU memory。

 the more Kwi cache you have more GPU memory required。

 And when it comes to the memory there is a classical problem with the memory Okay。

 if you look at the GPU memory and GPU memory is the most expensive resource that you have in the data center。

 Okay if you go with the traditional way of accessing the memory。

 What you do is the contious memory access。 the blockss that you will be accessing through the memory will be contagious and that contious memory access will create fragmentation problem This is a classical problem that was solve long time back in the Linux operating system in a Linux operating。

Stam application which are in the user phase。 They don't directly access the physical memory。

 how they access the memory is through the logical blocks。 Okay。

 we have something called the pages in the Linux。 the same concept applied for the GPU memory。

 and it is called the page attention。 So instead of you accessing directly memory memory block。

 you have the memory block table。Those will count the logical and。We physical。 So this way。

 you'll reduce the fragmentation。 reducing the fragmentation will help you to leverage the full memory。

 If you don't do this memory optimization or go directly with the traditional way of accessing blocks that will end up having。

Memory fragmentation problem， Page attention with the continuous batching solves that problem。

 VL M also supports multiple parallelism。 We support the tensor parallelism。

 There is a pipeline parallelism。 Exp parallelism。 So expert parallelism is very specific to the。

Mixture of expert model because mixture of expert model， if I take the example of myal large。

 there are 128 experts within that model。Okay there are some experts which will be highly utilized and there will be some experts which will not be utilized according to the use case you have What you can do is that you can break down those experts and run those experts across multiple GP you'll say that out of this 128 I want to run this certain experts on this certain GPU which are powerful GP and the other experts I want to run on this Rx or the older architecture of GP So expert parallelism will help you to do that parallelism where you can not only doing the multi GPU serving。

 but you are efficiently doing the multi GPU serving by distributing the experts across multiple GPU。

It also supports the quantization when it comes to the quantization。

 most of the people refer to the weight quantization。

 you have the F8 or maybe a 16 model you can reduce that to the4 that is the quantization VLLM supports all those quantizations you can use the8 you can use the in we are here to talk about the NVP4 my colleague Ukch will talk about that how NVP4 is supported with the VLLM but along with the weight quantization VlLM does support the activation quantization right because when you are solving a model and we have thousands of user I'm just taking the example you might have hundreds but when they connect to the model they will create the activation So activation is the intermediate state when you are token passes through the neural network or ANN。

You have the weights， your weights are in quantization， but when you get into the model。

 the activation mostly stays into a 16 or maybe E 32。

VL L M also supports the quantization of the activation， and that will save a lot of GP。

 The last one， it supports the KV cache。 You have the KV cache。 Let's say you have the model weights。

 You already quantized。 You loaded that model weight。

 Model weight quantization will save your GPU memory only。😊，For loading the GPU weights。 Okay。

 if it was taking。10 gb， you have quantized that it will take 5 gb。

 but when it comes to the inference， it is a KV cache because inference will generate the KV cache and if that KV cache is getting stored in F 16。

You will end up utilizing more GPpU memory。VL M also supports K V cache quantization。

 So these are the optimization that you can use。 You can start with the weight quantization。

 activation quantization and then K quantization。 So I will hand over to Us to talk about。

Gantization， that is N V F。 Thank you。Hey， everyone。 So I'll be covering。

In two parts my session first I'll give like a quick three4 minutes primer of numerics in the hardware。

 so you might have heard that the latest Nvidia JP is blackwell。

 they have like native MxfP support and also something known as NVFP4 What essentially is the meaning of that or how these precision are essentially breaking up That' what I'll be covering and then I'll be showing you a quick demo of optimizing these models with NvFP4 based precision on a blackmail JPU So Blackwell comes with native hardware support of these low precision there is something known as OCP OCP essentially is a consortium of organizations including Nvidia they introduce microscale formats how microscale formats are essentially different from traditional floating point or integer based numerics that we have been using they are different in three tangent。

 So for example， on the left of the screen you can see a traditional fP based vector or。

Right so we have a single scaling factor that scaling factor is in FP32 based precision at the bottom left of your screen what microbase based tensors essentially is we break down the vector into things known as blocks right so essentially we have multiple scaling factors for tensors so for instance for demonstration purposes I have taken a block size of four on the right of your screen and each block will have its own scaling factor now there are three components for any block format first is your element D types so for example its t4 m3 or if Im2 essentially exponent of four menes of three with one s pit。

And then there is a scaling D type so essentially at the bottom right of your screen you can see the scaling factor so it's E8 m0 by default in the blackwell for MXF format and then we have something known as block size block size essentially means that how many elements in a tensor they share the same scaling factor。

Now how do basically we interpret this block size format so I have like a very basic pictorial representation of this so on the left essentially are your encoded values of a tensor so you have 1。

53。0 and so on so forth essentially this is if I'm not wrong Fp4 based encoded scales on the left is metadata is 16 basically if you recall the previous slide I said that the block size scaling factor is E8 m0 essentially it's all exponents no mentea so 16 to par 4 and what we do is like we just used a decoding value there so1。

5 into 16 is 24 that's how we sort of reach to the decod value now inverse if you observe that most of the checkpoints that are released these days are in B 16 format right so how do you sort of reach Nfp4 or even the low precision formats is you basically do the inverse essentially。

you encode these sensors and then into a block format。

 then scale each value and then you sort of cast check I'll walk you through the journey we'll pick up a model right we'll quantize it。

 I'll show you how usually communities quantizing these models and then how these checkpoints are compatible with the inference compilers like VLM and others。

😊，But this brings to the original quot， as in invi sort of add this format in the first place。

 right natively in the blackwell infrastructure。 I just want you to sort of envisage a dot product of two vectors。

 So traditionally what we have been doing is we sort of do a dot product and bus a dot product is done we sort of apply the scaling factor at the last right from integer or4 depending on what precision you have been sort of falling in this representation。

 there are five5 scaling factors which are represented in purple。

 So think of this like a subblock or sub dot product happening right So every time this dot product happened the scaling factors were not sort of。

😊，Inherently we had to sort of do a pass outside of the tensor course。

 So what we did was in the Black pill tensor course this finalr granularity along with the magm right the scaling factors are also inherently added in the second generation transform engine based tensor course。

Now bring coming from Mx F8 to NVFP4 right so I'll be moving precisions pretty fast here the D type is E to n1 at the top of your screen if you can see there is one s bit which basically collates the entire4 bit numerics Now how does this different from your microscale format which I explained in the previous slide there are two very sort of circle distinctions first we use two level of microb scaling strategy the reason for that is for example。

 which we'll cover in the next slide if you see the first part we have like a 16 value block right so instead of the 32 value which comes with mx f8 we sort of follow a 16 value and then what we also do is we follow a high precision scale encoding So what I was showing E8 m0 or two path 416 right in two different slides here we are following like E4 m3 scaling format and then。

Hear reason is this slide basically if you see I have like a full precision input on the left and I try to encode it into two formats。

 One is Mx f4 another is Nvfp4 right on the top the scaling factories E8 m0 and on the bottom the scaling factor is E4 m3 right and on the bottom what we have done is we have sort of on the basic number line we have tried to calculate the Mc on the bottom right of your screen。

 So if you can see the Mc is 0。72 for E8 m0 and it's around 0。

08 for E4 m3 So moving the scaling factor to E4 m3 essentially gives us the additional flexibility to have more accurate encoding of the cancer which is evident from the example that I showed below and also one negative thing what what happens what youll see here is that the dynamic range basically sort of reduces So to counteract that what we do。

😊，I we do a second level of scaling factor which is per tensor based scaling and that is FP 32 base So first we do block scaling which is 16 value block and at the right most of your screen we do like a per tensor scaling factor to contract for the reduced range that we observe while sort of focusing on the accuracy by following this format。

😊，Another and the last distinction between MxFP4 and NVFP4 is MxFP4 comes with the inherent block size of 16 of 32。

 but NVFP4 what we do is we cut the block size in half so 16 in this case so that we can have more localized adaptation to the data dynamic range。

Now， how do we sort of do or reach this， you know， journey of4 bit precision。

 First step is most of the checkpoints these days are in 16 B like big deepse while they release F precision of checkpoint also。

 but most of the 90% of the checkpoints in open source models are in 16 bit So that lot of software out there which can enable you to quantize the models right So for example。

 this is pseudo called of N media library with this model opt。 So the flow is pretty。😊，Straightfor。

 just let me。So what we do is basically there are multiple formats which are so supported by model up so in this case its NVFP4 right and then what we can also do is we can have NVFP4 based KV cache as well and then directly we sort of quantized the model Now these are the all the different precision which you sort of can you know take your model into。

😊，Coming to the most important thing which is the accuracy because if there is the accuracy lost then there is sort of no point going to the lower precision so this is a comparison between FP8 to NFP4 for dips model right and you can see the different scores for MML HL and others the delta is pretty less。

😊，Then what we also do is we compare the KV cache phase precision as well this is for qua 34Db model again the delta that we observe is like pretty less but now coming to the performance and as in what exactly can we sort of get from NVF4 these are numbers on B200 on systems like G200 these numbers are much more better but since the demo will be on B200 hence I'm sort of showing B200 numbers So it's fP8 mp of MTp on and then NvfP4 with MTp on if we sort of have a vertical line from like 75 you can see the delta is approximately to do 3x in terms of the speed up and when we sort of use NvfP4 Kv cache as well another interesting thing that we observe is higher cache rated because now we are able to complex much more fit much more context in the same amount of memory right so on the right you can see the cache hit rate is also much。

😊，もえる？Then the traditional one。 Now， I'll take like one last minute to show you a quick demo。



![](img/e80e3d7f6157565ac7ac49e27eda7d99_4.png)

So this is a B200 machine。 So if I do ND SI。So the model that we be deploying today is Nemoron 30v from Nvida so what I'm doing is I'm taking a FP4 checkpoint a lot of F4 checkpoints are also open source by us for example deep Ckimiquiin all these models in FP4 precision are also there what essentially is doing it using flash in for backend to sort of use Mo group Ge and other gems for the4 bit and one thing what interesting thing what we did here is we sort of loaded the model of checkpoint what I showed in the slide that checkpoint is already prequantized and I used the4 bit checkpoint format here and then once the deploymentment is done。

We can sort of like launch the client code and just see how this model essentially is designed it's a 52 layer M E model with 2023 ma layers and 23 M E layers with six extension hits。

 So lets check if the model is deployed。So you can do both reasoning and nonreing based query as well right now。

 so for example， if you can see I had like a very big output the input was like give a highikku and GPP and you can see this is the reasoning trace like how the model thought and this is the output Yeah thats alld from my side Thanks a lot。

