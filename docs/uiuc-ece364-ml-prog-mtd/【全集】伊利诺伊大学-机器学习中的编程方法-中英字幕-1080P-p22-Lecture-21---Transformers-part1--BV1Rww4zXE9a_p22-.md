# 【全集】伊利诺伊大学-机器学习中的编程方法-中英字幕-1080P-p22-Lecture-21---Transformers-part1--BV1Rww4zXE9a_p22-

Yeah， although time me， I need to fix it anyway， yeah， so。

Let me make sure the screen is getting projected。

![](img/41aef183c5a0f59aac90280da97cb26b_1.png)

All right， okay。So。Following off last week's lecture， I felt like last week's。

 I felt like Thursday's lecture was a little rough。



![](img/41aef183c5a0f59aac90280da97cb26b_3.png)

And I thought about， you know， just continuing with some transformer， just some， you know。

 super like adding in some more information。 But I generally find that。

When your foundation is as shaky then every， then no matter what you add on top of it。

 it's still gonna be shaky。 It never ends well。 So what I want to do is go over to transformer lecture again。

But this time， I w to basically restructure it a bit so that we have a good idea of what we're doing。

 what inference is， what organization is， all of that。 Use do some basic coding model of。

 do some basic code snippets。 Look at that and then。You know。

 run through how the transformer attention works and all of that。So， hopefully。I mean。

 you guys have seen a lot of this before， I added in a lot of new content。

 especially sort of examples that you know we could explore and we could talk about and you know itll probably go faster than last time。

 but hopefully you know， going through this one more time。Will be beneficial， honestly。Above。

 be beyond anything else， it's most， if you want to get in this field。

 the most important thing you have to understand is transformers。

 most important thing you have to understand is intention。 So from that standpoint。

 it's probably a good idea is to just go over it again。 Make sure our understanding is strong， right。



![](img/41aef183c5a0f59aac90280da97cb26b_5.png)

So。Let's start off。 We left off。 So starting again， we left R N Ns because R N Ns are slow。

 basically。You have to process data sequentially。 This is true for both inferences and。You know。

 classification or any other NLP task， you have to basically put in data one word at a time。

 that's not a great thing。Do you imagine if you had to put in an image，1 pixel at a time。

 That was one of the examples in actual R an R paper。

 which was we put in image one later at one row at a time。 That's not great。 It's not。

 it's not ideal。 We want to be able to put in a lot of data at once computing relies on parallelization。

 Then there's issue， Then there's vanishing or exploding gradient issue。 Again， if we have。

A gradient is the function of multiple layers， and multiple layers will have gradients of either above or less than one。

 And so if you combine those， you could get something that goes trendsren towards 0。

 if all the layers have a gradient that's less than one or something that。Explse if all the。

 if all the layers have a gradient that's above one。 right。

 So that's what's known as vanishing gradient， vanishing or explode gradient problem。

And then there's the lack of attention。 Basically， an R processes each word in order and just looks at the word and all and has a hidden state to sort of。

Have an idea of what came before it， but not necessarily has a strong idea of what came before it。

 It's basically going to treat everything that I came before equally。 But we know the way we speak。

That's not necessarily a good thing， for instance， as I'm speaking right now。

 you're sort of listening to me and you're learning and you know that there are certain words that you're paying attention into。

For instance， when I say paying attention， you know that those two words are paying attention together and there certain words you're not you're not paying attention to。

 sort of stop wordss， the A， something like that。Just words that sort of allow us to have a flow into the language。

 but not necessarily are super informative。That's the issue of attention。 We don't want the。

 we don't want the networks to pay too much attention to the words that aren't related to the current word being processed。



![](img/41aef183c5a0f59aac90280da97cb26b_7.png)

So。To address these issues，wa， sorry， waswae and his colleagues at Google Research published a transformer model。

 which is in their paper， it was an encoder decoder model。 next lecture。

 we will talk about transformer models that have evolved since then。 We have encoder only the models。

 We have encoder only models。 We have decoder only models。 We have all sorts of different。

 we have layers。 We have all sorts of different variations on transformers。

 But this basic transformer is the one that preceded at all。

 so this will be our vehicle for exploration。So。This first step。

To use this transformer first step in， in this model。Is。Let's first talk about tokenization。Okay。

 because how we actually input a， how we input data into the model matters and the model can't take in。

A symbol， right， That's not， that's not a thing。 A model only takes in numbers， right。

 All these machine learning models only take in month numbers。

 So last in one of the previous lectures， I believe it was R and N lecture。

 we talked about one hot encoding。 where for each symbol。

 we put that we had a place in the vector that that was related to that symbol And so the symbol。

 the vector associated with a certain symbol would be 0，0，0，0。

1 for the place that corresponds to that symbol and then 0，0，0，0， That was one hot encoding。

 So we're gonna do something different。 we can't really do that when our vab。

 when our vocabulary size is in the hundreds of thousands。 maybe soon to be millions。



![](img/41aef183c5a0f59aac90280da97cb26b_9.png)

With our book cap， we are having one hot encoding for。

Having one hot back there that are million that basically our a million long is， is absurd， so。

What we need to do is tokenization， right， We need to be able to break language up into lital parts。

 into descriptive parts， but not too descriptive。Now， not not not。Not under descriptive。

 not super abstract， not super descriptive。 We have to find a good balance there。



![](img/41aef183c5a0f59aac90280da97cb26b_11.png)

So as we described last time， we have this idea where we have multiple different tokenization methods。

 We have the character based tokenization。 This is primarily what we do with one hot encoding。

 We break， we break words up into characters， even spaces。

 And then each of the characters gets assigned a particular number。 Bam。

 you put in the number into the machine learning network。 and then it uses that。😊。



![](img/41aef183c5a0f59aac90280da97cb26b_13.png)

Okay，You have word basedcod。 You have。Where each word is assigned a particular number。

 and then we put that， and then that number gets fed to our machine learning network。

 And it uses that。 Now， the benefit here is that the encoding space for this is pretty small。

Very small， right， It's only the number of characters being codinging space for this is pretty large。

 right， It's just all the words。Right， which， I mean， there are。I forgot。

 I forgot how many I forgot how many words there Miriam Wasster says exists in the English English。

 I think is on the word of 100000， right。So。Let's so if we have a number for each word， great。

 But then the issue becomes， you know， there are， what about things that aren't standard English。

 What about our names， Those aren't don't necessarily exist in the English language。

 but we still need to represent them。 Now， we could do a combination。

Of this of have character have have just have words and have characters for all the things for all the words that don't exist in the in the word list。

 That's good。 Or we can have a combination of things， right， So， for instance。

The Ngram based approach is the combination of things。 iss a combination of word based。 For instance。

 you want the word study in the in the， in the token to be tokenized。

 but it might be good to tokenize， basically S T U D。As one thing。 And then why as another。

E I U I O US as another thing。Yeah， I don't know any other I don't know any other suffixes were we studied。

 but it might be good to basically encode a word in a bunch of series of suffixes。

 because then we could combine different words， different suffixes。 right。

 We compress the vocab space。 but at the same time， we don't make it so small that we need to。

 that we need to do every single particular vector。😊，So。So， that's the。That's the， sorry。So。

 that's what's。That's what， that's whats。That's what tokenization is。So now。

 if we want to see tokenization in the real world， let's look at an actual example of tokenization。

 Last time we looked online about four examples of tokenization。

 But now I want to actually show you tokenization and code。



![](img/41aef183c5a0f59aac90280da97cb26b_15.png)

So what I'm gonna do here is I'm gonna cheat a little。 Well， it's not cheating。

 I'm just gonna download a pretrain model。 Okay， a pretrain transformer model。

 So a pretrain transform， a pretrain model is simply a model that someone has spent the time and effort building and training on some。

Some corpus of data， you know， they got a bunch of data from the Internet。

 They had a transformer model， Google， Cha Google， Amazon， Facebook， Everyone has their own LMs。

 They build the transformer model。 Start off with some random seed。

 and then they train it on the on the Internet。 Okay， and then they get a particular model。

 And then they release that model for all of us to use because they're a good altruists， right。

So all I'm doing here is I'm using， I'm， I'm。Loading a pret model。 And in this case。

 I'm loading a very tiny， not super smart pret model。 This is。

 this is distill G T 2 because I wanted to work on my actual on a CPU。

 I don't have a GPU on that laptop。 So all， all we are doing is basically we're asking the pietorch to find。

This model and download it and also find and also download its tokenizer。 Okay， so models tokenizer。

 And so model， each model has a particular。Tokenization scheme， okay， so。All the tokenizer is doing。

 The tokenizer is simply a pieytorrch object that looks at some tokenization scheme and converts text into tokens。

So。The token is is oh。 the actual tokenization scheme is basically like just a collection of tokens。

The tokenizer is basically what breaks the words up into that collection of tokens。

 and you don't need a different tokenizer。 You don't need a different program per model， because。

Why you all they're all doing the same thing。 They just have a list of tokens and then a list of tokens。

 a list of associated numeric Is。 And then all the then all they're all just simply taking in the text and greedy decoding them into tokens。

Does that make sense？So all I'm doing here is I'm loading a model。 I'm putting it in evaluation mode。

 We talked about that。 If I'm on it， we don't want it in。

We don't want it in training mode because then we don't want to actually change the model。

 At least not currently。 We'll talk about that more next time。 So what we'll do。



![](img/41aef183c5a0f59aac90280da97cb26b_17.png)

I。Oh， I I downloaded the same thing again。 Okay， whoa。It doesn't have to be efficient。

 I download the tokenizer again。 So what we'll do is we'll simply take the tokenizer。

 We take a piece of sample text。The quick brown fox， we encode that text。

 We tell the tokenizer to encode that text into a series of input Is。

 or we could tell that tokenizer to tokenize。Into a series of tokens。

And then we'll have a bunch of decod tokens。 And then we'll then if we encode it。

 and then if we encoded the string as a series of numeric numbers。

 we could also decode it based off the tokenizer。 Okay， so if we do this， the quick brown f。

 it gets tokenized as this， Okay， this special character， G。😊，G。Dot。This。

 this is basically just a random sample character that's that。

This particular model uses to denote a space。 Okay， it's not the same across all models。

 There's no standards here。 So this model in the and needs it needed to denote this space as something。

 It shows this un code character because apparently， maybe in its corepus of density'。

 this un code character used anywhere else and it thought it's safe。



![](img/41aef183c5a0f59aac90280da97cb26b_19.png)

![](img/41aef183c5a0f59aac90280da97cb26b_20.png)

So。You could tokenize that sentence like so。 basically have tokens， V G quick， G Brown， G Fox。

Or you could take the IDs。 you could first generate the IDs。

 These are the IDs that we would actually put put into the model。

 and then we could decode them using the same tokenization scheme。 again。

 this token that thisray here is basically just a dictionary it downloads so we could decode them using that dictionary and gets the original words。

 hopefully back。Yeah， please。Oh， that's a good question。

 Why not just use space for the encoded character In general。

 you don't want to just use space because it becomes hard to write code。

 especially if you're looking for a particular token， then youve just insert in space。

 And it's unclear。 You know， different compilers do weird things with spaces， right， So in general。

 you just。Put it as some character。嗯。And then， you know， if you， you could play around this。

 for instance， one thing we， thing we discussed last time was that there is a difference between space word and then that word alone。

 So in this case， the this with no space corresponds to a token ID D 4，6，4 with the space。



![](img/41aef183c5a0f59aac90280da97cb26b_22.png)

No， come on。 Oh， because I already started the computer。 That's why I's taking a minute。Yep。

 with the space， it has a different token I D，3，8，3。 You could play around with the tokenization。

 and you could play around with the different models as well。



![](img/41aef183c5a0f59aac90280da97cb26b_24.png)

Okay， all right。 so hopefully that makes sense。So a couple of things to keep in mind。

 token is not equal to word。 G2， again， thank you。 Like they use。

 they use the special characters to represent leading spaces。

 The number of tokens depends on how how the text is broken into sub wordss in this particular case we' very lucky。

 I mean， all each each word in the text corresponds to a particular token that's not necessarily always the case。

😊，呃这。

![](img/41aef183c5a0f59aac90280da97cb26b_26.png)

So。Now that we understand tokenization， let's talk about how inference works。

How do we get the model to actually generate a piece of text？ That's。

 that's pretty much what we're interested in。 right， That's what Cha EPT does。

 That's what all the modern language models do。 That's their primary use case to generate a actual。

A actual string。So how do we generate an actual string？ Well。

 let's look at what we get when we insert。A input sequence into the model。So if we have， so again。

 where we generated the model from the previous thing。 And then if we enter in an input sequence。

How is storagech not defined。How， how is that possible， Why are you doing that。You know， you know。

 it's defined。 You know， it's defined。

![](img/41aef183c5a0f59aac90280da97cb26b_28.png)

Okay， yeah， okay。 No， that that works。 Okay， so。So。Let's say we want to。

 we have a bunch of input I Ds。 We encode the quick round f into the， you know， numbers， the。

 the the sequence of four numbers。And then this is the sequence of four numbers that we input that we that we turn the brown fox into。

 And that all we're doing is that we're inputting this， we're inputting this thing into the model。

And the model， and the model objects remember， is defined。 Like。

 so we're just downloading a particular LM model from， from this from from a pretrain database。



![](img/41aef183c5a0f59aac90280da97cb26b_30.png)

![](img/41aef183c5a0f59aac90280da97cb26b_31.png)

And then， we get。Something out。 We got a huge matrix out。This is the shape of what we get out。 Okay。

 we get out what's called 8 logics。And this is the shape of the logic。 It has one row，4 columns， and。

50257。Things excellent， right， So the question is， what are each of these things。

 What do each of these dimensions represent。

![](img/41aef183c5a0f59aac90280da97cb26b_33.png)

So。Here's the key。 Here's the idea。First， first dimension represents batch size。 Okay， batch size。

 I mean， you you guys have you guys are well acquainted with batch sizes by now。

 So all we're do is so， you know， generally， people like to process things in batches because。

 you know， computing power is limited， so。

![](img/41aef183c5a0f59aac90280da97cb26b_35.png)

![](img/41aef183c5a0f59aac90280da97cb26b_36.png)

Bash size is always sort of a。A parameter will you we to input an output of the models。Okay。

 second option is the sequeing。The sequence length is the sequence length of the input。 So over here。

 we had a sequence length that was four elements long。 We get a sequence length。 That is 4。



![](img/41aef183c5a0f59aac90280da97cb26b_38.png)

Dimenssions and why。

![](img/41aef183c5a0f59aac90280da97cb26b_40.png)

The the third dimension represents the vocab size。Represents the number of tokens in the vocabulary of this particular model。

 So in G， in distilled G2。G distill G P2 who has a vocabulary size of 50257。



![](img/41aef183c5a0f59aac90280da97cb26b_42.png)

![](img/41aef183c5a0f59aac90280da97cb26b_43.png)

Okay， so what is this model， So what does this model tell us well。Each logic。

Each lo each at each place。For some， I represents a models's prediction of what token should come next after the I token。

Okay， so。The logic of whatever 1，0， or， I mean，0，0。

 that vector represents what should come after the first token。 So the first token is the。

This represents the probability space。Of what should come after that first token， Similarlyly。

 the what should come after the second token， the third token。

 And this represents what should come after the very last token， which would be in our case 3。

 There are only four sequences， right， So what the model outputs is a vector after each token。

That the vector in it contains a probability。That corresponds to each particular token in the vocab。

And so each so the probability， basically says， how probable should。

 how probable is this vocab item to come after this sequence item。Okay， so this vote， So this。

 this particular vector， this will be just one vector。one dimensional vector。

 This vector gives us a probability， gives us a series of values。

 and each of those values corresponds to the to if this particular vocab element comes after。

The quick brown fox comes after the word f。Yeah， please own it。



![](img/41aef183c5a0f59aac90280da97cb26b_45.png)

Yeah， in the， in the above example， yeah， So this will be， yeah。

 it would be a vector with that that many elements。 You might have to do a squeezer on sedes to like。

 get the get like remove the one dimensions， the single element dimensions。 But yeah。

 it becomes a vector。 So we could do that actually。😊，So generating a long sequence。

Becomes a principle。Of selecting of starting off with some word。Then putting it through the model。

Then we get a distribution。Of all the particular characters。

 And each come next to the this distribution， we have number corresponding to。

 does that character come after the last token。And then， we。Have a choice。 We have。

 We need to build more， right， We need to build a string。 So what we'll do。

 at least in this initial stage， is we'll do what's called greedy decoding Every time we get a particular probability distribution。

 we'll select the character that is most probable。 Okay。

 that the model says is most likely to come after the input that we've put in so far。

 So if we start off with the meaning of life is。😊，The model could say that the next most probable token is 2。

 And then so we'll put that。Into the input， the meaning of life is to put that into the model。

Then the model will give you a new probability curve。 And then you have。

 you have a bunch of different characters that it says are probable。B seems very probable。

 Live also might make sense， but we're gonna go with B because it's the most probable。

 So we'll say the meaning of life is to B。 And then we'll put it into the model。

 And then we look for the characters that come that that the model thinks could come after this value。

 It think understood could come after that。Very close behind。 if things able could come after that。

 The meaning of life is to be understood。 The meaning of life is to be able。

 The meaning of life is to be a。 All of these all of these things sound roughly correct， right。

 There doesn't seem to be anything wrong with any， any particular choice。

 which is probably why the probabilities of these choices are very close together， so。So we again。

 we just choose one。 We can choose the most probable to the meaning of life is to be understood。

 and we go on and on and on。Okay， that's how inference works。 So that is the， the that's the concept。

 But， you know。

![](img/41aef183c5a0f59aac90280da97cb26b_47.png)

The beauty of this course is， I'll give you actual code example。



![](img/41aef183c5a0f59aac90280da97cb26b_49.png)

So what we're doing here。Oh， man， okay。

![](img/41aef183c5a0f59aac90280da97cb26b_51.png)

Actually， ex。So what we're doing here again， we have an input idea in code。

 and then we get a particular output。 So all this function is doing is that it's generating a step。

 a particular step。 It's taking in the model。 It's taking the tokenizer。

 It's taking an input input text。 And and I'm taking in a device CPU because that's helpful。

 It makes it more generalizable I'm sure many of you have found out that using a GP is nice。

 So in this case， I'm leaving I'm leaving default that CPU to make things。😊，Easier for you guys。

 but feel you should change it， so。What all this model is doing is it's taking in the input。

 It's generating the input Ids。 It's then putting those input Is into the model。

 It's generating the output distribution。 It's looking at the output distribution。

 looking at the output distribution after the last token。

Then it's putting the output distribution after last token through a softm function seems like a good idea。

 right， Softmax， when you get a probability distribution and you want to process it。

 should you probably use softmax。 So it's putting it through a softmax。



![](img/41aef183c5a0f59aac90280da97cb26b_53.png)

Later， then。We choose the top K， the top K elements。 Let's say the top 10。

 This is just for illusstrative purposes。 Let's just say， look at。

 see what the top 10 possible choices are。

![](img/41aef183c5a0f59aac90280da97cb26b_55.png)

And then we decode these choices。 Again， these are numbers， these probabilities， these。

 these indices are numbers。 So we got to decode them。



![](img/41aef183c5a0f59aac90280da97cb26b_57.png)

嗯。And then， we choose the。We choose the we choose the next token based off createdy decoding。

 We add it to the input text。And then we do the same thing over and over and over again。 Okay。

 so this is how this function works。 Just just so you know。

 And this is this is an example of using the function。 So we start off with the text。

 The meaning of life is We put this text text into into that generate step function。

 We put its tokenizer in。 we put the text。 We put the model in。 leave it working on CPU。

 And so we see meaning of life is the next， the next tokens are2。 not a， meaning of life is2。

 that sounds good。 The meaning of life is not， I can imagine that's fine。 The meaning of life is a。

 that's okay， too。 the meaning of life is that。😊。

![](img/41aef183c5a0f59aac90280da97cb26b_59.png)

That that English is a little k ky， but I think that's fine。

 So we just choose the most probable thing， which is 2。And then。And then we go on。

 we input in the meaning of life is2 into the model。

 and then we see the most probable tokens to B is most most probable。 The meaning of life is2 B。

 sounds， that sounds good。 The meaning of life is to live。 also sounds okay。

 The meaning of life is to say。😊，That's a bit weird and conceptually。 But I think that sounds okay。

 English English wise。 So you just choose the most probable token。 The meaning of life is to be。

 again， we go down， we see the most proable， we see the most probable tokens understood able A。

 the meaning of life is to be A， meaning the meaning of life is to be lived。😊，That's fine。

 The meaning life is to be found that that could work and all of that， right。So we go on， we go on。

 we update the meaning of life is to be understood。 And then we go on， move forward and forward。

Does that make sense。Does anyone want to know what what this I really do want to know Oh you want's Yeah。

's， it's a very unsatisying answer。 So I hate to spoil life for you。 But yeah， if we run it。

 So new new function just generate end tokens。 And if we run it， if we run it for， I don't know，20。

 it's just the meaning of life is to be understood as a whole and to be understood as a whole and to be understood as a whole And yeah。

 so。😊，That it was doing good。And then it sort of got stuck in a loop， which， you know。

 happens with these simple models。 Does this model ever like。That's a good question。

So does this model end sentences is So G 2 was a very unrefined model。 And it was， it was。

 it was very unrefined model。 And the biggest reason it was unrefined is because the it didn't have any special characters。

 So it never really had any way to tell， tell the user or tell， you know。

 the machine or render that I want to end here。Future models。

 And we'll talk about this more next time。 More models， you'll see that current Cha E T 3，4。

 the llmas or whatever are all trained with what's known as special tokens。

 So one of the special tokens is sort of the end of sentence， E O token。 and then those models。

 when they're finished， they spit out the E O token。

 And then that signals to sort of the wrappper that you should stop generating tokens。😊。

This this was much this was't before all of that。 So that's why it sort of gets stuck in a loop。

 Almost every language model。 If you they don't have the special tokens and they're like simple。

 they get stuck in a loop because you still want them to generate， right， if they don't say。

 and itll just keep saying， generate more， generate more， generate more。 And at a certain point。

 I mean， you're just gonna get into a pattern， right， It becomes a deterministic loop。嗯。O。F。

 seemsms good。 under we understand what inference is。

 I really want to drive drive home to the point about what we're trying to do， what。

 what we're trying to infer because then when we talk about the transformer architecture。

 it becomes much more logical of what the inputs are and what the outputs are。

 And then we're just filling in sort of in between parts， yeah。😊，Oh， sorry， I didn't see you there。

 I'm not wearing my glasses。 that's why I'm not ignoring ignoring you。ま。对二。どうこ願大す。



![](img/41aef183c5a0f59aac90280da97cb26b_61.png)

![](img/41aef183c5a0f59aac90280da97cb26b_62.png)

![](img/41aef183c5a0f59aac90280da97cb26b_63.png)

![](img/41aef183c5a0f59aac90280da97cb26b_64.png)

![](img/41aef183c5a0f59aac90280da97cb26b_65.png)

![](img/41aef183c5a0f59aac90280da97cb26b_66.png)

![](img/41aef183c5a0f59aac90280da97cb26b_67.png)

![](img/41aef183c5a0f59aac90280da97cb26b_68.png)

![](img/41aef183c5a0f59aac90280da97cb26b_69.png)

![](img/41aef183c5a0f59aac90280da97cb26b_70.png)

![](img/41aef183c5a0f59aac90280da97cb26b_71.png)

![](img/41aef183c5a0f59aac90280da97cb26b_72.png)

![](img/41aef183c5a0f59aac90280da97cb26b_73.png)

![](img/41aef183c5a0f59aac90280da97cb26b_74.png)

![](img/41aef183c5a0f59aac90280da97cb26b_75.png)

![](img/41aef183c5a0f59aac90280da97cb26b_76.png)

![](img/41aef183c5a0f59aac90280da97cb26b_77.png)

![](img/41aef183c5a0f59aac90280da97cb26b_78.png)