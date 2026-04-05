# Skillshare【中英⚡虚幻引擎入门教程｜Unreal Engine for Beginners】 p19 P19 01_摄像机动画 [BV1aiAfzCEk2_p19]

Alright， let's continue guys lesson。 What is like 17 or 18。 perhaps。 wow， just think about it。

 like all the cool stuff that you've already learned。 It's amazing。 I got myself a coffee。

 So I'm super energized for the new lesson。 Allright， so I have created treat cameras。

 and I've also named them properly this time， we have one here。

 which is point at the table more like a close up。 we've got one here underneath the stairs and we've also got one here up the balcony over there。

 So treat really cool camera angles。 And what I want to do now is kind of like any H cameras。

 and maybe also like an object in our scene。 So how can we do that。 Well。

 we're gonna go back here into our content browser because we're gonna have to create something called a level sequencer。

 again， we can do that from the ads menu right here。

 or what I usually prefer is just to right click into my content browser go over to animation And in here。

 you should find level。😊，Sequence， click on that， which is going to create a new file。

 and I'm going to call that。😡，My。Animation。The most original name ever。 All right。

 let's double click on it to open up that sequencer。 And as you can see， we get a timeline。

 If you've been working in something like premiere or after effects or anything like that。

 you are familiar with these controls。 by default， your sequencer is empty。

 That is because basically anything that you see in this entire scene or anything that you can see in the outliner can be animated。

 So if that would already be in your sequencer， it would just be too much。

 What I really want you to do is add the actors in here that you want to an。

 So you want to specify those。 there are two ways to do that。

 we can click here on the track button and we have a whole bunch of things that we can do such as the life link track。

 which we'll talk about in the next lesson that is going be really cool， by the way。

 But in most cases， you're just going go over to actor to sequencer。

 So that means that you're going to pick out something from this drop down menu。

 which actually just represents your outliner and you want to move that into the sequencer or you can also just select here。

😊，three cameras in your outliner and just drag those like that into the sequencer。 And there we go。

 Let just collapse these cameras。 There are now all three here in the sequencer。

 as well as an extra layer。 and that is the camera cuts layer。

 If you have accidentally remove that because it is actually an important layer Don't worry。

 just go back to track And from there， you can choose camera cut track。

 So just click on that again and its back。 Now by clicking on the camera icon next to every layer。

 we can look through that camera here in our viewport。 So here is a stairs camera。

 We've got the balcony camera on top。 and you know let's set that back to lit There we go。

 and of course， also the table camera。 finally， we've got the camera cuts angle。 currently。

 we don't really have a camera defined yet。 So click here on this button on camera and we can choose any of the cameras here that sit within our sequencer。

 So let's start for example with the balcony camera。 there we go。

 we can now see that we are cut to this angle。 we can move forward in time。😊。



![](img/69fb49c5043ab06e1ea55b5727e659ad_1.png)

![](img/69fb49c5043ab06e1ea55b5727e659ad_2.png)

![](img/69fb49c5043ab06e1ea55b5727e659ad_3.png)

And then for example， change that to camera to the stairs。

 for example underneath the stairs and you can see here that automatically a cut is being placed and we cut from one shot to the other。

 we can of course also move that edit up to the left or to the right to make that shot take longer or shorter。

 If you want your sequencer to take longer by the way or your timeline just increase here this value by zooming out there we go We are now defining more frames that can be created and we can move up this endpoint here to the right。

There we go。 So now we have more space。 Let's also drag out the camera cuts layer here to take up that entire space like that。

 and maybe like a little bit further down here somewhere。 we want to cut to the table camera。

 So now we can cut from this angle， the balcony to the stairs and now to the table。

 So that is how camera cuts work， we can go back and forward etc。

 let's now start with animating these cameras。 I'm gonna go over to my first shot。

 which is going be the balcony camera right here。 and we're gonna have to select the camera here in the sequencer。

 expands that property， which is going to show like some of the basic properties of that camera。

 which we can animate or change such as the aperture。

 the focal length so that means that we can also zoom into our shot and everything if you don't see the right property in here。

 you can always click here on the camera component here on the right side on track which is going to give you more options like maybe you want to change the film back or the focus setting or anything like that。

 Unlike most editing programs。

![](img/69fb49c5043ab06e1ea55b5727e659ad_5.png)

![](img/69fb49c5043ab06e1ea55b5727e659ad_6.png)

![](img/69fb49c5043ab06e1ea55b5727e659ad_7.png)

where you already see all the properties that you could animate of a certain layer and really actually need to choose which property that you wantna track。

 And I think that is a good idea otherwise your sequencer would be a huge mess。 And by the way。

 let me just enlarge this windows so you can see better what's going on in here And that's really so interested in these settings right here so I can just like collapse the camera components or I can also just like delete that entire setting because like I said before you can keep it clean in here and only track those properties that you want to animate。

 let's open up the transform property and you can see here some of the basic settings like location rotation and scale and don really need the scale because you can't animate the scale of a camera or not at least like the view of the camera。

 maybe the camera itself you can but that's not really going to change anything let me just delete that as well there we go it's clean now we got two things that we might want to animate here on the right side we can see the keyframes so we can create one for the X Y。

 the Z and perhaps also for rotation。

![](img/69fb49c5043ab06e1ea55b5727e659ad_9.png)

Works just like any other viavi or editing program。 You create keyframes for a starting position。

 You move forward and time。 and then you just change any of these properties。

 So maybe you want to bring the camera a bit more to the front。

 maybe bring it down a little bit like so。 and perhaps also play around with the rotation。

 Let me just do something like move more here into the angle of。😊，It was bar and doors。

If I can do that， there we go。Automatically， keyframes are being placed as you change these values in here。

 So now if I play back here the sequence， you can see what that camera movement does。

 So this here is my first shot。 let's also do something now with to this stairs camera。

 which is the second one that we cut to。 And by the way， guys， you can always like change these cuts。

 like if you want them to start earlier you can just like move up that cut right there So right now before the animation stops we already cut to the next shot。

 you can see that here that is up to you。 you can also select any of the keyframes or all of them and move them up more to the right or more to the left if you want them to align with the camera cuts let me just collapse here this camera and I'm going to now select the stairs camera expand that property again perhaps remove this and as well under transform the scale there we go。

 And let's just do like a very simple traveler something maybe also enable the rotation properties。

 go forward in time， I usually always enable。😊，the properties I might not use all of them。

 but that way I kind of have like freedom of whatever it I do。

 So let's move this camera up a little bit more to the right size and perhaps like tilt a little bit。

 What is that the pitch There we go。 So let's have a look at that。A very beautiful shot。L。

Don't forget to drink coffee in a meantime， you don't want this to get cold。Alright。

 let's move these keyframes up。 I went Tim to aligned with the cuts。

 And over here we've got the table camera。 So I'm going to collapse stairs camera。

 select my table camera to get a view of that here in my viewport open up that property。

 I don't need the camera。 You know what， maybe let's do animates like zoom or something。

 the focal length。 in order to do that。 I do have to change something here about the settings of the table camera because it's currently set here at my lens settings that it's fixed at 50 mm。

 So I might want to change that let's say like 40 and 60 or something。

 I have like kind of like a play room between those two values。

 So now I can also change the value here otherwise I wasn't able to do that you can see here that even though that I'm zooming far beyond 60 mm it is locked at that 60 mm because of the lens setting。

 That's definitely something to keep in mind。 All let's set back to like 50 perhaps start at 40。

 and I'm gonna create a keyframe for that in the beginning go forward in time。😊。



![](img/69fb49c5043ab06e1ea55b5727e659ad_11.png)

![](img/69fb49c5043ab06e1ea55b5727e659ad_12.png)

And changed at to 60。 And now we get like this zooming in shot。Dramatic on the table。 Allright。

 let's also go to transform and let's play around withlam is delete scale。

 Let's play it around with the location as well in the beginning of the shot， X， Y and Z。

 I always do all the key frames。 and go forward in time。 And when I changed out a little bit。

 Perhaps let move the camera to the left， perhaps a little bit。😊，Maybe I don't know。

 like a little bit to the back。 Oh yeah， we can create that at Hitchcock Zoom。 look at that wow。

Isn't that looking great and maybe perhaps add like a little bit of a roll to it？There we go。

 like a pitch， like a jaw。There we go。 Let's play this back。 Look how dramatic that shot looks。 Wow。

 Okay， and that's basically it guys。 We have now an made it our tree cameras。 Oh， yeah。

 we have to select here。 The camera cuts angle。 And that way， we can also see the camera cuts。

 So let's play this back and see how our scene looks。 Wow， just loon from the stairs。

 really fast shot。 we've got this slower shot from underneath the stairs。 And finally。

 we have that hititchcock。 dramatic zoom。😊。

![](img/69fb49c5043ab06e1ea55b5727e659ad_14.png)

![](img/69fb49c5043ab06e1ea55b5727e659ad_15.png)

Looking great guys。 Now， maybe this is dramatic because one of these things are floating。

 So let's do that as well。 Perhaps like this ashtray or something。

 I'm gonna drag that into my scene as well。 There we go。😊。



![](img/69fb49c5043ab06e1ea55b5727e659ad_17.png)

Makes a more room。And you know， let's start that animation from all the way in the beginning。

 and I want to work with the location and the rotation again， set a keyframe for it。

And we're going to Oops， my keyframes are set somewhere in the middle。

 let's select them and move them up to the left。So don't worry about that， guys。

 if you have your keyframes positioned wrongly， you can always move them around。

 I'm going to go to the end and I'm going to change the properties in here。

 So I bring it up that ashtray and I'm going to like rotate that like a little bit。

As if it's floating in space， the jaw， I'm， I'm just doing something。Let's see how this looks。

 look at that。 Wow， and it's already starting in these shots。

 but we don't see it So there's no use of having that And made it in the beginning。 You know what。

 I'm just gonna move up all of these key frames。To here。

 because there's no use to have them already in the beginning。 So there we go。

 The ashtray is going up and it's rotating like it's a life。

Like it's floating in space or some kind of magic going on。 Look at that the ashtray。

 This shot doesn't make any sense。 But this shot looks dramatic。

 And there's a reason for it because we' got a floating ashtray。 Look at that。

 This is how the sequencer works。 And what I want you guys to do now。 is go ahead。

 Place a couple of cameras， animate their position rotation。

 perhaps at like one of your2D objects in there as well。 make that float。

 do whatever you wants with it。 I want you get a good feeling of the level sequencer。

 You can back for the next level when we are going to automatically animate all of these things。

 We've already seen how we can capture our facial motion and bring it over into Un。

 we can also capture the motion of an iPhone and bring it over to the camera and that way we could control the camera whatever our phone。

 How cool is that。 Well， that's for the next lesson。 cheers。😊。



![](img/69fb49c5043ab06e1ea55b5727e659ad_19.png)