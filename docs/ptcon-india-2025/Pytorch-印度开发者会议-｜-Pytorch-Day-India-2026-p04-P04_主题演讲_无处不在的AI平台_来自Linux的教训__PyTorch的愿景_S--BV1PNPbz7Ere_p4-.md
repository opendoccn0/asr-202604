# Pytorch 印度开发者会议 ｜ Pytorch Day India 2026 p04 P04_主题演讲_无处不在的AI平台_来自Linux的教训__PyTorch的愿景_S [BV1PNPbz7Ere_p4]

Thank you。 Good morning， everyone。 As as Ras said， I actually took on a new role。

 came back to India after six years， literally started。

 and I'm very pleased that my first speaking engagement is， in fact。

 the first pyt conference here in India and Bangalore。

 So I'm very glad that this is how I'm beginning my new role here。

 I wanted to do two things in the next 20 minutes or so three things。 actually。

 One is give you a little bit of history lesson， not a history lesson。

 but a perspective on IBM and open source， because I think it's probably one of the secrets that somehow we haven't really talked about as extensively as we should。

 So I wanted to give you a view of what's been IBM's journey in open source。😊。



![](img/bda243170091a1ee7208b53f4c9969cc_1.png)

Primarily to motivate how a lot of those lessons apply to what's happening with AI。

 So that's sort of one thing I wanted to do。 The second thing I wanted to do was talk a little bit about what were some of the lessons learned from the journey with Linux that is useful to keep in mind evolve the Pytorch ecosystem so that we start to see the same level of adoption and contribution from enterprises that we have seen in Linux。

 I mean， Steve talked about where Linux is today in terms of being the de facto operating system in data centers across the globe。

 And then the third thing I wanted to do is talk a little bit about what IBM has been doing in the Pytch ecosystem in partnership with Redhat。

 So you will see some commonality in what I talk about。

 And then I might dig in a little bit into IBM spire as an example of how we are doubling down in the Pytorch ecosystem。

 So those are the three things I wanted to do as soon as we are able to get some of these charts online So while they wait to bring up the chart。

 maybe I will。😊，I will begin。 So IBM has had a long journey in open source。

 What is probably not known is that our journey actually began with a few IBM engineers deciding to get Linuxux starting to work on the mainframe and power PC。

 That's our Crca，1990。😊，And that's when IBM decided to actually put in a billion dollar investment to help create the the Linuxox Foundation。

I see now。okay。I think we should swap this， swap， please。Awesome。So before talking about IBM。

 maybe I will begin with just one observation。😡，If you have seen software。

 every major inflection point in software technology has had open source not just be a participant。

 but eventually help shape how industry is adopted。

 This has been true from the very beginning from to operating systems to web infrastructure to developer tools to cloud native to now the world of J AI。

 And I see no reason why this is not going to be true for AI and open source for all the reasons that you heard from Steve and we strongly believe in the widespread adoption of AI isn't going to happen unless AI runs in multiple places on multiple platforms。

 sovereign data centers in private data centers on the public cloud supporting a lot of models。

 And I think open has a fundamental role to play to make sure that happens。 Yes， today。

 it's probably true that the world's best models are all close。

 but we know that the dissemination of AI isn't about just the models。 It's about how you connect AI。

😊。

![](img/bda243170091a1ee7208b53f4c9969cc_3.png)

To the rest of the ecosystem and open has a huge role to play。

 And I think this chart is merely to illustrate that we have seen this prove through time and again in every major inflection point in technology。

And I started to talk about IBM's commitment to open source。

 I'm not going to spend time on all of these of these icons。

 but the takeaway is we have had a long history，1999。

 we helped shape the Apache software Foundation 2000 we helped create the Linux Foundation， 2004。

 we were founding members of the Eclipse Foundation and then we are part now of the Pyar Foundation and so on。

 So we have a long history of being part of open source movements supporting them。

 embracing them adopting them and continuing to do that？ Now， why do we do that。

 because there is a point at which you asked what is the philosophy behind a very clear forpro company doing this And I think the Linux journey of IBM actually is quite illustrad So as I said。

 IBM's Linux journey began when a bunch of engineers decided to start porting Linux onto the S3931 with mainframe And it was clear at that point that that was the way to bring modern developer En。

😊，To a very established and legendary environment。 And then we have not stopped。

 So from 2000 to our participation in KVM， Openstack。

 a creation of an open mainframe project to help drive open source ecosystem under the mainframe。

 And now， of course， with IBM and Red Hat together， we are very， very。

 very big in our investments in AI。😊，So now what made this happen。

 Why was it that we were such a big participant in the evolution of Linux。

 What did Linux and the community get right that made it possible for companies like IBM and others to participate。

 And I think there were three big things that are worth calling out。

 And this is sort of the philosophical aspect that I think is important。

 First is Linux was did not try to be the best in everything。

 but it was excelled at giving you consistent and stable hardware abstractions。

 And that was important because what does an enterprise company look for。

 We want to participate in that flywheel， For what a participate in the flywheel， I want to say。

 what is it that I can rely on， which is going to drive more users。

 which is going to have more developer adoption， which is then going to drive more hardware support。

 And I can start to then grow my business through this flywheel。

 That's the first thing Linux got right with consistent and stable hardware abstractions。

 And I think that analogy holds perfectly for the AI。😊，Given what we are seeing happening。

The second thing I think Linux did amazingly well was a stable contract。😊。

Where whether it is a user kernel divide is the stability of the Cisco interface。

 it gave you a layer on top of which as a company you could innovate above or below。

 You could innovate below with best of breed hardware。 Get your things supported。

 and you serve a market。 example is the mainframe。 or the power platform。

 which was serving a very unique market， but could rely on that below。

 And it also allowed you to innovate on top because stability meant that I could develop a rich set of applications in ecosystem。

 same thing is going to be true for AI。 What I think we have the opportunity to do with Pyths is to be that layer that allows innovation below and above and really grow the ecosystem。

 And I think some of the philosophical decision of Linux as a lot to say in this space。

 And the third is a no brainer， but really， really， really important。

 which is Linux did not lose its community drivens stewardship。 And I think that is really。

 really important for corporations to come through。 So I put these three things as examples of。😊。

Sometimes it's easy to miss because it's been around now for a long time that these three principles are very。

 very germane to how we think of the Pyrch ecosystem growing and evolving to get to the same level of adoption and use in the AI world。

Now， at IBM， and I want to talk a little bit about our AI strategy and what weve been doing here and why Pyage is so central to our strategy。

 But I want to begin first with the fact that we have an open sourcebased approach across all layers of enterprise AI from infrastructure like IBMs where I'm going to talk about to platform to our data layer and to agent middleware。

 Obviously， things are more frothy， higher up the staff because we are very early in this game。

 But we are committed and what you see listed are all the open source projects in which we have made very intentional and strategic bets and investment。

 And our point is that we intend to embrace these communities work in these communities contribute and shape these communities and are very clear how then we are able to add value from a commercial software offering The value comes from obviously the serviceability to security。

 the integration， the governance and all of the value we are able to bring on top。

 So that's sort of a highle view of how open。😊，Central to IBM's enterprise AI strategy。Now。

 from a platform perspective。These are the projects that we have begun we have been investing in over the last three to four years with a very intentional strategy and this one is really in partnership with Red Hat。

 IBM and Red Hat together， we have been focused on on these four areas just to give out a few examples of how we got started in Pytorch our journey in Pytorch began with as we started building inside IBM research both our own models developing models for our products starting to get onto our platforms robust training。

 efficient tuning etc。 and a few areas where we began we started to work with the Pytorch compile team and we were one of the earliest adopters to start to use it for inferencing our teams and IBM research contributed a lot to the validation of efficient FPA training。

 the team based on our own internal experiences contributed large scale stateful data loaded to the Pytch community and very。

 very soon it was。😊，Clear to us that this was going to be core to our overall platform strategy。

 Of course， Steve already talked about VL LM with Red Hat now， the largest enterprise contributor。

 and we continue to drive innovation。 Some of the examples between IBM and Red Ha that we've been putting into the community is support for new model architectures。

 We contributed Kvc enablement inferenceency speedups for Maba to sell architectures。

 and then we continue to work with other partners。 We worked with AMD， for example。

 to help drive new kernels on their AM D GPUus using open AI Triton。😊，So Pytorch， VLLM。

 Huging F and Tritan are four projects today in which we are deeply entrenched。

 and we are very happy to be part of shaping the evolution of these projects and the associated ecosystem。

And Steve already talked about LLMD， so I'm not going to spend time on this。

 but we also are founding members of this layer on top。

 which is attempting to solve a real distributed inference problem and solveved problems of scheduling and resource management because we know that eventually inference isn't going to be about inferluencing a single model is going to be inferencing a collection of models where different properties and types and how to do that efficiently and effectively is I think a big space we're very pleased of course。

 that were able to do this in an open community with a marquee set of partners and certainly the growth of this project in the first six to nine months gives us a lot of comfort that this is a space that we have continued opportunity for open innovation。

So I want to now bring this back to what and the way I want to tell the story is think about this。

 we are talking about bringing bleeding edge technology in AI to probably the world's most established and legendary platform。

 And my argument to you is this marriage of bleeding edge technology where a legendary platform would not be possible without open at the heart of this。

 That's the takeaway that I want to leave with you。 Now。

 what is this legendary platform that I'm talking about。 I should do an introduction。

 because I suspect in this room myself included probably 100% of us were are not born when this platform was first created。

But it's a platform that survives today has upgraded itself。

 Every generation of technology continues to serve 70% of the world's transactions。

 including several executed in this country and has a TCO value proposition for this class of workloads that is yet to be matched by anything that has come thereafter。

 That is why today， the last few generations of the mainframe， the Z16 and the Z 17。

 have had their best years ever in terms of almost every financial metric we can think of。😊。

So it tells you that when you build enduring technology， it's very， very hard to shake it out。

 it continues to have value。 But what was clear to us。

 as we have seen in every generation is to this very enduring platform there was a demand for AI workload and we didn't get that quickly。

 we didn't jump on the AI ship on the mainframe right away。

 but we were starting to hear from our clients the fact that they wanted to run more and more machine learning models at scale。

 they wanted run machine learning models init of transactions while preserving high latency requirements。

 they wanted to now start to do bigger models in G AI。

 they wanted to do a combination of machine learning and LLms on the mainframe and it had to be done with low latency and in the secure enclave of the mainframe because it was going to be operating on sensitive data。

 So that's when we began this exercise of really bringing AI to the mainframe in a big way。

 we built us IBM sp accelerator。 and of course here。😊，In the audience。

 there are several people from IBM who can tell you a lot more about the accelerator。

 but we focused on making this work for the workloads that are going run on the mainframe。

 The goal of this accelerator wasn't initially to run every model out there in every configuration。

 It was for what we knew our clients wanted to do。 The other important design point in addition to power efficiency was the ability to grow this by customer scale and requirement。

 You can start with 8 cards per dryer， but you can go up to 192 cards over time。

 you fit and size it So you know what you're doing for the workload you care about。

 But what's most important for this community， is that the accelerator is connected up to the applications with a fully open source based stack based on Itoch。

 and we are able to leverage the investments in Pytch and VlLM so that the development experience。

 even though it is on a very specialized platform is no different from the development experience of every other AI developer out there who learns to work with Pytch。

😊，And we started doing this work by first building our own products on the mainframe that actually leverage this chip。

 So the first two products that deeply leverage spire are Wasonex assistant for Z。

 which is an assistant system that helps you maintain and troubleshoot and manage the mainframe and then a code assistant for Z。

 which， of course， addresses the unique programming languages that run such as Cobal and others that run on the mainframe。

 So our first two products themselves where sort of the guinea pigs for us to understand what is the opportunity to deeply optimized across application software compilers。

 open source and the hardware to really get the best performance and out for the workloads that we care about。

😊，And the journey that we are on is actually to get now deeper into Pytorch。 At this level。

 we were primarily leveraging the Pytorch stack for inference in serving。😊，Currently。

 our focus is certainly on inference because that's the primary workload we see happening on the mainframe。

 over time， maybe there is opportunity for select fine tuning。

 but we certainly do not see large scale training happening。

 So we're really designing our accelerator on our investments for that focus。

 And what we are actually looking to do is to double down a lot more to have our compiler be embrace much more of the Pytor ecosystem。

 So I'm not going to go down into the details， but the strategic decision we made was we want to have this spyre compiler work a lot more leveraging the dynamo and the inductor pieces in the Pytor ecosystem。

 That's why you see now both from IBM and Red Hat。 we're doubling down on evolving the dynamo and inductor ecosystem。

 And Steve mentioned the openre project really motivated by our recognition that we needed to make it easy for us to do the innovation that we needed to do on the hardware。

 but leverage open source。😊，InA big way for much of the compiler stack。What are the benefits。

 And this is where this is sort of open source at its best As a company。

 we get the benefit that we are going to leverage all of the work in the open with respect to model architecture support。

 other optimizations， we naturally inherit that。 But in return。

 what we're able to contribute to ecosystem is better support for dataflow accelerators。

 The IBM spre is fundamentally a dataflow design。 And so one of the things we are contributing back is making this ecosystem more ready for dataflow accelerators that now allows other accelerators to benefit from the work that is happening here。

 So I think this sort of journey is illustrative of how the world of enterprise great commercial software。

 the world of enterprise great commercial hardware and the world of open source can actually work together in a very。

 very powerful way。 I think our journey with Linuxux I gave as an example of we saw those three layers planning。

 IBM as a company， even prior to the Red hatt acquisition。

 but even more so with our Red Ha acquisition。😊，Benefited a lot from our open source investment。

 We were able to innovate below in our hardware， innovate above in our application space。

 And we are very， very convinced that that philosophy is going to play out in the AI world in exactly the same way。

 What's happening with the mainframe is just one example。

 But we certainly see this approach of having an open core layer。

 In some respects building an operating system for AI。 I think that is sort of the easiest way。

 I think I would summarize this。 What we should think of what us building through the Pytch ecosystem is the operating system for AI with the Pytch and ecosystem projects really as a central nervous system of this operating system。

 And if we build this right， I think we are going to see probably everything that happened in Linux and more happening above and below。

 So with that thank you for your time and hope you have a wonderful rest of the day。😊。



![](img/bda243170091a1ee7208b53f4c9969cc_5.png)