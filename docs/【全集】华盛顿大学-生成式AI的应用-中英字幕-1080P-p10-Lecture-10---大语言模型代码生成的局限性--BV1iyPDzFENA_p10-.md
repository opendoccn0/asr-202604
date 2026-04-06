# 【全集】华盛顿大学-生成式AI的应用-中英字幕-1080P-p10-Lecture-10---大语言模型代码生成的局限性--BV1iyPDzFENA_p10-

All right， and this。Part of the course， let's talk about some of the limits of large language model code generation。

 And of course， the questions on everybody's job there Freudian slip Min is。

 are the large language models with all of this co generation。Are they coming for our jobs。

 basically？And the future， I mean， who knows within？Five， ten0 years。Certainly。

 as this pushes towards what you call the singularity。

 which is the convergence where it meets and then exceeds human intelligence。

 certainly we're going to have to figure out some things at that point。But at this point。

 definitely not， I think this is going to push us to kind of a never higher level of abstraction where certainly a lot of the just grunt work code and code that often has been written a thousand times before you。

Like different database connectivity， all this plumbing sort of thing。

Those kind of things I do think we're going to start having the large language models。

 So for for now for the foreseeable future and。Not too much。 Is that foreseeable。

 I would have never guessed that we were at this point to pushing the edge。

 maybe even exceeding the Tring test where。You can have this fluid of a conversation with a machine I had no idea two years before we had chatt ET that we were that close to this so let's look at some of the limitations of these these large language models I have a number of them sort of written here。

So analysis of large amounts of data， so basically the large language models。

 you're really describing what the data looks like or you're giving them some sample of the data。

 it's not that iterative of a process and that's what I'm talking about with with the third one。

So like a kagle competition， we are definitely not to the point where the machines lock down the kaggel competition that human knowledge has nothing really to do with that anymore。

We used to say the same things of chess and go， so certainly that's coming。

 but at this point the machines can't really sit there and crunch and analyze on large amounts of data they need a description of what that data is and then they operate off the description and if their first model。

 their first pass it， isn't the highest of accurate， that's actually where autoML。

 which is very different then LLMs can be can be quite quite useful。

Operating at the boundary of human understanding。So most corporate work， let's be real。

 you are probably writing code that in some way shape or form has been written a thousand times before you ever wrote it。

Such as the reality。 So if you look across， I mean。

 if you think about what what modern software development is， often you go to stack overflow。

 you find something that's pretty close and you kind of custom fit it。

That's what the AI can do now really， really well。 If your main contribution to a software engineering team is that you can go take code off of stack overflow modified a little bit and throw it into production。

 That's awesome。 That was really awesome three years ago。

 but that's the kind of thing that the large language models can do quite well。

If you're doing something that is so new， so novel。

That just going even and looking at stack overflow and finding code to put in。

It's just not going to be there， that's the kind of thing the large language models can't do。

 I mean think about it at Open AI on the chat ET team。

 do you really think chat ET is one of the developers on that team？

They cannot push human understanding just yet， there's not been a scientific paper written completely by LLMs where they've made some scientific discovery。

Those are some of the milestones that I'm certainly looking for as we push to the singularity to convergence。

We're definitely not there yet at this point。Dealing with breaking changes in new libraries。

 so I do a lot of work with Pi QT at five and six。And the large language models really know Pi QT5。

And they will always give me code， this is for user interfaces。

And they will always give me code that is not， That is not。Right for Pi QT6。

 they'll give me pi to QT5 and I have to even say， look， you did this wrong and they will adjust it。

But with all the breaking changes in software libraries and programming languages themselves。

 they just have a lot of difficulty when you're kind of straddling that edge because they have not had their foundational models updated yet with those new things again also coping with new programming language features。

 certainly these programming languages add lots and lots of new features。

 most of this is what you would call syntax sugar that we are able to basically just to make things easier for humans。

I think you're going to start to see things in programming languages to make things easier for AI in the future as well。

 because if you think about what is the optimal programming language for AI right now。

 it does a lot of Python， but who knows， maybe you skip that level of the interpreter or the compiler that used to be between or that is between us and the low- levell assembly code at some point maybe you just have the large language models right primarily an assembly and not deal with that in between layer。

Large proprietary function libraries， I think this is what will keep jobs in the space safe for the longest is in your typical corporate environment you have these monolithic libraries of stuff that accesses all of the various systems and they're just big。

 big programs。And the large language models are simply not going to be familiar with all of the code。

That goes off and finds the rate table for a particular whole life policy that your program is now recalculating the premium values due to a policyholderer change I just rattled off something that's very specific to the industry I work in。

 which is insurance。But all industries have this kind of thing and the company products are very different。

 the large language model would know what a whole life policy is or it would know what premiums are。

 but it would not know specifically how a company such as the one that I work for would be doing that because these policies and the structure of them is at the very core of the competitive advantage that one insurance company will have on another。

And I kind of led into that as well， but modifying large monolithic software projects。

You really need to structure these and the unit tests。

 the SDLC folks have been preaching this for years。

 but you really need a bunch of small modules that you're going to make use of。U。

 and that have well defined contracts between them so that the large language model can modify one little island of that。

 one object and not cause the whole thing to come crumbling down。

So these are some of the key things that I think of in terms of limits of the large language models。

These are the ones that I view as more just not like Gochas but kind of core things that certainly are difficult to deal with。

 I think a lot of these will be solved by building the codegen more and more into things like the GitHub repository so that it could potentially load your company's entire codebase into to say a RAG database and be able to access it quite quickly for the LLM。

Well， anyway， any other limitations that you've seen definitely let me know in the comments that the ongoing discussion is often the most fun part of this。

 so thank you for watching the video and definitely subscribe so that you see everything else that comes out for this class and if this was helpful please give me a like thank you very much。

