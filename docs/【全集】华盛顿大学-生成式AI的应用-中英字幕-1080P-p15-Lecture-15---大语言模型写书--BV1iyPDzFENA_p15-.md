# 【全集】华盛顿大学-生成式AI的应用-中英字幕-1080P-p15-Lecture-15---大语言模型写书--BV1iyPDzFENA_p15-

How do you have a large language model write a larger document like a book？In this。

Part of the course， we're going to look at how you can do just that。

 We're going to see how you can have it create sort of a novel type book。

And complete with table of contents。And in this case， it's 20， I think about a 23 page book。

 you could certainly have it create longer length。sortrt of documents as well using this technique of sort of breaking across apart the request into a number of different calls to the large language model。

 so here you can see the final output of this I asked it to write an international spy thriller。😊。

And what it basically does is I have it generate first a random title for that so I do one call and I say hey。

 generate a random title for this and it's like oh， shadows across borders， I don't know。

 that sounds sounds legitimate。And then here we have， I have it then write a description for this。

 so in the shadowy world of espionage former CIA operative Sarah Blake is pulled back into the fray when so a former spy I'm thinking John Wick at this point who just tries to get out of it but is just pulled back in。

 I mean， in the case of John Wick they steal his car and kill his dog what else is John Wick going to do but get back into back into the fray。

So here's then I have it create the complete table of contents and then I have it one by one go and write each of the chapters and I provide some additional contextual information like I I provide it with。

The overall summary。 and then the the。The previous chapter。

 so it kind of knows where to continue with these things。

 if I was going to do a much more advanced version of this， and I've thought about this。

 this would be kind of fun。 I would probably have a generate the six or so main characters give them biographies and have them and kind of develop some character arcs and all of that and then put it together sort of all all into this。

 This is probably this takes it decently far， but if I was on an international flight。

 I don't think I would choose this necessarily to read， but it's it's quite a legitimate。😊。

Approach sort of at at this。 Okay， so let's see the code behind this now。

 So here we have large language model writes a book。



![](img/c919462e485d525d0d18f346fa02646b_1.png)

I'm using open AI so you'll need an open AI key if you want to do this。

 you could it's L chain so you could certainly have it use something else entirely if you wanted to the first thing that we do is we create the model。

 I'm using GPT 40 mini which should be entirely sufficient for this。If if I was doing this for real。

 I would probably have GPT 40， many be what I tested it on。

 and then I would use probably GPT 40 itself when I generated the final final book that I was going to try to get people to actually read。

 I suppose。So then some I create the function here， I don't give it a whole lot of system prompt。

 I say you're an assistant helping you write a book。

Then we pick our subject international spy thriller and then I tell it。

 give me a random title for a book on the subject and I fill it in， return only one title。

 no additional text。This becomes very important here。

 I try to really lock it down to just give me the text。

 Don't say here is a title that you I is that just going to get in the way of my parser and then I after I get that。

 I run that and says shadows across borders Give me a synopsis for a book title of subject on the subject and and it now generates the synopsis in the shadowy。

Blah， blah， blah， it， it gives you kind of what we， what we had there before。 Then I tell it。

 give me a table of contents for the book of title with the subject。

 So I tell it international spy thriller and the synopsis。 So I give it all of this。😊。

And I think that synapsis is really important to give it for the table of contents because that helps it to really frame it across what was described there and then we。

Get all of this。 And this is for the book that we just， we just generated， by the way。

 you could give it a different， a different subject， and it would certainly generate it。

 Now here I tell it， when I tell it to create the table of contents， this becomes very important。

I give it the exact format that I want for this because if I don't do this， it says chapter。

 it's hard to parse so this， and then I tell it no additional text。And it does a good job of that。

 I tell it no additional text and it is using the pipe just like I instructed so that my parser is now able to split these by the pipe and I get basically just an array with no chapter numbers because it really wants so badly to do that it wants to say chapter one period or colon and shadows of the past。

But I do that。And now we're going to generate the chapters。

 so I create this render chapter write a chapter， and I tell it what the chapter number is。

 I probably should have told it of 20 chapters or whatever so that it knows if it's near the beginning or near the end。

嗯。😊，But I do give it the complete table of content。

 so it knows sort of from that I tell her what the synopsis is and the subject。

 so I didn't give it the prior chapter that would have probably been useful or maybe the last paragraph of the previous chapter but。

At any rate here we are and it's generating chapter one。

 just so that I can see that I can do one chapter before I have it do the whole thing。

 the rain drummed softly against the window of Sarah Blake's Emily LED apartment。

 that sounds like things are going to go south in a movie。So that's kind of where we're at there。

And then as we go through。We start to build the book。 So you can see when I put that Pf up before。

 we had the title， and we had the synopsis。 Then I threw in the table of contents。

And then we we just render all of these and you can see I'm rendering them there and it just keeps adding it to it。

 it's all in Markdown because we're going to convert the markdown into into a PDF。

 then we generate the PDF of the book we're using PDF kit and also markdown and this does quite quite well。

And then you can you can finally download it and when you download it。

 that gives you that completed book that I saw showed you and this is how you generate something much。

 much bigger。If you try to do a book in a single prompt， it's not going to really work out that well。



![](img/c919462e485d525d0d18f346fa02646b_3.png)

Thank you for watching this video and be sure to read the complete spy thriller that I have there now you probably don't want to。

 but if this video is useful， please give me a like and subscribe to the channel so you see all the other projects that I work on with this。

Thank you for watching。