# 【全集】加州大学戴维斯分校-使用SwiftUI开发IOS-中英字幕-1080P-p02-Lecture-2---视图与布局--BV1SWwkz9Et4_p2-

Allright， how's everyone doing。Good。Okay， so there is some quick announcement so thing is。

The assignment zero is available for you guys。And。You can find this thing in the module or the home page here。

The same is zero。And。Yeah， I'm gonna show you guys how to actually accept the assignments from the Github classroom。

 Okay， I actually， I will really some people already done there。 but but anyway。

 youll click on this link。 You can see this view pops up。And just select your name。

 it also has a student ID， a pen。So like， for example， if I go with my name。

And confirm that and you can click on the accept assignments。In that way。

 GiHub is going to create a repossitory for you guys and give a second you can refresh the page and you will see a link。

Point to your repository。And this is the report just created for you and you upload and push all the codes to this reportory and you copy the link of your report to it。

And use the link submit to the canvas， okay。Just remember， do submit a link to the canvas， okay？Yeah。

 and of course， you have to push your code to the repository。And nothing is about recordings。

 so how you guys feel about like do you like recordings or you know， I do record all lectures。

 but I haven't decided whether I can to actually publish all the things。I me say， yeah。

 it' recording I't know。What's your guys thinking。What I think to going has miss something。back at。

So yeah， yeah， the current policy is kind of available upon request。 So if you do need recordings。

 yeah， contact me。 I can give you a link。Or like maybe you guys prefer just make all the videos like available to you guys after each lecture。

Ive be better or。Yeah， I。You guys prefer that？Yeah， awesome。Okay。No。Let's go back to our X code。

 So last time some students asked about like this。Thing it's calleds keyword here。

And I mentioned before the view is actually a port instead of a concrete type， but。

We're going to cover the Port thing later in this course。Before now， it just like you can't imagine。

Something like， you define some。Kind of。Ruu， for certain things， For example， in this case。

 there's some protocol named view， right， And when you have a structure， when you have astruct。

Named as content view and you use this symbol following by a view。

 It essentially means there is somestruct named content view and it behaves like a view okay。

And if you want to say something behaves like view or the more technical term is conforms to view Port。

 Okay， if you want to do something like that， there some requirements。 In that case。

 view Port requires you to implement one thing called body。 You have to provide a。

A variable named body， which also the type is sound view。Then let's talk about like。

Whats the meaningful of this sun。 So as I mentioned before view is protocol is not just the type。

 you cannot use that as a regular type， so you have put the sun keyword behind in front of the view in this case compiler going infer the type for you。

So in this case， the text is a concrete type。But the text is conforms to view Port at the same time。

 so I actually we can check this。那你。Actually opened the keycaster。There we go。Okay。

 now we can hold in the option key and click on the text。You can see， this is astruct called text。

And you can just scroll down to the bottom， there's a opening developer documentation。

 you can click on this， and you're going to see a document。

 which is a local copy of the Apples document。You can go way down to the bottom。And you can see。

What kind of protocol it conforms to， Okay， It conforms to view。 So text is。

Soundstruct that behaves like a view。But the text is actually the concrete type for this thing instead of just view。

 So when the compiler do the job for you， you will go into this code block and see what kind of concrete type you're actually using in this case。

 we are using the text， so you are replace the sum view with the text during the compilation in that case。

 if you just type like text which is the type of the body right。

Then we can try to build this project。You can see its still pass， okay。

That's why we use this sun keyword here。Go back。SoLike for example。

 there is something like image you can do that and you will still pass the compilation because you use a sun key anytime when the code compile。

 it just infer that for you okay。So bad。Okay。No， I see。



![](img/94a36f9f381fb5198b6737838248859b_1.png)

Or today's goal is。Learning some basic syntax for Swif UI like how to construct a layout for a Sw UI view。

And today we' got make it light。Quite simple view， which is a reminder group card。

 kind of like card actually， I can show you the。

![](img/94a36f9f381fb5198b6737838248859b_3.png)

Running up where that okay， this is one we just show you guys last time and this is the kind of group which well I list all the kind of to do list under the card and today we're going implement this view like there is some。

Bar， which is kind of label color label for the group。 And you got some name。 Okay。

 you also have some icons and there's a。ind of also I can indicate you can click into this view。

 okay， and do that。

![](img/94a36f9f381fb5198b6737838248859b_5.png)

Now the important thing is lets to try to deconstruct this view so anytime when you see a view。

 the first thing you should think about is how to like deconstruct this view into different like layout group in this case we can first separate this view into two group first thing is。

There are the color label， right， and on the right， theres a， you know， main icons or kind of thing。

 And they are horizontally stacked。 Okay， now take take a look at the。Right components。

 we can keep deconstruct this thing。And it can be separate into like four。Four things。

 the top one is three icons， right？And the next thing is the name for the。Well。

 for the reminder groups， which well I just gave a random name。

And the third thing is there is an empty space， just fill all the space right。

 and at the bottom there is a kind of nice icon here。

And all these four things are vertically stacked okay now let's take a look at all these three icons at the top。

Again， they are horizontally stacked。Okay。Now， speaking of icon。

 there's an icon library integrated into the old Apples Apples platform。Like including ours， T， MacS。

 which call SF symbols。And。When the split you are actually used as a symbol， which is icon。

 you actually treat as images， okay。And since icon。

 the icon library is integrating to all the Apple's platforms。

You may wonder like how we actually you know look up the icons like what kind of icon we're going to use right there's a app called SF symbol referenceence app which provide an Apple and here's the link you can click onto this link。



![](img/94a36f9f381fb5198b6737838248859b_7.png)

And scroll to the bottom， you can see there's a download link and yeah you can download this app。Now。

 actually， I have download this thing。We can take a look at this。Is that big enough my guys？Okay。

Now this is all the icons it shows， okay。And you can click on these icons to see all you know。

 like properties here and you can even change the color。

 essentially give you some guidance about like how I supposed to call this icon in our code okay and I can show you later like how we actually use these icons。

Now let's go back here。Now it's time to actually create the view we just mentioned， actually me。

Pull the simulator here。There's nice。Okay。So this is kind of the view we want to achieve。Yeah。Okay。

Here we go Now first thing is we want to create a new UI view， okay？Now how to do that。

 we can right click on the folder and this you can see there' is thing called new file， okay。

 we click on the new file and。Remember， we should choose this with UI view under the user interface tab。

 okay and we can go click next， let's give a name。And in this case， we do not call this as group。

Hard here。Okay。And do remember to pick the right location to save this file。 Okay。

 and click on the create。 And now in this case， in the X code， we can actually rearrange our files。

 It's not like just a。File system on your your like on your computer。

 you can actually rearrange the file。Like as you're one， okay？

Now let's take a look at this template Xcode just created for us。

 which is essentially the same as before， which is the all the content in the content view is exactly a same here now we can modify this view。

So what do we want？O呃。It谁的。First thing we want to do is how we actually want to horizontally stack two things The first thing is the blue bar at the left and the second thing is all the content。

 the main content we want displaying right there's one thing called Et which can help you to horizontally stack things together。

We can do ahtec like this The syntax for now might be a little bit confusing like you may wonder like why it works like that。

 but you don't need to worry too much about that in this this week。

 were gonna go over type system and how to do function calls， how to write function。In Sw。

 and at that time you will see why this actually work okay。Now， in this case。

 as I put the a stack here and there's a curly bracket。 and inside curly bracket。

 we can put different elements or different views into this。 For example， first thing I want is a。

Blue ish bar， right？And there's thing called color in Sw。 again。

 color is a view is something like behaves like view， okay， the concrete type is color。

 but it behaves like view。So I can see color， though。审刚 go go with blue。Like here， actually。

 I cannot。Part the preview。And you can see the entire screen is， but it's blue。Okay。

 now the next thing is I want all the things on the。Right。For example， in this case。

 I can just give a text。You can do text like this and give a string。 Maybe I see a new group。

And take a look at this preview thing。Okay。So you can see these two things are horizontally stacked together。

 right？Now。How about like we do want to like icons， right string and also。Another icon。

 like vertically stack， and as you may already guessed， there's another thing called V stack。

 which can help you to stack things vertically。Okay。Now， I can move。It text into the stack。

And above the text， we're gonna。Put some icons， Okay。

 which well we still wants to like lay out all the three icons like horizontally。

 which we also again need an edge stack。But we're going to do the eye consulator， okay。Okay。Now。

 below the text again， I need another icon， which is kind of the arrow key，This case。

Let me show you how to actually use the Sw use the SF symbol in Sw UI。 So as I mentioned before。

For every SF symbol icon in Swt UI， they treat that as an image， so we declare this as an image。

 okay。And。The constructor comes with a parameter named system names okay， the syntax looks like that。

 okay， and we put a string which indicated which icon we going use。Here。

 now let's go back to the reference app， let's see what kind of icon we want to use。In this case。

 I already know what the name it is， okay， it's called Sharon。All right， have we you？Yep。

 here you go。As long as you know the name， okay， you can just use the name。Put the name into。ですよ。

And you can already see， there's a little。I come here that's how you actually use。

The SF symbol in the swift。Okay， is that visible to you guys？A little bit else more， right？Okay。

 now let's go back to the top three icons here。It's quite more， but anyway。

 I already have all these three icons here。And的艺术客服。minder。Here we go。

 there are three icons already have the name， okay。When you actually program these icons。

 you have to go to the reference app， pick the icon you want and you know the name。

 put that back to the Xcode， that's how you actually choose your icons okay。In this case。

 I pull all these three icons into a horizontal stack。

 and that's how you see all all these three things are horizontally stacked。Okay。

That's how you do basic layouts。Okay， now let's actually take a look at this preview thing。So。

 as you can see。Give me a second， as you can see here。In the preview window。

 we can see the layout is pretty off， right， it's just four page。

Thing and like when you actually use a card， it doesn't display as a full screen， right？

And when you're actually programming or develop your program， you can adjust the preview。Like。

Do things like you can display several different views in the preview window so you can see things quickly and easily okay。

In this case， I want to say。The group card view， maybe just， I don't want that as big as this thing。

 How am I supposed to do that。 There's one thing called view modifier。So you already have a view。

 and in this case we have a group card view， right？We can。Call view modifier on all views。

And viewmod essentially， just a function call。Defined on that clause， okay？In this case。

 there is a available。View modifier to all the views called frame。By using frame， I can define light。

What kind of space I want this view to take。 Okay， in this case， Im going go with， let me see。

With this one， I don't need the alignments here。Let's get rid of alignments。And the type。Okay。

 so the free。Take two arguments， first is width and second is height。

 and their type are also s above sge float with a question mark。So for the sge float。

 its essentially just a float， but it used for swift UI to calculate some graphic stuff。

 you don't need to worry too much about this type is essentially just a float。

As for this question mark here， we will get to that it's called optional。

 so essentially this is not a CG flow， this is optional of CG flow。

But right now I just need to put a float inside here。Maybe I can go with 200。And maybe。5。

And here we go。A little bit more。Is that better？You can see all the things。Here。

 and you can see the frame is already specified for this view， but you can hardly see that。

We can actually add another thing in which maybe we won to do a border thing。

 like add the border around this view。 Again， we have a view modifier called border。Okay。

And the inside border， the first argument take is。Is ship style。 Well。

 it's quite complicated like complicated。 Like what kind of ship style is。 But for now。

 you can as long as you know is we can pass the color color into the。Shap style。

 please example I can do a color， maybe red？With a voice like。2。In the here go。

 you can see how you actually define a border around this thing，Now。Let's go back to the card view。

 okay。One thing we need to adjust is the width of the color，Again。

 how are we supposed to let the color be a little bit like smaller or？You know， it's too wide， right？

You already know， like by doing a apply a。View modifier again， free， we can do that。

So I don't need all this argument here。I can go with maybe 20， I see。Actually， I always using Tang。

Here you go。 That's how you actually。Define the frame of your view， okay。Now， let's see。

 Another thing is the layout with spacing。For the content is not right。

 because we still want a space between the icon and the name of。Like the new group text， right。

 Are we supposed to do that， There's another thing。 It's a view， actually called spacer。

And you can do space just like that。So what space what does spacer actually， So how spacer work。

So when you declare a spacer， essentially take all the space that the parent view can offer you in this case I already defined the frame should be that large okay and it takes all the space。

TheThe parent container actually offer。 so it just。You know。

 take all the space between these two things。 That's how you use spacer， okay。And in this case。

 we also want to， you know， adjust the icon here。 I want to go。To the right， in this case。

 we can do a little trick。 again， apply a asht。Okay， move the icon inside this matcht。

 and then we apply a spacer。See， that's how you do this。No， let's see。

The basically layout is just like that， right， but you know， all the things just。They're just like。

 for example， in this case， the icon just。That are close to the border， right。

 sometimes you don't want that。How am I supposed to create a padding around this icon again。

 there is another new modifier called paddings。Just do pennie like that。So in this case。

 you didn't specify any。Arguments to this。In this way。

 the smooth you are gonna infer or like automatically get some value for your padding so you can guess for you。

 But sometimes maybe you don't want it to guess。 maybe you wont specify like， just want like。5。

 you know，5 patterns around all sides。Okay， you can do that。 Just put a a value into that。 Actually。

 we can check the document of this thing。あしい。Okay， so the document is actually quite complex for you to you know understand right now。

 but essentially first it can takes a edge which defines which way you want to apply padding okay for example。

 I can go back to this thing。And I can see， edge the set the。Why maybe I'm going to go with vertical。

 which means I only want to apply vertical paddings in this case you can see there's a blue circle。

 there's blue rectangle here， you can see there's no padding。Horizontally。

 they're only padding vertically。Of course， you can do like go with horizontal and you can see the changes。

 okay。Now， there's another important thing in Sw U are is actually in Sw system is type inference。

 as I mentioned before。 Okay， in this case， the Sw also can infer the type for you and save you lots of typings。

In this case， the padding takes the edge do set， right you already know that。

 so you can just get rid of edge do set。O， and just say倒 example。You can see the comp still work。

 so exactly the same as before。And yeah， that's how we actually use the type inference to， you know。

 save your lots of typing。Now， let's see what kind of other things we want to do。

Nothing is about like alignments。 right， So how we actually align these two things。

 I want the icon and the， you know， the reminder group name to align at the。

The start the to the left。Okay， actually， we can do that with the。

Let's see with the vertical stack here， this is a vertical stack contains all three elements and Vi spacer。

 okay。So with the vertical stack， again， it takes some arguments。

 we can do bracket after vertical v stack and theres a thing called there's an argument called alignment。

 okay。And you can do horizontal alignment， without leading。Which can align。

All the thing to detect left。So there's one thing you need to mention is why Apple used leading。

Okay you want to go to the left， but Apple say it's just leading， not just left。

 The reason is there's lots of different language in the world okay and some language。

 their kind of language natural flow does not start from the left， right？Some language like Arabic。

 I guess， stuff wrong right？In this case， it's really hard to specify because you。

 you want your app actually work on every device for any language， right？So when you specify like。

 for example， if I see left and when you change the setting to other language， for example。

 like Arabic。You just mess up your U。 Okay， so when you see leading， Apple gonna say。

 I'm gonna infer what kind of language or what kind of direction you want to say。 In this case。

 we are using English， right， So the leading means left。 okay， and you can see also say trilling。

 which in English in the context of English， it means to the right。Okay。Now。

 let's go back to the leading。Again， for the leading thing。

The swift actually do the type of inference for us。

 so we can just get rid of the horizontal alignment。 and just say leading。

So essentially align all the contents inside this ver set to the leading position and the English which is left。

 that's how we do these things。Now let's again， apply a padding around this vertical stack。

Cause I don't， I want some space between the blue label and all the contents。

And we can do this by adding another padding around the vertical stack。 again。

 the V stack is a view okay， so for any view it has a padding as its view modifier okay so you can apply a padding here。

And in this case， actually， we can remove this one because， you know， in this case。

 you can see the padding for the。For the icon， it's a little bit too large。

 I can just remove this one。Here we go。 That's how we。See all things。Okay。Now。

 another thing about the stack， including at and V stack is spacing between each elements within the stack。

 You can also specify that。 In this case， maybe I want say， I want some spacing between。The icons。

 the name and the icon at the bottom。 Okay， I can apply that setting on the V stack， say。Sa。Spaccing。

And just give a value， maybe I can go with 10。Okay。

 you can see all the spacing is automatically applied different to each elements inside the vertical stack。

ok。Maybe a a little bit smaller， like 5， okay。Now， again。There is something we don't want， which is。

 you can see there' is a little bit empty space here。The， the reason is， when we actually apply a。

Ht or V stack sometimes apply automatically spacing between elements。 So we can explicitly say。

 I can go with spacing with 0。And you can say， he's kind of。Smaller。O。Yeah， that's what we want。喂。

Okay， now the next thing is we want， we want a kind of corner radius around the card。 And again。

 this is achieved by another view modifier， which called。For the radius， let me see。 This is edge。

Corner radius， actually， Yep， it's called cornerner radius。Can just go with maybe like 10。

Oh it's hard to see。 get rid of this border。 and you can see there's。Corrant radius applied。And no。

We get rid of the border right but you know sometimes we won't see like difference between the actually we won't see the boundary of this view of our card We actually do that we can apply a background。

 for example， in this case that today we're going apply a gray into this。Cart。

 are we supposed to do that？Now， again， go back to the。Edget here。

 which is essentially the entire view of our car view right now。We can apply a。Background here。

 again， background take a color。And we can go with gray。So the color dog gray actually is。Yeah。

 this ones gray。 And that is applied here。Okay， with a background。But the thing is。

 it's just too dark， right， again for。A color， it has a view modifier called Opity。

You can go with maybe 02。And here we go。And for the opity， it range from 0 to  one。

 And when you go with one， it just O okay， and go with 0， essentially just transparent。Okay。

We can go with  point2。Yeah， that's how we do the background。 Now。

 let's check out other things what we' missing right now is first thing is the font weight。Right。

 in this case， you can see the text is bold。 How we actually make this。

 So you can go to the text element。 You can see。Feground sorry， It's actually font weight here。

And then we can see if we want to type all things out。

 we can see type weight do bold It actually when you're actually developing your app。

 you don't want to do that because it's tedious you can just get rid of all the things。

 Just say I can show you a completion。 You can just say do。

 you can see all the auto completion pops up。You can see bold。And that's it how you do that okay？

Now there's also lots of other view modifier available to different views。

 which requires you actually to read the documents or search online to you look some help。

 actually there's lots of view modifier and you usually don't know all about them， all of them okay。

Now， let's see。 We also want to change the color。Or one of this icon， for example。

 this exclamation mark， mark is red， right， or we actually change the color。Of the icon。First。

Let's find the icon which define here。Oh， another thing to mention is when you actually select the thing in your the UI or the element in your editor。

 you can see there's a。Blue rectangle also pop up pops up in your preview。

 which is the thing you just selected。 Okay， that's can。 It can helps you to。

Quly locate what kind of elements you are looking at， okay。And again。

 we can play one thing called foreground color。 Again， foreground takes a color。 as you can see。

 you can see， just dot。 I don't need to pull the color behind this。 Okay， you can see dot。This time。

 we're gonna go with red。O。That' sounds good， right？No。We basically already have the view。Okay， now。

We actually want to extract some constant out， for example。

You don't just create a random group with a predefined name。

 right You sometimes want to create a card with something you just prede。

 maybe store in your mobile or user defined a name， right。You can just extract this thing out。Again。

 we create a string variable， just like we did on Tuesday。 Okay。

 you can see more like maybe you can call this group name。Again， give a name like new group。

We can put the name。Here。And you can see the pretty exactly thing because we don't。

 We didn't change anything， okay。We can also express some other thing， for example， maybe。

We want the color。 The color label want to want it to be customizable。

 We can also declare a variable named， maybe group。Label color。With color到。Let's see。

 default for one。 We gotta go with blue， okay。And replace this， we。They're variableable。

And this is exactly the same as we did before。Okay， and for this color thing。

 like how we declare this variable， we say color do blue， right。

 we actually we can actually define this thing differently。 Again， we can see。

We can give a type annotation to this group label color。 We can see color。So in this case。

 we don't need put the color behind this thing anymore。谢谢。Yep。

So you have like several options when you're actually declaring a variable because this will do the type inference for you。

 okay。Now， let's state that way。 And again， okay， maybe we can try to do the。

Just give a random variable。 Maybe we call this。Adget spacing。I think maybe you go with 0， okay。

And put that ahtag spacing。 Maybe we replace this one with this variable here。

Andm trying to build that。And you can see you actually give us a arrow， okay， it。

Cannot convert type int。To expect an argument type a SG flow。Because， as you may see before。

 the type of spacing is a s float。But what's the type here， What's the type we declared。

 just declared that stack spacing。 again， we can hold an option key here。And click on this。

 you can see the comparison say， it's ink。Because you just gave a 0 to that。 right。

 So compilers think it's int。In this case。First thing we can do a， you know。

 we just declare a CG float。And in the constructor， it can takes the in。 You can just do that， okay。

It works。But there's an alternative way， which we can just give a type annotation。

 you can see CG flow， so we explicitly tell compiler。The Atax spacing is a Cdge float。In this case。

 again， we're gonna check the type。 You can see the compiler this time can correctly infer the type for us。

 Okay， this is S G fault。And this also actually work here。Now， let's actually play around with。

The preview。So again， the preview， as you can see here， the declaration here， again。

 it's a sound view。 So the preview essentially is a view。So we can do all the things in the preview。

 for example， I can just do a V stack， maybe I want to see different group card view with different frame。

You can just copy， paste several things。Resume this thing。 you can see。

We have three group card view inside our one similar one preview。In this case。

 we can also adjust the width。 maybe I can I want to check on maybe you what if we go with 300 and they are looks like that。

 Okay， so in this way， you can quickly check your program or your view via the preview。Now。

 let's see we already defined the three three variable inside our group card view。

 So how we actually customize this thing。So again， that's actually start from scratch， I can see。

Group。Card view， which essentially the view we just created。 Okay。

 and we call the constructor on that。 You can see it already have a constructor provide for us。

So there is no constructor we explicitly find for thisstruct thing。

The swift generate all the constructor for us。And for the difference between thestruct and class in Sw。

 we're gonna to talk all this thing later。 and you're gonna to see the policy about auto generating construct constructor going to be different between the class andstruct。

In this case， for all thestruct， we have three constructors。So we don't need to define for ourselves。

Ourse but on our。 Okay， I can go with。 Maybe you I， I want to define a new group name。

Maybe I can go位 eyes says one night。And here we go。 Okay， we can apply a frame on the。レビルですも。

Like this。Yeah， that's how you actually quickly prototype。Your view and see all the change。

Inside your preview window， instead of just run the simulator。 But sometimes you actually want。

 you want to run the your app in your simulator， because sometimes。With the so you。

 maybe for example， if you want to use live data。You have to go with the simulator。

So period just for you to quickly prototype your your view， okay。And let's see。Oh， there's nothing。

 It's about。Funt， the font size， for example， here。I see， maybe for the。For the， our group name。

Maybe I want to go with a bigger font size。Again， we apply a new view Moifier card。Funt。

And you can see it takes a font。And there's a lot of preset size for you。Okay。

Now maybe I won't do a title， which is a big wine leaf。 Yeah， this is pretty big。

This is how you actually use the font to apply on the text。

There's another interesting to mention is the font actually also can be used on an image。

That's because the icon is essentially just a。Just a font。 Okay。

 so you can apply this font on your S F symbol。 maybe I want to make this thing a little bit bigger。

 as how do that。You can actually use customized font size instead of just using this preset for you you can use that。

 but Apple actually recommend to use all this preset size because they're actually dynamic across all different settings on your iPhones okay so if like if possible。

 just use all these preset things okay。I'm going to get rid of this thing。And let's see。

Get rid of this。There go， let's go back to normal。Maybe we can also try another view modifier。

 Maybe we， let's see what kind of variable we define。 Okay， we define a group label color， right。

 We can actually give a color when we create our when we creating our group card view with a I group。

Label color and。Followed by column， and say。Oh， I can go with colored do maybe right？

And can see the third one， which is what we just adjust。Goes to rent。 Okay。

 that's how we actually call the。Constructor of our view and define or like give some initial values to that。

 Okay that's how we do that。Of course， we can just get rid of this color if you want，You can， again。

 hold holding option key。 Click on this thing， actually。Click on the group color label。

 You can see the color label is a color。 So the compiler already done the type inference for us。

 We can just get rid of the color if you want， okay。Yeah， that's about。

 I think that's all about today。Any question。Anything。O。All right， and see you guys。Next week。



![](img/94a36f9f381fb5198b6737838248859b_9.png)