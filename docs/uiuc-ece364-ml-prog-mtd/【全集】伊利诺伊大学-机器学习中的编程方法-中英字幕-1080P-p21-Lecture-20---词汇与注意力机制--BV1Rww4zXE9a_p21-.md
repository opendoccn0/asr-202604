# 【全集】伊利诺伊大学-机器学习中的编程方法-中英字幕-1080P-p21-Lecture-20---词汇与注意力机制--BV1Rww4zXE9a_p21-

The over。出いか。啊另外一。Allright。All right， so last time we talked about。image。theres说话。嗯。

So we talked about the。more recent advances。So。Yeah。If that's your thing， by all means。

Keep exploring those models。Now， we are getting into generative textbook。So。

 so today we're going to start off by discussing。The foundation of pretty much every large language model that exists。

 every large language model that's assisting us with our work， which is the transformer model。

There are so， so many lectures on how transformers work online。

 there are so many and so by all means I don't like I'm not going to say that this is the best or anything。

 but I will try I will attempt to explain transformer models the way I understand it and if hopefully hopefully that captures hopefully you understand everything based off my explanation。

 but in case you can't there are plenty of plenty of videos。

 YouTube videos that sort of have different explanations of transformer models。I mean。

 the most famous one being 33 blue 1 brown did quite a famous series on the transformer models。

 so you can feel free to check that out， but。I think today we could， we could power through。

 I could give you the explanation the aspects of transformers that I understand。 And yeah。

 and let's see where that leads us。 Today is gonna be a little bit of a code。😊，Hd。嗯。Sorry。😔，Come on。

 What are you doing， Okay， today is gonna be a little bit of a code late lecture。

 That's because of the homework problem tomorrows homework 10。 one of the homework 10 problems is on。

 actually。Writing code is basically coding up a transformer yourself。 So because of that。

 I don't want to spoil that problem。 So I sort of it sort of didn't really put much code in today's lecture。

 Today will be more about conceptual understanding。嗯。And then so， so yeah， so today。

 we're gonna go over to basic transformer model on Tuesday。

 we're gonna go into the different types of transformer models， you know。

 bidirectional decoder only those all the flavors that make modern neural modern A modern AI models great。

 And then and I still haven't decided what I want to do Thursday and the following Tuesday。😊。

It will be something so。Yeah， and so let's let's jump right in。

 So we where do we left it leave off last time with text generation or justgen models in general。

 And last time we talked about generation， we were basically talking about recurrent neural networks that you have a particular network that you could feed a sequence into。

 and it will give out。A sequence， one or more tokens， right， And one。 And so they famous paper。

 there's a famous blog post。 I think it's a blog post titled The Unreasonable effectiveness of。

 of R N Ns。 We talked about how R NNs can be used to basically do almost any machine learning task。

And a big part of that is because。The inputs and outputs are。Scalable， right， they're not fixed。

So you have a particular sequential input， you can model anything you want as a sequential input。

 obviously text you can model as a sequential input， but images also complete sequential inputs。嗯。

Signals themselves are sequential inputs。 So you have a sequential input。

 and you could get out a sequential output， or you can even， you know。

 wait to input all in all this input in the entire sequence and then take the last output and use that information for something。

 That's basically semantic classification。 All that good stuff， right。So R NNs are pretty great。

 but there are problems。 There's a reason why AIs didn't pop up or at least didn't work that well prior to 2017。

 and the problems with R NNs， at least yeah， the problems with most R Ns。

 even even the more complex ones were a that it was slow， sequential。

 anything any time you attach to the were sequential to computing。You're going have a bad time。

 no matter how fast your computer is， basically serial input and output is never a great thing。

 You always want to make operations paraizable。Which RNs can't really do。

Then there is the issue of the vanishing gradients， Okay， so。Actually， I'm gonna。

 I'm gonna write a little bit on the board。 So the finishing gradient issue comes because when you have a actual output function。

 let's say we have a D F over D， X。This， of course。

 is according to our according to our machine learning models， this is actually equal to D F over。

 let's say。DaA， then Ta over。DB， then。Yeah。B over D and B。C over the。第。

And then all the way down until you get to a point where you have something D symbol。Over Dx， right。

 That's basically how great in。Now， the issue with this of course。

 is that if let's say the loss of these are less than1 right， then we have 0。5， then we have 0。

5 times 0。5 times 0。5 times 0。5 all the way down to Dx times 0。5。

 And what you get is what's called a vanishing gradient because you're multiplying many layers of gradients together right this is the same thing that we saw when we were discussing visual networks also that when you have a very deep network。

 it's very easy for the layers in the beginning to not have that as much effect on the layers on output or the layers and the end to be harder to train。

Right。So。This is what's known as a vanished ingredient。 Also。

 there some people refer to this as the explode ingredient problem because you could have a loss that's greater than one。

 So if you have a loss of 10。 average， loss is 10 for each of the stages， then you get a huge number。

So then you get an exploding radius。So that is the vanishing ingredient or exploding ingredient gradient problem。

 There's a very well known paper on this。this。I want us， oh， man， what was the author's name。Oh。

 venio， yeah， Oh， veno。I don't know how I forgot that learning long term he published he published a paper that was learning long term dependencies with gradient descent is difficult。

 This was back in the mid-90s right， Yeah，1994 And yeah， so this was always a no problem with RNs。

 or with any sort of deep deep neural networks， just the fact that gradient descent with deep nets makes things more difficult。

So。Fanishing gradient problem has been around for a while。 It's just， you know， it'。

 it's hard to solve。 So you got to figure out some clever ways to fix it。嗯。

And then last thing is simply that R N Ns don't have any form of attention。 R N N's process。A word。

 one word at a time。And so you're getting a word sequentially。 But let's say the sequence is like。

You know， something more complex。 I mean， if this makes sense。If the。

 if the sequence was like the red dog， that's totally fine。 you don't really need attention for that。

 You know， red comes before adjective comes before a noun。 The adjective is is related to the noun。

RN could handle that easy， right？But what if。We have a sentence， a more complex sentence。

 which was the。Michievous dog， who was also read and had a。Smush face。

 So then that sentence is much longer， and the descriptives of the noun are in both beginning and begin both before and after the now。

So， in that case。RNN have a more difficult time。Right， I mean， they have the hidden states。

 They have hidden states， so they could sort of try to deal with it。 But in practice。

 it becomes a very hard thing for R N to model complex language。

So that's why if you actually train an R N and you train it。

 if you train it on a huge English data set， you know。

 and then you sort of try to get something out of it， you will get。Maybe you will get。

Some very simple sentence structures out of it， typically。嗯。So， and that's because this。

 this issue of a lack， I think I should say， lack of attention。Okay， so。You know， it's a good model。

 It R N N are no disrespect to R N。 We shouldn't。 We shouldn't ever disrespect the foundational technologies that brought us where we are。

 but。There are， there is room for improvement over R N S， right。And specifically， the last issue。

 the lack of tension is the room for improvement。So。The attention issue。Was。

A big leap was made in the attention issue when when in 2017， a Vawae butchering so many names。

 I'm sorry， Ashvawae and his colleagues at Google Research slash Google Brain published a paper called attentionten is all you need。

 this was the first publication of what we now known as the general transformer model。

 The general transformer， it's actually a pretty short paper。

 So you know those of you that are scared of reading research papers。 this is probably the one。

 this is one of the few research papers that you really don't have much to appear on。

But the thing that they publish was basically， they publish a model where， which。

Had a encoder and decoder。And what was important about this model is it had its specific structure。

 It took in a bunch of inputs。 it took in basically the entire sentence at once。

 every single word at once， and then it had a nice little what's called a attention mechanism that allowed the model to connect to connect the related portions of the sentences together。

 embed those pass that information onto a decoder and then work with a particular and then do a particular。

So the big novelty of this paper is the attention mechanism。

 even though this is really what even though really this is like the first introduction of the transformer。

 the reason it's called attention is all you need is because a transformer is basically a simple feed forward model。

 but with attention layers dispersed。可。So there's all that makes sense。Okay， so。In this lecture。

 we're just going to step through this little model and try to decipher each of the each of the steps。

And this will and then hopefully once we got a hang of that。

 then next time we could talk about more complex iterations of the transformer model。So transform on。

 step 1， let's start off at the encoder at the basic at the smallest stage of the encoder。 I mean。

 at the at the beginning of the encoder。 sorry， right from the inputs。

 And so step  one will be to look at the input embedding。 Okay。

 so first thing we're gonna do is try to embed the inputs。Okay， so。

First thing we got to do to embed the inputs。Is tokenized inputs。

 Machines are great at performing lots of complex operations。But they only take in numbers。

 They don't take in actual， They don't take in symbols。 Okay， that's that's only us。

 We take in symbols， machinesch take in simple， real numbers。 So the question is。How do we convert。

A input that is symbolic into a series of numbers。So we got lot of， we got a lot of choices here。

A lot of choices， pretty much everything you could think of in history has been tried。 you know。

 every sort of tokenization mechanism that you think of has been tried。

 And so the big three are character based tokenizations。So character based tokenizations， basically。

 you have。Let's say you have the ASI alphabet。 Each symbol is related to a particular ASII encoding。

 a numeric number。And then。And then base off that encoding。

 you could give the model a series of numbers， right， so。Let's say we have the phrase。

 studious students。You would convert S to the character 19。 I know this is an ASI。 This is just。

 I I'm assuming just alphabet of lowercase characters and we're encoding them from 1 to 26。

 So S would be character number 19。 So we encode that character as 19。

 T would be character number 20。Yeah， here number 20。 and we can。 So instead of giving the machine。

It must the letter T， we give it a character 20。 U will be the character 21， et cetera， et cetera。

 et cetera。Okay， so this is what Ive， I'm now I'm now realizing that the first thing we talked about。

In the R& N lecture， I want to say， was one hot encoding。

And so this is the next step up from one one hot encoding。

 where basically we just encode each character as a particular number and we just map， well。

 we map each character as a particular number， and then we give in a sequence of numbers to the to the model。

Then let me jump to word based encoding。 Word based encoding is pretty much exactly the same as asking encoding。

 But， you know， instead of having a dictionary a dictionary of characters to numbers。

 you have a dictionary of words to numbers。Okay， so word based encoding is simply。I mean， you have。

 however many number， however many。However many words there are in your language。 I think。

 I think someone said that。In English， most people only use around 20，000 words。嗯。

But you basically associate each word with a number， in and pass in that number for each word。

So the benefit here is that you have a much larger what's called a vocabulary size。

You have a much larger vocabulary size， which isn't great because your your model would have to sort of figure out word number 3232554。

 number 32 number 3，2，5，4，4 is equivalent to the word Studious that's going to be harder for the model to figure out but。

It increases the amount of information per token， so the extreme here is you don't have much information per token。

 but you actually have a smaller vocabulary size that makes your model smaller。

 it makes the computation a bit faster， easier， but you have less information per token。

 which harms the performance of your model On this hand， you have the most information per token。嗯。

Well， not the most， but you have a larger amount of information per token。

 but you have a very large vocabulary size， which makes your model。

 which makes computation on your model more difficult。And so。

This is not tenable because vocabulary size is large。

 So you would have to have a dictionary that's huge。This is not tenable because basically。

 there's very little information for a token。 So as a happy medium， this is。

 this is a very NLP thing。 as a happy medium， you have this Ngram basedcoding where you embed words and or sequences of characters。

Okay，So an n gra is simply a sequence of， is simply， I don't know， some twopo of characters。

 three characters， four characters。 And then you would have。

You would basically break the character break the words up into those groups of characters。 So if。

 for instance， you see this group den't appear a lot。

 then it's useful to have a token that represents that group。You would still， in this case， have。

Have n gras that are just say， just B， just C。 So you could get words that don't。

Fall neatly into the other tokens like that。 neatly into the other en gras。

 We would have just A just E A C， but。But it's still better than the extreme case here。

Theyote the two extreme cases。So。Most， most large language models currently。I know Cha GT has a。

I know it has a vocabulary size， at least G3 had a vocabulary size of around 100000。

 I think most models have a vocabulary size around that big and basically that 100000 is a mixture of common words。

 like the study， etc。And common words， commons， common prefixes， common suffixes， like us， dent。

 etca and。All the like littleer characters here， S， E， A， B，C， etc cea， because for instance。

 when you type something into chat GPT， like I'm an AE student。Well。

It wants it segments I in its own thing。 It segments comma N and its own in its own token。

 It segments EC，E in the token E and C， E in its own token and then so on。So why the。

 why the why the choices， why these choices。Why， like how you。

 how you tokenize language is not a science at all。

 And I'm sure open AI has spent an ungodly amount of money figuring out what the optimal tokenization scheme for for every language is。

And so they landed on around vocab size of around 100000。 This token。

 but the tokenization schemes changes between language models， you know， Laama。嗯。

What's the Google AI。Gmini， yeah， Lama and Gemini， open AI， all these people。

 all these guys have different tokenization schemes。

 So you have to use specifically the Lama tokenizer with the Lama model。

 And every time they release a new Lama model， the tokenization scheme who changes again。

I don't know， there's no science here， it's just people just trying to optimize。

 it's people trying to optimize something and this is one of the few things that it's more difficult to train。

 although there are like algorithmic methods to try to figure out the best organization scheme。

 but that depends on the model and solve this whole optimization scheme yeah。玩具。

They still will not like it。Oh yeah。 so for so basically most most like open AI is basically a combination of all of these。

 So most stop words， for instance， so stop word is， for instance。

 something like the and something that is very common。

 it's just used to connect sort of the sentence together now together that pretty much every tokenizer will have token specifically for those stop words。

Oh， yeah。 But it's so， it's so a lot， a lot of large words are still have their own token。

 even things like。I want to say like Harry， like common names like that。

 Those have their own tokens too。 also， if you want to check it out， I'm gonna。



![](img/610a9ab13363929423b8e3c41e7cd199_1.png)

嗯。Chats。

![](img/610a9ab13363929423b8e3c41e7cd199_3.png)

GBT tokenizer。 There's a nice little online tool that I use all the time。 Is this one。I am。

This isn't the one I was thinking of， but I think it works the same way。Oh， yeah。 yeah。 You could。

 You could view how things are tokenized this way。 So at least this is for G T 40。 Oh。

 it looks exactly the same as G 3。Oh， interesting。But it has 200 k。Yeah。Okay， yeah。

 So I'm like so again。 So okay。 So I guess man。 It's amazing how primitive my knowledge it becomes in just a year。

 So tokenization up until， I guess up until 3。5 Tbo was 100 tokens for the vabized But now I guess it's closer to210。

 And you could see the way it tokenize is it student is its own token and is its own token A is its own token I is it token。

 E is its own token， but C E is also its own token。

 I don't understand that that is one thing that's always confused me。

 But this has existed for a long time。😊，Oh， C， E。 Oh， that's a good explanation。 Oh， maybe， oh。

 maybe。Right， that's let's see。So it does factor in capitalization。 B C E is its own token。 Oh。

 that that could be80 is its own token。 Oh， interesting， It could be because of common error。

 I thought it was like some weird。 Like there are a lot of computer engineering students like working there。

 like we have to have our own token。 But but no， that's good。 thank you。 I learned something today。

 All right， well。😊，I had fun。 Allright， should we end lecture here or something。 Yeah。

 pleasekens determined the people。😊，David。Yeah， the token is determined by whoever releases the model。

 So the tokenizer is set beforehand。 It's basically a large dictionary。 And how the tokenization。

 I mean， there are there are research papers on like on optimal tokenization schemes and all of that。

 But I don't think there's any there's no ground truth。 And because it's also model dependent。

 how your model is structured， affects like how big your vab size should be how big your vab size should be affects like how your model is structured。

 And then you have this third thing， which is if your model is optimized， for instance， like。

There like there's thousands of different GPT flavors right I mean when I make my Tixie figures sometimes I use the Tixie one。

 so I'm sure for every chat GPT flavor they change the tokenization scheme to be better for that so yeah。

Do you have a question here。あのです。First space is also。嗯。YeahYeah， I mean， I don't know。Oh。

 that's a good question。 I just assumed spaces were。Oh， they are a separate token。 Oh， I guess oh。

 that's interesting。Yeah， yeah。 I guess you have separate tokens for with a space and without a space。

 I don't know where that will come up， though， oh。わやさい。のま。I wonder。Oh， space on its own。

 like multi spaces on it。 Okay， so this is all one long space。 but students on its own。That is a。

Yeah， that's a separate to， oh， well， no。Token。Token students to token Is。

 top five most frequent tokens， frequency 2。 Oh， this is the same token。 But then how do I。

How do I do， Oh， I know。 Oh， how do I， I know how to test E， E versus。There we go。 C， E。

 are these separate tokens。 Yes， these are separate tokens， Very interesting。Yeah。对。

IfYou take the space away。Well， if you do student students， it says that so it says student too。

 if you do student student steep Yeah， this is how we're gonna spend our entire lecture。 Well。

 it looks interesting。 but yeah， it is two different tokens Basically。

 although that sort of makes sense。 Well， actually no I I guess because if it doesn't have a space before it。

 the student here instead of being like its own word becomes part of another word。

 So I guess you have to have a separate token for those two cases。😊，Yeah。I'm surprised that there is。

There is a token forken separation between these two。

 I would imagine I would have thought that there was only going to be that one token。

 but there is some。ABCD。If you do， well， ABC， it is its own token， but D becomes its own token。

 There's a lot of nuances here。 So， yeah， by all means， have fun with this。😊，Yeah。

 but this is basically every model has its own tokenization scheme。 If we change to， for instance。

 let's go to Turbo， which is a little。Yeah， nothing has changed here。Yeah。

 I don't know where the extra 100 K tokens are coming from。That might be a good thing to。 Maybe I。

 maybe I'll look into it。 Okay， good。 Yeah， so tokenization is simply the art of breaking up a language into chunks and then mapping those chunks。

😊，To a number。 Okay， and the numbers don't have to be close together or far together。

 They have no relationship with each other。 It's just， you know。

 you know that you have 100000 chunks。 and then you just go down the line。 Here， 1，2，3，4，5。嗯。Okay。

 good。So。Let's talk。SoLet's assume。Word tokenization。 So let's just for the sake of visual clarity。

 We're just gonna assume word tokenization for the time being。 and so。Looking at word tokenization。

We have a sentence。We have a sentence here。 So then the tokenizer breaks。 It takes each of those。

 each of those words in the sentence and。Outputs a number。And then when you output a number。

 you have a， you output a number。 that number corresponds to a column of what's known as the embedding matrix。

Okay， so again， everything in machine learning is machine learning is a。Is a vector or matrix， right？

 Well， vectors are't matrices。 Everything in machine learning is a matrix。So why do we embed。

 Why when we could， Why don't we give the machine learning model this instead。

 why do we give it this instead of just this number。And the reason is because， well。

When we input in a particular word， we want to give the machine learning。

 We want to give the model some information about what the word means。RightRight now， these numbers。

 they had contain no information about what the word means。 the model has no。

 no semblance of knowing what graduated means， what honors means what with is all these all these numbers are pretty much equally distant from each other right。

 But that's not ideal。 That's not how language works。

 We know that certain certain words are closer together like students and studios are closer together than you know。

 with and with and。Graduated， I don't know。 or graduated and honors。Right。

 those two are closer together。 studious and student are closer together。

 Hoors and students could be close together or they could be far apart， depending on the student， so。

So the question is， we want to give the machine learning model that information。 We want to give the。

 I mean， that， we want to give the machine learning model the information we， as human beings have。

 which are certain words like cat and dog， are more related than other words like dog and table。So。

 what we do。Is we want to。Develop a way to encode semantic information。Into the input。

 we give the machine learning model。And so the way we do that is through an embedding， right。

 the way， same way， you know， when we did convolutions after doing a bunch of convolutions。

 those features sort of embedded some particular aspects of the original image。Same idea here。 We。

 we want to convert this number into a big vector so that this vector contains some information about the original word。

 Okay， now， the question is， what should this vector be。

 And that vector is for the actual model to decide。Okay， this vector is a trainable parameter。

 So we have what's known as a embedding matrix。 And this embedding matrix is has the size of whatever we call this the model size or the embedding size。

 So let's say this model size is 5，12。So it has 5，12 rows， and it has。Whatever the cap sizes。

200000 columns。 Okay， so each of these columns refers each of these columns relates to a particular。

I particular。Word or token in in the vocabulary。 Okay， so we start off these。

 we start off with a bunch of random values in this matrix， right。And then as time goes on。

 as we train， the model will slowly see， hey， the word student and students often appears together。

 So I'm gonna try to make the distance between the embeddings of students。

 student and studios closer together。 Okay， so the model will sort of， as it sees more data。😊。

And as you train it， it will try to make the embeddings contain more and more semantic information。

And so there is that classic and queen's example。 the the queen versus king example that people like machine learning。

 people like to taut all the time that basically you。

Have a embedding for king and the embedding for king minus the embedding for man is equal to the embedding for queen minus the embedding for。

Minus embedding for a woman， right， That sort of thing。 Well， the， the， well。

 the reason that has that that happens is because。If we have a。

If if the model is trying to embed some semantic information into it。

 So it might see that for instance， for instance， the word king appears in the context of he and him a lot and also in the context of royalty a lot。

 So he'll see， okay， I got to combine sort of the embeddings for man and embeies for royalties for this new word。

 which is king。Okay， so as you're training the model， it's updating this embedding vector。

Eror embedding matrix。Okay， so this embedding matrix stays consistent for。 I mean。

 once the model is trained， this embedding matrix stays consistent。

 although every time you do train it， you， I mean， you do。It depends on what you're doing。

 Sometimes you want to update embedding embedding embedding matrix。 Sometimes you don't。

 But once the model is trained， once you sort of give it， trained it on， let's say， all of。

All of English literature， then your embedding then your embeddings here will contain semantic information about each word and will allow you to and will if you do a quick distance measurement。

 you the distance between the embeddings for a dog and cat will be shorter than the distance between the embeddings。

Dog and table。Does that make sense to everyone？So this is a classic embedding this。

 This is a classic embedding the embedding problem that， you know， is very common in LP。

 The only difference here is that this is just。One aspect of the model。 This is like， you know， in。

 in natural language processing prior to the large spread proliferation of。

Large proliferation of difference， like you know， transformers or RNs。Or even linear networks。

 you had were you tried to create these embeddings using some determinant signal algorithms。That。

 I mean， none of them were， I mean， none of them were unsuccessful。

 but it turns out that this method works much better。Just give the model some space。

 some random parameters that I could train。 And then eventually as it goes through the training process。

 it'll figure it out。Who knows how it's machine learning？

That's just some garbage data I pop in matrix with。 But it's， it's， I mean。

 there is no real way to like， look。 I mean， if you try， so， I so。

There's a reason why pretty much every video， every video you see online will discuss these things conceptually。

 It's because you're gonna get a series of number in the embedding matrix。

 Let's say you download the pretrain model from pi source。

 one of the one of the Bt or one of the Bt models。 You could look inside the embedding。

 You could look inside the embedding matrix。 You could see a bunch of values here。ve been pretrain。😊。

I don't think anyone could possibly decipher it。 It's just a bunch of numbers。 And it's， it does。

 We know it contains semantic information about what the words are， because。

Because if you relate them to each other， again， you can see the embeddings or certain words that seem more connected to each other are closer together。

 but beyond that， there is no real way to sort of decipher this number relates to like gender。

Those sorts of things， I don't think even are contained inside a single number。

 It's probably some weird combination of things like genetics。

 right it's like each of those like little genes there's like four or five possible values。

 And then but if you look at a specific gene， you can't say like oh， this gene is on。

 therefore I'm gonna be7 feet tall。 It's like a whole combination of things that come together。

 So that's probably what's happening there although I do wish someone could come out with like a really good paper that's like。

 yeah， that's the pattern。 if it exists。 Yeah， please。😊，TheThe size of the major。Yep。

 beside on the matrix， that's what we refer to that as the model size。 And yeah， that's arbitrary。

 So 512 is the one that they use in the the Wasswae uses used in the transformers's paper。

I don't know what the， I don't know what the model size is for current G， but I think it's。

I think it's huge。 It's definitely， it's definitely in the like tens of thousands and not hundreds of thousands。

 Yeah， it's much， much larger the model size。 And yeah。

 you wonder if there's even that much semantic information in words。

 But like in the English language， I mean， at a certain point。

 I would imagine there's not much use for making the embedding size is ever increasing。

 But apparently， I'm wrong。 So so open AI， like every model。

 the embedding the model size get larger and larger and larger and larger。 And it's kind of insane。

 And that's also one of the reasons why you pretty much need a large。

 very very BP GPU to run these models anymore。 just the embedding matrix alone。😊，嗯。OK。Good。

Does that make sense， embeddings， Okay， so the next thing， I mean， you you most。

 most of you have probably seen embeddings before， but you probably haven't seen positional encodings before。

So positional encodings， one thing that I mean， positional encodings had had been discussed prior to this paper。

 but this paper。Had a new。嗯。No， this picture is too big。 Okay。

 this paper developed a new type of positional encoding， which made things work much better。

 although it be made things all much clearer。 But let's just go into the core concept behind positional encods。

 Poal encodings exist because we want to， we want a method to reference a word at a particular position in the sentence。

 Okay， we want the model to be able to see。😊，This word is in this position。Okay。

 so one thing that isn't great is if you don't give a positional encoding， then。What happens is that。

 you know， I mean， on one hand， the relation between the rows can help。 it can help the model a bit。

 but it becomes very hard for the model to sort of remember。

Like this word comes after this word and the other word occurs like two or three words down becomes very hard Okay。

 because， you know， these are matrix times matrix multiplications and sort of as you do matrix times matrix multiplications。

 the positions of each of the words and stuff， it sort of gets lost right row times column column times row。

 all of that things get mixed up， added together。 So the position and so the position of different words gets lost so。

The important thing that。Isn it unique。 the important thing that people have been trying to do prior to this paper is try to embed the position of a word within a sentence in the actual embedding of the word。

Okay， in a useful way。In a way that works。 Okay， so there are a bunch of different types of positional。

 Oh， So how do we do that， Well， at least in the， at least in this particular transformist paper。

 what we， what they did was they started off。 Well， they got the embedding。There we go。 Come on。

 there we go。We had the embedding， and then we had some particular position encoding that we made the position encoding the same size as the embedding 5。

12。 And then we added the two together to get the full， to get the full encoding of each word。😊，Okay。

 so the first word would have a particular embedding。 It would have a particular position encoding。

 Then you would add these two together。 Okay， And what's important is that these position encodings are the same for。

It would be the same value for for a word in the same position for all sentences， right。

 So for the first word in every sentence， they would have the same position encoding。

 That's kind of an important thing also， because you don't want to keep recalculating the different position encodings。

 You don't want the position encodings to be different for every single sentence because。Well， A。

 you want to save that compute power And B， like， if the position encoding is different for every single sentence。

 then the model's not really learning positions， right， It's learning some rather random crap。

It's just learning， it's just learning something else。 It wants to be able to。

 this position en codingd has to be consistent because it wants to be model has to learn。

 These values correspond to this word is the first word of the sentence。Okay， so the question now is。

 how do you get this position encoding， How do you encode a particular。wordord。Inside a position。

Let's say inside a vector of 5，12 real numbers。And so the answer that the transformers's model gave。

Zoom out。 there we go。Is that you use sinusoidial functions。

 to use alternating sinusoidial functions。 Okay， so you develop a function。That's。Takes in。

 you have a function that takes in a position， the actual the actual integer position of the word inside the sentence。

 So 1，2，3，4，5。And then you have the number of dimensions， or actually， you have a。

 you have the index of the dimension。 And this is the number of dimensions of the model。

 So we're using 512 in this case。 So for each value of the vector。

And each value each position in that position encod。Each value in that position encoding。

 we put in the position of the word within the sentence， and then we calculate this function。

Which is a sign of the position over 100002 to2 I over。D dimension of a model。 Okay。

 and then we put that vector and we put that value here。Okay。

 and then what's unique here is that if we in that， if we， it's for the next position。

 for the next number。We do the cosine。Okay， and then we switch back to the sign。

And then we switch back to the cosine。Okay， so P O S is a position in sequence。

 I is embedding dimension， and D is the total embedding size。 So the 5，12 that we were using。 Okay。

 and then even dimensions get the sine function dimensions get the cosine function。 Now。

 I know a lot of you are looking at me are like， where the hell did this come from。I have no idea。 I。

 I genuinely have tried so hard to get the rationale behind us。And as far as I could tell。

 there is no。There is no straight derivation for this。

 This is something that is that came out with this paper。

 and I looked at the author's previous papers， and I didn't see anything related to this particular thing in their previous papers。

 so。Yeah， someone will has to find them and ask them。Yeah， if anyone could hunt the Vewani down。

 please。 this is， this is the one question I want。 How did he derive his position on coding。

 But the I， but the reason that this works。And here are some theories。

 here are the explanations that people always give for the reasons that they work。1。Is that。

The core reason for using zananoids is that。对。Encode both absolute that science soys are both smooth and periodic。

 So， for instance， you have， if your sentence， I mean， we're using 5，12， right。

 if your sentence is more than 5，12， let's say it's 1000。I mean。

 let's say we're not doing one sentence。 We're doing an entire。Paper， right， and you。

 we have 1000 words。 We don't want something that is constrained that to like the size of the model。

 right， so we have to have some function where we could encode larger context than the size of the model。

 right， So we can't just do a one hot encoding， which would be really nice。

 and would be my initial thought。 So we need some function。 We need some smooth function。

 So sinusoids are generally good in that respect。 They smooth and periodic。

And then they encode both the absolute position and relative relative distance to each other。Because。

I don't know why it all jumbled like this， because。

If you because you could easily compute the relative offsets of the Sanus Sos using this identity。喂。

So if you're able to， if each difference。Each each different dimension has a different frequency。

Has a different frequency。 You could。 The low frequency capture is long range patterns。

 The high frequency capture is low local patterns。嗯。And in the paper。

 they specifically say they you sign it in cosines a different frequencies And for each position。

 they generate a vector whose indices are sine functions and whose odd inices are cosine functions of different wavelengths。

 Okay， so what they're doing。Is that in their position en coding。

They're actually each different number is each dimension is related to a sinusoidal function of a different frequency。

And。And we and。And putting that together， adding that to the original embedding。

Adding this to the original embedding。 Remember， we're not， we're not giving the model that this。

 these values on its own。 We're actually adding these to original embedding。

 This allows the transformer to work backwards， to extract the frequencies contained within。

This vector and get the actual and get the actual positional get the actual position。Okay， so。

That is as good of explanation as I could possibly give。

 And I know it's a very unsatisfying explanation。 The， the basically。

 the best thing I could tell you is that it just works well and。😊，Right。Sorry， oh， there you go。嗯。

It just works well and it works well because the sinusoids。

 because the sinusoids are encoding the position in a summation of different frequencies and doing so gives each position vector basically a different pattern。

 and then the transformer model is able to pick up on that pattern。

 even though it's added to their original embedding。

 it's still able to pick up on those perturbations in their original embedding and extract the position of the words。

Okay so this isn't the only type of position encoding。 There are many。

 many types of position encodings even before this paper。

 both learned and fixed fixed would be something like one hot encoding。

 but there are also there was this concept of learned position encodings that was quite popular before this paper。

 but of course， Waswae Wasswae did do an analysis where you compared where you can compared to learned position embeddings to these sinus a little position embeddings and found that there was very little difference。

 And so if there's very little difference between a deterministic model and a trained model then you should just go with the deterministic analytic model。

Right， so that's how that's how the position encoding of these different the of the model works。

 But what's most important is that you remember。You go from word to tokenization to embedding。

 You add the positional encoding to that embedding。

 And then you're finally left with the input vector to the on。 Okay， it's a big。 It's， it's a trip。

 It's a whole thing。 but this。This matrix right here。

 basically the D model size times the number of tokens in the sequence。

 that is the input to the transformer model。Okay， so now that we have the amplitude transformer model。

 the next step is attention。And specifically， we are interested in a multi head attention。

 although let's start off with just simple self attention。 Okay。

 so attention itself is a mechanism that allows the model to focus on different parts of the input when producing a particular output。

😊，Okay， so。So ideally， we want the model to look。At a sentence。Like here。Like here and see， okay。

 the word studious is related to the word students。And the word studious is related to itself。

 Of course， And it's not super related to the word。喂。Okay。

 so we want basically a matrix that takes that gives you values where one that gives you values that corresponds to how much a particular word corresponds to another particular word。

Okay， so in order to do this。In order to do this， the attention mechanism they propose is。

Called scale do products attention。 And it is a combination of three different matrices。

 the query vector， the key vector。The core vector， the key vector and the value vector。Okay。

 so what do these vector so in the encoder， in the encoder。

 each of these each of these each of these， oh， I shouldn't say vector。 These are mat matrices。

 anyway。The query matrix， key value matrix and value matrix。 Okay， so in the encoder stage。

 each of these values。Is equal to。This。This matrix here。

The input matrix we got before by taking the embedding。

 adding the positioning encoding that is of size sequence that is of size model dimension。

 time sequence。 That is equal to Q。K and V， query， key and value， okay。So。

The formula that we do is that the attention is equal to the softm of the query times the key transpose normalized by this scalar。

Times V。So let's， let's just take this step by step。 The query times key transpose。This is a， oh。

 I guess I flip the dimensions around。 That's okay。 This is a this is a 7， a 7 by 5，12 matrix。

 Then we multiply that by a。5，12 by 7 matrix。 That's error there。We multiply the F，54 by 7 matrix。

 and then we divide that by scalar。 So what is dividing these two by these two together to get。

 We get a 7 by 7 matrix。And we get a 7 by 7 matrix where ideally。

 each of these values corresponds to how related。One word is to another。O。

And we're going to add in some weights and training trainability in a minute， so if you're like。

 why how does that work， well， of these embeddings。

 each of these embeddings contains semantic information that multiplied by each other could do this。

 but also we'll add in some extra training in a moment。But we could take the。

 but we could take the multiplication of this。And then we'll pass it through a softm where the softm gives you where the softmax makes each row total equal to one。

Okay， so what happens in this case where each row totally equal of one is that once you pass each row through to softm。

 you get a series of values which say the is related to studious。

 It's related to student more than it's related to what。Okay， you get basically a attention matrix。

Okay， and once you have this intention matrix。You multiply this by， oh， that's， that's error2。

 You multiply this by the value vector。By the value vector， to weight。

The inputs to weight the inputs that to weight the inputs so that certain inputs that are more related to each other are weighted more heavily。

And certain inputs that are not weighted that are not really weighted together are weighted less heavily。

Does that make sense？So once we do， so this is the idea behind attention。 We multiply key key Q。

 the queryrry times the key to get basically。Normal is like a curve。

 a distribution where the distribution that tells us what words are most related to each other。

within the sequence。 And then we multiply that again by the input sequence to basically weight the input sequence so that the words that are so that the embeddings of the words that are more related to each other。

Are larger than the embeings of the words that are less related to each other。Okay。

 so that's the basic idea behind attention。 There are some nuance。 so an example of this。

 you could do a little analysis。 So this is in the original Veswae paper。

That you could do a little analysis of this and if you look at attention。

 you will see if you look at the attention matrix， you will see certain words like you know in the sentence the law will never be perfect。

 but its application should be just in that sentence you see law and it's being strong having a larger weight because presumably these are very related to each other。

And it's useful because you could see， you could actually see that the model is sort of understanding its。

 it's referring to law in no other tokens。All right， but。The。

 but the attention that is used in thewae paper is not that simple scaled out of attention。

 It is what's known as multi head attention。 And a multi head attention is almost exactly the same as what we just discussed。

 except accept that for the cur key in value。 We actually multiply it by a。By a weight matrix。To get。

 And actually， this should be a model by model weight matrix。 Sorry， not a sequence by model。

 a model by model weight matrix to get a new to just get a Q prime。 Okay， this weight matrix is just。

 again， a tunable parameter helps the model learn。😊，Whatever。Okay。

 and then what we do here is that we break the matrices。 Remember， this is a 7 by 5，12 matrix。

 We break these up into， let's say。Four parts。We break each of these vectors up into four parts。

 We do the multiplication， multiply Q times k transpose divided by the fluid to multiplly multici。

We multiply Q times K transpose normalized。 then then put that into a soft max function and then multiply that by V。

That is whats known as one head。 And we do that for the other portions of Q， K and B。Okay。

 so this is what's known as multi headed。As multi headed attention。And the reason this worked。

The reason this works。So there is a question of why we're doing this， right， because mathematically。

 this seems like pretty much exactly the same as if we just， you know， I mean， yeah。

 we added it in some more trainnable parameters。 But why do we have to break it up Because if we're if we broke it up and we're just doing the same computation。

 then once we come then once we have all the different heads。

 we combine the heads again and then past it through another output output parameters。

 It seems like the computation is exactly the same as if we kept everything large， right。😊。

What's the difference？It is faster。 There is， theres a little bit。

 There is an aspect of it being faster， although with modern， like， I mean。

 there are modern algorithms that are able to break matrixs multiplications into literal parts。

 So the speed isn't amazing。 The speed up isn't amazing。

 although I do think there will be some speed up， but the the but the computation isn't exactly the same as if we had just。

 as if we just did it with the larger models。 What's the difference of computation。 Yeah，😊。

Like when word。Yeah， you're so close。 Basically， there's an extra little term here that' sound there。

 The extra little term is softm right， over here， if we had， if we kept all of these big。

 it would take the softm of that entire 5，12。😊，Right， but because we broke it up into four parts。

 you take the softm of these two。 you take the softm of this multiplication。

 Soft mass exists multiplication， soft mass and this multiplication。

 And then you combine it together。 So that extra。Those extra non nonlinear activation functions break up the computation。

 right， Same thing as we remember， we talked about constantly that。

We have to break up every weight matrix。 We have to shove in some nonlinear activation。

 because if we don't， the weight matrixes could just be combined and form a new weight weight matrix。

 right， In this case， same thing。 But remember that。

The attention is the formula for attention is softm of Q times K times V。Right， so in this case。

 if we do， if we kept it one large matrix， we would do softm of Q times K。Times V。

 But that would be a single softm for the whole thing， right， In this case。

 we're doing softm of Q1 times K1。 And then basically we're breaking the and then we're times it by V1。

 So we're breaking the dimensions into four and separating it out from these other heads。

 So the model has a better opportunity of devoting each head to a different aspect of the language。

 Maybe one head is looking for adverbs。 another head is looking for adjectives。

 Maybe another head is looking for prepositional phrases， etctera， etca。😊，Okay。

 so those extra little， little linear activation layers end up making a big difference。Okay。

 so that's what multi head attention really is。 It's just shoving a couple extra activation layers into the computation so that the model could segment the could segment the processing up。

 and look for different aspects of the language。 And this is four heads。 But， you know， I mean。

 I'm sure UP T has thousands It has model。 It has thousands of heads going for it。😊。

Using thousands of heads or if if not hundreds of thousands。Does that make sense？O。

So that's how multiheaded attention works。 And again， there's a good way to visualize this。

 They give an example in the paper where you have multiple heads。

 Each of these colors corresponds to a different head with the actual opacity corresponding to the value of attention。

 And you see that， for instance， one head is one head connects making with difficult very well。

 Another head is connecting more with difficult。 So one head is like one head is making is connecting adjectives with or adjectives and adverbs。

 Another head is connecting different nouns or verbs with verbs with。😊，Adverbs， that sort of thing。

So each of it has gets trained to do some different thing。

Similar to how in a convolutional neural network， each of the filters gets trained to look at a different aspect of the picture。

 right， All these concepts are related。 You basically give the model more space and more segmented space。

 And each of those segmented spaces starts looking for a different thing。😊，Makes sense。

So attention is actually the hardest thing to understand with， with these。

With these transformer models。 So by all means， you could either watch your recording again or look up some other videos。

 But eventually it will click， look up some explanations。 eventually click。 It will click。Okay。

 so the rest of the。The rest of the， the rest of the encoder is pretty standard。

 You go from the multi head attention， you add it to the original input embedding， you add it。

 you normalize it。 Remember that batch normalization step。 that's very present here as well。

Then you pass all of this again to a fee forward network， then you add it， then you add those。

 the input and output of that together， you again normalize it。

 so all of these things seen we have seen before and again the linear layers are trainable。

 the normalizations have two trainable parameters， so the model just learn something。嗯。

So all of that and that is basically your embedding your encoder。

 so your encoder will output a sequence length times the model dimension size matrix where every row corresponds every row is a vector of size model dimension and that corresponds to you know some semantic information about the sequence about that token and about how it relates to sequence as a whole。

Okay。So。Oh。Where。That doesn't make sense。Okay， I don't know where the settings for these went。

 but let's just， let's just go through to Python。I was supposed to be all of these are supposed to be sides。

 well， whatever。So now we have the decoder。The decoder is almost exactly the same as the encoder。But。

The decoder is is almost exactly the same as encoder， but it has， it has two differences。

One is the masked attention。It's simply the idea that。You could。

TheThe mass attention is simply the idea that in the decoder stage。

A decoder is supposed to get a sequence in token by token。

 and alpha is sequenced token by token by token。So what you would don't want the decoder to do is if you have a sequence of。

 let's say， the studious student graduated with honors。

If the decoder is supposed to output the sequence， it can't look forward。

 It can't look forward and see， and see that， okay， there's a student here。

 so I should output studios right now。 It should be， you know， deterministic。 It should be forward。

 It should only be able to look forward in time， not in the future， right。So。Because of that。

 the attention。The attention for these values should be negated。Okay。

 the attention in these the attention for the values forward in time in the future should be negated。

 so the decoder can't look forward in time。And so the easiest way to do that， I mean， this is softm。

So basically， you want to pass that you want to pass these through a softm function。

 So the easiest way to make these all 0 is to simply make them negative infinity that way。

 this will be the biggest value。 And all of these will be small， tiny values。

 So you'll end up with 1，0，0，000。 Allright， That's just how softm。

So this is what's called a mask attention。 you just basically multi this multiply this layer by a mask or you add oh sorry you add the mask to this layer and this mask is literally zeros here。

 so we're preserving the original values plus negative infinity here。

Or negative unbelievably large value。 And then you get the mass attention。

And so that's so that's one aspect of the decoder that's different。

 The other aspect of the decoder that's different is cross attention， cross attention。

 If we look at this model again。There you go。We see that the embedding。

 the stuff we calculated and embedding has to come into play somewhere。And the place it comes into。

 the place it comes into play with is in the attention mechanism。 Okay。

 so we have one attention mechanism in the decoder。 That's as normal。

 That's the same as the the prior， that's the same as the prior attention mechanism， but mass。

 But now。😊，We have another attention mechanism。 And a new attention mechanism is simply trying。

To is simply trying to take information from the encoder and use it to determine what parts of the decoder input I should actually。

Cause what parts of the decoder input I should actually care about。Okay， so because of that。

So because of that， we need some， we need this， the the output of the encoder to go into some inputs of the some inputs of the attention here。

 And specifically how they do it in the vwaonic paper is simply that the key matrix。

And the value matrix come from that encoding matrix。Okay。

 and a queryrry matrix is the decoding matrix。 is the decoding input。

So what happens when you do this， Well， it means that you get the queries for each of the rows and the queries。

 it starts， it's multipied by the encoder， which has information about you know， the embedding。

 whatever was the input， the actual what you need to pay attention to So you multiply those together。

 you get a vector that's like， okay， it's based off this input into the decoder and what we got from the encoder。

You need to pay attention to these values from the encoder and use those values from the encoder to combine it with the decoder input to generate a new output。

Does that make sense？Okay， we're gonna， I'm gonna this will make sense if we look， I'm gonna。

 I know I'm out of time。 but I will， this will make sense if we look at inference。And so inference。

 this is how inference works。Let's say we have a question answer task。

Let's say we have a question and answer task in this。 and we want to use transformers to answer it。

 Okay， so the， so the input to our， to our model is。Start a sentence。

 There's always a token that represents the start a sentence。

 There's always a token that represents the end of sentence。 Okay， so let's say the， the token。

 we have a， we have a， we have a task that says start a sentence。 Mary has。Mary had three apples。

 but ate one。 How many does she have now。And so we put this sequence into the transformer。

 We get an actual in we get an actual matrix from the encoding。 No， we get a actual we get an actual。

😊，We get an actual matrix。Sorry， oh， from the embed， yeah， from the encoding layer。 we get。

 we feed it， we feed this sequence into the encoding layer。

 We get an actual sequence times the dimension of a model encoding matrix。And then we pass that into。

 we pass that value into this multi head attention。We have。

 And then what we need to do for the decoder， we need to prime it。 Okay， we need to prime it。

 So we need to generate some values。 So we start off by having we start off by having a start a sentence spokenken。

 and having the decoder go through and generate the next value after start a sequence。

 It's gonna actually generate the word it's going guess the word Mary。 Then after that。

 we're going have the decoder go through and generate the next the next word。

 it's going generate the word has and so on。 So what is it doing when it's generated the next word。

 it's looking at the previous words， it's already generated。

And then we go through the decoding stages up until we get to the softmax layer。

 And then once we get to the softmax layer， we get。

 we get a probability distribution for every single word in the vocabulary。😊，And based off， what。

The words are most probable。 what words are most probable。

Then we actually take that word and we add it to the sequence the decoder has generated。

 So in this case， we start off that we have generated the sentence Mary has so far。

 So we go through the decoding step。And so we go through the decoding step at the softm。

 We get a bunch of， we look at all the vocabulary words。 And so for some of the words。

 there's gonna be almost no probability。 like banana。 there's Mary has banana。

 doesn't make a lot of sense。 So we're gonna say 0。01。😊，It's gonna be a low probability。

 But therefore， in some of the numbers， theres gonna be a higher probability。So。

 the higher probability number。We could just choose that number and add it to our sequence。

 So we go from start a sentence Mary has to Mary has one。And that will be our new sequence。

 And then if we want to if we want to generate the next， if we want to generate the next sequence。

 we put Mary has one into the input here。 We keep the embedding We keep the embedding the same。

 The embedding vector stays the same。 And then we generate the next probability distributions for the vocabab space。

So。That's how inference works。 I know that's a lot to take in。

 So next time I think what I'm gonna do， I'm gonna to spend a little bit more time discussing training and and inference on this and go over the transformer model one more time really quick to make sure everyone has it down。

 But hopefully this has whatt your appetite， this has sort of sparked some some thoughts。

 And next time， if you have more questions you can ask me。 But yeah。

 So that's the beginning of how the transformer model works。😊，嗯。Com吗。My trackpas says stuff working。

 Its sold。 Okay， so we're gonna talk about inference and training more tomorrow。

 But that's it for today。 The project descriptions。 I mean， they're actually updated。

 And I think they're they're updated on my over。 I have to update the Github drive。

 And I'm gonna update the website today slash tomorrow。 And homework 10 will be assigned tomorrow。

 and most importantly， have a good weekend。😊，Yeah， so keep an eye out of the。All right。

 thank you guys。I get there。nel 7。

![](img/610a9ab13363929423b8e3c41e7cd199_5.png)