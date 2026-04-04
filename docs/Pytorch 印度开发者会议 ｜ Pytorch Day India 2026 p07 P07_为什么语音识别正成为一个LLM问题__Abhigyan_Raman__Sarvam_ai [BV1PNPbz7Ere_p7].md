# Pytorch 印度开发者会议 ｜ Pytorch Day India 2026 p07 P07_为什么语音识别正成为一个LLM问题__Abhigyan_Raman__Sarvam_ai [BV1PNPbz7Ere_p7]

![](img/5cefb5d9aa92944f7b2c3b5bdb71add7_0.png)

![](img/5cefb5d9aa92944f7b2c3b5bdb71add7_1.png)

Hey， hi， folks， so。So I'm a fulltime data janitor at Sm before that I was at A for Paristh and before that in college and some couple of stints。

 I've been doing data work I would say for last almost 10 years。

 quite seriously and sometimes building models。And why do I choose to say like this because data is what I have observed in the last 10 years scales very well。

 model is something which of course new ideas come new architecture come。

 but when you are a data janitor you have so much things。

 so much scope to just experiment experience how you can curate more and larger scale data。😊。

And interesting data， if what doesn't scale eventually dies。

 So this is true for any civilization as per K theshev law。 And it's， I think。

 true for all the AI things that are happening。😊，So I'll talk so keeping that scaling aspect in mind I'll divide this speech recognition as a problem into three eras。

 One is the precal error and the actually two eras。

 the LLM error and there is a transcription error when people were trying to figure out how do you scale the architecture。

 how do you scale the data well So in the pre-caling era which I am not gonna talk a lot。

 but it's not very old， by the way， it's just five or six years when we were doing things like Dgram things like ctC R Nt like models。

 which were fairly small selfcontain did one task which is just transcription quite well。

 but it didn't do a whole bunch of things， and you have to add different components to make it work For example。

 you had statistical LM module to make it really the transcription look good。

 there was a normalization module punctuation LD speaker So it was like k of all the different component in order to make it work which made the system。

😊，FraileSo then came the transition era where we realized that， okay。

 you can scale the data and there are architectures which can support scaling data。

 which means you can do better generalization。 we can do multitask。 you can have multiple languages。

 But on the model side， of course， there are bigger models We to vector to was theres still hundreds of millions of parameter。

 not billions of parameter。 Whis was one of the drop the pivotal movement， which came。

 which showed that。😊，You can scale the model。 You can scale these data。

 and you can achieve generalizability across different task within a single model。 But still。

 you can see that the theme here is scaling。 Still， we have not entered the L L M error。

 So what is the LL M error。😊，During I mean， once this GP wave flow。

 we realized that LLM are generalized models。 it has some understanding of the world。

 and it fairly scales well with what kind of task you give。

 So basically prompt engineering and all became started becoming popular。

 So this is the era when it's very recent when people realize that really you can scale data to order tens of millions of hours from1 hundred0000 hours。

 the LLM component， which is your brain， sits as the decoder， it remains the same。

 And if you are able to get generalized behavior。 Since LLM is what is powering the intelligence。

 you can basically add this modality on top of your LLM。

 and you can basically do everything which an LLM does。😊，So this is a story in short。

 I'll quickly go through a little bit more details。 I mean， I'm dividing into more phases here。

 the dark ages when it was 10 years back when I started doing speech recognition。

 when we have to hander out features， there were different models， it's a system of systems。

 And if anything， any one piece broke， the entire chain broke。😊，Then came the first revolution。

 which is the frame prediction models。 This is when end to end deep learning started taking shape。

 We have to work to conform still they are very relevant。 There are small， efficient， focused models。

 Theyre extremely relevant， but there are still issues。

 And one of the issues is that you still need some external modules to really make it work in production systems。

😊，The pivotal moment came in 2021， I think 2018， sorry。

 when whisper was released and the paradigm shifted because the first time。

 roughly 700000 hours of noisy， diverse data。 pseudo labelbeled。 It was trained on that。

 we realized that speech can be treated as tokens， you can do multiple task and。😊。

Autoregressive model， the trait of having a generative model instead of a frame prediction model actually works。

 It does not hallucinate in the It does hallucinate sometimes。

 but people realize that the hallucination is actually a feature than a bug。😊，So the。

 the adoption of whispers still till date is very high because of the first model。

 which was generalizable。 It was the first audio condition LLM， as we call it。😊。

But then the moment this was very clear that audio can reiterateerate just as a token。

 you can have a very strong LLM decoder。 You can have a projector space which takes the audio features and projects into the same vector space as text。

 and then you can do basically any task。 You can summarize， you can do diization。

 you can ask general questions all through the audio modality。😊。

So I quickly go through architecturally how it shaped so it started with something like there is a encode block。

 This is a traditional so this is still end end ASR this is still relevant but here you see that there is the encoder which is the main powering thing。

 decoder is a thin layer it's usually a one layer multilayer perseron and you do framewise prediction so you have this input audio you divide it into frames and every frame will have corresponding prediction so it's a very deterministic system which works when you can see the disadvantage here。

 it doesn't have full context or it doesn't have the kind of it's not a generative model it's a discriminative model but it used to work really well and still does。

😊，Then came this slight different。 If you look at what what change happened from frame prediction model to autoregressive model。

 the decota became autoregressive。😊，So encoder is still more or less the same。

 It's a non causal encoder system。 But now you have a decoder。

 which is completely transformer autoregressive decoder。

 And you have a cross attention layer connecting both。

So now what happens is you pass all the input audios。The internal， you don't predict anything。

 you just pass the cross attention from from the encodeder side to the decoder side。

 and that captures the acoustic features to the decoder side。😊。

So you basically input the audio and there is a concept of the prefix where you actually give certain commands。

 initially it was just very few set of things that it can do and it was past as special tokens。

 for example， here transcribe language is past English start of token and some time until this is something that you force it。

 So you force that you have to follow this path and then it starts generating So if the audio was the quick brown f the first time you generate the the which goes back into the model and next token is quick and like this you progress。

😊，So this was the fundamental shift in how we used to do speech recognition。 And honestly。

 for the first time， people realized that you can think of ASR more as a language problem than a linguistic problem。

 So basically， your conditioning your LLM。 In this case， back then。

 LLM was not a term that was still introduced。 So your decoder。

 which is actually a language model with an encoder。

 and you can keep sampling from this distribution。😊，So the next step， the next step is， of course。

 there is one interesting kind of limitation of this system that you have to use a cross attention layer。

 So the encoder， it encodes the audio in the cross attention Kv values and of course。

 self attention values and that is what then you start decoding but if you want a system which is which can work with the modern LLM。

 you don't want to inject cross attention into the into the decoder layers。

 So that's why you come up with an architecture where you pass audio through an encoder。

 you get the audio embeddings and this also you can see that it generalizes because it can you can go up to any length of the audio size you break it into chunks here 30 minutes30 seconds chunks it's broken into 30 seconds chunks it is passed through the audio encoder。

 you get the embeddings。😊，All the different audio chunks。 you concatenate it。

 and then you pass it through this module， which is the crux of audio LLM。

 which is the adapter module， which transfer your audio embeddings from the audio space to the text token space。

 and then this is passed as a generic token to the model。

 So the audio features coming out from the adapter layer goes into is concatenated with whatever prompt you want to give。

 Again， the model， the text model is very good at understanding the prompt。

 So if the audio features is now aligned in the same space。

 you can basically use the same prompting strategy and feed into the LLM directly。😊。

So the audio features concatened with the text feature of please transcribe。

 You start getting the transcription。 It's still auto aggressive in the decoder side。

 but you see the difference。😊，So little bit I'll reflect here what is happening。 Of course。

 broadly we understand that there is audio which is being encoded。

 there is a adapter layer which transfers it into the same space as the text space and there is LLM。

 but the component is adapter layer， although it's thin。

 is the this is a component that requires most amount of training and。😊。

When I come to the training part， I'll explain that what actually goes on behind the scenes because although these may be two layered linear layers or few layers of con layer or transformal layers。

 but this is where encoder and the adapter together works to just make sure that your LLM is not shifted because of adding audio complexity。

😊，There was one interesting 26 last two months， I have been observing。

 and I've been part of some of these changes through Serm that audio LLMs are great。

 They can do general LLM stuff， but they do sometimes hallucinate when you want to do very precise task。

 speech recognition is a very precise task。 You want frame level prediction generally。

 but you also want it to understand the context。 Under the knowledge of the world。

 Sometimes you are speaking some entities。 you want it to capture it accurately。😊。

But sometimes it fails。 And in fact， that's why these audio LLM are further fine tune to specialize for ASR task。

And this is a statement from Coin 3 ASR paper， which came out last week which says that general audio elementss are too creative。

 They hallucinate content and you can jailbreak the system that isn't there and struggle with some specific things like timestamp alignment and speaker diization。

 etc。 Even today， the Gemini 3 pro or the other frontier models struggle with timestamp alignment。

 So how do you really make it work， make it excel with with such precise task。😊。

So we have seen recently this shift happening that there are specialized ASRL Lms where you take the audio L and make it work for specific defined framework task we have seen Y voiceice ASR come I think all of this in 2026 it does very long form transcription and this is another interesting point that I want to mention that now since if this is your architecture。

 then basically you can encode any length of audio。

 treat it as a token basically down samples and you can fit a lot of tokens in the token space。

 So if your token spaces like 32k or 128 k。 you can actually transcribe or do audio operations on hours long audio at once So this is extremely helpful in let's say when you want to transcribe a meeting or let's say a YouTube video or any kind of long form audio。

😊，Then having this ability to fit everything in the long context of LLM。

 it provides it really a big boost。😊，V voice ASR。 It does not just 60 minutes single pass。

 but also it has unified duration with time stamping。

 It's interesting paper that they have come out with。

 They have open source the model as well coin3 AsR， which is released last week。

 It's also focused to do context understanding long form plus real time component。

 And maybe Ill touch a little bit on real time aspect if I have time but all this then v transcript to。

 which is from Mr， it came out。 this is also this its just two days back。

 it came out you see the theme here。 All these models are now trying to focus on ASR。

 There are two important components。 One is it should be very precise。

 It should not hallinate you should not be able to jail breaks a system。

 Second is the performance of it。 in order to deploy such systems and within we are trying and seeing what are the challenges that are required。

 When you try to deploy it in a real time kind of scenario。 You need to obtain。😊。

Across different layers。 These are huge models。 These are generalized models。

 So how do you trade off the performance and the runtime efficiency， So the interesting thing。

 v transcript came up with this real time concept streaming concept in the audio element just just to highlight what does streaming mean although we know that decoder is streaming。

 But the encoder usually is not streaming。 encoder is give the entire audio， you encode everything。

 And then it decoder starts autoregressively。 But in real time streaming systems。

 we want that as you start speaking， the transcription should happen as it is。

 This was possible in the traditional ASR systems where it was mostly frame prediction。

 But when you have encoder layer and then a decoder layer。😊。

It becomes a challenge for the encoder because in encoder。

 the attention layers are all bidirectional by default。 So you tend。

 you have to encode everything all at once and then start decoding。

This is a challenge that recently we within server and also we are seeing across the board。

 Microsoft， Alibaba， M not all trying to solve this problem。 So basically。

 you want to inject streaming self attention causal attention。

 self attention blocks within the encoder so that you can do streaming inference。😊。

So a audio this is a blog that came out a few days back。

 which also is basically an audio LLM built on top of 3 B LLM。

 and it does really well on different styles across languages， different styles， same model。

 long context， understanding long audio transcription。 And if we have time， I don't think we have。

 but we can show demo of what it's able to do。😊，呃。So why we need specialized ASrLMs for security precision control。

 it restricts the instruction to what you want to do doesn't allow you to jail break the formatting control if you want different kinds of formatting。

 you know， for example， we speak in Hindi but we mix a lot of English words and sometimes you want English words to come in Roman rather than in the Niagri script or in the native script。

 So how do you control these different style。 So you train in all these different style and you can control it through the prompt and of course。

 the biasing earlier in early days， hot word biasing used to be through a specialized module now you can bias it using a prompt。

 So for example， v allows injecting almost  hundred context words or you can even describe the domain。

 put it as a context that will bias bias the transcript and it's very interesting because these are the places where the real capability of an LLM shows up。

Quickly， I'll cover the training part of it。 What happens。 It's very brief。 But again in 20 minutes。

 I could only do that much。 Step one is what we call as alignment pretraining。 you take existing LLM。

 you take audio encoder， you combine them， you add adapter layer。

 and then you freeze the LLM and train the adapter and then adapter plus encoder on millions of hours of audio text pairs。

 So these are not just audio text transcript pairs， but also audio text continuation pairs。

 which is like an next token prediction problem where you have audio and text interleaved。😊。

Then you have long context expansion。 So initially you focus on smaller。 and this is， I think。

 common across text only LLM training as well。 Then you expand context window to larger sizes of audio。

Then you do supervise fine tuning which focuses on certain tasks and this is basically you provide the text data also to retain the world understanding this is where you unfreeze the LLM module and train all the things end end the next is ASR specific SFT this is what these new whatever LLMs have started doing where they focus on ASR only task they inject special tokens。

 they make sure it works really well with hard task difficult task for a regressive model like what timetamping speaker allocation and then finally the post-training reinforcement learning stage。

😊，So I think I'll stop here。 I mean， I am happy to go through this， talk about it in the happy hour。

 But yeah， thank you all for your time。😊。

![](img/5cefb5d9aa92944f7b2c3b5bdb71add7_3.png)