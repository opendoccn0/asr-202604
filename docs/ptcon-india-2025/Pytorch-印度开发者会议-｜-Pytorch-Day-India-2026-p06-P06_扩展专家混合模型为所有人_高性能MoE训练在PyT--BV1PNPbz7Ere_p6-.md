# Pytorch 印度开发者会议 ｜ Pytorch Day India 2026 p06 P06_扩展专家混合模型为所有人_高性能MoE训练在PyT [BV1PNPbz7Ere_p6]

![](img/ad535039017ae67c6b079c15ee2c91fa_0.png)

Thank you so much。 Hi everyone。 Good afternoon。 Hope everyone had good lunch。

 So broadly what we're gonna do today and what I really want that after this session。

 what everybody takes away is at least some fundamentals of how do you go about training these mixture of expert style models and and there are generally different challenges that we see while training these models And the way I want to sort of segregate this topic is to sort of bucketize the software framework that's required to do both pretraining and post training。

So if you look at the pre training side of things， you see that the most important factor that people generally care about for training these M E style models。

 one is performance。 second is。To ensure that the models don't collapse well training。

 And third is to make sure that。You， as a user， have the ability to customize。

The entire training loop。 So what we have done is we have two broad frameworks for training M O E style models。

The first one is called as megatron bridge which is again built on top of Pythtch and broadly megatron bridge is for those kind of users who want to do training at extreme scale。

 broadly what we are talking about is 2004，08000 GPUs but if youre like a user where you don't want to train it at such large scale and prefer to stay in the you know hugging face ecosystem or are more familiar with the hugging face APIs。

 there is a second framework called as auto model。Which， again， is purely based on Pytch。

 but then it gives you more API experience to that of hugging face and transformers。

So what's an MOE model？All the models that you see today that are coming out are generally tending towards this direction of mixture of experts。

 So the way to visualize this in simplistic words is that in a transformer model we're used to see these dense style models like Lamas of the world。

 you simply replace the feet forward layer with a M E layer。

 Now what is this M E layer that we are talking about。 So the way to visualize an M E layer is。

To think about two smaller components， one is a router and the second one are smaller feed forward networks are also called as experts broadly the task of the router is to run learn a distribution or probability distribution。

And as soon as it receives some to tokens， it needs to figure out that to which router should it route that particular token to。

So you have a router， and then you have n number of smaller experts。So typically， if you look at it。

 the both of these hyperpar are。Tuneable， that means you can decide how many。

Rooutrs do you want inside an ME layer as well as you have the ability to decide how big or small you want these routers to be now the advantage over dense models of these ME model is one you get the ability to have more parameters。

And。The best part is that you don't really need to activate all those parameters while inference。

 you can only activate few experts that basically helps you to make sure that your inference compute budget is much less。

Now， the next question is， why is M O E model training a little hard。

And the way to visualize this is bucketing it into these three different categories。

 The first category is that many of these ME models are quite large in nature。

 that means you need to figure out that if I have such a large model with so many experts and I have so many GPUs。

 how do I kind of distribute this model efficiently across all those GPUs to get maximum flops。

And hence， you need to think about model parallelism。

 So there are all these different kind of model parallelism strategies that you will see。

Like expert parallel， pipeline parallel， context parallel， FSDP and tensor parallel。Broadly。

 the one that is very interesting in case of M E is the expert parallel because the expert parallel kind of decides how do you distribute the experts across the GPs。

 So let's take a simplistic example。 say if you have 1，28 experts in a single M E layer。

 and your expert parallel size is say 8。 That means on each GPU。

 you will have homing number of experts。 It basically becomes。😊，The total export。

 which is 128 divided by your EG size。So expert parallel is extremely important。

 and we are seeing this strength where as these models start becoming more sparse。

 that means it has lot of experts， you want to make sure that you are able to effectively distribute these experts across multiple GPs。

 the next kind of parallelism that's important in this case is pipeline parallelism where you kind of take this large M model。

 say of。4 pillars。 And now the way you want to sort of。

Distribute the model is you want to split the number of layers of the model across different pipelines。

 so say if you have a 40 layerered MOE model and if you set a pipeline parallel of two。

 your first set of GPUs will have 20 layers and the next set of GPUs will have the other2 layers。

Similarly， when you have extremely long context。Context parallelism extremely becomes important because it splits the sequence length by the context parallel dimension。

And then you have FSDP， which is fully sharded data parallel with sort of shards。

 all your model weights， gradients and optimizer states across GPUs。

The second fundamental challenge is the routing and dispatching overhead that means because you have so many MOE experts across multiple GPUs。

 you want to make sure that as soon as you you know each router once they get these experts you want to make sure that you are effectively able to route the tokens across all those experts and hence you do end up doing a lot of communication like all to all communication。

And second is that because these experts receive only a partial input。

 the overall gem efficiency also decreases a lot and hence in order to address some of these challenges we use these three kind of combinations of optimization one called as MOE permute fusion。

 second is router fusion and third is MOE group gem broadly the goal of group gem is to make sure that as you have multiple MOE blocks on a single GPU。

 instead of performing gem operation on single these MOE blocks。

 you are able to now do one kernel which runs in gem operation across the whole MOE block。

And third problem is the routing imbalance problem that means when you are training these models many times you will see that the tokens start getting dispersed only to few select experts because of which instead of all the experts which are available。

 there are only few experts that are sort of contributing to the final output which causes a disbalance。

Now， what I'm going to talk about is the auto model framework and how we have sort of integrated many of these optimization inside this auto model framework。

So broadly what is auto model Auto model is a Pythage de ten native framework that allows you to use all those model parallel techniques that I broadly talked about and it also helps you to do pretrain and post training of these LLM and VLM models the whole code base is very much yal driven that means you can。

Change these hyperpar of your con directly through Yaml configuration。

 What we have additionally done is that we have also integrate many of these custom kernels from transformer engine and。

DPP to make sure that the performance of the model training is and you achieve good MFU。So broadly。

 let me talk a bit about and show you a small demo of how does the。



![](img/ad535039017ae67c6b079c15ee2c91fa_2.png)

Auto framework look like。Okay。So you can see here what I have is three simple files。

 one is tokenizer do S， this tokenizer dot S file basically takes a simple JN and will convert this JN file into an IDX bin format。

In this case， I've already created the I X bin files。 So now I'll just show you the。

When 3B config so here you can broadly see that this configuration file has all the important parameters of doing distributed training like your TP size。

 CP size， PP and EP and others。You also have auto pipeline capability that means instead of you having to manually decide that how many layers should be in each of these pipelines。

 the auto pipeline will automatically do that for you。Then you have the entire model definition。 Now。

 in this model definition， what we are doing is we are。

callling kernels from Transer Engine for attention Line and RMS norm blocks。

 and we are also leveraging deep EP， which is a really highly optimized dispatcher library from Deepse。

Below this what you have is your simple loss function and data set functions。

 in this case Im just using mock data， and then you have your optimizer and scheduler hyperbar。

So what I'm doing now is that I'm simply running。Simple pretraining job on this data set。

It'll take probably a few seconds to start this job。As you can see。

 all the hyper parameters would get rendered out here。hich is quite easy to visualize。

 And as you can see the training has now started。 you can see that the power consumption is pretty high。

 That means you are getting pretty good amount of flops out of your GPs。

So this is a very simplistic way of running MOE models as you can see it's fully very simple。

 it is configurable through these Yal files and you can directly use To to start the workload。😊。

So anybody who is getting started with M O E models， they can， you know， easily。

Take a pre MOE model and start with a workflows using the auto model。



![](img/ad535039017ae67c6b079c15ee2c91fa_4.png)

The next important thing is how do you decide and how do you maximize the performance so there are certain important things that we should take into consideration so the first question is how do you decide what should be your expert parallel size so generally you want to make sure that if you have a model which is small enough you should ideally keep your expert parallel within a node that means if if you have an eightway system you want to make sure that your EP size is less than8。

So in this case with  when330b model， we have about 128 experts and our EB size were going to keep it to it。

 If you move it to 16， what will end up happening is that you will go beyond the unviding domain。

 which is across two nodes and your overall communication for expert parallel will increase which will lower down your T flops。

So ideally， the best practice is that if you have a small model。

 always keep your E P within the unveing domain。If you have big models， say like beefse and others。

And you want to keep your EP greater than 8 like 1630 to 64。 in that case。

 you should always make sure that you are also activating the 1 F1 B pipeline parallelism overlap so that。

Your communication and compute are getting overlapped because of which you will not see these kind of pipelining bubbles happening。

These are some numbers across different model architectures while you are running it with auto model and as you can see we have tried it all the way till about 000 GPUs。

 but there will be situations where probably you want to scale beyond 000 GPUs。

 you want to probably run it on 2000 or 4000 scale。At that point of time。

It' is more advisable to move to this framework called as megatron rich。

 so megatron Ri is basically an extension where what we have really done is we have brought out all the parallelisms that were existingly there in the auto model but then we have an entire megatron core codeways that enables you to do。

More perform distributed training。 So I'll show you workflow also for that。



![](img/ad535039017ae67c6b079c15ee2c91fa_6.png)

So for also megaron bridge， the workflow is quite straightforward。

 you can see that I'm simply calling this pretrain dot pfi and this Btrain dot pe essentially。

Reads a config file here。Which is this custom Yaml file。 So in this custom Yal file。

 you do have all the different hyperpar associated with the trainer， the model itself。 Now， again。

 this might be more sophisticated than the auto model in terms of all the hyperpar that are available。

 But then it allows you to be more nuanced and more specific in。The things that you want to do。

 So there are a lot of there are quite few advantages。 Additionallyly。

 Let me show you some interesting plots。

![](img/ad535039017ae67c6b079c15ee2c91fa_8.png)

So I just start this run， as well。

![](img/ad535039017ae67c6b079c15ee2c91fa_10.png)

![](img/ad535039017ae67c6b079c15ee2c91fa_11.png)

So if you look at this 1 D B plot now again， have not done it extensively but you can broadly see that there are a lot of these plots like COx balancing loss。

 This is an extremely important loss when you're training mos。

 ideally you want to make sure that when you're training mixture of expert models。

 the value of the COx loss is somewhere near to one。 if this value becomes greater than one。

 say like 1。11。2 or 1。3 that means your experts are getting。

Your experts are not balanced that means there are only few experts that are participating in the forward pass so having a very detailed nuance of what is the CX loss value across all the layers is another important thing so you can see here that there are a lot of these plots that that tells you what is your load balancing loss across all the different layers in your model。

Another important thing while training these models is to look at L2 grad norms。

 this is extremely important because when you train it at such large scale。

 you will see that if your training starts diverging you will figure out why is it diverging from these grad norms。

Genenterally， what we have seen is that there are certain layers that will start。

NowW whosese gradum will start increasing because of which there are high chances that your training run might diverge。

So here what we have is we have the gradnos getting printed across all the different layers in your model。

So all these plots are very helpful to sort of visualize the dynamics of your model training。



![](img/ad535039017ae67c6b079c15ee2c91fa_13.png)

Okay。Yeah， so as you can see the training has started here and roughly for this custom model we are getting several around 364 T flops for GP。

 Now again， this model is quite small and it's an M E model and hence we are not seeing very large numbers。

 but I'll also show you some equivalent numbers for dense models。嗯是。

So in the new Blackwill architecture you have the ability to sort of also use low precision for doing pre training runs as well as post training in this case what I've done is I've just taken a Lama model。

And the first thing that we do is that we are trying to run it with BF16。

 and as you can see with BF16， roughly we are able to achieve about 1，000 tariff lops per GP。

And again， even running this is quite straightforward。

 that means all you need to do is just set your pretraining convict， that means micro bad size。

 global bad size and other parameters， rest all the details about the model architecture optimizations are already part of the recipe that I'm calling here。

 which is the Lama 318B pretraining recipe。If you want to try out with the MX FPA8 precision type。

 you can simply modify the config dotm precision config and you can replace it with BF16 with MX FPA8 mixed。

 once once you add this flag， then you can broadly see that the overall performance。Goes from。1。

1 K T flops。All the way to 1。5 K T flops， which is roughly about 30 to 35% more。

And when you scale that to NVFP4 you will broadly see that the performance further increases to about 1。

7000 T flops， which is 1700 T flops， so again， this is the next set of things that we are basically seeing is that people are now using low precision recipes for even doing pretrain for these ME style models。

So。Yeah， that's， that's all I had。

![](img/ad535039017ae67c6b079c15ee2c91fa_15.png)