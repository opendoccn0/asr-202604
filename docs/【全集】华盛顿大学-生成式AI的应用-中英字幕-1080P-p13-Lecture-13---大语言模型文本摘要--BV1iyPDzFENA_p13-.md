# 【全集】华盛顿大学-生成式AI的应用-中英字幕-1080P-p13-Lecture-13---大语言模型文本摘要--BV1iyPDzFENA_p13-

As we continue to look at large language model programming and L chain。

 let's look at text summarization， we already looked at text generation。

 and next we're going to look in depth sort of a use of this， but let's look at how we can summarize。

 so text summarization。We are going to look at how we can summarize a single PDF。

 so we're going to use GPT for many。And we're going to use a low temperature because we want some creativity。

 but not a lot， it's just it's just summarizing it。

And then we are going to have it summarize a single PDF。 So an academic paper。

 you can see I put the link in here， and this is the paper。 This is a very， very famous paper。

 Atten is all you need。 This basically launched the transformers。

 which is the foundational model for。

![](img/4edda215c1655c1ba1fdc76b9aec7729_1.png)

Large language and much， much of the current generative AI revolution that we are right now in the midst of So here is the code。



![](img/4edda215c1655c1ba1fdc76b9aec7729_3.png)

I am creating a chain， I'm using a chain that's built into L chain so they provide you with a nice chain already that is doing a map reduceuce sort of a sumization and what it's going to do with mapRuce is it takes the entire of the text and it breaks it into a bunch of chunks that are small enough that it can summarize and it just keeps reducing those depending on how big the PDF is until it gets to one summary so it summarizes all the pieces then it summarizes the summaries and more and hopefully it doesn't have to go through more than a few layers of that but that's basically what it does。

We're using something called P PDF loader， which is a common library for PDF loading。

 there's a number of these out here， so if you're doing cogen you probably want to lock it in and tell it which PDF loader you're interested in。

We then do a load split， which is what I said， it's breaking it into those chunks。

And then we get it and we get the output text， that's the summary and we display that with markdown。

 so it says the paper attention is all you need introduces the transformer model based on attention mechanisms。

Which outperforms existing tasks and and so on and so forth。 So this gives you a nice。Summary。

 you can specify how big of a summary you want， you would put that into the prompts that is sort of requesting that and that's what we're going to see here。

 so this is how you can customize it here I'm saying write a concise summary of the information but give it in Spanish or you can say give 10 pages in Spanish or something like that。

So here is here it's doing exactly the same sort of thing。

 but we've customized it and it is giving that output entirely in Spanish which is quite useful。

The multilingualness of this is really pretty amazing。

 I mean you could take a paper written in Mandarin。

Provide the instructions in Japanese and request the output to be in Spanish and that would all work just fine。

 Now we're going to summarize multiple PDFs I'm giving you several of them here that I picked。

And we're going to give them， give it a list， it's going to go ahead and load each of those。

 so it's loading that summarization chain。And it's reading these， it's splitting。

 and then you basically just give it the list and it reads through all of those。

And now we combine those and this is where mapre is certainly used and this is where the chunking strategy becomes quite important。

 I just pick these numbers fairly arbitrary so it's doing chunks of 500 tokens and it's letting them overlap by 100 tokens because you don't want just a hard cut at the end of it because sometimes something really important is going to be split between two of those chunks and then it provides the summary of sort of all of those together it tends to be a little shorter because I'm thrown a lot at it for it to potentially potentially summarize it'd be really fun I don't know give it an entire encyclopedia and say well summarize this into one paragraph or summarize all of Wikipedia into one paragraph no idea what that would what that would come back with but this is kind of an introduction on summarizemarization for large language models thank you for watching this video and please like and subscribe if this was useful。



![](img/4edda215c1655c1ba1fdc76b9aec7729_5.png)

To you so that you can stay up to date on all of the latest things。

 at least that I do in artificial intelligence。