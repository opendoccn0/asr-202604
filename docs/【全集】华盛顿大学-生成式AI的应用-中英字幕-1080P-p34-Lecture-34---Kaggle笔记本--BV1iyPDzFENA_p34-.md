# 【全集】华盛顿大学-生成式AI的应用-中英字幕-1080P-p34-Lecture-34---Kaggle笔记本--BV1iyPDzFENA_p34-

Let's look at Caggle Notebooks， so you have a CAggle competition that you need to complete for this course。

I very much recommend that you use KaGgle Notes to complete that because otherwise you're going to have to download the data set that you need to complete the current semester's KaGgle Comp and then say re uploadload it into Google Collab。

If coab collab is what we primarily use for this course， so you can see I have Collab Pro here。

We will see more about how to actually run， say an entire large language model inside of a Kaal notebook。

So there's really two ways that you can run the。The actual LLM。

 you can use GPUs and they give you some free GPUs on Keggle。

We'll get more into that when we get into part 8。4。

 where we see that you can actually run the GPU and more importantly。

 the LLM from your GPU enabled notebook。 We're also going to see that you can use a small large language models。

 you would certainly run a small large language model from Caggle。

 but you can run them from your laptop in many cases。

 if you have enough memory so we will look at that and then finally we'll end out this part by looking at the current semesters Cale。

All right， so kgel Notes。 I have a lot of images here that shows you basically how to step through them and do various things。

 realize these are evolving software。 Kaeggel is certainly making improvements to this。

Always refer to the current documentational kggle and realize that this might change from semester to semester。

 if this， if it changes sufficiently， I will certainly re record this video。Now let's look here。

 we're going to go to Kagggel and instead of just showing you my screenshot。

We're going to actually make use of。Kag kaggle notebooks。

 usually you're going to want to go one to a kaggel competition。

 or you can certainly you can certainly just create a notebook entirely ad hoc。

 That would be if you went to code and then you just did new notebook and and you're there。



![](img/43ac5bf013bb0216150e3f23e42d9093_1.png)

![](img/43ac5bf013bb0216150e3f23e42d9093_2.png)

Let's， though， actually go to a competition。I'm going to go to one of the competitions that I created for previous classes。

This is something from applications from just the previous semester。 So we'll look at this one。

 This is where you are trying to guess people's ages。

 So what you're going to do for the current semesters kle， which will be different than this。

 you will get notebooks from you'll get one notebook from me。

 So I will literally give you a solution。

![](img/43ac5bf013bb0216150e3f23e42d9093_4.png)

And the only requirement that you have for the。For the the classes that you somehow extend that solution and and and make it somewhat better。

 Some of you are going to get go way beyond what I give you。

 and you'll be in the top of the leaderboard。 Some of you will willll just get the grade。 And。

 you know， I get it。 There were there are classes that I excelled in。

 and then there's classes where I I just wanted D A and moved on。 So that is。

Or some really hard classes that I just wanted to be and moved on。 Yeah， I was I took a。

I took a class in the law department when I was a young， ambitious master's degree student。

 That's a mistake not to be repeated。All right， so let's， let's say that here。

 like I had given a starter notebook。 So we'll go ahead and open the starter notebook。

 And you can see that basically this is so what I did for this starter。

 and I'll probably do the same thing。 I provided a prompt。Here。

 this is the prompt that I gave to Chat EPT to write this starter notebook。

I will probably give you a similar prompt for。For the current semesters Cale project。

 it depends on the project， but if that makes sense， I will give you this。

 so this shows you really how powerful these large language models are that you can basically just generate your starting position for this。



![](img/43ac5bf013bb0216150e3f23e42d9093_6.png)

![](img/43ac5bf013bb0216150e3f23e42d9093_7.png)

Now。When you get a notebook like this。If you just want to run it， that that， that's great。

 And there's， there's potentially multiple versions。 you're going to want to create。A copy of this。

 So you would do copy and edit this notebook。 And notice that shows kind of a fork in the road。

 You are forking。I'm using GitHub terminology， I'm using source control terminology。

 You're going to copy and edit the notebook。So now you'll see it says fork of charter。

Startter chatbot。Chaet EptT starter。And you can， you can now now if you su save a version。

 don't don't do that lightly because if you save a version。

 it's going to try to run all the code on your thing and it's going to go unresponsive for a bit while you're waiting for that。

 you tend to do that when you're reach important milestones。But now we're just here。

 We are running it。 and you can see the input is that's going to be whatever competition you started it on。

 you're not going to want to mess with that。The output。

Is in that Kaggle working directory so it's going to put a file， probably your submission file。

 whatever files you want to that output directory， and then you can download it or you can actually submit it as your solution and then when you submit it as your solution。

 its going you're going to get a leaderboard rank。That's what that button's for。

 So you can submit this as many times as you want to every time you make a you make a change to it。

 you can submit。 I will probably limit it to like five submissions a day or something like that。

 I don't want people going completely insane and trying to just just get a better and better spot of the leaderboard typically if you're doing that。

 you're going to overfit the leaderboard anyway。Then the sessions options， you can use a P100 GPU。

 that's an older one。We learn a little bit about TPUs in this class if you want to use TPUs。

 go for it。But it's a Google proprietary technology， so I focus mainly on GPUs。This， the two T4s。

Net wise， that's probably more powerful actually than the P100。But keep in mind。

 you have to do custom coding to use two GPUs that doesn't just happen automatically。

So usually I would say go for the P100 unless you're particularly good at writing multi GPU code。

And then you can choose to turn your internet on or off。

So we'll talk more about that when we get to the specific semesters kggle， because basically you。

You'll probably want the internet on because you'll probably， I mean。

 you're going to either reach out to Cha EptT and use it through the API and now realize that costs money。

Or you're going to load a small， large language model into your kle environment and and utilize it。

 in which case you'll then want to。You'll you'll then want to。

TYou'll turn the internet on if you're using external or you will leave it off if you're just running it locally。

And the accelerator， you can also specify as none。Because you only get the accelerator for so much time。

 So if you're just running exploratory data analysis， don't leave the GPU on。

 You only get it for so many， so many minutes。Because it's all free。So now that I've turned it off。

 I can choose to run it。 so I'm going to go into this code block and I'm going to choose run。

 and this is very similar to Jupiter to coabab for Google。

 It's very common and you'll see its session started and it' it's going to download the data so that we've got all of the data and it gets your environment really ready to go。

Then you'll want to make sure you stop your environment when you're done with it so that you're not wasting all of your cycles。

 you use the little power button up here to do that。So it it's running。And by the way， too。

 these Jupiter notebooks， this is kind of the currency of a lot a lot of these like if you're using。

Most of these tools that let you do web based， cloud based， data science machine learning。

 you're using some sort of a notebook， be a Jupiter or a Jupiter lab。Okay。

 now the first time when this runs this does take a little bit， I'm going to just jump through this。

Okay， so that ran。You'll notice too these paths that I have hard coded into here。

 that is where your data set automatically loads。And it's it's going to typically be in the kgle input。

 I just usually when I'm first starting， I will do like the exclamation point Ls and just see basically what is there。

 So we've loaded these CSVs into into that and we can start to continue to run this code and you're basically there in a notebook。

 and you can continue running as you as you set this up You can see some of the the warnings and the red。

 you can't run modern machine learning software and not get some warnings。 I'm kidding， but it's。

Its sort of how it works， and then you can just continue to run this。

You'll want to try to run the sample code that I give you。

 I always give sample code for a kggle competition， because that's how real kgel competitions work。

 The data that you'll get is always completely unique to that semester。

 So we'll get more into how to run a small large language model。

 Both from your laptop in the next part。 And then also in Caggle。

 So thank you for watching this video。 And please subscribe to the channel。

 If this was useful to you。 Give me a like。 Thank you very much for watching。 And。😊。

See you on the next video。

![](img/43ac5bf013bb0216150e3f23e42d9093_9.png)