# Pytorch 印度开发者会议 ｜ Pytorch Day India 2026 p13 P13_探索基于瓦片的编程抽象用于KLA的图像处理_Work [BV1PNPbz7Ere_p13]

![](img/65e38b3a862217c40100d038df250006_0.png)

Thank you all thank you very much the organizers for inviting us to be a part of this talk I'm really excited to see many active faces。

 hopefully the caffeine is pumped in。 I know I'm the last talk before the panel and then you all going back home on a Saturday evening I'll try to keep this entertaining right My name is Praip I'm Before I start I really want to acknowledge my lab beds at ACL who really enabled me to be here to talk about some fun explorations that we've been doing with evolving programming language that NVD has release called Kote。

😊。

![](img/65e38b3a862217c40100d038df250006_2.png)

So before I start， I want to have a show of hands， how many of you know what Kla does？😡，Hopefully。

 those who work in Kayle know it， the others。Very few hands， right， O， that's it's pretty typical。

 But what I will do today is， and this is the reason why I set the talk up this way is。

Halfway through the talk， you will realize without you knowing that we have affected your life every day and multiple times today。

If you're not convinced make sure you listen to me if you're not convinced I'll give you a free beer in the evening so we'll first talk today about what is semiconductor process control and that is the process through which we affect your life every day we'll then talk a little bit about the data processing stack that we use in our tools which are actually big machines and finally I'll come to KUile there's enough time on KUile but let's get started so what is semi process control。

😊。

![](img/65e38b3a862217c40100d038df250006_4.png)

![](img/65e38b3a862217c40100d038df250006_5.png)

Many of you are involved in chip design。 I， too， was a chip designer， but。

What we don't realize is when we finish designing the chip and we send the chip to the fab。

 there is a whole world of complexity between that step and you getting the chips back。

On the left side is what a transistor looks like today。

 thats a cartoon of whats called a gate all around transistor which is the building block for the 3 nanometer chip that is used to power my Mac。

 many of the other laptops that you have over there。The cross section of this thing is about。

10 to 20 nms。The cost section of your hair is 10000 nanometers。😡，Think about scale。

What the manufacturers are trying to do is they're trying to draw this or build this。

At about 20 nanoms。And that's just the building block of water transistor is。

 if those of you who study electrical engineering wondering I studied source drain that's all done。

 It's done many years ago， this is what transor looks like today。

 The middle is the building block of 3D9 which is the component that is used to build your NVme all the 128 GB 1 ter phones that you have that is the building block for that it's hard enough to draw it in graphic Imagine drawing that at a cross section of 100 nanoms。

The last one is what's called retical， those of you have done photography。

 that's the negative that is used that into which a circuit is converted before we actually manufacture your chips。

That cross section is around 100 nanometers。 So what I'm talking about basically hopefully convinced that these are fairly complex geometries to build and the complexity is not just in that it' difficult to build。

 It also takes a very long time。 The cartoon here actually shows you the various processes involved in building a single gate all around transcesor。

And this process takes any time between three to six months。

And only after the entire process is done， can you actually electrically test it。

So imagine in the base layer， if I had a mistake， I'm done every single chip。

 every single transistor that I've made will not work。

And that fact that he put up for tens of billions of dollars is not going to be able to produce chips that will work。

 Don't look so grim。 Yeah there help。So what KA actually does is we make what are called process control tools these are big machines about say a quarter of the size of this stage。

 these enable us to identify defects early well before you can electrically test it。

So this is a cyberphyical system， everything that is used to take an image of the wafer while it being manufactured and to process that image is all contained inside this physical system so compared to all of you who build and use those wonderful clouds which wonderful GB 200 chips on some data center。

Our world is very different because everything is physically housed inside。

We use illumination sources in optics， which is a whole plethora of interesting technologies in physics。

 which I will not go into。 They have high speed sensors which collect data at a rate of about 50 gigab per second。

That amounts to about four petabytes in one AR operation。

All Facebook users in the world generate four metates in one day。

 This is one tool in one session generate four pettes。

 and we process all of that data using image data processinging pipelines that are sitting physically inside these machines。

So when I talk about the fact that I run big data， it really mean I run really big data inside this thing。

What do we do with this？😡，We use this to do two things。 We do what's called inspection。

 which is where were actually finding defects。 The images on top are actually scanning electron microscope images。

 The cross section of each of these images is approximately 50 by 15 nanoms Again。

 scale cross section of your hair 10000 nanoms。 This is 50 by 150 nanoms。

 And I'm trying to find a defect like that。If somebody can find the defect in the bottom right corner again beers on me today but it's really intricate problems that we are trying to find on the other hand we also make systems that are called metrology systems。

 what these systems do is using light we actually measure the critical dimensions of a transistor。😊。

Again， when I study electrical engineering and some of you who have gray hair like me or no hair study electrical engineering。

 we would a study that critical dimension is distant between source and brain。

 but today's transistors have something like 25 to 30 critical dimensions that are required to be precise at an angstrom scale for you to have the transistor working correctly。

😊，We use light and imaging technologies to be able to measure these things。

 And it's important to do both of these steps in manufacturing。 because if you can't find the defect。

 you can't fix it。And if you can't measure it， you can't control it。

 And the reason why it's called process control is because manufacturing is actually today an approximate。

Operation you'll see here that the straight lines are not really straight anymore because of quantum effects what's happening is we are manufacturing with light。

 which is a dimensions close to the real dimension you trying to manufacture so when you try to draw a straight line it's sort of jagged。

 but if that jaggedness is within a certain control the function the transistor still works。

 hence our tools do what's called process control。Statistically。

 it's come down to a little bit more math enough marketing material。

What we do on the inspection tools is called an outlier analysis。

So we find the mu on the sigma and we are trying to find outliers，1 sigma，2 Sigma，3 Sigma tools。

 and we've been doing deep learning in this for a long time。

 We couldn't call it deep learning earlier because it was not a fun or a good word to use。

 but now I can say we've been doing deep learning on the metorology side again is still statistical except that instead of measuring sigma my goal here is to really measure mu。

Right I want to find the mean I want to make sure that the mean is within control so that my manufactured devices are actually working correctly now I told you that I'll convince you that I affect every single device that's manufactured。

 we make these machines for literally every step in manufacturing all the way down from unpaed silicon till it comes out on a printed circuit board that can go to ship for electrical testing。

And there are some steps in the process that only Kla makes tools。 And hence。

 literally every single electronic device that's ever been manufactured has been seen by a K。



![](img/65e38b3a862217c40100d038df250006_7.png)

And so my clicker， your phone that you' checking Instagram on， hopefully not。 But if you're doing it。

 it's all being affected by the systems that we've actually put。

 So now let's talk a little bit about data processing and where we actually end up using high performance computing and AI。



![](img/65e38b3a862217c40100d038df250006_9.png)

The processinging stack as I mentioned starts with our optics we use both optical systems that have a wavelength of 200 to 1000 nanoms is from the DUV to an IR space we also have a scanning electron microscope that's much better resolution one nanometer I showed you some images those look really nice nicely what we call as result you can actually see structures but those are really slow we also have high speed sensors that collect the data I'm not going to talk about these two if you want to geek out on this'm happy to chat offline but the data processinging starts with the supercomputers that are sitting inside my tool these are clusters of CPUs and GPUs that collect the data。

We call theseze computers。 These come in with raw inputs。 This is just sensor data coming in， you。

 response at different wavelengths。We then do what's called optical detection。

 This is an example of what the optical image looks like。

 If you're sitting there wondering that my resolution is looking bad。 and hence you can't see it。

 It's actually what it looks like。If I were to take the same image in the scanning electron microscope。

 you can actually see the structures， but my goal is to try and use optical inspection。

 which is about thousand times faster than the same to be able to find the false。

And finally what I want to do is I take these faults out when an optical detection algorithm says there's a fault you go to the same you actually review is that a fault is it not a fault。

 you hopefully said it's a fault and it indeed was a fault and then we give out some information in the form of ato to the process engineers to go improve the process so essentially the workload is very simple take an image process the image give information three steps image processinging you can guess that image processing is something we've been doing for 50 years and today the world of image processinging algorithms are augmented by AI could potentially be used inside our tool。

😡，This looks almost like a textbook chapter or a table of contents for a textbook。

 but it actually is true， the kind of algorithms that we investigate to use in our tools span all the way from the basic machine learning models like random forest in both suggestion looking at autoenrs。

 pixel CNNs， physics space machine learning all of these are algorithms that we investigate to use inside our tools to augment image processinging algorithms that already exist today but I'm not going to talk about this what I will do is to focus a little bit more on the compute today I'll finally get the kupile at that point where when we look at my compute stack at various stages in my compute I use different kind of accelerators。

On the one hand， when I gather inputs coming in from my sensors。

 I'm working in real time or near real time processing。

When I go to my optical detection and I start running detection。

 I'm doinging more batch processinging or throughput to computing。When I go to the same verification。

 I have a few number of structures to actually verify a few sites， a few locations to look at。

 so data is a little more structured， its still batch but it's a little more structured and in each of these steps I use different kinds of accelerators to do my work。

And therefore， when we look at our algorithms， which I shown you earlier。

 the way we guide the deployment of our algorithm is through a model called the speed of light right the speed of light model is a very analytical。

 it a very intuitive model where you take a workload composed of computer operations and memory operations。

😊，We convert that to how much time the operation should take。

 you have to do you know n by compute throughput or end by memory throughput to do the time and depending on whether you are in a latency use case or a throughput use case。

 you compute the speed of light as a sum of tcompiment or as a max of tcompeement。In fact。

 we have tried this metric when compared to many other metrics including the roof line analysis。

 ettera to measure what they expected speed of light as we find this metric to be very powerful。

 it's very basic but it's still very powerful because you are not coloring the speed of light based on the implementation the issue with the roof line analysis is that it's already colored by your implementation so if you did a very poor decomposition you actually predict the roof line to be very poor so this actually guides us a lot better than that so we really start with what we call the speed of light analysis and we say okay we first asked the question if I used what I call a GPU native language which is the lowlel language that's close to the GPU can I actually achieve speed of light performance。

We started here， of course there's been have a lot of work done in the community trying to hope that you can write code and Pythch and get this performance。

 a lot of compiler experts I can see sitting over here who working in this problem but we said let's go to the ground。

 let's go hit the metal and let's look at Kuda， let's look at H。

 let's look at DPC++ and see what is the runtime for the kernel and the total runtime including the transferverses of IO。

 how does that runtime compare to the predicted time which is sequential which is your latency use case。

 or your parallelel which is your throughput use case。

What we found this a paper that we had published in the SIC a couple of years back was that depending on the GPU and the combination of the software and the hardware。

 you actually could get very different runtime characteristics and how close you are to speed of flight。

So this of course led us to believe that it code designing your software and your hardware is a very important abstraction for you to achieve good performance and so we started looking at ways by which we could do close to metal programming close to metal programming is fun but if you look at tors this is just a MaM and that's an equal and coa code of a Ma if you can read the code from the last line you get another beer for me its 185 lines of code to represent three lines of torch code。



![](img/65e38b3a862217c40100d038df250006_11.png)

So this is not something thats sustainable right this is becoming increasingly complex and this is particularly important for us at KA because when we ship tools。

 our tools live in the fab for 10 to 15 years。😊。

![](img/65e38b3a862217c40100d038df250006_13.png)

And we need to pay our engineers to go and debug tools and debug the software for 10 to 15 years。

And if that's the code， they have to debug， I don't think they'll be working for me anymore。

 So I've got to find a better way for me to be able to figure this out。

 So the block based abstraction to us is very exciting because it's actually an abstraction that is sort of midpoint between looking at all the way at the block image level。

 which is what pytorch and other high level models do。😊，Or all the way down to threads。

 which is what a model like Qa does。 The blockload model is particularly exciting because the application engineer is responsible to convert that grid into blocks and the compiler takes care of the problem of taking the blocks and comping them down to the hardware specific workloads。

And on the right side graph， there is a graph from Philip De from the recent Triton conference where he actually was showing that there are now a lot of programming languages that help you write the curve between performance and productivity where on the top left is SAS which is lowle assembly programming for an Nmi GPU bottom right is Ny gives you the best productivity。

 but the worst performance and there are many stops along the way depending on what's interesting for you。

😊，For us， this is particularly exciting because images naturally map to this block based models。

You naturally operate on images in patches and patches have certain constraints and' semantic。

 So images actually work very well。 So we asked two questions。First question。

 can a block based language achieve speed of light for MS mis processingsing models Again。

 we go back to speed of light and say that's what I want to hit。

 Can a block based program help me second， again， since the motivation was to not do that 190 or 160 lines of code kernel。

 can I actually get better， Can I develop easier， Can I maintain it a lot easier。



![](img/65e38b3a862217c40100d038df250006_15.png)

So we looked at different languages here I'm going to be talking about Kutile which is a recent announcement from NVD at GTC this year where they have shown that Kil is a programming model close to Ny here is a simple definition of a softmax。

😊。

![](img/65e38b3a862217c40100d038df250006_17.png)

Colonnel written in Ny where you just take the different areas you do NP dot max n。

 EXP to convert to Kuile is a very simple conversion All you have to do is you introduce a CT dot load to load the tile and CT dot stored to store the tile otherwise KUile has a complete extension of Ny and can be used and it gives you really good performance。

😊，The other interesting part about Ktel that for us was very exciting is that TaiR is actually embedded natively into Cuban for portability right so TaiR becomes a first class citizen similar to PTX as a virtual ISA and the conversion from the TaiR dialect down to SAS is actually handled by an MLR compile。

😊，And the other piece from a kernel developer perspective that we found particularly exciting is that you had the choice of staying at a block level or dropping down to a threat level or coming back to a block level whenever you want so Kile kernels and Qa C++ kernels can call each other This is not yet available in the first drop from what we understand but this is something that we think is will be a very powerful paradigm that Kile brings to the table so we've been evaluating this I'm not going to go into a lot of details given in the interest of time but some of our early ris are very promising so here I'm showing you on the y axis relative performance for different filters compared to the speed of light for that particular filter。

So 1。do means that I hit speed of light， anything less than 1。0 you cannot hit 1。

0 because that's like ultimate you get close but if you cross 10 as a bug in a kernel。

 luck nothing crosses so if you're closer to 100 the better for you for some kernels like2D interpolation we actually get very close to speed of light with coile kernel for different kernels depending on the radius and the implementation sometimes you don't really get there but from an early implementation this is particularly exciting because not only does it get there it also gets there in less than half the lines of code which is particularly the most exciting thing right now on the right side you can actually see the gaus filter which is like a 300 line quota kernel I can write it in less than 100 lines and I can get to close to 80% of perform。

Similarly， the 3 d interpolation， I can get to almost speed of light is about 50% of the lines of code。

So Kal becomes a very interesting angle for you to look at if for example you don't want to write everything down at the kuda or a low level programming language。

 you can write it at a higher level of abstract， block based programming could be exciting much easier to develop and if there's composibility and that you can work between the block level and the threat level you can actually switch between them and that becomes a very powerful paradigm for your years。

A quick couple of notes on the programming experience。

 It's been a very interesting programming experience using Qutile one of the big advantages is that since it's a based indexing。

 I don't have to do all this point automaticrithmetic where we introduce a lot of bugs of course with cloud code and sonnet 4。

544。5 and 4。6 I don't know if that still is applicable whether it makes mistakes but I make mistakes and with array based programming it's a lot easier with Kil。

 one of the big advantages we also see is that hardware constructs like TmaA automatically get mapped and that's a very powerful construct and we can also extract different subtles for easier programmability There's been some challenges and limitations I think some of these may be addressed in the future。

 we have a power of two limitation today it only works on tiles which are power of2。😊。

not all structures of us fit in the power of toolss so that becomes a challenge。

 we'd like to be able to dump this in MLR format and actually look at the MLIR source which is not yet available and the last piece which I don't think that will get released is that the Ter to the Kn compilerrs actually close source that's a close source compiler it helps to know what the transformations actually are to be able to generate better code but that's a limitation。

We have a more detailed talk actually coming up in GTC this year in the interest of time。

 I just want to point you to this。 This is where we'll be giving a little bit more details on both Kutile and what our experience has been in evaluating both Triton and Kutil and how it stacks up against each other So I'm gonna to wrap up hopefully I've convinced you that we've been enabling to push Moore's law and enabling you to put the supercomputers into your hands today pushing Mos law every day。

 Good software hardware codedesan is very crucial。 I've heard this theme already from multiple speakers before me and is something that I've been doing for a while and I think it's a very important thing。

 and Kutile has a block based programming and language looking very exciting for us and looking very promising I also heard a lot about Trion today that's also a very exciting prospect for us overall again。

 thank you all for the opportunity That's all I've got I'll be around if you have any questions。😊。



![](img/65e38b3a862217c40100d038df250006_19.png)