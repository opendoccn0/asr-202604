# 【全集】华盛顿大学-生成式AI的应用-中英字幕-1080P-p41-Lecture-41---大语言模型与DALL-E制作插画书--BV1iyPDzFENA_p41-

Let's see how we can use generative AI with a Python program to create。A novel or something longer。

 26 pages in a PDF file， you can see it here。It also creates sort of the cover。 Now。

 I probably might want to do some further prompt refine refinement。

 It's actually doing a picture of the book， but I mean， I don't know。

 you could have a picture of a book as part of the cover art， certainly。

 but I told it to create a spy thriller。 So shadows of deception in the international spy thriller。

 seasoned intelligence officer Claire Donovan。 So I guess that's Claire right there。😊。



![](img/1dceeade65a53afb129242ddca4a8ecf_1.png)

So let's see how we build this because it creates table of contents and all the various chapters。

 so I want to ahead and write on this ahead of time。



![](img/1dceeade65a53afb129242ddca4a8ecf_3.png)

It does assume that you're using open AI， so you'll want to make use of the key to put in your open AI key。

 you see I've already granted it access。And what this will do。Is LLM writes a book。

 so we're going ahead and we're creating our GPT 40 model。

And we create this simple function here that just queries the large language model。

 so you send it a prompt， it gets you the response back from the large language model。

We're also creating a method here called Re Dolly3 here you pass in a prompt。

 the file name and the height and width。And this will go ahead and generate what your props had to generate。

It gets the image URL and basically downloads it from there and is able to then save it to a file name that you're going to use to embed into the book。

And I also have it show you the image。Here I'm giving it the subject International Spy Threr。

 so it's going to go ahead and create everything else。

 so the first call to the LLM asks it to generate a random title。

Then we ask it to generate a random synopse based on the title。And now that we've got the snbs。

 we're going to use that to the synopsis， we're going to use that to。Generate the cover art。

 which we do right here。 We created just at 768 square。

And now we request the table of contents and notice I'm asking for them in a very specific format。

 If you don't do this， it's going to say like chapter 1， colon， and stuff like that。

 it's harder to parse。 I just want it separated by pipes。And then you'll have all of that。

And then we just convert all of these chapters into a list of titles。The title of each chapter。

Because now we're creating a function called render chapter and what it's going to do is write a chapter and I have the prompt there describing it。

 and you can see I run it here and we just print it out。

 but we're going to run this and attach those on the end to a PDF that's going to ultimately be written。

So here we go ahead and we create the book， we're going to basically just add strings to it in Markdown。

We're going to loop over all of the table of contents， but actually before that。

 that's where we put the image in。We read the image and we are going to actually base 64 encode it is this seemed to be to me the most reliable way to put this into the markdown file。

Then we loop over all the chapters and render them one by one by one。 you can see them here。

 this part takes some time to run through。This code's relatively simple。

 it simply takes the markdown and generates a PDF for it。

 and that's what I was just showing you at the beginning。

 and you can certainly use this to download the image。

So this shows how you can take the book code that we did before， which just generated the text。

And have it generate the markdown and a potential cover image。

 so thank you for watching the video and please subscribe to the channel and give it a like if it was useful to you。

 Thank you very much。

![](img/1dceeade65a53afb129242ddca4a8ecf_5.png)