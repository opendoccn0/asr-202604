# 【全集】华盛顿大学-生成式AI的应用-中英字幕-1080P-p29-Lecture-29---基于RAG的文档问答--BV1iyPDzFENA_p29-

Retrieval augmented generation Reg lets you take documents and augment your foundation model with them。

 so all of your prompts coming in， they're going to scan some database of documents that you provide and augment it with with that information。

One of the most common things that you will use Rag for is question and answering over those。

 those documents。 We're going to see how to do this， both with text files and also with。PDF files。

So let's take a look at the code that we have for this part。Just like everything else in this course。

 I do provide you with this code here that basically looks in your keys if you're using coab。

 which is what I recommend for this course and gets your open AI API key。

 don't hardcode those into here。 that's bad for security。

 You upload it and somebody's going to exploit your your account。

Then we go and install everything that we need， Pi PDF and other things just so that we can make use of PDF files as well。

 so that installs all of that。And now we're going to do question and answering overra documents over so this will be documents that have been loaded into an embedding database。

 ChromaDB is the one that we're working with in this course and what we're going to do is I'm going to give you some sample data。

For RaG to be particularly effective， this must be either data that is more current than what was in the foundation model already。

 what the foundation model already knew about or data that is proprietary。

 like maybe company information。 So an example here is I use Gen AI to create a bunch of sample data。

 So a bunch of biographies for people that don't exist。

Eleena Martinez is a seasoned robotics engineer at Future Tech， I made that company name up。

 there might be a future tech。A leading innovator in artificial intelligence and robotics based in Silicon Valley with a master's degree in mechanical engineering from MIT。

And over a decade of experience， Elena has been pivotal in the development of autonomous robot systems。

 blah， blah， blah， blah。So this。We have a bunch of files of just a mess of these biographies。

 and we're going to be able to ask the large language model about these people。

 even though they're not in the foundation model because they don't exist and most people are not in the foundation model。

 I find that I am in the foundation model， they usually know about me， but mainly。

 I think because I' I'm a YouTube。YouTubeber influencer and not even a really major one。

 so there does seem to be some bias towards influencers certainly there。Okay。

 these are the files that I generated。 These are all on my data site and you can go in and access them。

They are just， there you can see it's just a file full of biographies for for people that。

And it doesn't look like there's a whole， some of these look pretty similar， but it's generated data。

 So we're going to use G 40 many。And we're going to basically have all of these URLs。

 These are all the different files。 We're going to count them together。 They're text files。

 So that makes it a bit easier。 But at the end， we'll see how to do PDF files because assignment 6 that is due in conjunction with this module you'll need to do P files。

 These are very important。 So the chunking sizes， So it's 900 tokens is the chunk size and then 300。

Is how how far we move on each one， so each chunk。Each 900 range would。

We'll move it by 300 and 300 and so on。 Then we're going to loop over all of these URLls。

 and we're going to build up the documents。 The documents are these chunks。 So。

 we print out that we're reading it we。Load it from the URL， we get the content。

 and then we create the chunk passing in those two critical values。

Those are configuration parameters that you specify if you're using generic sort of chunking strategies。

 you can use your own chunking strategies that can get very complex。

 And this is some of how you really cause rag to be effective。 It does require embeddings model。

 and we're just letting a default to this， which will work well for Cha chroma Db。

 So now we establish our embedding function and the splitter that's going to do the actual chunking and we we obtain the document。

 the chunks from the document， we load them into Chroa Db see we're creating chroma Db from that embedding function。

Now we're going to set up a chain。To allow us to actually query it。

 So we're going to now basically load a rag prompt。

 This is a standard rag prompt that hugging face gives us。 So here is what a rag prompt looks like。

 This is actually quite important。 So this is the default one that you're using。

 you can create your own。 Certainly， you're an assistant for a question answering tasks。

 use the following pieces of relevant information to answer the question。

 If you don't know the answer， say you don't know， it's always important to say。

 because itll it'll tend to make things up。

![](img/96e1d63aabcbadf26967a2b7cdb729f3_1.png)

Use three sentences， maximum and keep the answer concise。

 So you may want to use your own if you don't want three sentences or you want something。

 something else like that。 So the。You can see here。Li。Question that it's attempting to answer。

And then the context， the context is what comes back from the embeddings database。

 this is the RA component of it that it's augmenting it with。

So you can see this is basically how this works。Everything gets built into into the prompt。

 and then we build a chain。 So we give it the context is is the retriever。

 So that's that's the querying of the chromat D B。

![](img/96e1d63aabcbadf26967a2b7cdb729f3_3.png)

And the question。We're going to then give it the rag prompt that this is going to all feed into。

 goes into the large language model， and then it gets the string output。

You can now invoke it and it will it will run that actually it does know the answer to that I was trying something here。

Here earlier， but it basically gives you the description of her。 If you do scan for her directly， it。

 it basically tells you she is an avid rock climber and all that stuff that was in her biography。

 This is going directly from the database。 So this is the text actually there earlier would be where we ask it to。

To answer the question。 and I will correct that， but believe me。

 it does it does give a legitimate answer for her I was。Adjusting to a few。

 to a few changes in length chain。 And here you can see it basically prints out that that prompt that I that I showed you before。

 This was provided by。By lynching and here you can see where we're actually grabbing data from the from the rag sources。

 you can see too， that it doesn't， it doesn't always clip it nicely there because it's it's doing that 300 token。

Kind of kind of a split there。 Let's see how to do it over Pdf documents。 So I generated a book。

 a steampunk book， kind of like 20000 league beneath the sea。 maybe。 And if you open it。

 I have a link to it here。 But if you just open that， it is a Pdf file。

And this was generated by the book generator that we saw earlier in the course。

 And it's just a whole it's just a whole novel。 And we're able to load it in as a PDF document and then ask questions about it。

 This code will be very useful to you for assignment 6。 So certainly be aware of that。😊。

And then the the star of the of the book。 And by the way。

 all this code is really pretty much the same except that。We're doing this。

 we're using the PDF reader， and we're extracting the text from the PDF。 that's really the only。

 only difference。And then it loads the whole thing， we have the chain that we can make use of。

 and then I can ask it who is Eliza Hawthorne， this is nobody from the real world。

 this is the main character from this book that it generated for me。

And it explains she is a determined inventor and a central character and a narrative involving adventure and innovation in a steampunk setting。

She seeks to challenge this status quo and uncover the truth behind the forces manipulating technology in London。

 Eliza embodies the spirit of change and empowerment ready to forego forge her own path amidst chaos。

Sns rivetine。So that is how you can perform question and answer over this。

 you'll get a chance to go a little deeper on question and answer when you do assignment six for yourself。



![](img/96e1d63aabcbadf26967a2b7cdb729f3_5.png)

Thank you for watching this video。 If This is useful。

 please give me a like and subscribe to the channel so that you don't miss anything out that I have on this course or other videos on artificial intelligence。

