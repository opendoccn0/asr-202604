# 【全集】加州大学戴维斯分校-使用SwiftUI开发IOS-中英字幕-1080P-p07-Lecture-7---导航与动画实践--BV1SWwkz9Et4_p7-

Okay， so have you all get announcement about like the rescheduling for Professor King's speaking。

 a guest speak session， right？Okay， so we gonna。We move the session guest speaker session to next Tuesday。

All right， and there's another few announcements。 So first thing is about the late submission policy。

 So because。I see there is some confusion about how to submit things late。And so we this unchan。

 So first thing is you no longer need any request。 So don't push anything to your work your hub after the deadline。

 Okay， so if you do push anything， so you're gonna be automatically considered as a lead submission and。

Lead penalty going be calculated based on the times stamp of your last commit， okay。And also again。

 don't forget to submit your GiHub repor link to the cannabis because its quite important， okay？

And it was actually was 10 points for each assignment。 So submit that before the original deadline。

 even if you want to do you know late submission。Okay， so。Okay。

 and nothing is how many of you want to， you know， get some a separate and interactive session talking about like your code。

 like maybe I can give you a sound， I can look over your code and give you a sound， you know。

Feedback about sound。Coding style or you all sort of things。If you do want one I can make a sheet。

 maybe by tonight。I can send an announcement about that。Anyway。Let's talk about today's topic。

 So first thing is the computer variable again， and today we're got to see how we define a getable and setable compute variable。

 so all the compute variable you seen so far is a read only compute variable。

 meaning you can only read it on that okay， you cannot assign anything to that variable。

And the next thing is navigation。 Okay， and the navigation part we're gonna focus on。

 there's two major view in Sw UI。 first thing is navigation view。

 and the second one is navigation link。 So you usually use this two view together to navigate it。嗯。

You know， navigate between different views。And the next thing is the animation。 Okay。

 there are two major types of animation。 First is implicit animation。

 and the second one is explicit animation。 So I'm gonna talk about the their difference。 Okay， later。

 And also， if we have time， we're gonna talk about view transition。 If not。

 we' gonna put push that to this Thursday。And yeah， that's just diveing。

First is the gutter and setter for computer variable。 And as I mentioned。

 So all computer variable you've seen so far are read only。And by reading only。

 it means actually we implicitly somehow define the getter for that computer variable。

 and what I mean by getter essentially means the behavior we defined when you access that certain variable。

 the compute variable。 So you can take a look at this one。So you have a class named as circle， okay。

 and it has a radius and parameter and。Yeah， parameter。 And in this case。

 the circle is just a store value a store variable。 Okay， and but the parameter is。Parameter is。

A compute variable calculate based on， you know， the radius。Now。

 let's take a look at this thing here， so。Essentially。

 when you define some compute variable like this， it's really only and you somehow explicitly sorry。

 implicitly define the getter for that compute variable。

 So this code is actually exactly the thing as here。So as you can see， this is syntax。

 you want to explicitly define a getter for this computer variable。So when you read data from this。

Varable， this computer variable。 essentially， you go through this line and calculate the value based on other values。

 okay。Now， let's take a look at the set， so。We can always explicitly define a set for our computer variable。

😊，And the set defines the behavior when you want to write to the value like assign to that value。

 Okay， you can take a look at the syntax。The syntax is quite similar to the gut。 Okay。

 you just have a knock he will like set。 Okay， inside this scope block。

You define the code or define the operation you want when you assign a value to this variable。Okay。

Now。Let's talk about like why we actually need getter and Seter for a computer variable。

 like why they can be helpful。 So I give you one possible use case here。

So where you can actually help you， the compute variable with G and set can help you to sync。

Varable values， we like in a hassle free manner。 Okay， again， this is。Our circle class。 Okay。

 but this time。I define both to。Varable here as stored variable。Okay， so what if I want to， you know。

 add a function later， maybe。I want to set a parameter through a circle。

The thing is when we have that function， right， we have to keep in mind that we do want to change both value because they have to keep in sync。

 right。But the thing is when you define like more and more functions where you want to constantly。

 you know， change things， maybe change the radius， right。You have to keep both thing to in sync。

 and they can be a little bit overhead。 you know， sometimes just forget。So。There there's like we can。

 We can use the compute variable with Ga and set to help us to， you know。

 trying to avoid that kind of overhead here。 So， for example， I can use set here。

 So when not assign any new value。You're going to call this function。Okay。

 call this function in this set code block。And it will calculate the radius and change the radius。

Okay， so by doing that， whenever you actually want to add new function。This just change one variable。

 Okay， you don't need to pay more， much more attention about the radius because it just gets synced。

Okay。And also， you can see this new value here。 So still we found last time。

 maybe we talk about the property observer and you you。

Have see two property observer first is well set。 And next is DS set。 right。

 You already see this new value when you use the DS set。

 So this is the value the compile with compiler create for you automatically。

 It means it actually it represents the represent the。New value you want assigned to this variable。

Okay， so you have this this value for free， this variable for free。 Okay， but， of course。

 you can define your own name for this value。You can use the syntax like that。

 Okay so here youll give the name you want use and during the compilation。

 you want to assign a new value to this variable。 Okay， you can use this variable。Okay。Now。

 any question about this computer variable thing。And one more thing to mention is so when we talk about the protocol and you have see。

The get and set specify fire。 And that guy get and the set is different than this two thing you seem here。

 You see here， okay。And。And also， when we talk about the protocol。

 we mention one thing is when we only specify a property inside a protocol to be only gettable。Right。

 in that case。Oh sorry， to set to be set。 In that case， you cannot use a read only compute variable。

 But in this case， this computer variable， you can be， you can get value from that。 Okay。

 you can also set value to that。Okay， so this is a different computer variable。



![](img/d7339b331cfd9a6c1c41130ffa35381a_1.png)

Now， let's take a look at the navigation。 Okay， just let's jump back to our。



![](img/d7339b331cfd9a6c1c41130ffa35381a_3.png)

Mexico。Here， okay， I'm actually resume this thing。Here we go。Okay。

So actually what is the navigation view， so this is the reference app we are building right now。

And you can take a look at this thing Okay， so this is the reminder group card you have down in assignment1 right。

 and when you click on this。Sorry， when we click on this。

 you're supposed to navigate to the next view， which contains all different reminders。For that。

Remin group。 Okay， and you can see this thing。 Okay， you can navigate back and forth。 Okay。

 this thing is the navigation view。 Okay， you can also navigate to the next level if you want， Okay。

 you can even see you can。 We can， you know， go back to the previous page。

 And this is navigation view。And how we actually get this view。It's quite simple。 Okay， again。

 let's go back to our content view。And take a look at this school view hsle， this is our。

Mean view for our app。 Okay， so were gonna use a new view， name as navigation view。Just simply。

You know， wrap around the scroll view。Again， take a look at this thing。 Actually， let me round this。

I can see。 you can score here， okay。But you can see there is an ugly， you know， reserve space above。

 So this is a space reserve for the navigation view。 So for example， I can have some icon here。 Okay。

 I can actually said there are two buttons。 Okay， and I can also have a， you know。

 a large title here。 Okay， so this empty space is reserved for the navigation view。😊。

You can disable that， okay？By doing by applying a view modifier name as navigation bar hidden。 Okay。

 so it takes a bullion。 So if we set set the bullolean to2， you can。

 you can see the in health thing got。Kind of hidden。Now， how about like。

 how are we supposed to change the title or assign a title for that navigation view。 Again。

 we apply another view modifier name as navigation title。 Okay， it takes a text。 Okay， it。

 it can also take the string。 for example， I can say just okay。Okay。

 you can see we already have a title for navigation view。

And one more thing to keep in mind is when you want to apply a navigation title。

You don't apply this thing on a navigation view。 Instead。

 you apply this thing to the view inside the navigation view。 Okay so in this case。

 we apply this navigation title to the scroll view。Okay， so that's how you get the title。No。

Let's take a look actually， take a look about like how we actually want to navigate between different views。

 So right now， we have a， you know some sort of navigation view。 But thing is。

 if you want to click on this thing。It just， it， it does nothing， right， because you still haven't。

Tell the Sw U I well to navigate to。 Okay， so how we supposed to navigate to other views inside the navigation view。

 Okay， you're gonna use another view name as navigation link。 So let's take a look。Okay， so first。

 actually， we're gonna look at this thing。 Okay， so this is the group card of view。

 So they are individual group card view。 Okay， and when I click on this card view。

 I want to navigate to someone else， okay。So we're going to use a thing called navigation。Wk。

There you go。And we can use this initializer。 You can see this initializer takes。Actually。

 let me change to the。外团。

![](img/d7339b331cfd9a6c1c41130ffa35381a_5.png)

Okay， is that better？Awesome。😊，So this navigation link here， it takes two parameters。

 First thing is the destination， and second one is label。 So the label here。

Lets first take a look at the label， so label here is this carbu。So以。

Is the kind of the appearance of this navigation link what kind of button here。

 So we put this card group card view here， okay。And the first argument is a destination。

 It means which we want to navigate to， okay and。In case， I just want to define a new view here。

 just a text。I cant say out。Okay， in this case， let's try to round this thing again。 Okay。

 you can see all these inter turns blue because it's like automatically when you apply a navigation link the way you are gonna automatically apply a button style on there。

 Okay， you can rever that。Bye。Explicitly apply a button style。 Okay， and the are gonna go with。Plant。

 okay， so you can revert all this blue is。effectffect on the navigation link。Now。

 let's try to click on this thing。 Now you can actually see there all these thing are becomes like clickable。

 Okay， You can click on this thing。 You will navigate to another deal。

 which is the text we defined here， okay。And in this case， actually。

 when you have other like swift UI view in a separate file， you can just declare your view here。

 okay？Now， how about like maybe we want。诶呀。Navigation title， navigation。Title for this view。

 So when we go into a detail detail view about this reminder group， right， we want a name。

And in this case， we can again apply the navigation title here， okay。So in this case。

 I just gonna use the name。Actually， you can just use the name， okay。

Let me take a look at this thing。So again， when you click on this thing。Retoring this。Click on this。

 You can see it changes to the name of this reminder group。 Okay。

 because this name here is the reminder group we loop over。 Okay。

 that's how you apply a navigation title。Is that clear。Okay。Now。

 let's take a look at how we supposed to add the button， you know， on the navigation。 for example。

 here， I have a。Button here， we can create our， you know， open up our inspiration view。

 And we also have this icon here to give our like temperature thing。

 So how we supposed to add both to icon or button， okay。Now， let's go back to our navigation。

 Actually， it's not navigation。 view。 take a look at the school view here。

 So the view inside the navigation view。 Okay， we can apply one thing name as tool bar。 Okay。

 so it used to be called as navigation bar item， I believe。

But Apple actually changed the naming to the toolbar。

 The reason is when you're on the iPad and you use the virtual keyboard， you will have some。

 you know， toolbar on the above the key virtual keyboard。 And this is kind of。

Convenient way to help you to navigate。嗯。Actually not navigate to access some special button on the navigation view。

Now， let's take a look at this thing。 So inside this toolbar， it takes another view， right。It takes。

 it can take。A thing name as two ball item。Okay， and let's take a look at the initializer for the tool ball item。

So it takes two arguments。 First thing is the placement， and the second thing is not a view， okay。

 but not a view to display。 and for the placement， you can go with navigation leading or navigation trolling。

So by doing navigation for leading， essentially。In the context of English language， okay， just。

Put that thing at the top right。Sorry， top left corner， Okay， so in this case。

 let's put something here。 So you're going to put the content here。Let me see actually。

 I have this thing。 So essentially I just put a。Icon， okay， just random an icon here。

 So you can see there's a share button。Okay。You can also again， add another to item。 And this time。

 we're gonna place it as trillion。Okay。Just put something else。Okay， that's another。

 another button here。 Okay， just see a random icon。 So that's how you， you know， put things on the。

Very top of the navigation view， okay。Now， let me see。

 is that all clear for the navigationvig view stuff？Okay。

 and the one more thing I need to mention is。When you define a navigation view here， okay？Actually。

 that's first。Find。And minimize this thing。Okay， so this is an navigation view。 Okay， so this is。

Creit bracket to define the body of the navigation view， So on the navigation view。

You may want to apply one thing name as navigation。Vi styleyle， okay。You can see there are two stock。

 So first is stack。 and second is columns here。 Okay， and you want to be explicit about that。

 So when I plan for this course， So Apple has a bug about this thing。 So when。So on iPhone and I。

By default， all navigation view is a stacked manner。 Okay， and on iPad。

 you can define it to be a stack or columns。But when， when I， you know， plan all this thing。

 there is some bug here。 And when you don't be explicit about this thing， you will get some。

 you know， weird animation here。 I'm not quite sure whether they have fixed this thing， but。Just。

Put that hair， okay？So you you essentially just explicitly tell the navigation view to be a stack。

Okay， behave like a step step。 So for the columns， when youre on the iPad。

 you usually can see kind of a， you know， master view on the left。

 And there's some detail view on the， on the right。 And this is a column stuff。Okay。



![](img/d7339b331cfd9a6c1c41130ffa35381a_7.png)

No， let's。Get to the next topic， which is the。

![](img/d7339b331cfd9a6c1c41130ffa35381a_9.png)

Animation。Okay， so there are two different types of an animation。 First is implicit animation。

 And second one is explicit animation。 So let's first take a look at the implicit animation。 Okay。

 so both animation， both type of animation actually is quite simple to implement。

 So for the implicit one。Its just simply a remodifier named as animation， Okay。

 and let me show you how to do this thing， okay。

![](img/d7339b331cfd9a6c1c41130ffa35381a_11.png)

![](img/d7339b331cfd9a6c1c41130ffa35381a_12.png)

So actually， let me first create a new group。 Ive got name as。Navigation demos or whatever。

And I uploaded like three files。 I believe on the canvas here。

 So we're gonna use these three files here。 Okay， so we can download these three files on the canvas。

 It's in the module。Week four， I believe。And you can unzip there to get these three files。

And in this case， I just gonna drag and drop one of this file into these animation demos。 Okay。

 so this one。And nation demo does swift。 Okay， we're gonna drag and drop into this group。 Okay。

 so one thing to keep in mind is when you drag and drop a file to a。Excco project by default。

 When you uncheck this thing， youre gonna create a link to your。Local file。 okay。

 so when you do something like that and you just push your code to Github or you know。

 just send you a project to someone else， they won't be able to find find that file because it's just a link to your local environment。

 Okay， so make sure to check this。Box， so。All the file， when you drag and drop gonna be copied。Okay。

 and click the finish。Okay， now let's take a look at this thing。Mi。Animation demo or split file。

Let's resume the preview here。Okay， so first take a look at all these things， all this。

Property is marked as as state， so I define the width， I defined height。

 I defined opity and a flag to switch color and also a scale okay。Now let's take a look at the body。

 So what kind of body has， essentially just a rectangle， okay， and I can' apply a few。

Which is a few color and is switch color based on this thing， based on this flag。 Okay。

 you also can you also have a frame with a specified width and height by applying this to view modifier。

 And， of course， we can apply a view modifier and opity to change the opity of this rectangle。O。

And there's a new thing， it's called scale effect， okay。So the scale effect， basically， well。

 as the name suggest， is scale the。View， okay， actually， let me show you。 So by default。

 it applies one， okay。And if I want to scale on both direction， okay， I can maybe apply it too。

 you can see it got scaled， okay。But when you're using the。Skill effect view modifier。 Okay。

 there's one thing you need to keep in mind is when you apply a skill effect。

 the frame of that original view won't change。So you can take a look at this。Blue rectangle here。

 okay。So they， it represents the frame of this view。 In this case， is the rectangle view。 Okay。

 and when I apply a skill effect， you can see the layer， you can see this yellow one got scale。

But the frame actually remain the same。 So when you later， when you want to do some animation。 Okay。

 on there， you may see the animation doesn't work maybe as you want。

 because the frame doesn't change， okay。You're gonna see that， actually。

Now let's go back to use the variable here， use the scale and also here some controls。

And this is some technique you may want。 you may find。Pretty handy with the development， your app。

 and you can organize your code in this manner。 Okay。

 so this thing is just looks like exactly the same as the body you defined。 Okay。

 so this is a computer variable。😊，And it's a read only computer variable。 And the type is some view。

 Okay， so it's opaque type。 and the compile are gonna infer that type during the compilation。 Okay。

 and inside this thing， we define the several buttons here。 So all these thing are the buttons here。

 okay， and when you call this or using or reuse this code block。 You can just say controls。 Okay。

 so this is a view。 Just use another view。 Okay。Now， let's first take a look at this thing。

All this button， I just simply change around all these properties。 So like， for example。

 I change ways。 I'm gonna， you know， you know， increase to 300， if it's not or go back to 150。 Okay。

 all these things are quite similar。 Okay， actually， let's first take a look at all these buttons。

Like what kind of be here it creates。 So for example， I click on change with。 I'm going see。

The the width of this rectangle change， right， I can also change the height。 Of course。

 I can change the。Oopity and the color。 and also the scale。 Okay， so this is， now。

 when I when we change the scale， you can see。The of this button doesn't actually get pushed down。

 So the reason is， as I mentioned before， the frame， when you apply a skill effect。

 the frame of the original view doesn't change at all。

 So just change the kind of the graphic layer you see， okay。But when you change the height。

 in this case， we essentially change the frame。 Okay。

 you can see all this button get pushed down because the frame changed。ok。Now。

 let's try to apply some animation。 Okay， so， for example。

 maybe we want to animate the change of the width。Okay， how is supposed to do that？

We apply a animation view modifier on the rectangle。Okay。

 and the animation view modifier takes two thing。First thing is the animation you want to apply。

And it's defined in the animation clause。 Okay， it got several choice。And。For this one。

 we're gonna just go with default。 Okay， and also， we can get rid of this animation thing because it's type infr type inferred。

 okay。Now， for the value， it means what kind of value change I want to you want me to observe okay。

In this case， I want to say， I gonna let you observe the change of the width。 Okay。

 so the width is the variable I define here。 Okay， so by applying this thing， I essentially say。Well。

 when the， when this variable， when the width changes。Okay， I want you to animate the rectangle。

 Okay， but like the timing of how you animate this thing is a default one。

 And the default one is a linear。 Okay， the default is linear。 And I believe the duration is one。

 or I'm not quite sure， but it's linear animation。 Okay。

 so this animation here defines the timing of how you animate things。 Okay。

 but all this intermediate state of this view gonna be calculated by with your automatically。

 you don't have to you know， manage all these states。So that's。Just that easy。 Okay。

 now let's take a look at this thing。 Now we want to change the ways。

You can see we have the animation， Okay， so that's simple， okay。Now。

 maybe we want to apply another animation。 Okay， and this time， we're gonna go with a linear。 Okay。

 with a specified duration， so。In this case， we want to apply a linear and is。

 and the duration is 2 seconds。 Okay， on the value。Height。Okay。

Now let's go back to the view and take a look at this thing。 Okay， let's say change height。

You can see it takes two seconds for the rectangle to anmate its height。

But one thing you may notice is。Well， the rectangle get animated， right， But all this control here。

Well， it's just， you know， jump around。 Okay， so why is that。

 Because we apply animation on the rectangle， right， but we don't have animation on the controls。

 Okay， how are we supposed to fix that has。It's simple。 Just apply the thing on the controls。Okay。

 now let's take another。Now change height。You can see all these things animated together。Okay。

Now let's change back。Of course， you can also apply some animation。Like， maybe let's try。

This one in triple8 spring。And it takes arguments。 I'm not quite sure all this argument。

 how they work together， because I'm not expert on the animation stuff。 Well you can just， you know。

 just try around， tweak this number。 This time， just go with 10 and for the damping。

 I'm gonna go with sorry， Well， for the stiffness I' gonna go with 100。 and for damping。

 I'm gonna go with 10。 Okay， and the value we want't observe is the scale。Okay。

 so the interp spring essentially create a bouncy effect。

 And let's see how that kind of effect it creates。 So let's click， click on the scale。

Is that visible to you guys， It kind of bocing around。 Okay， so that's the interolating spring。

 the animation want use， okay。Now， let's try， give another try on the maybe other values。

 For example， we can definitely animate opity。 Okay， now we're gonna go with just。Well， linear。

Actually， Medi Dia is a div one， so we can animate the opity。Observe on that value， okay。

It're going to change the color。Give me a second， change the op， actually。Ch aity。

 and can see you got animated。 Okay， of course， you can apply another view。

 another animation view modifier with default on the color。えそいつ。Let me see。

 Actually iss a switch color。 So switch color is a flag is a boolean。 Okay。

 and the boolean is used inside this view modifier。 Okay， so you can see when it's true。

 I' gonna use red， when's fast， I'm gonna use color yellow， Okay。

 and when you apply animation on that。On the rectangle。

 okay and we switch or change this switch color variable。

And the swift U I or the view or the rectangle view gonna observe that change。 Okay。

 and you will say， okay， you want to animate this thing and you want animate from red to yellow or from yellow to red。

Okay。So let me。Let's do the thing。 Okay， change the color。 You can see it got animated。 Okay。

 so one thing you need to know is。In swift UI。嗯。For like the majority part of native control。

 for the majority part of native control， you can just animate this control， like without any actual。

Thme， you just apply animation remifier。 Okay， but it doesn't mean you can automatically animate anything。

 Okay， so if you want to learn more about how to。Customize your animation。 You have to know nothing。

 It's called。And matable data， I believe。But we're not going to coverve this in this class。

 So maybe I'm going to put this thing in this week's optional materials。Okay。

 now this is the implicit admission， okay。

![](img/d7339b331cfd9a6c1c41130ffa35381a_14.png)

Now， let's take a look at this。

![](img/d7339b331cfd9a6c1c41130ffa35381a_16.png)

Explicit animation， okay？So the explicit animation， again， is very simple。

 Its just another function call。 Okay， so the function call with。

 so the function call is by using it with animation。 Okay。

 now let's take a look at how we actually use this thing。 Okay， so now actually。

 let's first comment out this thing。😊。

![](img/d7339b331cfd9a6c1c41130ffa35381a_18.png)

![](img/d7339b331cfd9a6c1c41130ffa35381a_19.png)

We comment out of the implicit animation for the animating the width。 Okay。

 we don't need this thing here because we want to apply explicit animation here。 So we do that。Now。

 let's go to this button we define here。 Okay， so this is a button we want to we use to change the width of the rectangle。

 And this is the function we define。 So like when we click on the button， you know。

 we just change the value back and forth。 Okay， now this time， I want to be explicit。

So let me show you what does that mean to be explicit？Okay， so， for example。

I'm gonna use the if else here。 So if。The wis， okay？Is already equals to 300。 Okay， in this case。

 I just gonna simply set the with to。1，50， okay else。So by doing that。

 So if the width already is 300。 Okay， I just gonna shrink that。 Okay， there's no animation at all。

Okay， but what if it's like it's already1150 and I want to animate it to be grow like animate the row process。

And we can do this with this thing， its name as with animation， okay？

And you can take look at this one。 So this with animation takes a closure， okay。

So you put the code you want to animate inside this with animation。So， for example。

 I want to change the width。Let me see back to30。Okay。Now。

 so this is how you apply explicit animation。 Okay， so with explicit animation。

 you can have some extra， you know， logic checking here。 So you may do some special things。 Okay。

 you want to be explicit。 Okay， let's take a look at this thing。 Okay， again。

 we're gonna change the width。😊，So this time。You can see when we actually grow the width。

 it got animated， okay。But let's take， let's just give another try。 We want to shrink this thing。

You can see just freak， okay， because there's no animation anymore。Now， we can， again。

 just like the dot animation view modifier we see before we can define the timing for this animation。

 Okay， by giving another。Arguments to this view with animation， okay？It also takes a animation。 Okay。

 you can say default。 Okay， maybe we can try something else like。Well。

 let's try and to this thing like。The interolating string here。 Okay， so it take also。

 it also can take a animation。We need a pras list here。Here we go。 Now。

 let's take a look at this thing。 Okay， so you have a， you know， specified。

Animation which is interpolating spru。Okay， that's how you apply this with animation。

To do explicit admission。Okay。Is it all clear？Awesome。😊，Now let's take a look at another thing here。

 okay。So this time we thought。Grab this thing。 It progress ring view。 Okay， let's grab this thing。

To our view folder here。Again， we're gonna copy this item， okay。

Now let's take a look at this progress ring。I resumes the preview。 Okay， so this progress ring。

 we are， you know， modifying right now。 iss actually the this ring。 you can see here。 Okay。

 so when you finish one step， the ring just grows， okay。

And it reflectss the progress you have done so far， okay？Now。

 let's take a look at this thing and how we actually you know create this effect or the endless animation。

 Okay， first take a look at all this。Properties here。 So I define the active color。 Okay。

 so this active color going be used。To represent the color of this progress bar or progress win ring。

 okay。And this thing is corner radius and gonna be used to just as a name just to define the corner radius。

 Okay， and this property here is stroke with， you're gonna be used to define our like the width of the progress ring okay。

 and the last thing is the step progress。 Okay， and were gonna put a value from 0 to one to this step progress。

 So to give it a0， it means we have't finished anything。 Okay。

 and to give a one means we finish everything， okay。Now， let's take a look at all this body thing。

 Okay， so for the inside this body， I have just。Again， define a button here。 So for this button。

 when you click on this button， essentially I just gonna increase this step progress by  point2。

 Okay， And when you grow， when you grows larger than  one， just go back to 0。

This is the button we have。Now。Let's go back to this thing。 Okay， this is round the rectangle。 Okay。

 this is new thing for you guys。But actually， you have used some of this kind。Before。

 so this is a shape。 Okay， so this rounded rectangle just give you a。As the name suggested。

 a rounded rectangle here。 Okay， and you can assign a corner radius here。 You can give a style。

 So in this case， we can go with a circular one。 You can take a look at other thing。

 like continuous or circular。😊，You can just tweak around to see all the difference here， okay。Now。

 so this is the round the rectangle we have here， okay。The first thing we need。

Is a view modifier name as train， okay。Let's take a look actually， actually。 So first。

 I'm gonna go with this thing， maybe from 0 to 。1。 Okay， actually， it's not visible， maybe 2。4。Oh。

 sorry， actually。 I need to feel this thing first。I should let me take a look at this thing。嗯。

You' not supposed to be。Okay， here we go。So you can see all this difference。

 Maybe we want to do with 01。You can see it feels part of that。 Okay。

 maybe to  point2 and  point3 point5， it feels the half of this rounded rectangle。 If I go point8。

 you can see it goes。It feels more。 Okay， if I go one， just kind feel the entire space， okay。No。

Let's play another thing， because we just want a kind of ring style。 We don't want， you know。

 entire space to be filled with some color。So you can apply another view modifier here。

 his name as Spe。Okay， for the content here， for the content。

 the first argument it takes is you can put the color here。 This case， you're gonna go with。

Maybe this one。 Okay， and for the style， we can define a stroke style like this。 Okay。

 so I'm actually format a little bit。Okay， we don't need all these things。 Okay。

 so if you wan know like all these different arguments it takes。

 you can just go to a documentation and you know， look around， okay。So for the widthis， in this case。

 I can use this。Varariable， for the line cap， I'm going to go with a round style。Oh。

 let's take a look at this thing， okay。Now， you have a kind of a ring like thing。 But the thing is。

It looks kind of weird， okay？So the the issue is， when you apply a stroke， okay， on a shape。

It kind of the half of the stroke actually is beyond the boundary。 Okay。

 and half of stroke is inside the boundary。 So kind of the the stroke you apply gets trunced， okay。

So to kind of， you know avoid that problem， we have another view modifier in that's inet。 Okay。

 essentially just shrink that thing a little bit， okay。And this time， I'm going to shrink that by。

The stroke is divided by 2。 Okay， now you can see you have the ring like thing here， okay。Now。That's。

Tak this value。 Okay， for example， I' gonna go with 02 point2 here。

 You can see the ring starts from here。 Okay， and ends up here。 Okay。

 But the thing is we want the ring starts from this point and go this way around。 Okay。

 so how are we supposed to do that because it kind of inverted right now。So again。

 there's a view modifier named as rotation effect。 Okay， and it takes a thing named as angle。 Okay。

 so you can declare angle like this。 And the angle actually takes a degree or radius。

 So whatever you want。 in this case， I' gonna go with degrees。 I'm gonna go with 180。

 So it just kind of invert all this thing。 rotate that around， okay。So now I can change this thing。

To see all different effect。 Okay， actually， now this time， we're gonna use the step progress here。

 okay。Now， let's run this thing and use the button to see the behavior。Okay。

 now let's click on the increase progress button。 You can see the progress ring progress bar actually。

 you know， grows。 right， And when you reach the one， just go revert back to 0， okay。Now。

 the next thing is we want it to be animated。Okay， so again it's。Easy。

Just with a with a animation view modifier。 Okay， and maybe， for example。

 we gonna go with the default one。 And this time， we gonna observe on this thing。 Okay， on this。

Step progress， variable， okay。After that， you can take a look at this thing again。 Okay， you can see。

It got animated。Okay。That's how you make a progress ring here and apply the animation you want。Okay。

 is it all clear？Awesome， no， let's take a look at another thing。 Actually， So actually， so far。

 we have covered some basic concepts of animation。 Okay， you can already make your own animation。

From here， but there's a major caveat here， let's take a look at this in animation demo2， okay。

 we're going to drop this file into our animation demo group。Okay。Let's take a look at this thing。So。

When you apply a dot animation。View modifyifier when you want to do a implicit animation。 Okay。

 it only works for the view that is always on the screen。 So， for example， here， I want to， you know。

 let me actually run this thing conditionally， show or hide this rectangle。 Okay。

 so I want the kind of the transition between the， you know show and hidden to be animated。

 So maybe you want to do a play animation here。 Maybe a default fold and observe the。 sorry。

 actually it's。S， rectangle。Okay， so this flag here is used to show this rectangle or not。 Okay。

 you maybe you want to do something like that。 Okay， but the thing is。

You cannot actually see any animation here。 Okay， the thing is just as， just as I explained before。

 the animation view modifier only works on a view thats always on the screen。 Okay。

 you just kind of animate all this property， maybe you want to animate the width， animate the height。

 But if you want to animate the show and hidden。Andimation， it won't work。 Okay。

 If you want to achieve that， you have to go with。ItExs animation。 Okay， again。

 you can see the button here we use to shoe or hide this rectangle， okay。Now。

 we're gonna apply a with animation here。 Okay， and then we're gonna put this code inside this with animation。

 let's take a look at this。You can see it has a default kind of animation， okay。And for this thing。

 we're gonna talk about more detail in the next lecture， which is actually view transition。 Okay。

 so when you show or hidden some view by using a flag， essentially， you。

 you are not just doing some simple animation anymore。 You actually want to， apply some transition。

On that view， how am I supposed to show this view or how am I supposed to hide this view， Okay。

 it's about view transition。And we will talk about that next time，Any question。哇塞。All right。

 see you guys， is Thursday。

![](img/d7339b331cfd9a6c1c41130ffa35381a_21.png)