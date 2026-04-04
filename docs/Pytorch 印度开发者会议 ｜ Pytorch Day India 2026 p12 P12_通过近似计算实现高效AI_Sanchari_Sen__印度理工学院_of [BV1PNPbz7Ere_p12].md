# Pytorch 印度开发者会议 ｜ Pytorch Day India 2026 p12 P12_通过近似计算实现高效AI_Sanchari_Sen__印度理工学院_of [BV1PNPbz7Ere_p12]

![](img/f75028059208ac8ee4271dc537729d21_0.png)

I'm starting my lab in ISC so I'm going to talk about certain things that I am interested in as exploring as part of my research there and overall I am interested in building systems that can run AI faster and more efficiently and looking at techniques across the hardware software stack for it and in today's talk I am going to briefly talk about one such technique there and it's called App computing。

😊。

![](img/f75028059208ac8ee4271dc537729d21_2.png)

So some background on why I want to talk about it here。 So looking back a little bit。

 starting from 2012 when like Alexnet broke out and cause this kind of a deep learning revolution。

 if we look at how the models have evolved over the years we will see an increasing trend in the compute requirements of AI models and the graph here is trying to illustrate that where the y axis is showing the floating point operations that is required to evaluate a model and the X axis is the evolution in time and the individual points here are really the different deep learning models。

 and as the graph is showing there is clearly an upward slope here。

 and one other thing that comes out from from this graph is how the accuracy has evolved。

 So lighter model lighter color models are really higher accuracy models。

 and what comes out from here is that。😊，Increasing these floating point operations is also kind of tied to better AI models。

 So we were able to go towards better AI models by also increasing their compute demands。😊。

Another related thing that happened in the process was also this increasing memory requirements of the AI models and a similar plot as before here where it's instead of compute it's highlighting the memory requirements and the y axis is showing the model size in terms of number of parameters which is really the weight size of the model and again x axis is the evolution of time and as we see there is a huge increase in the memory demands of these models and one other thing that comes out from this graph is also how this kind of has not been able I mean the increase in hardware。

 the increase in memory on the hardware has not been able to keep up with these demands so there needs to be some new ways of addressing these compute and memory demands of AI models if we want to keep building efficient scalable AI systems。

😊，And that is where approximate computing comes in and as a background。

 this is really a design paradigm that can exploit intrinsic error resilience of certain applications to reduce their computational and memory demands and achieving both performance and energy benefits。

😊，And one example of why we have this error resiliency in AI applications is shown here。

 there are other reasons behind error the resiliency as well。

 but I'm going to illustrate it in the context of say an image recognition neural network model where say you have trained it to classify between a cat and a dog。

 and what we have as the output is really the probability certain of the image being a cat or a dog。

 and the winning probability is really the identified class。😊。

What we observe is if some of these intermediate computations of the model where you're trying to evaluate the neural network are performed incorrectly or with some errors。

 even then we don't see any difference in the overall category that has been produced by the model。

 especially because of this probability probability and thresholding that happens at the end。

 So even though we see differences in the probability of say it being a cat at the end of the day。

 the willing probability still that of a cat。 So you are able to get the same accuracy without I mean even when performing some of the underlying computations in an inaccurate manner。

 And this is what is exploited by approximate computing。😊。

If we look at approximate computing techniques for AI。

 there are various techniques that can be applied to different levels of the hardware software stack all the way from algorithms or the application layer to like the hardware digital logic layer。

And in this talk today I'm going to talk about the techniques grouped into two categories。

 one is more general approximate computing techniques and another is more targeted approximate computing techniques。

😊，Now what do I mean by general approximate computing techniques these are a broad set of techniques that can be applied to almost all types of AI models and by types I mean say convolutional neural networks。

 transformer networks， diusion models etc and examples of this would be quantization and pruning we heard a lot about quantization in the past few talks and I won't be going into as much detail as they went into but this is also lifting it up a little bit to talk about how these are important and why they really help in achieving more efficient AI。

Now， as I said， and as what most of you may already be aware。

 like quantization mean I'm going to talk about what quantization is now typically in the past weights activations errors or any data structures in AI models where stored in more traditional data structures like the I3P 754 format where you would typically use 32 bit to represent a single value and quantization helps represent them in lower than 32 bits to reduce the cost of fetching them from memory and also computing on them。

 so it's kind of addressing both the memory and compute demands of it。

 so basically instead of these 32 bits divided into like s exponent and Mantea bits you you could have say a B float 16 representation which is pretty common right now where you would only use 16 bits to represent these data values and with this you can get like a direct 2x reduction in memory and compute cost and you could also go to more integer。

Presentations and say use an intake value。 And one advantage of integers over floating point is that you can get even higher computational cost benefits because doing an integer multiplication is often less expensive than doing a floating point of computation。

Now， as is obvious， quantization will lead to some kind of a loss as same the same value is not cannot be represented exactly in the lower precision。

 So we are basically taking a range of values and then converting it into or throwing it as a single value。

And the challenges here are in these domains of how do you really come up with techniques that can quantize with minimum impact on model quality。

 and people have looked at novel quantization schemes and formats。 and we， for example。

 have heard about NVF before quite mean in quite detail in the previous talk。

 and that was one of the attempts to also mean， achieve quantization with minimum impact on accuracy。

 especially in the context of LLMs。 I mean they came up I mean relatively recently because of the overall accuracy laws that we were seeing with LLMs。

And one thing that I also want to highlight here and may have also been obvious from previous talks is that not all hardware platforms can natively support these lower precision computations so we have to be careful there like we could also we would also require some hardware software specialization when executing these lower precision AI models like often CPUs may not support the exact Mx format that we discussed before。

 so even if you quantize a model to the NVf before， you may not see the benefits on a CPU。

 so we have to be careful there。 and as part of my research。

 Im interested in looking into this in the context of also more emerging AI models and any possibility of newer quantization schemes or formats that can help in them。

The other general approximate computing that's quite common is this approach of pruning where pruning is really forcing some zero values in the different data structures again。

 say weights， errors or activations in the AI models and this is targeted towards introducing sparsity or really the present I mean some zero values in the process So you could have a very dense matrix。

 I mean， the tensor here could， for example， represent a weight of a particular layer after pruning。

 you could see some of the values become zero。And why is it important Because number one。

 it helps reduce the computational requirements because redundant zero value computations can be skipped。

 So one thing to note is one of the main primitives that we see in these AI models are something called multiply accumulates and that is the operation that I have shown here where you would do like say x times y plus z but this operation really becomes redundant when one of the operations are zero。

 So basically you are able to reduce the computational demands by by introducing this parrssity。😊。

The other thing that happens is that we can also reduce the memory requirements because we can possibly store these sparse data structures in a more compact manner and that can make your memory accesses faster。

So again， similar to quantization， the challenges here are how to prune this different AI models with minimum impact on the model quality and this could involve one or more data structures。

 like how can you do it for say KVc data structures。

 how can you do it for for the weight data structures and there are different challenges in all of their contexts and there are also other challenges that come up when you go beyond the more traditional AI models to more newer AI models。

And now I'm going to shift gears and talk about more targeted approximate computing techniques。

 So basically the general ones are common techniques where you are targeting the data structures that are common across all of these AI models and you are trying to reduce their sizes by quantization or you want to introduce zeroes in them。

 So the overall principle is the same and it can be applied across all AI models。

 but targeted approximate computing techniques kind of identify specific opportunities for approximations in different classes of models based on their unique computational characteristics。

 and I will highlight some examples from my past research here。😊，And basically。

 I'll talk about approximate computing for long， short term memory networks and spiking neural networks。

Long short term memory neural networks were kind of a precursor to today's LLMs and it was briefly mentioned in the speech recognition talk that we had RNNs as one of the initial ways of speech recognition and in this so basically at the end of the day the LSTM networks also processed tokens and you would typically like process one token at a time in the example shown here we have neuron with an approximation level of 0。

5 and the 50 only 50% of the incoming connections are active and only 50% of the outgoing connections are active This is also determined based on on some some weight values based on we would always deactivate lower weightage connections before higher weighttage ones and why does it help because we are propagating spikes only along the active connections and any update along the in。

😊。

![](img/f75028059208ac8ee4271dc537729d21_4.png)

![](img/f75028059208ac8ee4271dc537729d21_5.png)

Conctions are skis， skipped。To to illustrate in an action。

 like when you feed an input to image to to the network。

 we would start off with all neurons at their highest approximation level and as time progresses。

 we would see that there would be some neurons which will be moved to lower approximation levels leading to certain connections being deactivated。

 and this can proceed till you have say just a single active neuron at your output layer which would indicate the winning class or you reach the end of execution and all of this adds up to give 1。

4 to 5。5 x reduction in spikeob ops 1。2 to 3。6 x reduction in energy。

 This was on also an hardware accelerator that was designed for it So I don't have the details here。

 And overall at the time level this was on server time we get like around 1。3 to 3。9 x reduction。😊。

In time。To summarize， approximate computing is an is a promising approach to address the high computational and memory demands of AI models。

 and they can be both general or targeted in nature。

 and some examples of general approximate computing would be quantization and improving。

 which you have probably heard more about。 But then beyond that。

 certain types of AI models can also offer other opportunities for approximations once you truly understand their computational behavior。

 And you can get even more savings in in compute and memory by exploiting them。 Yeah thank you。

 that was I had for today。😊。

![](img/f75028059208ac8ee4271dc537729d21_7.png)

![](img/f75028059208ac8ee4271dc537729d21_8.png)