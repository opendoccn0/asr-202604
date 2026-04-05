# Skillshare【中英⚡虚幻引擎入门教程｜Unreal Engine for Beginners】 p24 P24 01_虚拟制作示例 [BV1aiAfzCEk2_p24]

Hey guys， welcome to one of the last lessons of this class。 I know it's a little bit sad。

 but this one is very fun， actually， we're going to bring together some of the things that we've learned throughout this class and put that into a real life situation。

 So the D now is to use the iPhone as a camera tracker not as a controller just use it as a tracker and also the Dix。

 we're going to control that as well as we're filming myself and turn that green screen。

 We're going to record with a real camera over there in the green screen studio at the same time。

 record an unrealreal engine and an afterwords and postproduct like an after effects or premiere。

 we can lay those two shots on top of each otherer and do the green key。

 All so let's go inside Unre engine and set everything up。

 And this is gonna be a little bit of a recap because we've done this before。

 go over to the window on top。 and we're gonna go over to virtual production and then choose lifelink because the first thing that we want to do is link the iPhone to the engine。

 So go over to source here on top go to message bus source and your iPhone should appear in here。😊。

Doesn't and that means that you haven't opened up the app yet。 So do that。

 We're gonna go over to the lifelink Vcam app tap on that。 And as you're doing it。

 you should see your ios device pop in in the life link window click on that to connect it。

 that's the only thing that we have to do we can now just close the life link window thing we're gonna do is go to the window here on top or the menu then go to virtual production and we're going to take the virtual camera to actor bring that into the scene and perhaps move that up a little bit。

 so going be that importance because after the iPhone is going to take over its movement。

 Now in order for the iPhone to take over the virtual cameras movement。

 we need to connect them or link them together So with that camera select it。

 go into your details panel and you want to click on Vcam。

 which holds all of those options And here on top you should see virtual camera and you want to enable that there we go and then we can link here our iPhone to that camera So from that dropdown menu。

 choose your iPhone Now one last thing we have to do and that is scroll down and under output we need to make this。



![](img/9e4193e09e21a1624f662f1ed4ace31f_1.png)

And as we do that， we can then click here on the connect button。

 there we go and we should be connected to the Un engine and your tracking should all work。 Now。

 since we're only going to use the iPhone as a tracking device。

 we don't need all of these controls in and everything。

 So what I'm gonna do actually now is simply deactivate that option。 There we go。

 And you'll find that we get this reconnecting pop up right here。

 don't worry your tracking is still working。 All right。

 let me just go out of the pilot view and you should see your camera floating around in here there we go。

 Now automatically， it will also create a marker， a book marker， don't worry about that。

 I'm actually just going to delete that in the scene。 And as we're moving around the iPhone。

 the camera is being tracked as well。 So now it's our turn to place this iPhone in the green screen studio and I'm gonna need Jane for that。

 So you can go ahead grab that iPhone and actually place it inside of the camera。

 we have a special bracket for that and that way we can mount it sturdy onto the camera。😊。



![](img/9e4193e09e21a1624f662f1ed4ace31f_3.png)

And as Jen is doing that， you might notice that， hey， our camera is gone。 Where is it。 Well。

 that's because he ran away with the iPhone， which is controlling the camera， of course。

 So I'm going to click on the virtual camera and try to find it and it's right there apparently in the dark。

 You know what， let me set my lit view back to unlet so I can better see my camera。 It's outside。

 Oh wow then are a couple of things that I want to do in order to take over the control because that's essentially what I'm gonna to do reposition that camera。

 we're gonna have to disable a few things。 So with that camera selected。

 go back to your Vcam and we're going to scroll down because there are a couple of options that we want to disable for the iPhone to control which we can all find back and the modify stack So right in here。

 you should find an option called where is it thumbticks。 You want to disable that。😊。



![](img/9e4193e09e21a1624f662f1ed4ace31f_5.png)

![](img/9e4193e09e21a1624f662f1ed4ace31f_6.png)

![](img/9e4193e09e21a1624f662f1ed4ace31f_7.png)

![](img/9e4193e09e21a1624f662f1ed4ace31f_8.png)

As well as under I think in next5， you'll find the lens options。 I'm going to disable that as well。

 What that allows me to do is just selected the root virtual camera here on top and set a focal length for myself。

 like that is one thing that we can do， for instance。

 set that to like 20 or something and I can go into the pilot view automatically I've gone into there。

 So I can just right click and use the was keys to move around and actually create a framing that I like。

 let me just set it back to lit to get a better understanding of the scene。 there we go。

 and like a framing like this should work。 I think this looks pretty good。

 All I'm going to eject from the pilot view and have a look my camera should be at the right spot that is perfect。

 something else that we want to do is also set the focus。

 So we' gonna to set the focus where the actor is going to stand But where exactly is that going to be we're going to use a little trick for that。

 I'm going to ask gen right now to take off the iPhone from the bracket of the camera and actually place it。

😊，On the floor where I am going to stand later。 and you can see here at the camera。

 it's kind like floating like a ghost around。 there we go。 it sits now on the floor。

 And now I'm going to mark that point， which we can actually do by creating a simple shape。

 So go up to the ads menu here on top。 go to shapes and take something like the cylinder。

 drag into your scene on top of your camera。 And I'm going to decrease the size a little bit of that one。

😊，But I do want to extend that in height。 There it goes。

 And this here is a spot where I'm going to stand。 We've marked it。

 So now we can ask Jen to take the iPhone back off the ground and position it back into the bracket of the camera you can see there the camera following that beautifully。

 It's always funny to see that happen。 Allright so now if we select the camera。

 we should see the cylinder in our shot。 and we can go over to the focus settings。

 which should be right here。 focus met and we can set that to like manual focus distance。

 take the picker and let zoom a little bit more in that cylinder take the picker and let's pick the cylinder like that。

 which should put the cylinder into focus or the spot where I'm going to stand。

 Now one problem here guys。 when we're going to render out this movie。

 that cylinder will also be in my shot which we don't want to happen。

 So what we're gonna do here is select that cylinder go over to the details panel and I'm going to search for a hidden and there should be an option called under rendering actor hidden and game。

 enable that。😊。

![](img/9e4193e09e21a1624f662f1ed4ace31f_10.png)

And now we're telling unreal like hey， that object should stay in there whenever we're working inside of Unre。

 but once we're going to render， you have to hide that object and we can actually already do that in the editor view if you press the G key to hide all these billboards right here that cylinder will also be seen as a sort of a billboards and it will be hidden from the editor there we go so you can always toggle back and forward between these two views Allright everything is set we can now start recording so in order to do that we're gonna have to go over to the window and top go to cinematics and choose the take recorder if that withno wasn't already open inside the take recorder we need to define which things need to be recorded which obviously is going to be the virtual camera so let's drag that into the take recorder as well as the DMix which were also going to control during the life record now we can just drag in the static headlight in there because that is not actually being animated it's actually more our DMmix library which is going to do all the numbers and the magic and all so we went。

Dix library to be inside of the take recorder Now to do that。

 we're gonna have to click here on source for which we can also select an actor from the outliner。

 but we can also select here the DM library。 So just select that and just like with the static headlight we need to select the library and to find which library that we want to work with because yes。

 we can make multiple libraries。 we've got only one which we created in the previous lesson。

 So just select that DMm library and finally add all the fixtures which we were defined within library here into the take recorder and there it is the aperture 120 right we can now go ahead and press the record button inside Unre engine and I'm going to ask gen to do the same thing but then with this real life camera And as we're now both recording I'm also going to ask him to bump the camera a little bit as it's standing on a tripod because that way we're getting a synchronization point we see a bump in the real camera but with that tracker mounted on top of it we also see that back in our unreal engine shot So that is a real good point。

😊，S the two shots together。 And now it's time to go into the green screen studio。

 So let's do that guys， let's go over to the green screen studio。 I mean， no， I'm lying。

 This is a saloon。 That's right。 I'm standing in the saloon right now， guys。

 And I hope that they're serving good drinks Theyre at the bar。 I do hope so because I'm。😊，Oh no。

 a spotlight。 Now， I don't want to stand in the spotlight。

 I'm a little bit shy when it comes down to spotlight。 So please turn that off。 Thank you。

 You know what， I actually feel much more safer for inside the engine。

 So let me just go back to the Un engine。 Alright， you can hit the stop button。

 and I will do the same thing right here。 In Un engine， hit the stop button there we go。

 So now where is that recording。 You should see a pop up right here。

 which if you click on browse to automatically bring you to it， but it's now faded out。 It's gone。

 So let's manually go to the folder where our recording is in。 So that is in the content browser。

 and I'm gonna go over to cinematics， a folder that has' automatically been created by the take recorder。

 open up takes。 And you should find the today date in here。

 which you've gathered all of your recordings。 We only have one， which is seen one。😊。



![](img/9e4193e09e21a1624f662f1ed4ace31f_12.png)

And here it is the level sequence。 We can just double click on that to open it up and here it is。

 guys。 Maybe you scrub through which you can see the entire camera motion happening。

 which is really good。 but the D mix isn't working。

 And that is because we need to be in simulation mode。 So go in top here。 we've seen that previously。

 and we need to be in simulation mode to see the Dix。 All right。

 let's also select the camera cuts view， there we go。 And now if you played this back。

 we should see our D mix working。 Jane was here， I think fumbling around a little bit。

 So let me scrub a little bit forward in time。 I think right here should be the right point right come inside of the frame。

 So here I'm talking about how nice it is and the bar with the drinks and everything。

 and somewhere right here。 the spotlight should go on and I probably be a little bit of afraid。

 I'm a little bit shy。 when it comes down to spotlight。

 So spotlight goes back off and I walk out of the frame。 So that recording went really well。

 we have the camera shaking there and we got the DM mix working。 So that is great。

 All right so now it's time to render。😊，Throughout this movie that we've recorded so that we can place our green screen shot on top of there due to green keying and have our final video。

 But that's for the next lesson in which we'll discover how rendering an unreal engine works。

