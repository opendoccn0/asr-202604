# 【全集】加州大学戴维斯分校-使用SwiftUI开发IOS-中英字幕-1080P-p08-Lecture-8---LazyGrid视图过渡动画--BV1SWwkz9Et4_p8-

![](img/72ed7edbcb2a8518c041f0069b3a8b51_0.png)

Okay。Let see。

![](img/72ed7edbcb2a8518c041f0069b3a8b51_2.png)

So any of you have started the second assignment？No， okay。

 so I do recommend you to start that as early as possible， Okay， so because。

It includes lots of like scatter codes， which you haven't seen so far。

 and it kind of includes lots of syntax。And you may not familiar with that yet。 actually。

 you have no all the syntax you need。But。All the files or the codes provided to you are quite complicated。

 Okay， so do pay attention to all the scanning code。 and， you know。

 just get familiar with all this code， okay。Sounds good。Now。Let me actually see。 So。 yeah， today。

 So we're gonna still continue about animations and new transitions。And after that。

 we're gonna talk about the。The啊 song kind的。The mechanism behind the Sw UI， because like so far。

 you have been using Sw UI。A lot， right， And you have been， you know， making views。

RightAnd you have been using like as state thing to， you know， mutating states， right and。

But the thing is， well， so far， all the things seems like just magically happen， right。

 and you do animation you just magically happen。 But today we're gonna talk about like how this will you are actually managing these things behind the scene。

 okay。😊。

![](img/72ed7edbcb2a8518c041f0069b3a8b51_4.png)

Now， actually， before we start， actually let me show you one more thing。So。

In the Sc code provides to you for the assignment， too， we have a， we will have a working code for。

 let me actually show you。

![](img/72ed7edbcb2a8518c041f0069b3a8b51_6.png)

So this layout， okay， because so far， all the view you see is just simple layout like from top to down。

 Okay， but in the reference app， we can see all this card is layout like kind of in the like a grid format。

 Okay， It's not like just from top to bottom。So how are we supposed to do that。

 So we're going to introduce one new container。 Okay， that's called a。



![](img/72ed7edbcb2a8518c041f0069b3a8b51_8.png)

Lazy。V great。 Okay， so this is a container that actually let me first switch to the light mode。



![](img/72ed7edbcb2a8518c041f0069b3a8b51_10.png)

Here we go。So this one is called lazy V grid， and you also have a lazy edgesh grid。Okay。

 so for the laser V grid， so first take a look at this one is。ThePart name of that is V grade。 Okay。

 so this is a great layout， but it expand vertically。 Okay， so first。

 you're gonna lay things horizontally。 And when you know， the things overflow。

 just wrap to the next line and layout things vertically and the lazy and the edge grid gonna do the opposite thing。

 Okay， but why it's lazy。😊，Cause。When do you like？It's just for example。

 when you do the for each one， okay？And yeah， you just put that into the edge stack。 Okay， it， it。

 it kind of like initially like， essentially all the views you want to use at once。 Okay。

 and can be quite expensive to the wrong time， okay。That's why we need a lazy one。By doing that。

 you kind of reuse the space or reuse the cell you used before。 So when you scroll down you know。

 some some view out of the screen， kind of recollect the view。 Okay。

 and put the new data into that view and just use use that。 Okay。

 so you don't need to essentially a new view in that case。 That's why we need lazy one。In that case。

 we can make UI more responsive and all the things more efficient。Now。

 let's take a look at how we supposed to use this one。 So first thing we want to do is。

Wrap this for each thing。 Okay， into the。Into a lazy V grade。 Okay， and then actually。

 I'm gonna show you a trick。 Like how are you supposed to do that。 So first。

 holding on the command key。 Okay， and click on this one。

 You're gonna pull up a kind of quick action。 Okay， you can see。The the bottom one is embedded。 Okay。

 you can click on this one。You can。 so you can embed this thing into another container。 Okay。

 in this case， I'm gonna go with lazy V grade。 Okay， and lazy V grade takes two things。

First is a column。 So the columns thing is a kind of a blueprint of the layout。

 You want define for that lazy V grade。 Okay， and the content here is。The each one。

Is the for each one。 Okay， so this one is the content it takes。 Okay， now how about this thing。

 So how we define a layout for the。Laszy V grid， okay。

 let me actually first type all this thing for you。So first take a look at this thing， okay？

So I defined a computer variable here， which is a array of something called grid item。 Okay。

 and for each grid item defines the column。Inside your lazy V grid。

 So how you want to make the colon。诶嚟。Looks like， okay， in this case， I define two things。 Okay。

 two great item in this array。Essentially， it means I want a two column layout inside the lazy V grid。

 Okay， so actually， let me first put this thing here and take a look at the behavior。Okay。Oops。

 I guess you're gonna start this thing。Okay。There we go。 So you can see the。Preview of this thing。

 So right now you have a two column layout for the for the content view okay。

 but we have still have to adjust things a little bit to make it looks nicer okay。

 because right now the spacing is not right， Okay， so we adjust this thing。

Let's go back to the coat here，So first thing， you want to know。Is。This one， Okay。

 so for each grade item， Okay， as I mentioned before， it defines the column。 Okay。

 so how the column should layouts。And this one， the first thing it takes。

 it defines like how many with this column going take。 Okay， And in this case。

 I'm going to use one called flexible。So that means the S U I during the like layout。

 like during the compilation or actually during the you know。

 the wrong time when you're trying to lay out things for you， you're gonna。You know。

 like be flexible about the width。 So in this case， I define a minimum width to be 80。

 So in that case， if you got a wider screen， like， for example， if you are in， you are using iPad。

 right， in that case， you can expand this thing。 Okay， you just define a minimum width here。😊，Okay。

Now， I also can define a spacing here。 Okay， this spacing defines the space between two great items。

 In this case is the spacing between two columns。 Okay， and also， you can specify a alignment。

 So these alignments。Specify the alignments in vertical way。Okay， so first take a look at this one。

 actually， let me pause this thing。TakeTake a look at this one， this card， okay。

So you can see there is a bluish rectangle here to indicate the boundary of this card。

 Okay so when you have a card or like multiple cards with various height。

You have to define the layout behavior。 Okay， in that case， we're gonna。

Make each grid layout like a line at the top。Okay， so you can see the behavior in our reference app。



![](img/72ed7edbcb2a8518c041f0069b3a8b51_12.png)

Here， let's take a look at the reference app。 So if I have a。Reminder group with a long， long， long。

Maybe like this。 you can see these two things align at the top。 Okay， instead of like center。



![](img/72ed7edbcb2a8518c041f0069b3a8b51_14.png)

Okay， that's how you define the vertical alignment in the V grade。 sorry， laser V grade。Okay。

 now let's adjust the paddings。 Okay， so for each lazy V grid。 What if okay， I'm， I'm like。

 I talk about like， what kind of behavior this spacing like so this spacing defines the space between two columns。

 right， But you want to define the spacing between each row， How how you supposed to do that。

 so the lazy V grid can also take the spacing。 Okay， just like ash stack or V stack。 Okay。

 so this spacing defines the space， you wantan to take。😊。

Like between each line or between like each row。 Okay。

 so maybe I can go with a little bit larger like this。ok。

Now I also just need to adjust this padding here。So why it has a larger padding because we put a padding here。

Okay， so for each group card of， we define a horizontal padding and the size of padding actually inferred by super UI automatically。

 okay。Now we don't need this one anymore， let's take a look at the preview。

But the thing is all the edge， like the left and the right edge of this lazy v grip kind of。

 you know。Just stick to the edge of the screen right and we don't want that。Well。

 if you want a nicer。Vi you don't want that， how are we supposed to do that？To fix that issue。

 so we can add a padding around the Vi grid。 And this time again。

 were gonna apply a horizontal padding。So now you can see it adds the padding。To the laser V grid。

 horizontally。Okay， that's how you adjust the view。Now， that's for the。



![](img/72ed7edbcb2a8518c041f0069b3a8b51_16.png)

For the two column layout， okay。No， let。

![](img/72ed7edbcb2a8518c041f0069b3a8b51_18.png)

Get back to our slides。Okay。Lets see。Yeah， actually， it's as demo for the transition， new transition。

 Okay， so last time I mentioned that， I mentioned that the view modifier。



![](img/72ed7edbcb2a8518c041f0069b3a8b51_20.png)

With animation。 Okay， the animation view modifier doesn't work when you want to， you know。

 show or hide some view because that kind of related to view transition。 Okay。

 now I'm gonna show you how to do the view transition here。 So today。

 were gonna implement this thing。So this floating button， Okay。

 and this is actually consists of two views。 First thing is this kind of。

Circle icon It a floating button with a plus SF simple on that。 Okay， and when I click on this。

 first， you can see there's a little bit animation here。 Okay， and it opens up a。Fly over panel。

 kindndness。 okay， view。And yeah， today we're going to try to implement this thing。



![](img/72ed7edbcb2a8518c041f0069b3a8b51_22.png)

Okay， now let's go back to our code。Here， let's create a new swift U I view， okay。

So this time'm gonna to call that as action button。Here we go， so now we have the file okay。

So let me see， so what's the first thing we want to do so we want to have the like circle button at the bottom of the screen。

 right？How we can do that。Well， first， we can create a image， So the name of that one should be the。

 I believe it's a plus sign。Actually， let me， yeah， it's plus。So it's a string should be a string。

Plus let's see the preview here。So now you can see we got a plus sign here。Okay。

 now let's apply some view modifier on that thing to make it looks like more like the thing in our reference app。

 So first thing is we want to adjust the foreground color， which the color of the icon to be white。

 okay。And the next thing is。We want to specify a frame。 Okay， in this case。

 I'm just gonna to hardle one。 But when you're actually doing your project or。

Like making your own app， don't do that， okay？But this time gonna hardle this。Fraring here， okay。Now。

 and I， I also want to make it， make a background。 In this case， I can make it a。不务 background。

Like this。 Okay， so now you can see we have a kind of。Square view here。Now。

 let me show you a new view modifier， okay。This one is called clip shape。Okay。

 so when you apply this view modifier， Okay， the smooth UI can clip that ship with the clip that view with the ship you define。

 Okay， in this case， I'm gonna say， so clip that view with a circle。Here go you have a circle here。

Okay。No， let's see， so like if you want to add a shadow， it's totally fine you can add a shadow。

 okay？But now that's， that's to think about the next thing is how we supposed to lay out these things correctly。

 because we don't want that up there like at the center of the screen， right， we want to be layout。

At the bottom of the screen， actually add the bottom right of the screen， okay。

We're going to use some， you know， simple container， okay。First， we going to need a At。

So by doing that， we can lay out things horizontally， okay， and I'm going to apply a spr here。Sorry。

 actually it's a vertical stack。Lyine things vertically。 okay， and I apply a space on that。

By doing that， you can see I push the button to the bottom of the screen。 right。

 I'm I supposed to put this in， you know， to the right of the screen。Any idea？ Yeah， going with。

 like， go with ashtag with another spacer okay。Is move this here in you spacer。There we go。

 Now you can see we have a no， properly layout theme。 it's not properly because we still have some。

 we still need some padding here。 Okay， we can add a padding。On the top container like this， okay。

Now we basically have finished the layout， okay？Okay， I also have one thing to mention is。

So I think I have mentioned before。 you can adjust the font of the S F symbol or the text view。 Okay。

 you can do something like font。With maybe like body title or whatever you provide you。 Okay。

 but sometimes you might be， you might want to be more specific。 if you want to make a font that。

It's not included in all in this list。 Okay， you can still do that with。One thing called dot system。

 okay。So take a look at this initializer。 It takes a size。 Okay。

 so you can specify the size of the font。 In this case， we're gonna go with 22。 Okay。

 you can go with larger value like this。Okay， that's how you define a more flexible font。

Now we're going to go back with 22 and also。When we apply this view modifier on the top container。

 it can it， it will get。Proagated to all the interview。 Okay。

 that's why when you apply a font on the V stack， the image actually also get resed。

 The font also applies to the image。Okay。Now let's take a look at the next step we want to do。

Now we want to make it clickable。Okay， so how we make it clickable。

 we want to define a new variable as state variable。This case， we is gonna just gonna name your as。

 maybe。Well， show。More。Okay， and the default is false。

So later we're going to change this Boolean value to true or false to open up the fly out panel or close that。

 okay？Now， let's see where we want to put our fly out view here。

So take a look at this one so we have a spacer， okay we and we have a S sub symbol okay。

 so between the spacer and the image， it's going to be our fly our view。Here。

 so if the show more is true， we're gonna have some fly out panel， okay。Is that all clear so far。

 so good？Yep， that's how you show。Yeah， that's how you use the state。

Varable to conditionally show some view。 Okay， you have done this in your assignment 1， I believe。

Right。Now， let's actually build this this。 Okay， actually， before that， actually。

 we want to first implement the animation of this icon。 So when we click on that icon。

 we want kind of rotate this thing。 rotate this S F symbol。 So are we supposed to do that。 So first。

 I'm gonna apply a un tap gesture here。 So when we tap the icon， we're gonna toggle this show more。

Okay。Don toggle this。Okay， so when we tap tap on the icon， you're gonna change to false if it's true。

 and， you know， vice versa。Now， let's apply a rotation effect to achieve the kind of rotation effect。

 When we click on the button。 Okay， and this is animation we talked about last time。 Okay。

 so how we apply this thing。 So we're gonna use turnary operator。 So if。It is。 show more。 Okay。

 Were gonna go with degree with 135。Otherwise， you're gonna go with 0。Okay。

 so all this doc degree or do 0 is defined in the angle class。 Okay， so due to the type of inference。

 again， you can just get rid of the angle。 just say do degree or do 0。Okay。Now， so far。

 we don't have any we don't have any animation， but it should work。Like， rotate。Okay， I clear。

Now let's apply animation， okay？In this case， we can do that in an explicit way with explicit admission。

So any idea how we supposed to apply explicit animation on this。You know， case。一啊 the。Yes， exactly。

 So we're going to use with animation， Okay and we're gonna put this thing into this one。

Now take a look at this one。You can see you got animated， okay。Now， this time， actually。

 I want to do some， you know， something fancy。 Maybe I can want to define my own animation， okay。

So let's take a look at this one。 So how what， what kind of animation we can use。

 This time I' gonna show you the animation called spring。 Okay。

 so I show you the interpolating spring before。 Now， this time we can use the spring。Okay。

 this time it takes。This for the spring， it takes three arguments。 Okay， you can， you know。

 tweak the value around and see the different behavior of that。 But this time， we not go with。

in55 for the response and 。6 for the dumping fraction and。0ero for the blend duration。

The code is kind of， you know。A little bit ugly to look at it right now。

 but we're going to fix that later。But anyway， we have apply a customized animation with a kind of spring effect which also has a bouncy effect here。

Now let's take a look at the animation we applied。Is that visible to you guys。

 kind of bouncing around， right。So now。Take a look at this thing。 Okay， it'。

 it's kind of ugly here because， you know， all this colors just， you know。🤢，Can be messy。

 So we can organize this thing by， again， using extension。Okay， so let's create a new extension file。

Which is a swift file。 Okay， And this time， we're gonna call as animation。Custom。Mest。Okay。Now， this。

Extendent on the animation。 Okay， so we can import the swift U I。Okay， and we can do with extension。

 and we can extend on， extend on animation。 Okay， we can define a static that。

And the name should be maybe bouncy animation。Here。With animation the spring。Here， okay。

 we can pull the value here。6 and 0。So now we have a。Extend animation with a new static。

ALet variable。Okay， which name has bouncy animation。Now， let's go back to the view， okay。Now，' we。

 now we can get rid of this thing。 Okay， we can just say dot bouncy animation。喂。Again。

 you can go back to check the code。 Actually， check the。Preview here。

 You can see all this thing just， you know， work。 Okay， as usual。Okay。Now， that's。

Create our fly out panel， okay。Now， we define a newstruct here。Youstruct， we're gonna call that as。

Fly and。What's name， okay， the action button。Fly。Out。Pa到。And it has to be a view。Right， okay。

 so to be a view， again， we need to provide a variable name as body。 and type should be some view。

 Okay， by doing that， we conform to the view particle。 Okay。

 now we have to define something in the body， okay。This case， we're going to go with a at。



![](img/72ed7edbcb2a8518c041f0069b3a8b51_24.png)

Again， take a look at the reference app here。 Okay， take a look at this thing。 Okay。

 essentially just several icons layout horizontally。 Okay， so we need a edge stack here。



![](img/72ed7edbcb2a8518c041f0069b3a8b51_26.png)

Okay， and we're gonna put some buttons here。 Maybe for now， we're gonna just do with button。上把称。

actuallyM， let me show you。We I talk about this one here， so this initializer。In this initializer。

 you can provide a action here。 You can also provide a， you know， view。 In this case。

 we cannot do with a icon。 Its another S F symbol。Well， we can just well again。

 go a plus or whatever。And we can print to something， you know， just hollowo here。Actually。

 we can create this preview right here if you want。Let me stop this one。There we go。 Let's go to the。

Yeah， this view is the view I just created， which is an action button fly panel right now。

 it just has the button right in a Htack。Maybe later， we're gonna add more button。

 Maybe I just copy paste one right now。 you can see all these things here okay。Now。

 I can modify this asht。 First thing is， again， I' gonna change the foreground color。

 which is the color of the icons to the white。But I'm gonna apply a padding on them after there。

 And also， I'm gonna specify the frame， and the high should be。35。 Okay。

 so I just hard code all this thing here just for simplicity。 Okay。

 and I'm gonna change the background to blue。Okay， the next thing I want to do is the corner radius。

 I just wanna make a nicer view。 Okay， so apply some corner radius。 so here we go。

 You can see the flower panel layout here。 Okay， but， of course， we maybe want some spa in here。😊。

You always go with 10。 Okay， maybe 20。Okay， here we go， that's our flat panel。Okay。Now。

 before we actually put that file panel。Back to our action， action button view。

Let me actually show you another thing。So， for example。

 if we want to wrap this button into another view that we created。For example， let's call it as。

Ststruct action button item。 Okay， again， it's some view。And this time， you also have a body。 Okay。

 so for this body， it just so this action button I action button item we are creating right now。

Essentially just a button。 Okay， so let me show you like how we supposed to create a view that can pass in some action。

 passing in some function， okay。Now。Right now we need to define two things here。First is。

Call as action。 Okay， so this is action we're gonna take when we click on this action button item。

 Okay， so the type is a function and the function takes nothing and returns nothing。Okay。

Another variable we want to use is label name， which is the name for the icon we want to display。

 Okay， so the type of that should be a string。Okay。Now， in this。Body in this view。

 we just wrap a button here， okay。And for the label， we're gonna use the label name。 Okay。

 and for this action， we want to execute or the code we want to execute in this in this code block。

 were gonna do with action。 and we're gonna call。The we're gonna call this action function because the action is a function。

 right， The type is a function type， okay。We can call the action inside this button， okay。

Now we can also define a initializer for this view， okay？Let me show you how we supposed to do that。

 First thing we take is label name。 Okay， and again。

 the external and internal name are all are both label name， name as label name。 Okay。

 and it's a string type。Okay， the next thing is。In actionction， okay， and externally is omitted。

 Okay， and you have the action as internally。Okay， and this time the type is void。 Okay。

 so I can assign the label name to the label name。And assign the action。TD okay。

 but the compiler gonna store some warning to you， okay。So let's take a look at this。I is。Assigning。

Non escaping parameter action to a， you know， escaping closure。 Okay。

 so when you see some arrow like this， essentially means you want to assign。 Actually。

 you want to store a action or store a function。To a variable that can be called later。 Okay。

 so you won't call the action right now。 I'm gonna sort that function and call that function later。

 okay。And to， you know， silence the warning of the compiler。

 you can put the at escaping before the type here。Okay， now the compiler。I'm to be happy with you。

Now let's go down to this section， okay， take a look at this one。Now we can use our。

 use our action button item。 We just define。 Okay， so let's take a look at how it looks like This is our action button item。

Okay。Now， you can take a look at the construct。 the initializer the auto completion provides for us。

 Okay， so first thing is the label name。 Okay， I'm gonna go with a something called folder badge。

 the plus， whatever。But now the， this is the important thing。 So you can see right now。

 we can passing a code into the view we created， okay。In that case， just put on。You know。

 maybe in tap。あ来か。Anyway， that does that kind of do nothing right now。 Okay， of course。

 we can create another one， right， maybe。One thing call I see X mark。

 which kind of display as a cross， okay。Sorry， it's tapped on。Plus， whatever。 Okay， that's the。

Action， fly out panel。Take a look at the preview。So that's what we created。

 Now let's move this thing。Move this thing to this view。 Okay。

 so this is where we put our flat panel。 Okay， now let's put this in here。

go back to the first preview we can see okay。Let's round this thing。オッケー。Okay， let's click on this。

Okay， you can see。But we got animation， okay。But the thing is， you kind of。You know， we we。

 so first thing is we can see there's kind of the the change of opity on that view。 Okay。

 because by default， for any view。This way， you aregon provides you a transition with op。Okay。

Now we can adjust the behavior by applying our own transition。Okay。So the again。

 you're gonna use the view modifier name as transition。 Okay。

 just like a just like when you apply it dot animation， it's just an a regular view modifier here。

Okay。Now， let me show you how to apply your own transition， okay。So， for example。

 I can change that to。Maybe this one scale， you can take a look at the effect。Here， okay。

 so this is kind of the default one default animation provides to you。

 and also there's one called slide， okay。Take a look at this thing。It kind of ugly。But anyway。

 we're going to customize that Okay， and the last thing is identity。 Okay。

 the identity basically do nothing。So that's identity means， okay？Now。

 let's try to apply our own transition。 Okay， again， were gonna。Use the actually。

 let me for share that。 So first we can apply。 So all this transition you can you see before is defining any transition class。

 Okay， and you can create your own transition。Like， maybe。So there are some some， well。

 available transition defined for you， for example， you can define where to move。Okay， in this case。

 maybe I can see move to。Trually。If look at the behavior here。 Okay， well。

 that's kind of the default behavior when you apply a move， okay。Now。

 let me show you how to define your own transition， okay。Now let's move to the extension。 Okay。

 let's create a new file。Again， it's a a swift file。And we're going to name that as。Any transition。

And the name should be。Okay， now were gonna again import U I， and we' gonna extend on any transition。

Okay。Now I'm got to create a。Static。Static variable。Re name as a floating menu。奶牛泡泡。Okay。

 the type is any transition， okay。Actually， I gotta change that to more because it's a computer variable。

 Okay， for computer variable， it cannot be let okay。Now， I can apply a any transition here。

 Maybe I can go with move to edge。 Maybe I can show you， maybe we can go with leading one。

 how it looks like。 Now， go back to the view。Let's go back to the view， and use the。Floating menu。

 pop up， okay。Let's go down。Take a look at this thing。

You can see it kind of goes to the to the leading position， okay。No， that's actually。

Apply the behavior we want again， go back to the。Actually， it's not this， is's this one。 Okay。

 go back to the transition。 Okay， so how we apply our own transition。 Okay。

 so first thing I want to do is kind of change the scale。 So take a look at the reference app。 Okay。

 so when you click on this thing first。

![](img/72ed7edbcb2a8518c041f0069b3a8b51_28.png)

Kind of it moves towards the trailing position。 Okay， and also scale okay。



![](img/72ed7edbcb2a8518c041f0069b3a8b51_30.png)

So how are we supposed to do that？We can combine movement on this。And in transition， Okay， so first。

 we're gonna go with trillion position。 Okay， and we can combine。With a。Let's see。

 So we're gonna go with scale okay。Now， let's go back to the view。And take a look。 action。

 which one is the con with action button view。Let's take a look at this scene。No。Okay。

 let me restart this。Wait second。 did that change？supposed to be right。The action button。

Have guys see any problem here。Ca I actually already put that thing here。 The the end position。

 okay with the combined。Let me try something like that。子的opT。With combined。Yeah。

And combine with the move。Oh I see the move should be put out。Lossing。Let's take a look at this。Wait。

 there's something wrong with the pre thing。Okay， actually， let'ss try to run the thing in the。

In our app， okay， in our standalone simulator。 So you can do this thing by replace this thing here。

 Okay， so first look at the main entry point of your app。 Okay， and swap this thing。

 which is content view。 Okay， swap this thing with your own。View， okay。



![](img/72ed7edbcb2a8518c041f0069b3a8b51_32.png)

Next time on， let's take a look at let's see what's the problem here。Now here you go。

 there's some problem with a preview， okay， don't trust the preview sometimes。It happens， okay？

So that's the view you can see， okay。

![](img/72ed7edbcb2a8518c041f0069b3a8b51_34.png)

Now， let's go， go back to this thing。 Okay， now take a look at what we did， okay。

So we first apply opity transition。 So it kind of fade out， right， And also it with a opity。

 combined with a scale， it kind of scale down。 Okay， we closed and it also combine with a move。

 which moves to the trailing position。 Okay， so that's why you see the kind of behavior。😊。



![](img/72ed7edbcb2a8518c041f0069b3a8b51_36.png)

Like this。O。

![](img/72ed7edbcb2a8518c041f0069b3a8b51_38.png)

Now， here we go。 actually， let me show you one more thing。 Okay。

 so there's one thing defined any transition class， name as is issymmetric。Okay。

So for the asymmetric， you can define two things。 First is insertion and second one is removal。 Okay。

 so when the view shows up。You use the insertion animation defined here。

 And when the moon when the view disappear， it use the removal。Anim transition here。 Okay。

 so if you want to do transition like differently when you show the view and like hide the view。

 you can apply this asymmetric transition。But in this case， we can just use this one。Okay。

 sounds good。Now， let's go back to the。Our action button view。Okay。

So is there any question on the transition stuff？Here。明新的。Itbels， actually。You can。Please do。Okay。

Well， I cannot figure out a concrete example right now， but do matters。So。It won't work in this case。

 I think in this case， when you switch around this combined order， it won't matter because well。

 we don't have anything to interfere with that process。We can discuss like this after this class。

 okay， it matters， okay， so one thing I can tell you it matters。Okay。

 now let's go back to this action button。Here， okay， so we have some action button。 Okay。

 now one more thing I want to show you is， so for example， Okay， so when we。

 let me try the preview again。Here we go。So。So what if I want to use this close button here inside this action button F panel。

 Okay， like， I want to use this close button to close the cloud panel。How are we supposed to do that？

So you may think we might want to change this thing， right， we might want to change the show more。

 but the thing is。The close button here is defined inside this action button F panel。

 and we cannot change that。 So one thing you can think about is maybe you can define new。Well。

 a new variable， maybe show more again， and it's a booleion， all？And by default。

 maybe it' go always false， but whatever I can。Pas this thing。Here， we this show more。 Okay。

 do you think you gonna work or not。hy that。这是是。そしか。Conscript。Yes。

 and also the booting is the a value type， right， so you pass around and just get copy。 Okay。

 so it's gonna you have two different variable name as show more and you change one of that。

 You won't value another one， right。So how are we supposed to do that when we want to link a。

 you know， some variable between these two views， we use another thing named as。Finding。Okay。

 you have things at state。 You have seen at observed objects。

 But this time we' gonna to use one thing called at binding。 Okay， so for this one at binding。

 we're gonna bind some value from its parent view。 Okay， so in this case， for all binding variable。

 you cannot have a default value because you just use the value from the parent view。 Okay。

 so how we use this binding here。 now go back to this thing。Were gonna use this syntax。 Okay。

 with a dollar sign before that。 So by doing this thing。 So this show more refers to this one。

And when you apply a dollar and before that， actually， the U creates a binding for you， okay。

By doing that。When you change this variable here。😡。

It kind of refers back to the show more value variable。Deeffinine in the parent view。Okay。

 so let me show you， so maybe I can click on this one， Okay， I'm going to toggle this。

Resume this thing。Again。Anyway。Let me let me see what's the arrow here。Okay， here you go。 Okay， yeah。

 so。When you define the binding here， okay and you also want to use the preview to take a look at your view。

 you're going to have some problem。Because it takes a binding。 Okay， in this case， for the preview。

 just for the preview， we can do something like constant。 Okay。

 and I can put a true or false here because were gonna take take it takes a bullion， okay。Okay。

 now that's how you fix your preview。为啥个？Okay， I have to put the show more。There we go。

Let's try to resume this thing。You can see when I click on this button， it works。 Okay。

 But the thing is， we still have。 we still don't have any animation when we click on this icon。

 right， Ca we don't。 we didn't apply any animation here。 So we gonna again。Do the implicit way？C。

Buncy animation and Po。Taggo function inside this one， okay。There we go。

You can let's try to run that in a simulator。

![](img/72ed7edbcb2a8518c041f0069b3a8b51_40.png)

Okay。So first， the animation is working for this one。 Okay。

 and the transition is working for the file panel。 Now。

 let's try this one and see that animation also works。 Okay， and the transition also works。

Any questioning on that？

![](img/72ed7edbcb2a8518c041f0069b3a8b51_42.png)

Alright， that's how you' using。That's how you're going to use the binding to bind the value between different views。

 okay。Actually， I believe we are kind of behind the schedule now。Okay， anyway。

 I show you one more thing。 Okay， so maybe we want to extract this thing。 Okay， the。

 this entire view to another computer variable。 It's called the。Maybe。Mebody。三。Okay。

 and I'm gonna just copy。And paste this in here。 I'm going to use the mean body here。Okay。

Do you think they're gonna work。Well， I mean。From the syntax， it works， right。

 but you can see the arrow here， okay。So the issue is。Okay。

 let's take a look at the error  error message。 It says function declares an opaque return type。

 but has no return statement in the body。 Okay， so。

The the switch U I cannot inferact the Sw cannot infer the type you want to return。

 So the sound view is a op type I mentioned before。

 and it infers the type inside from your code inside this code block。 Okay， but in this case。

 you can see it just it has the E statement here。 Okay， and returns the image。 in this case。

 it returns a action button fly out panel。 Okay， so you cannot infer the concrete type。Okay。

 so there's one quick trick to how to fix that by applying a thing called Viewbuer。Okay。

So the mechanic behind the view build is quite complicated。

 but essentially just help you to create a unified type。

To provide the and provide that type information to the compiler。

 So the compiler can satisfy with all this thing。Okay， that's how you use viewbuer。

 and you may wonder。You know why this one actually works。 Okay， that's because。The everybody。

Varable have a view builder。Prorovise for you implicitly。Okay， so actually。

 it already has a view builder。Okay。And I mean， in second assignment。

 I believe you may find this one like helpful。as long as the bare name is body。sorry what？You mean。

 like as long as the variable name is body。Then the view viewtor is provided。No。

 it's not like define Okay， so first thing is the body is come with the view particle， right？

It's just some view type with the variable name。😔，Yes。

 but if you want to conform your view to a view， you have to provide this variable。

 and it has to be named as body。variable nameYeah， so if you want to confirm to a view protocol。

 you have to provide a variable name as body， and the type is some view。

So the body is a reserved keyword， but it's not a keyword， but。Or trigger something。Yeah。

 it kind of define the， in the view particle， but it's not keyword。For the Swift is not keywords。ok。



![](img/72ed7edbcb2a8518c041f0069b3a8b51_44.png)

Oh I think， yeah， that's all for today。 Actually， we haven't get to the the U thing。Anyway， yeah。

 that's all for today。Yeah。Just wonder， like， how you guys think about， like。

 Do you want to know the。Like mechanism， you know， behind the s wire how actually。

Mage the wrong time。 or manage the lifetime。 or manage the life cycle of the， of the views。

Do you guys think that kind of can be helpful？Okay， if that is。

 I gonna go over this thing maybe next week。Okay。Yeah。



![](img/72ed7edbcb2a8518c041f0069b3a8b51_46.png)