# Pytorch 印度开发者会议 ｜ Pytorch Day India 2026 p10 P10_通过OpenReg为PyTorch启用新设备_Antoni_Viros_i_Martin__IBM [BV1PNPbz7Ere_p10]

![](img/f423dc49a5214680cd0c458be0df3dd7_0.png)

All right， so hi， I'm Antoni。 I'm from IBM。And。A little of my story before I start start speaking about this。

 I joined IBM about three years ago from Me。 I was with the Pytorch team on my short stay there。

 and I've been still working with Pythtorch and Torch compileile， essentially for the last。Yeah。

 last three years， I guess， and a half。And for the last year or so， I've been working on。

Enabling the IBM spire hardware that Sherian mentioned in the morning。For byythers， right。

 and that's sustained know different approaches in the last year and a half or so。

 but today I'm presenting the newest approach we are dealing with。

 which is you enabling a new device through open registertry。And before I continue。

 I want to make a shout out to everyone in the team。

 There's a lot of people here today in the audience。 And I， you know， I'm just the one'm presenting。

 but。Just the third spire Repo， which is the open source part of this has 23 people working on it。

 And you can see I'm not even the top commuter， not in the first line。

And thiss like also like teams working on LMD， VLM， you know， model Nevin。

 lighting the compiler itself， CICD Pror， communications， car frameworkware diapers。

 And we need all of these people like， no， just making a device doesn't get you like。

Models running on your hardware without a driver， You cannot even like turn on the car， right。

 all these things。 So I want to make， make sure that everyone is feels included in this。All right。

So as far as devices indge， this。Two kinds， right there's into devices that would be like things like the CPU。

 Kuda， MD， and also like the MP， the metal MacBooks， right？Everything else。

 every other device that Tton Pytorch will be an out of2 device。 These are things like， for example。

 the Intelga HUs， the SN MPUs or IBM Torchpi， which is what I'm going to be talking about today。Now。

Okay。All right。Thankfully， in this one not the case， even a year ago。

 there's been a lot of work from the Pythr team on trying to get。😊。

New accerators onboard it as easily as possible， right？

One way that this is done is through these open drech and torcellularator frameworks。Essential。

 Tosator is a set of APIs from Pythtorch。That enable or like help you enable a new device。

 And openre is。And just basically like away for。 So I just grab all these APIs and create an example that uses both Python and C+ plus code to show you exactly how you would create the new device。

 Now， the OpenD device will not actually be running on a GP or on a custom hardware。

 It will run on CPU， right， but it will run our CPU through a path that's not just the Pyth CPU way。

 So that helps me or anyone else trying to enable a new device。😊。

To understand how or what exactly are the API I need to implement， to make sure， you know。

 my device works on Pyth as expected。Now I put the links to the documentation down here。

 both for like To accelerator and like OpenD， you can take a look later and the second link is just the Pythdge source code for OpenD。

 the first link is just the Pythrdge Do for it。But essentially。

 there's four things that a device wagonend has to do。

 One is making sure Pythtorology is aware that the device exists。

And knows how to start the device like you know how to call the drivers， start the runtime。

 make sure that everything is ready to run your code right second。

 it has to allocate the memory of the device， so when you're running your code you need to have tensors。

 the sensortens need to be in your device memory and at some point you may need to move tensors you know your model weights from the CPU like from the drum to the DM of your device and back all that stuff this is also part of the job for these things。

There's also a third thing， which is。Pythch needs to know how to run your device code on your device。

And then finally， as I was saying， you need to know how to transfer the data。Now for IBM spire。

 as I mentioned， we created this torch spire ribbon， I have a giant QR code there。

 if you want to check it out， it's all open source。

And what I'll go through the next slides is just all those14s I mentioned， you know。

 like enabling the device， registering it， turningning ops， allocate memory。

 how do we do this in Trpire？Which is， you know， a little more complex than just open rack because it is an actual hardware that has its quirks。

 So we have to deal with that， right。All right， so what does the United station look like。

 That's what you see on the left of the screen。Very simple。

 there's just two lines you essentially say Pythrch and I'll go through in the middle of what this is。

 but Pythch has something called the dispatcher， so when you run a Madm on Pythrch。

 you say torch Mad of matrix I and matrix B right the dispatcher checks the inputs A and B like this matrix is A and B and says okay matrix A and matrix B are on GPU and they are then sensors。

 therefore I need to run a kla kernel or matrix A a matrix B on CPU and need to run a CPU like manualmal kernel and then it will even more complex things like oh do you have an Intel CPU or an AMD CPU then you can play with a dispatcher to make sure that you are getting the most perform kernel for your thing right？

So Pytorch added this private use one dispatcher key in a sense， that you can change the name for。

 like you can say， okay， dispatcher for private use one。

 we have a new name and you can change that to sppire or NPU or Qa or whatever you want， right？

And then you have to like once you have renamed， you have to register it as well。

 and you have to register it。😊，You have to register the startup up code for it， right。

 like whatever starts the runtime and the drivers for the code。 And that's what。

That looks like it's on the right， right， I haven't。

You know I only put this Python codinging here because I didn't have enough space to put all the C++ code that actually starts the runtime and the drivers。

 It's all on the reportpo， you can check it out， you can follow you know。

 if you look at the C library， the start runtime function you will find it it's like probably 150 lines of C++ code that starts the spire device。

 right？But essentially， that's what this is。 like you have to import the C library that knows how to start the device。

 start it， and then。Whatever else we want to do， like， for example。

 torchpiire includes an inductor plugin， So we're also loading the inductor plugin here。

 Tensorors inspire at a little special， and I also go through what I mean a little special。

 but we have to change what torch tensor means in Py torch a little bit forpire。

 so we also have to like patch the tensor functions in Python when we load torchpiire， right。😊。

All right， what next， let's go to Memorial location。So。P doch implement an allocator interface。

 right there's a function that's allocated and a function that's free。

 and that essentially lets you allocate memory in CPU。

 in GPU or in any device if you implement those interfaces。😊，嗯。

It also integrates seamlessly with a Pythographic collector。

 which means that if you get a tensor and then that tensor gets deleted through Python by a garbage collector。

 then that will call everything that you need to- it will give a signal to your device that you need to delete that。

 right？And in our case， our specific allocator also deals with deals with the uniqueness of the spre memory model by the uniqueness of it。

 I mean， for example， on CPUus， you are most most allocations are aligned to 64 B or 32 B right。

 depending if you have a 32 B CPU or 64 B CPU on NviDdia that is similar。

 you can like align essentially to 16 B or to 8 B depending on like know。

 if you're using tensor cord or not In the smallest allocation you can have is 128 B。😊，Right。

 so we have to deal with that。 And this is where all this dealing with that happens。嗯。

As you will see here， we also have to implement a bunch of functions that let you tensors。

 so the five more important most important ones are these ones like this empty， empty stride， as。

 set and copy from， essentially these that you copy data from the CPU to the AIU and also allocate memory on Aspire device or anywhere else。

And you will see that on C++， which is a this argument in C++。

 you actually have to use private use one， you can adjust use Spire as your device。

Then we go to the dispatcher so as I was saying when you call a function on Pythdge that Pythrdge notice is a Pyth function like Torch a right this is implemented by each device in a particular way right like we will have a coa kernel that runs a we will have a CPU for loop essentially that will run ad for you and Pythron is to find a way to like grab that Python function torch at and send it to the relevant C++ or Python function that implements that right and the way it works is to the dispatcher if you ever want to spend a good like。

Work day， just drilling interesting things。 You can like there's plenty of blog posts into the dispatcher from like the Pyth team。

 explaining how this works。 It's a very complex piece of technology。

 but I think it's pretty cool and ends up running pretty fast。嗯。

What I want to get to here is though is you look at the bottom left。

 you can see how you can just call this storage library implementation and just say， okay。

 I'm implementing the function ad from the namespace8N which is most patterns function in space 8N except for like collectives like things like that well call like multiGBU essentially。

 and then you can call you can say any C++ function that you can write can on your ad right？

So in our case， for us， for example， we have a specific kernel that runs inspirespire and again。

 you can take a look at what that looks like in the source code。

 but then you can essentially just say， okay， when you call，A on spyretensors。

 please call this function and then you need to make sure that whatever you're calling return something that semantically is equivalent to what Pythtor expect you to return。

 right like if you call to judge， you need to make sure that you're actually calling at you could implement a sub function like implement subtraction。

 but then people would complain to you that there is a fact， right。Okay。

A little bit of an side on spire compilation。So。Spiire as a hardware project started。

About seven years ago at this point。So originally like Pyth was not as popular as it is today。

 so the original compiler was built for graph frameworks like TensorFlow and TBM。Now。

 we still use this compiler， right Like the work is already done。

 We don' want to like waste all the hard work from the original lip tool team of which like a lot of people are here today。

 So want to， you know， we want to reuse as much as we can。 So we essentially originally replaced。

Inductor in Pythrch completely like we just dropped inductor and just use this compiler right what we did then was like essentially trace CPU graphs like。

 you know， we would exit the models as if they were in CPU。

 and then we would run them N to n in this compiler that would essentially move all the tensors from the CPU to the spre device。

 run everything there and return the tensors to the CPU before turn them to the user， right。😊。

F issues with this。 One， it's pretty hard to debug because you only can run into end things。

 So you don't have like eager mode to like see if some tensor is think something weird。

 We also depended on Ny to do tensor manipulation。 So essentially。

 the tensor from the CPU unit to like。Get transformed to Numbai tensors。

 And then you need to move Numby tensors to the device。

 And that's good if the D types are supported by Numbai。

 But then things like B flow 16 are not supported。 FP8 is not supported。

 So that created a bunch of features that we had to deal with。

It's also hard to customize behavior because you you are essentially telling Pyth。

 I'm running a CPU graph， so it uses all the optimizations that it has for CPU right。

 but sometimes that's not what we want right like when that change some behavior and you know being takingak a CPU is not cutting it。

So for this second duration of the compiler， we said， O， we won。As everyone else。

 we want Pythch programs to run as fast as possible。 We also need a compiler for Spre programs。

 which we cannot have already， right， And then we also have。

 you know T compile is the most supported way to optimize Pythr programs。So we said， okay。

 can we use all of it， can you use dynamo， AOT dispatcher intertroductor and not just the first two。

 as we were doing before， right？And the answer is， yes， we can with a lot of extensions for inductor。

And。Why inductctor， right， Well， as I was saying， it's the built in compiler。

It's implemented in Python that means that it's a lot easier to get more people to work with Inductor。

It generates both。The runtime code and the device code will generate the kernels for our device。

 But even only not just generate that。 Well also generate the code that runs the kernels for you。

 right， That's interesting because before we had to implement all of that by ourselves。

There's also you know mapping of Pythro jobs into primitive so if you ever take a look at how many operations are defined in Pythch there's a file called native functions that Yao in the Pyth source code if you take a look at that it's like about 40。

000 lines and there's at least 2000 operations defined in there so if you have to write a compiler for each of these 2000 operations you'll be there for years inductor grabs all these functions and decomposes them into simple functions that you can implement a lot easier。

It also will break full models into kernels that you can compile you know either  fu to Earth fuse。

 but you can the nice thing is you can actually pick the level of fusion you want。

 right like you can say， for example， for GPUs，fuse kernels are very useful because。

The launch kernel overhead is usually the limiting factor for inference performance， right。

In our case， that may not be the case， Inpi， for example， we can launch kernels very fast。

 so we can say， okay， we may want to have smaller kernels than what a GPU would want， right？

There's also a bunch of memory optimizations。You can change you know how fast cars low。 sorry。

 how many like tensors I actually allocated a memory versus like precomputed at different points。

You can support symbolic shapes， which is very important for deco other models for little lamps。

 You don't have to deal with pointer arithmetic usually， And also。

 you can plug in backends like I was saying。So what does our plugin look like。

 we basically add a bunch of compiler passes， which is easily done with inductor that optimize our particular memory requirements。

We also change the heuristics of the passes that already exist in inductor so we can do like。

You know， exactly what we want for our device， we also leverage you know most of the inductor code base。

 so if you look at our code base versus like the inductor code base， the inductor itself is like 130。

000 lines of Python while we only have 4000 lines of Python and that let us you know run our own device compilulation in there。

We also have a bunch of documentation in RFcs。 And to give you an idea of what an RSC looked like。

 for example， as I was mentioning， the memory layouts on the。

pire device are kind of weird compared to like GPSUs like you know the usually would say like row major column major。

 these things you like people things that everyone knows， right。

 Inpiire we have something called tiles， which is similar to the concept in Q， but not exactly。

 So know you can read through this RFFC in our repo。

 but essentially we have to know you know we want to contribute these things back to upstream Pyth so that other people that have。

Weird memory requirements can also benefit from our work。And last but not least。

 a very nice thing about using inductor and Torpire by themselves is that you can actually use inductor to run eager mode with your own device right that's a nice thing about keeping everything in the Pyth's ecosystem so you can say okay my implementation for Mo instead of thing a C+ plus like ad hoc function for like MA Mo you can say you know I know Mamal can be compiled through inductor because I implemented it through inductor so I can just compile Mamo and then run the compile Ma Mo as an eager function and then you can cache these things with building caches for inductor and Dynamo and everything and then essentially get like。

Eager mode for free or almost for free。 If you get a compiler that works well for your own device。

And in last minute or so， I will just go through what our objectives are with the torch P Dpo。

 first one is that we want to support the most common 80% operations in Pytorrch。That's important。

 because。You know， most models will use some of these operations。

 And then when a new model comes out， that uses a。I mentioned that Noma has seen before。

 and it's happened a lot lately because there's a lot of exploration in new architectures and everything。

 It will be easier to support them if I support 80%， right。

 like the work you have to do go from 0 to 50 is usually a lot more。

 especially if you can decompose things in like small ops。We also want to support BLM natively。

 like we currently support BLM for SIre， we just have to like run special model implementation。

 special kernels， special code， special compilers， we want to support BLM natively。

 like no need know you can just download BLM， install towards spIre， everything should work。

We also and that's coming out later， but it's coming we want to let people write kernels。

 right like the same way you can write Titon kernels or kuda kernels for GPUs。

 we should be able to write kernels for spire， is that going to be through Tion。

 iss that going to be through something else。I'm not saying yet， but。Essentially， yes。

 we want to let all of you be able to write kernels with our device。Of course。

 we want to contribute back some of the work we're doing for other accelators， like the tile tensors。

And。We also are working on enabling multi deviceevice support at the beginning。

 this is gonna be for inference or we're gonna have PlM to like orMD support where you can run like models with Tensor parallel like context parallel or X parallel in multipire devices multipire devices eventually we also want to support fine tuning which will not require a little more work。

 and if you want to see you all these things I'm seeing here are in our polyromap。

 our polyrom is actually you know in the Github issues in the Torchpi Repo So if you like again this is the QR code for the repo you can just go there and like take a look it's all there。

So thank you very much， this is little for me。

![](img/f423dc49a5214680cd0c458be0df3dd7_2.png)