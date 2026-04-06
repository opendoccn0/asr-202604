# 【全集】华盛顿大学-生成式AI的应用-中英字幕-1080P-p01-Lecture-1---生成式AI应用--BV1iyPDzFENA_p1-

Welcome to T821559 applications of generative artificial intelligence at Washington University in St Louis。

 So this course covers using large language models。

 Age programming really using L chain to develop agent frameworks that you can use to perform a whole host of automation tasks using this amazing new technology of generative AI。

 One important aspect of this class is we do require that you purchase。😊。

Some amount of open AI API credits。 We say to budget for about $100 for the course。

 but I found that in the past， it's usually much less than that。

 just depends on how many times you need to rerun the various assignments to get through it。

 We do focus on open AI just to keep this straightforward。 However， the code uses L chain。

 which abstracts a lot of the different aspects of these。 So you can probably substitute in。

GCP or bedrock， Amazon。Certainly for this， it's just。For the course that I'm leading you through。

I'm going to assumeoo open AI。 Now， this course is offered at Washington University and as a result。

We will use Washington University Technology to actually submit assignments and that kind of thing。

 So if you're going to follow along with this from the internet， which you certainly are able to do。

 you won't be able to get assignments graded or that that sort of thing or any sort of credit for it。

 but all the videos are out there。On my YouTube channel so that you can certainly take a look at those。

 Now， the syllabus is， is here， and we'll look at that in a moment。 But the overall outline。

 and this is a github repository that I'm looking at。 The link is in the description。

 If you're logging in this to through the Washington University large。😊。



![](img/e5580efa93c929ded8503dc47bca410e_1.png)

![](img/e5580efa93c929ded8503dc47bca410e_2.png)

LMS learning management system， then you'll have links directly into it。

 but everything is through GitHub because GitHub is a very good location to store this in。

 so we get into prompt based development， so this is using prompting to actually do your software development。



![](img/e5580efa93c929ded8503dc47bca410e_4.png)

![](img/e5580efa93c929ded8503dc47bca410e_5.png)

So a very important thing the WU asks as professors that we tell you。

To what degree you can use generative AI in a course。 And to what degree is it cheating。

 You can use it for anything in this course。 I mean， I am not going to tell you。

 you can't use Gen AI to write your code for a Gen AI course。 I mean， that would that would be crazy。

 Then we get into large language model。 So just an introduction to them。

 We talk about text generation summarization。 We see how you can send a prompt off to open AI and get a result back。

 Now， we're doing this completely through L chain。 So that abstracts a lot of the differences。

 And you're able to just just send it off and not worry about the。😊。



![](img/e5580efa93c929ded8503dc47bca410e_7.png)

![](img/e5580efa93c929ded8503dc47bca410e_8.png)

Technicalities of the API calling of， say bedrock versus open AI versus versus GCP willll deal a chat in memory。

 Lage language models don't adjust inherently remember things。 They have a really hard time learning。



![](img/e5580efa93c929ded8503dc47bca410e_10.png)

You cannot actually teach the large language model itself really all that much。

 unless you fine tune it。 And even then you're not adding knowledge to it。

 you're more just adjusting its tone。 So that's a very significant difference between our minds in large language models。

 they don't learn， particularly， easily。 This can also be quite good。

 because you can make them forget things really easily。 If you're going to run。

 say something1 thousand times。And you want to see the results of each one from from a fresh flow。

 So we show you how you implement the actual memory so that the chat actually remembers the last thing that you just asked it or how you can persist this and come back to it the next day and carry on the conversation that you were previously having with it。

 Data extraction is a huge usage for。

![](img/e5580efa93c929ded8503dc47bca410e_12.png)

![](img/e5580efa93c929ded8503dc47bca410e_13.png)

Large language models， you can use it to take unstructured data and just go in there and get little bits and pieces out of it that you need。

 This makes it a lot easier than regular expressions and other things to go in and them break it apart。



![](img/e5580efa93c929ded8503dc47bca410e_15.png)

We get into rag。But the need for rag in 2026 is debated。 Certainly， I see frequently ragg is dead。

 long live ragg。But。There's several。Rag is basically you take a lot of data and you break it up into a bunch of chunks。

 and the large language model can go use it as a reference and find the things that it needs。

 That's the closest it has。 sort of there's other ways to do it to learning to remembering things。

 So， if your company has。10，000 pages of policy and you want the large language model have access to it。

 RaG is what you do to accomplish that。One of the ways now。

The input to a large language model can now get to。It can get to around 500 pages coming in。

 so one technique that sometimes is used in place of rag is you just send the whole document right off to the large language model and ask a question based on this 500 page document。

Or what is our process for approving a new？Large language model or something like that。

 Something that's unique to， to the company information。 and it will do it。

 The only problem with sending 500 pages into into an LLM 2 off hand that come front of mine  one is。

But the cost， the token cost， you're going to have this giant token cost every single time that you go through。

 that's not going to be that much it'll probably still be less than a dollar。But you're。

 you're just you're really taxing that large language model。

 whereas Rag would have narrowed it down to just the pieces you need and sent that。

 The other issue is。Large language models， they reason。 You hear a lot of， do they reason。

 do they not reason， Yeah， they they reason certainly in my opinion， at the LLM level。

 and then when you add add a frameworks onto it， they're definitely reasoning。

 maybe not human grade reasoning， but they are reasoning。So what that means is。You， so that， I mean。

 I'm sorry。 the problem that you run into there is the reasoning powers are much greater on the first 16000 tokens on a lot of these large language models。

 So if you're just jamming a whole book in there at it and expecting it to reason on something towards the end。

You might be disappointed。

![](img/e5580efa93c929ded8503dc47bca410e_17.png)

Agents， this is huge。 agentsts are agentic software has taken the world by storm。

 So this is something that they will teach you。 This is basically how you use traditional code together with large language models。

 together with rag together with a lot of different things。

 and you bring the whole thing together into one actual solution。



![](img/e5580efa93c929ded8503dc47bca410e_19.png)

So that's fundamentally what what agents are。 and you get into tools where they can search the web。

 lots of really powerful things。 Then we get into a CAg assignment。

 That's one of the major assignments for this course。 You have 10。



![](img/e5580efa93c929ded8503dc47bca410e_21.png)

![](img/e5580efa93c929ded8503dc47bca410e_22.png)

Programming assignments， do the first 10 modules and then the CAgal assignment。

 that's really the big things。You have a whole new data set that I create each semester for the CAAgal assignment。

So it's always something， something brand new。 you're allowed to use whatever you want to。



![](img/e5580efa93c929ded8503dc47bca410e_24.png)

Get。A top ranking in that。

![](img/e5580efa93c929ded8503dc47bca410e_26.png)

We get into multimodal and text to image。 Multimodal is where you can send things like an image in。

 you can send a picture like you can send a picture of atictact toe board and ask it， hey， who won。

 and it'll tell you and send a picture of a chessboard and say what would be a good good next move for white It it will tell you So these are very useful。

 You can have them actually look at images and they can do amazing things。

 they can O the text on them。 it's quite powerful。 and text to image。

 This is where you just tell it generate an image of an astronaut at the bottom of the ocean planting a flag of whatever country you desire。

 So thats that would be that Stamlit is how you attach basic user interface to this。

 you can put user interfaces in front of your your applications。

 and then the users can interact with them quite effectively。😊。



![](img/e5580efa93c929ded8503dc47bca410e_28.png)

You can also use large language models to generate your streamlit code often enough。

 fineine tuning is when you do actually change the weights of the neural network and you can fine tuneits so that the tone is closer to what you actually want it to be。

 You don't usually use fine tuning to add new information like you wouldn't necessarily use fine tuning to add company information。

 Youll usually use rag or some sort of embedding for that。 Pro engineering。

 This is how you build better and better prompts， speech processing。

 This is how you can take the output。 You can basically just give it text。

 and it will speak for it so you can make your chatbots be truly talking bots because you can also take recordings of speech and get the text from them。

 Then finally we wrap up in the final week of the semester talk about some future directions of technology and end off the Cagal assignment all that sort of thing。



![](img/e5580efa93c929ded8503dc47bca410e_30.png)

![](img/e5580efa93c929ded8503dc47bca410e_31.png)

![](img/e5580efa93c929ded8503dc47bca410e_32.png)

![](img/e5580efa93c929ded8503dc47bca410e_33.png)

![](img/e5580efa93c929ded8503dc47bca410e_34.png)

So that is the course for the semester for whatU students will be。

I'll see you that first Monday and we will I'll take you through all of this and we'll submit the first assignment。

 see how all of that works Thank you for watching and if this useful the so you see all of the various AI topics that I work with Thank you very much。



![](img/e5580efa93c929ded8503dc47bca410e_36.png)