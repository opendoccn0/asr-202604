# 【全集】伊利诺伊大学-机器学习中的编程方法-中英字幕-1080P-p02-Lecture-1---PyTorch存储、索引、CPU-GPU、数据类型与函数--BV1Rww4zXE9a_p2-

All right。All right so。Is my， the mic working。I am not hearing it。 Is it working。

You you hearing that。 okay， yeah， it's working。 All right。 it sounds different today。Hopefully。

 if you're watching a recording， hopefully you could turn up your volume or something。 I'm sorry。

 Okay， yeah， so today's the second lecture。In this section of 364， one quick announcement。

 I know a couple people joined late， and。Like for piazza and for piazza。

 you have to like I have to manually add people。 So if you joined late and you're not added to piazza yet。

 p ping me like just email me and I'll add you to piazza。 It's not it's not a canvas should be fine。

 Piazza who's probably not fine。 Prairie learn， you should be able to add yourself。

 So if you have any access difficulties。 Ping me。 that's that's moral。 Okay， so。Let's see。 So today。

 today's lecture is on high torch storage， indexing， CPU， GPU data types and functions。 So last time。

 if you'll recall， we went over。We went over a brief introduction to Pytorrch。

 you know that whole Alexnet example， that's our goal towards the end of the semester to be able to write a deep neural network without too much difficulty fairly quickly in Pytorrch。

And so that's roughly the skill level you need。 That's approximately the skill level you need for interviews。

 So if we get there， should help everyone out。So。We introduced ourselves to tensors。

 and now we are going continue on with tensors， talk about indexing。

And then we are gonna talk about functions and。Just sort of using pie to to view the computing pipeline。

 And then next week， we'll brush up on linear algebra。 And then we could finally start writing some。

 doing some auto gradients and regression stuff。All right， so。Yeah， advanced slicing indexing。

 common activation functions。Multi function derivations and。Computation graph。So by the way。

 all misspellings are intentional。 I I am going to Trump route and being like， whatever。

 whatever is on the screen is totally intentional。Let's see how that works。 Okay， so。

And so tensor storage。Let's talk about tensor storage first。

 And then all of you have taken 220 already and recall that there is a memory hierarchy in every computing system that works together to deliver as much data to the processor as fast as possible。

 I am seeing a red flickering。 So everyone else is seeing that， too， right。 Okay， let me just。😊。

This is getting a little no。Wait， did it work。Oh my God， okay， one sec。哎。Let me try。Alternate。

Al right， any let red fliping。 No， perfect。 alright， so。Okay， so everyone here has taken 2 20。Okay。

 I thought it's awesome。 and we know that there is a memory hierarchy at work。😊。

That we need to get data into the CPU into a processing unit。 We have GPs now。

 we have all we have tensor processing units also， so we need to get data into a processing unit。

 but we know our processing units are small because they're small because they need to be fast and yet getting all that data into that small space is a difficulty right。

 So we have a hierarchy at work。 mainly we have registers that are close to the processing units that are close to the AU that。

To that can be accessed within a cycle。 And given that modern memory modern chips are run at a couple gigahertz speed。

Those the fastest memory runs at about tens of nanoseconds right so we have those registers。

 and then we have multiple levels up。 We have caches that exist on the CPU that give you more space。

 allow you to store more data， but also it comes at a cost， they're slower and then we have RA。

 but in the CPU and GP space where again， we could store more data。

 but you have to cross the DDR bridge in order to get to that data So that's again。

 it's the latency penalty and then we have hard and then we have hard disks which。Are another。

 another， which can store even more data。 But again， it's another re latency issue。 And then finally。

Well， even though it's being， even though it's being slowly phased out there。

 still do exist tape drives in server farms where you could store a large amount of data。

 but they're also incredibly store。 So incredibly slow。

 So this is more for data that you will rarely， if ever access， but you don't want to lose。

 And then as you go， you have data that you rarely that you sometimes access。

 but don't need immediately， you could store it。 And then when you want to access it。

 this data gets transferred to Ram。 the Ram data gets transferred to cash cache data gets transferred to CPU and so on。

 oh， that should be CPU registers， not Ram。 Okay， small， small typo there。嗯。Okay。

 so the point of this slide is that there is a inverse hierarchy between。Between size and latency。

 right？So， or actually， size and latency are closely correlated。 Let's say that。

 A size and latency are closely correlated， but latency， we want as small as possible size。

 We want as big as possible。 So you get a nice little curve there。Right。

 so that's our that's the issue。 And the issue is especially pronounced when you are dealing with modern AI applications that have just become increasingly larger。

 I think I。Don't think open AI reveals this explicitly。

 but their models are well into the trillions of parameters large。 and so。So the question is。

 when you're developing a data intensive computing application。Or not or， you know。

 the data includes both the training， inference data， but also the model data。

 all the weights that the model， all the weights that the model has。The question is。

Where is the data， How do I get it there。Does all the data fit into machines at once。

 Do I need all the data to fit into the machine at once， You know， you could， in theory。

 train a large model on multiple GPs， as most large companies do today， But that is。

That is hard to get working， to get the training process working on multiple GPs。

 You need a lot of advanced computing techniques to do that。

 And can you load all your data into the CPU。AOr could you load all the data into the GPU around。

 And again， that's， that's a big question。 Most of the larger models on hugging face， you can't even。

Below them all on a single GPU。Which is the hard thing， right？So。There's no general answer。

 You just got to play it by year， but we have to be we have to be aware of the constraints。

 and more importantly， we have to try to be as conservative with our data as possible。

 We can we can't afford to waste anything。Okay。So。This is actually computing is almost cyclical because I remember about 20 years ago when I first learned computing。

 everyone was learning C。 and my computer science professor sort of beat into me the importance of freeing your memory at the end of every at the end of every program because the compiler back then didn't automatically do this。

 It wasn't as optimize as it was today。 then fast forward college 10 years later， Python comes along。

 No one cares about memory anymore。 memory is effectively free。 scripting languages take dominance。

 People don't care about memory anymore。 And now 10 years later， we're back to oh my and memory。

 we've used too much。😊，And now we have to be conservative with memory again。 So nice little。

 So you guys， hopefully， you guys in another 10 years， we won't。

 we won't need to worry about memory anymore。 And all the models fit。

 all the models fit and a small the CPUs。 But in the meantime， we have to， we have to be concerned。

 Okay， so。😊，Talking about memory。Talking about memory， let's go。

 let's continue our discussion on tensors。 And last time we talked about。

Striidedes and tensor views versus views versus actual memory allocations。 And so this time。

 let's continue on with that and talk about constiguity。So， as we remember。

Every tensor is stored in a。In a torch， thats storage container， this is just one。

 this is just one  struck inside the tensor object。 And this contains a data pointer。

A CPU pointer or or a kuda pointer to store the data into GPU Ram。嗯。It'st the number of size。

 element size and the strides， right， And so we know with these。With these things here。

 we could storear most dimensions of most tensor dimensions。

Most tensor dimensions in a continuous block of memory。

 and having it all in a continuous block of memory is actually a wonderful thing because it allows us to run things as fast as possible。

 right。😊，So， as an example， we have。A， we can initialize a random torch tensor， like so。

They use else。There we go。We can initialize a random torch sensor and we could actually test if the tensor is contiguous。

 there's a nice little helper function that by pi torch that allows you to check a memory。

 if the memory is contiguous and check what the size of the memory is。The shape， the size。

There we go。And。嗯。Yeah， what the size of the memory is along the first dimension and。诶。

as well fix this， I'll re uploadload it later。And what the where the various where where a is stored。

 and also if we want to put a in the CPU， we know where to where it goes， where the data pointer is。

 I mean， when we initialize it by default To assumeoos， you want to put the data in the CPU。

 So that's why B is also stored at the same location。And also， you could。Use some helper functions。

 for instance。You could have see。You could use the exponential functions to change around the data and have C stored at a new location。

嗯。Like so。And。Therefore。And so we do various operations and。We got various things。One quick question。

Oh， quick question before we move on。Sorry， why。Is。Why is C not of you。Just checking if you're awake。

I see none of you。And this is an incredibly super question， so same yeah。Yeah。

 you're changing the data， right， Yeah， Okay， Just Yeah， you're changing the data。 We still want。

 I mean， A， the A is still there， right， So we still need the original data So we' changing the data here。

 This is so therefore， this this right heres a new block of memory with exponential of the values in there。

 Good。 And also， remember that B is actually a view of a。 We know this because the two。😊。

Data pointers are exactly the same if they're since they're exactly the same。

 we know that when we said B is equal to a that CPU。

 it didn't allocate a new memory that instead Pi torch said well。

 do we really need to allocate a new memory instead I'll just allocate a new wrapper and have that wrapper point to the same same data as a and therefore。

That's what this is showing。 So B is a view of a。 And so when we change the value of A， A 1，1。

 we set it equal to 0， the value of B1，1 is also equal to 0。Okay， so that's the concept of views。

And so。Some more examples， for instance， if we。Initialize a。Tensor。A， a3 by three tensor。

 a that contains the values0 through 8。Then we could do some nice advanced indexing the same type of indexing we do with nupy arrays and take a subset of that tensor。

 For instance， if we want these values right here， we could simply say B is equal to a。1，2，3，1，2，3。

Now continue3 and 13。Right。So。That makes sense， right。I think that's reasonable。 So。

 so the one major thing to discuss to point out right now ahead of time。

 and we'll discuss this more is that pretty much every sort of slicing operation you could do in nu。

 you could do that with pie torch tensors also right Pi torch is pretty much has stolen a lot for nu pie。

 not stolen borrowed。 generous。 It borrowed with great with great affection。

 So everything you everything you could do with nu pie。

 pretty much that functionality is built in tensors also。😊，哎，干嘛。Here we go。Is B a view of a。No。

 why not。对。There are different sizes。 That is true。 They are different sizes。

 but we do know that views could be smaller， right， We could， for instance， have。 let's，'s。

 let me see if I could。No， maybe。B， okay， there we go。 I could， for instance， I could make。

I could say C is equal to。诶。What was dynamic。1， I don't know。F C。No， that's that's from later。

 There we go。 So， So that makes sense。 So if I do。What was it dot dot data pointer， There that。So。

 I want to print。Prince， a dot。对的。Wer。Okay。See that data pointer。They do look to be， oh。

 they are different。没人的。Yes， oh， well。Wow。Let let me do a sanity check right now。 As。3。3， oh， not。22。

S to 0。To1。A 2，1。 Oh， maybe it is different。 Oh yeah， no， no， they are。

 they are a view of each other。 So they are a view of each other。So we do a small test。 So if。

 if since a is smaller。Then C， if， if oh， if C was larger than a。

 let's say C was equal to a repeated， then I would totally agree with you。 So you can't fit。

 you can't。 It's the pigeonhole principle， right， You can't fit more memory into a smaller space。

 So you have to reallocate。 And pretty much whenever tensorflow has to reallocate memory。

 it just reallocate its entire block。 It doesn't like not doesn't when you have to reallocate memory。

 like you can't reallocate it in place because then you have to make sure the neighboring memory is not being used in all of that sort of。

So so it's still possible that。B is， is a view。 Well， B is smaller than it。 So in theory。

 we could still， we could still fit the data that B is referring to。 It's still。

Ftable in the in original A， right。So what do we think。Have I ruined your confidence in your answer。

 Yeah， I mean， it's still possible B is not a view of A。 that that doesn't disprove any。

 This hasn't disproved anything。 But this I just wanted to sort of get that sort of thought process out of here that just because you。

 the two memories are not the same。 The one can't be a view of the other。O。Okay， interesting。

 So that that would be， that would be interesting way to do it。

 So instead so if we wanted to represent B， we could use a little bit of we could use a bit of computing intelligence or like just some pattern recognition and be like。

 okay， since we only want this sub array。 then we just point the data to this point at 0。

 And then we point the data to this point at 0。 And then we just have the stride and this direction equal to 1 and destroyed stride and this direction equal to 2。

 And that should take care of most things， right， let's see what it actually does。😊，Come on。

 All right， Come on。 Oh， there we go。So。Little same storage helper function I wrote there because。

 of course， when I'm just looking at the data pointer。

 it gets a little misleading because as you just saw， the offsets。

 the offsets need to be accounted for。 But the the point of all of this is to say that yes。

 B is a view of A。 So even though B is a subset of a。😊，It is a view of a。Okay。

 that seems pretty reasonable， right， That seems pretty reasonable by adjusting the strides you could do a lot。

 You could pick out a subset of a tensor and you don't even need to reallocate any any new memory。

 which is kind of cool。 And the algorithms that go behind of this are actually kind of fun to look at。

 And they're not too hard to understand。 So if you guys ever have questions about that。

 There's some good resources。 I think there was a blog post I linked in the last lecture that you could look at。

 anyway， So。😊，Is be contiguous。Yes all。No。Why了。Yeah， well， what do you think， What do you think。so。

 because in memory。Considering the way E is set up。It's probably like four or five。Yeah。没。Like 4。

 five minutes it。That is true。 Yeah， that's， that's， that's a major apprehension here， right， Yeah。

 because in memory， when you， when we allocated a， you imagine that when a was allocated。

 the memory would go from 0，1，2，3，4，5，6，7。😊，And now you have B， which is going 4，5。 and then 7，8。

 You imagine there's a6 that's being omitted， right， So we could actually check。 There is a， again。

 helper function。 that checks。 B is contiguous。 and actually， you are absolutely right。 It is false。

 And so。😊，You guys didn't fall for the trap that I was hoping you would fall for to generate some instructions to me。

 this looks very contiguous。 right， The first time I tried using pi for， I was like。

 why wouldn't it be contiguous Because it's just this one block of memory， But again。

 as you guys correctly ascertained， you're going from a two This is a two dimensional structure and memory is always a one dimensional structure。

 A memory is just one list。😊，So， because of that。We have a 3D structure and we could represent it。

As a list of memory。 But really， what it comes down to is。

 and it would have been nice to actually match the code。😊，That was dumb。

 but but the point remains that when we， when we get to be， we could still。

 we don't need to allocate a new memory。 The strides take care of everything because we just point the data pointer here。

 stride of one in this direction。😊，And stride of2。It's stride to2 in this direction。 right。

 So everything worked。But。Oh， stride of3， sorry， stride of3 in that direction。

 So there is a mathematical way to make the strides work in the。

 in the sense that you won't need to allocate new memory。So。That's good。

 But the issue is that the memory is no longer contiguous。So。The question now is， does it matter？

This contiity matter。So。ItDoes contiity matter。 And I。

 and I tried to set up a quick experiment here where let's。

 let's imagine let's let's get two two tensors。 One is contiguous and one is not contiguous and just test how fast we could do。

Math operations on them。 Okay， so let's have let's just generate a random， random tensor。

 And let's next generate a noncontiguous tensor。 And one way to always reliably generate a noncontiguous tensor is to simply do a data transpose。

 That's because if you flip the rows and columns， then when you iterate through the rows。

 you're jumping a lot of spaces。 right， So when you take the transpose of。

 when you take the transpose of a piece of data， you're losing constiguity。 okay。😊，Now。

 is that an issue， Maybe， maybe not， but。We could test that。

 We're test that out by basically taking this noncontiguous vector and creating a new tensor that is contiguous。

 And that's， and that's very easy to do with this nice little play towards helper function。

 whatever to the tensor dot contiguous。 Okay， so dot contiguous right here。

 What this is doing is actually reallocating。😊，More memory。Okay， when you want。

 when you're transforming a noncontiguous sensor into a contiguous sensor， how do you do it。

 There's only one way， right， You have data that's noncontiguous and you need to force it to be contiguous。

 I mean， there's no other way than to create a new block of data and make sure all the data appears contiguously in it。

 right， in that new block， right？ So this is what this helper function is for contiguous。

 And then all we want to do is。Matri multi supply， the non contiguous vectors together and matrix multi supply the contiguous tensors together and see what we get。

 And so if we do this little experiment， we see that。😊，We get。哎。Small， but definitely noticeable。

Slow down if we for noncontguuous vector spaces。 So in this case。

 we have a approximately 20% slowdown。 This case we have， So this takes 01。1 hundredth of a second。

 This takes11200th of it the second。 Okay， so is it the end of the world。No， no。

 it's not the end of the world。 But if we scale this up。

If we scale this up to a massive machine learning model。

 suppose you're doing something with millions， trillions of parameters that could all either be contiguous or not contiguous。

 you know， things that take days to train that 20% could be the difference between getting your thing done。

Within the next 24 hours or waiting another 24 hours or having a week shaved off your training time or so on。

 Right， So 20% so 20% in this case， it's not。20% isn't especially significant in this case。

 but in a case where you're dealing with massive models， it could be significant。

 So one of the things that you should be。 So， again。

 speaking of data and data and being careful to track where your data is。

 Also be careful to track how your data is represented if it is constiguous。

 it's always better to have cons。Right， of course， it comes at of cost because you have to allocate a new memory block when you。

 when you force the data to be contiguous。Pluses of minuses。

Program machine learning is almost an art at this point， than science。Okay， any， any any questions。

No。Everything seems reasonable。All right， so。Now， let's we touched upon it earlier。

 but let's talk about indexing。Let me put this on， do not disturb。All right。So indexing。嗯。Indexing。

 so let's talk about basic indexing。 We got a torch。 we got a torch tensor。

 and we want to take a slice of it， as we saw in one of the earlier examples。

 So that's pretty simple。 We take a slice of B。 We take what what do we take， We take the two rows。

 the。One and two， and we take the one column。One and two one column。

 that would be that b is equal to this matrix here。 yep， that makes sense。A2 by one matrix， so。

And also， we could manipulate if we manipulate the data and B。

We also manipulate the data in A as well。So all that makes sense。嗯。Actually。

 this is probably a good example， just to remind you guys that it works both ways。

 it's not just if we manipulate A， B changes also， if we manipulate B， A changes also。Right。

So they share the same data space。 Okay， so you could effectively say they're both views of each other。

 That's why in， in Pi torch， I don't think there's any function that says， is there like。

Tensster dot is view because is viewt is a relative thing， right？

Everything can be a view of each other。 So really， the only way to see if something has a view is just to see if two tensors share the same data storage。

And that helper function I showed you earlier helps you with that。嗯。Let's see。

 So if we have a new10 by 10 tensor， we could。We could take every other row。And every。3。Yep。

 and every three columns between one and five。And so a little bit of advanced slicing here。 And。

 of course， if we change。And of course， if we change the value in B。Let me print A again。

That might be good。We also see that the value in A changes as well。嗯。No。For also， if we print a oh。

I did that there。 We changed the value in A also， okay， good。So。Also。

 if we look at the storage for both， again， we see that they have the exact same data pointer。

 so it makes sense that they would be views of each other。Advance indexing。All right， so I mean。

 I can't go through all of slicing and indexing in this lecture。

 There's actually like the amount of like cool little indexing stuff people come up with with Python is。

Iss its pretty nuts So I mean the the nuy documentation has a lot of good examples on indexing。

 but just a couple more that are maybe a little interesting。 for instance。

 we don't necessarily not everything has to be spaced out evenly we can index based off taking some random rows these are take some random rows and take the one and four column from each of these rows so take the one and four column from row 0 14 take the one and four column from row11114 that makes sense one4 column from row 4 row 3。

31，34， yup， makes sense。 So all that indexing works。I think all that is reasonable。No。Minimize that。

If we look at the data pointers。We get the data locations for the various tensors that we。That we。

Defined， based off each other。So alertness check is B of view of A。Yes。Okay， I mean。

 I like the logic where just， it's just a subset of a， right， So we should be able to， to we should。

😊，O。Okay， so that's the issue， right， So that's so the issue right here is that in theory。

B is B has less data than a， right？ So it seems like maybe we could like like the previous examples。

 we were able to create a view out of a because we only needed a couple subset of a to form a u tensor。

 right？ But but the issue here is that these are just effectively random numbers， right？

 So the stride is a single number in each dimension， right？ So if we have a stride。

 So the question is， what would the stride in the zeroeth dimension be here。😊。

There's no single number that could represent this mess， right， This is just a bunch of random rows。

 So because of that， B can't be B can't be a view of a。 And in fact。

 if we take a careful look at the data pointer right here。

We see that the data pointer is very different between A and B， right， It's not even an offset。

 It's just a significantly different data pointer。 And so B is definitely not a view of a And also the one other reason I put this in slides is because I was looking at this at two in the morning the other night and I was I looked at this And I was convinced these two data pointers were the same because I was only looking at the first couple numbers and I spent literally an hour at like one in the morning be like。

 how could this be possible。 Why is how is B a view of a， how is this working。

 And and I Googled like how do you slice how do you represent random slices as strides like a good like 20 times。

 I asked open AI。 I was going nuts。 but then eventually I looked deeper and I was like， oh。

 they're not the same data pointer。 all of this is to say that don't do what I don't do what I did。😊。

Build helper functions， build gooyies that don't that don't force you to look at raw data with your naked eye because that's almost guaranteed to screw over sometime。

 Okay， so that helper functions same storage， I highly recommend using it Anyway。

 I thought that you guys might fall into that trap， too。But it's good to see。 Okay， so new example。😊。

嗯。A is again，2 by 2D tensor from 0 to 100，0 to 99。 sorry， and we just want。Well。

 let me ask you guys something。 What is， what is B。What would， what would be。

 what would be be in this case， Jesus， What would， what would the tensor be。B， in this case， don。

 I can't think of another word。Any ideas。It would all be false。20。Only 20， okay， yeah， so。Yeah。😊。

Yeah， yeah， you caught yourself。 Okay， good。 So yeah， basically it would just。

 it's taking the first column of a and just checking if each one is equal to 20。

 which only one of them is only the value at index2 is equal to a。 So there's a true there。

 The rest of them will be false good。😊，All right。Good。

 I'm glad you your guys this pilot towards knowledge is still。Still very fresh。Alright。

 so same same similar things that you could do with C。 C， you could use another tensor。

 You could use a tensor B to define which rows， which rows and columns you want to index。

 So same thing as in nu effectively。You be just basically be this in dimension zero simply means。

Only look at row2， which means only look at this row and take all the values from this row makes sense。

 D is saying pretty much exactly the same this is just sort of a comparison。Makes sense， so。

Lots of nup slicing is all always very interesting。 There's。

 there's a select group of Python programmers that insist on doing writing code in as few lines as possible。

 and it's always interesting to see the slices some people come up with。嗯。And of course。嗯。Whoa。

 even looking at。It would be is B a is B a is B a view of a。No， right。

 It's two totally different things。 This is true false。 As just a hold it。

 B is definitely not a view of A。 is C A view of A。No， it's not。

 That's actually kind of an interesting thing。 C is not a view of a。

 mainly because the compiler doesn't always optimize perfectly。

 You're using something that you're using a variable that effectively could be random to index another tensor。

 and it does not like that。 The compiler does not like optimizing based on run runtime values。

 So usually， usually doesn't usually doesn't。😊，Creative view。 It creates a new array。um。But。

 of course， D is a view of a。Okay， for that reason， this is a deterministic thing。

 The compiler could。 The compiler has an easier time。

Easier time slicing based on deterministic values than other eras， which could could be any value。

This is， I personally think this is likely to change in。

This is likely to change probably by the time of Pi's orchestrary。Who knows？ Currently。

 That's what it does。嗯。Okay， let's see。Checking for。All multiples of 7。 That seems pretty simple。

 We just do exactly what we did before。 We just take a check if the modulus of 7 is equal to 0。

 print B， and then。We get a new tensor B。That's just truths and falses。

 and then we could use this new tensor B to index a to get a new array like this。

 so getting all the multiples of seven。All the good fun slicing。So， yeah。

 use use views whenever possible。Wwhichch pieytorrch tries to help you with， but of course。

 knowing how these slices work and knowing how slices are represented。

 that always helps you to optimize pieytorrch also compile pilot isn't perfect。

 you do have to rely on your own intuition a lot of the time。嗯。O。How much time do we have。

What do you guys think， You guys want to try a couple of these。

Or do you want to move on to your next topic。对。You want to try。

 Let's try let's try some of these quickly。 How will we extract every third row。

 every third element of the last row。 And let's say x is right here。 So I could。I could write。Here。

 I could right below this。嗯。Oh， well， I gave it away。 Okay， every third element of the last row。

 You take， you take the last row。 you take every third element。 Okay， why not be。

 I know why this happened。 It issue with this this rise setting。 Okay， how about。

 how about we just do extract every multiple of 9。 How will we do that。😊。

Does anyone want to give it a shot？Yeah， please。Then。Oh， actually， yeah。 why， why I define anything。

 yeah， friends。呃X yeah。Thats very。嗯。Is equal equal to 0。 Yeah， pretty much。 yep， exactly。

 exactly on the money。 last one。 extract every perfect square。



![](img/59676dc81f15960131a9609ceaa0b3b0_1.png)

![](img/59676dc81f15960131a9609ceaa0b3b0_2.png)

Oh。I don't know what that is。Prince X， let's do that formatting。 I wasn't thinking of it， but good。

Extract every perfect square。I will give you a hint。There is a function， a torch function。

 Let's use a torch function， square root of x。 that might be useful。Yeah。Yes， exactly。 okay， good。

Ofour that square Ru on。Lud1 is equal to equal to 0， perfect。What am I doing here？Oh，0，0，0， Jesus。呵呵。

Yeah， yeah， so。So perfect。 yeah， you don't usually， I can't remember the last time I modulus one。

 So no， good。 Okay， so that's fun。 Ining is always fun。 That should be a fun midter question， right。

😊，Okay， so。Now that weve be in that indexing horse， let's move on to pie torch functions。Okay， yeah。

 we have some。 good so。We came we talked about functions a little bit last lecture。 remember。

 So again， we have basic mathematical。 we have all the basic mathematical functions in the Tensor library。

 Again， it's pretty much mirror is an nu almost exactly the only real difference is that for several functions。

 we have that underscore that does in place in place computations or this E XP。

 which returns a knee tensor， right So remember what this underscore means。

And you also have trigonnometric functions and all the sort of good functions。嗯。So。

If you have a you can initialize or in a variable， take the log。

Or take the log by returning a new tensor， or you could take the log by doing the tensor function。

 both them share both of them return the same value。So all that so hopefully makes sense。Same as nui。

 there's a useful there's a useful function in for torch。

 I can't remember if if it's a numpy also I have to check but is the where function where you could make the value of one variable where you could create a tensor that chooses between the values between the values of two variables based off a particular condition。

 Okay so the where so the where function basically says given this condition。

 either use the value from x for this particular element or use the value from y for this particular element。

So， for instance， in the example here， we have we want to make sure that all the values that we have some random tensor X that has both positive and negative values。

 but we don't want negative values。 That's that's we have a beef with negative values for some reason。

 So we basically just want to make sure that if。X is if x is positive， use that value in Z。

If x is negative， use the value from y and Z。可以。And then that works out pretty well。

 Where is where is where the function where is very useful in a lot of different machine learning activation functions。

 So that's why we're mentioning it here。嗯。So。So， there are two。Okay， so， oh， that's I。

 I'm ahead of myself。 Okay， so functions， which are a part of the torch library。

 are often like basically standard functions are often referred to as activation functions。 So thats。

 so that is。That doesn't include the basic math functions。

 but it includes a lot of different machine learning activation functions。 For instance。

 rectified linear unit rectified linear units is a activation function that is specific to the toch library。

 and it's because this function is used in a lot of machine learning applications。 And again。

 all this function is basically if the value x is greater than0， use that value。

 if it's not greater than0， then put then select 0。

 right this is important for a lot of machine learning machine learning that's that don't really want to use negative weights。

Same thing with sigmoid functions， I'm sure you guys have seen this one before。Sigmoid function。

 very standard torch function that that's that appears in。

very standard towards function I appears in multiple in almost I can't think of any machine learning models it doesn't appear in that so basically you have this step step function right here。

 So this step function it comes up pretty much a lot in computer science。ItCom up a lot。 actually。

 a lot of you are probably electrical engineers， right。

 So this comes up a lot in like amplifier designs and stuff like that。So， so yeah。

 you simply define the function， you call the function， you get the function pointer and you。

 you simply plot it。Make sense。 So this function goes between 0 and 1。Because if x is negative。

 then this value goes to 0。 and then you go have one over one。 If x is positive。

 then this value becomes as big and then one plus some big number。

Under one is equal to it gets to zero， closer and closer to zero， so that's why。嗯。Okay， so。嗯。Oh。

 I said that reverse， but you guys probably are following， you guys understand what I was saying。So。

I let's try to modify the sameoid function。Let's， let's work let's let's just try to work on that。

 So the idea of the sigmoid function， we have this0 points that is centered around 05。And we have。

We have both will people try to modify this function basically to both shift this 0。5 value。 So。

 for instance， if we want 0。5 probability at 5 instead of 0。5。

 that that might be something we want to do。 and we could also maybe want to stretch out the sigmoid so that it doesn't rise quite as rapidly as we as in this standard as in this standard metric。

Okay， so any ideas for how we would do that。 First。

 any ideas for how we would modify the sigma A function where。

For argue to include argument tau where where the sigmoid has a sharper transition for some values of tau and where it has a sharper transition。

For smaller values of howo， and a。Stretch transition for for larger values as how。

 Any ideas for how you would modify this little mathematical function。So that it stretches with tau。

Yeah。Yeah， so that's one。So I could just put slash bra。No， don't do that。 Okay， fine。

They're not gonna be the cool I D， okay。Okay， good。 So that'll help us with the stretch。

 Any idea on how to。Shift it， left or right。By some， by some value B。Yeah。Yeah， exactly。嗯。So， minus。

Slash。left。Minus B slash。There we go。 Yeah， And so if we。If we write a， we write the function a bit。

If we hopes。Okay， well I guess I'll just zoom out。We could see that with。There we go。There we go。

 Thank you， Firefox。嗯。You can see that with those modifications， if we make tau small。

 the transition is sharper。 If we make tau big， the transition is slower， if we。Make B。

 if we make B small， the transition gets shifted over。 we make B big。

 Maybe the transition gets shifted， right。Make sense， right。

 So that's actually the more generalized version of the sigmoid function that a lot of people use。

 but anyway。um。Yeah， so that's the sigmoid function。 That's so the sm。There we go。We could go。So。

 many。Many， many activation functions。 And also to notes， I mean know。

 a lot of you are gonna be looking up these activation functions on the Internet。

 So one thing that I want to mention now that we'll get into later a bit more is that effectively。

 there's a sublibary of the Torsha at N library called Torsha Fun and。

The functions and both define and both have implementations of the same functions。

 The only difference is that the torch functional library， the torch functional。

Library has no inherent state。嗯。The Tor the Tor N N library， sorry。

 the Tor N N library has no inherent state。 The Torrs functional library has inherent states。

 It doesn't matter for these activation functions right here。

 But then if you go into different machine learning machine learning functions that we're going discuss later on cross entropy。

 there will be a difference just in how you write your machine learning model。

 So just something to be aware of if you look up online for different activation function。

 just be aware that if if you're using Torrs N or Tor N functional。

 Okay just changes the syntax of what you're doing。

 And we're gonna get into we're gonna get into how a bit more but for these particular activation functions。

 it doesn't matter because they don't have internal states or memories。

 So either one works pretty much exactly the same。嗯。So speaking of other activation functions。

 we got softm， which I'm pretty sure everyone has heard of already。

 The idea behind softmax is simply。2。May it to show that one， to show which ten which。H。There we go。

 The idea behind softmax is simply that you have a probability for each part for multiple outputs and just to normalize that probability curve so that one output appear so that one output one output appears more probable than the rest。

 So for instance， we have potential。We have we could do a softm along dimension 0。So。Oh yeah。

 we could do a softmax long dimension 0。 So for instance we have quote unquote activations of negative 。

2806 and 0。353 and we could use softftmax to determine that we could use softmax to normalize it and say。

 okay， this value is more probable than this value and so on。

 Okay so this is usually a last layer This is usually used than the last layer of many machine learning models and it's simply there to sort of determine which。

Determine which output seems most probable because the one thing Softmax does is normalize everything to be a sum of one。

 normalize each dimension to be a sum of one。So kind of an interesting function there has a lot of practical applications。

Okay。So the major the reason why people tend to use softmax a lot over something like linear normalize is that。

 you know， negative values and x shouldn't give negative probabilities， in fact。

 if we're looking at just if we're looking at simple magnitude of the issue if we're looking at simply at the magnitude of x。

 that matters right and。And constant offsets like。Straight constant offsets for all elements across the board。

 It doesn't matter to soft， so it doesn't。It so it only cares about the relative difference between variables。

 not the。Over what the actual value of the variables are， right。

 So it's just weighing the variables weighing the variables with respect to each other。

 And we'll get into more why softm works when we discuss deep neural nets。 And also。

 I would like to mention that there are are people that are vehemently against softm and view it and say there are that are better activation functions。

 I don't know， but。But， you know， these things are all have and someone always has to be a contrarian。

 right， but the idea， but the major thing to remember is that for most deep neural nets。

 softm is used， especially at the。Especially at the last layer of the model。嗯。Okay， so。

So let's just start with， and were gonna start the evation。 So that's。So what we， what do we discuss。

 We discuss indexing and we discuss activation functions。 We're going to begin。

 So we're gonna to sort of introduce derivations and computation graphs quickly。 And then next week。

 when we discuss linear algebra， we'll get into more of those two subjects。 Okay。

 and that will be for the lecture。 So derivations of basic functions。😊。

Derrivations are important because if we want to train a model。

 we have to know how much changing the input of the model changes the output of a model， right。

 That's， that's basically what the derivation tells us if we small what the small change in input will do to would do to the output。

 so。How do we do that， Well， there's an analytic approach， which you know。

 the derivative of sine is cosine and et cetera， et cetera。 If we have all these rules。

 we can have all these rules memorized， but also there is the abstraction of that the derivative of a function is simply equal to the limit as h equals to zero between two consecutive points of that function。

哎。So。For instance， derivative x squared is simply equal to。

Ap point the slope between a point x plus H。Squared and the points x squared。

Over the distance between these two。 over the distance between the x values of the two， which is H。

And then we could solve all that。 We could do the math there。 the limit has H goes to 0。Which is。

 of course，2 x。Okay，And so that's how computers calculate their derivatives， right。

 They don't necessarily solve things analytically。 They solve things numerically。嗯。So。

So there are some analytical methods that you， there are some analytical ways to， So again。

 you have these， you have these sort of rules that we've all memorized to compute derivatives。

 But unless you're using Si， these rules are almost entirely irrelevant。

 The computer is using this function to compute the derivative to compute the derivative， okay。

And so what if we have a composite function， for instance， as we're gonna discuss more。

 a deep neural network is one activation function feeding into another activation function。

 Fe into another activation function， feeding into another activation function。

 So the output point is going to be a composite of multiple activation functions， right。

 So how do we calculate the derivative of。😊，A composite function。Well， it's a simple chain rule。

 right？I'm sure all of you have taken Cal1 or two。 So in order to compute the derivative of F of X by hand。

 we simply need to redefine。Each of these functions， we could abstract them by saying。

The innermost function is g of x is equal to x squared plus1。

H of G is equal to log g K of H is equal to sine H and so on and so forth。

 And then we would know that the derivative of the derivative F with respect to X is simply equal to the derivative of K with respect to H。

 the derivative H respect to G， the derivative G with respect to X。

 And so D H and D H cancel out D G D G cancel out。 And you're left with D K， which is sine。

Which is the outermost of Dx。So。You could do this fairly simple。 D F， D， the。HD the O。😀。😊。

So DFDX is simply equal to all of this。 Okay， so not fun to calculate by hand， but still very doable。

Okay。No。It's very structured， so。So this can get very lengthy and the time。

 but the derivative is very structured and this and what we could do and this is structured because we did the decomposition right what's important here is that we do the decomposition and we simply numerically calculate each of the steps of the decomposition to get the change at the output or at F with respect to X right so we could very easily go and get the change。

 get the change in G with respect to X。 we could calculate that numerically using the limit then knowing the change in G。

 we enter that in here。 we could calculate the change in G with respect to H using that limit and so on。

 So this is what's called the forward pass。So this was called the forward Passs。嗯。

So we evaluate all the derivatives into corresponding locations and multiple them together。

 We're going to go over some many more examples of this next week。So we're going to go over that。

 But before we， before we depart， I want to sort of。I wanted to sort of get to the point where。

You can start。Messing around with these， with activation functions in Tensorflow。

 And that then there's a nice little software package in Tensorflow that there's a software concept。

 There're called computation graphs。 So again， let's look at the function。

 F of X is equal to sine of log of x squared plus 1。😊，So。Right now。

We have to manually implement the derivative of we have to manually implement a derivative。

 right unless we're using a package Simpi， but Simppa has its own issues that I won't get into。

 I've had a lot of have a lot of experience of Simp if you want stories I could give it to you but unless you're using but you don't want to use Simpi So usually when you want the derivative this you would have to implement。

 you would have to calculate out the derivative and implement it like so right now that's not a fun thing to do both for the user and for the computer。

 In fact， it's not fun so。Whenever so， and especially not funded。

 because if the function changes a little bit， we would have to recompute and reimplement everything again。

 So， so the good thing is that really， the core benefit of pi torch and auto different and most auto differentiation tools is that they provide much more effective ways to compute the derivative of composite functions。

 Okay， so。😊，They do this using what's known as a computation graph。 So what， what do。

 what does a computation graph do， Well， let's look at。

 first look at a piece of code for how we would compute the derivative of this。

And so how will we compute the derivative of。This composite function， sorry。

 F of x sign signine of log of x squared plus one。 Well， we simply say x is a tensor。

 We simply set set x to be a tensor， and we。Seets。These stresss。

 and we tell pi torch that we want to calculate the gradient。 I。e。

 We want to compute calculate the derivative with respect to X， right。

 so that x that requires gradient equals true。 That's us warning pi torch。 Hey， pay attention to X。

 Pay attention to all the functions that end up using X。

 because we're going need to calculate the gradient of those functions eventually。

 we're gonna need to calculate how those functions change with respect to X at some point in the future。

 So I'm setting this true right now so that you could。Set your。

 set your different structures the way you need to。 Okay， and then we。

 and then we have the composite function。 We have G is equal to x x squared plus1。 We have x。

 we have H。 sorry， is equal to torch dial log G， and we have K that is equal to torch that sine H。

 okay so。What does this mean， So what do we do， So now we have basically a function that goes from x to K。

And we know F is simply equal to k。I should have labeled I should have labeled Kaazza anyway。So。😊。

We have we have a chain that goes from x to K， and we could do some interesting things。 First。

 we could ask the we could do a sanity check for ourselves and ask and ask pi torch to to see which of these are leaf nodes。

 because what we're doing is effectively formulating a graph。

 We're saying X is connected to G and G is connected to H and H is connected to K。

 So pi torch itself is keeping track of the different nodes。 And it's telling itself， okay。

 these things are here。 they form a graph where x is a leaf and G H and K are nodes in that graph。😊。

Okay。So。So。What we do next。 Oh， sorry。 And so what we do next is that we could also calculate the actual values of G。

 So we know that x is a tensor equals to1。 So we know that x。

So we know that G is equal to one squared plus one。 So that would be 2。 That makes sense。

 Then we got the log of 2， which is， or the natural log of 2， I should say， which is 6。931。

 I hope that makes sense。 I'm not。I can't do。 I can't do natural logs off the top of my head。

 And the sign of that， which also is equal 2。63。 So all that makes sense。 And now。We could do。

 We could calculate the manual derivative。 And now we want the derivative， right， So again。

 like we said before， we could calculate the derivative manually using this long function。Which is。

We could calculate the derivative at one using manually using this long function， which is  point0。

7692， or we could calculate it automatically， which is simply。Saing。

We is simply asking for x side the gradient and x side the gradient would be equal to。0。7967，6，92。

Okay， so。That's a pretty cool little trick， right， because instead of we don't need to calculate all of this out。

 all we're doing is telling torch this tensor， make sure we keep track of the gradient。

 anything based off this tensor toch pi torch creates a dependency graph based off it。

 then and then when we ask it to calculate the gradient bam。😊，It doesn't。

 calculates it so simply before us。Okay， so what so that's pretty neat。

 What's also neat is that there's a nice little package that lets you visualize this so。

Those connections between the functions is's called a computation graph， and。

Computation graph is actually not a commonly used term。 if you want， so computation graph。

 if you want a good， if you need a textbook for a computation graph。

 I highly recommend a rocking text on deep learning。

 that has a chapter on computation graphs by the way， if you want textbooks or anything。

 post on piaz。 I have lots of good to book recommendations。But。So the question is。

 is there a way to visualize the computation graph。

 And there is a way for specifically for torch do N N library。 And simply what we do is， again。

 we define some composite function。 So in this case， we。Define a soft maxlay。 Oh。

 we define some composite function。 We have different activation functions。

 and then we define some particular graph， which is。

 I guess these three activation functions sequentially。

And we define a input today graph5 by a5 by7 input， and then we close it。

 and if we could visualize it using a nice little utility called Tensor board and what you get through is visualization is the input and how pi torches actually。

EIs actually creating a graph of the composite function。Okay， so you go from a input that is。Oh。

 this is from a old version。 That is 2 by 3。 It was it was 2 by 3 by 4，55 7。

 It would change to 5 by 7。 Sorry about that。 And so you go from an input that is 5 by 7。

 And then for each of these， it tells you the dimensionality of the outputs。

 then the output dimensionality and so on。 So what's useful about this computation graph is that it allows you。

 in this case， it's not that special， right， you could have done this very easily by hand。😊。

Very easily by hand。 But imagine you have a deep neural network。

 Imagine you have Alexnet that we talked about last time。

 you will see a computation of graph of Alexnet very soon。

 Then if you have that computation of graph， that lets you very。

 easily very easily view your deep learning model in a way that's visually appealing。

 and it would probably help you see some errors。😊，And also was one last thing to note is that you could define。

 you could define a new neural， a new。Module using functions that aren't part of torch。I mean。

 the whole point of torch is simply that you could use any activation function。 So again。

 going back to our example of signine of log of x squared plus 1， we could define。

 We could go here and define a new。A new activation function。

 which is simply G is equal to x squared plus 1。 H is equal to log G。 K is equal to sine of H。

And we graph our net。And write it to our file。 and then we use Tensor board to view our file and like so。

Like so we get a new computation graph where we go from a particular input that's any of some particular size。

 and it tells us how the size changes as it goes on。 Of course。

 all of these functions don't change the size of the tensor that will be coming up in the future。

 but the functions that do we have the computation graph that goes to particular values that goes GH K and then to output。

Okay， so that's kind of neat， I think。And there's a lot of nuances that goes into it that unfortunately we don't have time for。

 but that's something to mess around with on your own time。Yeah， hopefully。

 hopefully you guys enjoyed today's lecture， and we'll talk about。😊，And we'll talk more。

 we'll start talking more about linear algebra next week and how to do it apply torch。Alright。

 that's all I have for today。 And yeah， have a good weekend， guys。 Oh， yes。😊。

Were you gonna show the public。I'm gonna upload it。 I'm I was working on it for today。

 but got there was a bug in somewhere。 So I'm gonna upload it。

 And it's for a future for the deep Ne lecture。 I'm gonna it's definitely gonna be for deep It's gonna be into deep net lecture。

 But for this one， I was like there's always a problem with lectures。

 Like if I try to show too much advanced stuff。 then it just confuses people So like it has to constantly I like do I put this in because it's kind of neat。

 but then am I the only one that finds the need and stuff like that。 So I decided against it。😊。

So I just forgot what the synt of why we this negative one。



![](img/59676dc81f15960131a9609ceaa0b3b0_4.png)