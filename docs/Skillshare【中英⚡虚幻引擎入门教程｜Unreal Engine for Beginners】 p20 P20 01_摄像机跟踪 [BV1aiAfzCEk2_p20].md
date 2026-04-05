# Skillshare【中英⚡虚幻引擎入门教程｜Unreal Engine for Beginners】 p20 P20 01_摄像机跟踪 [BV1aiAfzCEk2_p20]

We've already been having so much fun inside Unre Engine。 Now it's time to get frustrated。

 The idea is to use our phone as a camera controller so that we can use its gyroscope to move around forward backwards even use some controllers on our screen to actually control the virtual camera inside Unre。

 So really cool on paper。 but unfortunately， all of this is so new that it's actually super booked So I'm gonna to try and show it to you guys it's actually super easy。

 and I just really hope that nothing goes wrong。 We are gonna bump into a few issues。

 and I'm also gonna show you guys how to actually solve them so what I have right here is a life animation sequencer。

 and I'm gonna to open that up we've seen it in the previous lesson how this works I've just placed some keyframes for that ashtray which we also animated previously andm just zoom in a little bit more on that and what I've just done is just letting that float up and what I want to do is kind of like with my camera follow the movement。

😊，Of that ashtray as it goes up， but I want to have that real handheld camera motion to that's where the iPhone is gonna be really useful。

 Alright， how do we set this up。 Well， first of all。

 we're gonna have to go back to that life link menu go to the window and top go over to virtual production and from there locate life link click on it to open up the panel Now this time on the iPhone instead of opening the life link face app we're going to open up the life link Vcam app。

 This one is also made by Unreal engine and can be downloaded for free from the ios app store And like previously。

 you want to set the I address。 this time the app is going to ask you immediately for that before you can start using it don't hit connect just the app。

 this is one of the first box that we're going to run into just open up the app that's the only thing that you have to do and already set the I address in there。

 That's it。 we're now going to go over to source here in the life link panel then choose message bus source we should be able to start。



![](img/50e08815df0ae716b235ea18f8819618_1.png)

![](img/50e08815df0ae716b235ea18f8819618_2.png)

Our iPhone in there。 if it doesn't close the app， open it again。

 Its kind of like do that a couple of times。 perhaps like hard close the app and open it back。

 there we go。 it appears。 That's one of those first books。

 So just open and reopen the app a couple of times and you should see it in there。

 Click on it and it's been added to the life link。 Allright， that's done。

 We can close life link right now。 What we want to do next is still not hit connect。

 because that is going to break everything。 What we want to do next is create our virtual camera。

 Now we're not gonna work with a normal city camera actor。

 We're actually gonna work with a virtual production camera actor。

 and we can find that back here in the ads menu on top。 go over to virtual production。

 And in there we can find a virtual camera to actor。 This is the one that we need。

 So drag that into your scene there we go。 I might want to like rotate that like a little bit and put it in place。

 It's not really that important where exactly it sits because we can。😊。



![](img/50e08815df0ae716b235ea18f8819618_4.png)

Use the controller or the iPhone in a moment to position the camera better。 But so there we go。

 This is fine。 Now， let's connect the app to the virtual camera。

 We're gonna go over to the settings of that virtual camera actor and you should see here in the components。

 you should see something called Vca。 We're going to select that。

 And one of the first settings is for virtual camera and of course。

 you want to set that to enabled and the next thing we're gonna do is change the lifelink subject to the iPhone right here。

 there we go。 Now scroll down still don't click on connect because it will give you an error We're gonna scroll down we're gonna locate your output。

 if you can't find this option， you just have to like expand here the output property。

 then expand index Exp output and make sure that that is active as well。 There we go。

 And you'll see that your interface will kind of change a little bit don't worry too much。

 we can now hit connect on the iPhone and if everything。



![](img/50e08815df0ae716b235ea18f8819618_6.png)

![](img/50e08815df0ae716b235ea18f8819618_7.png)

Well， look at that。 We can now start controlling the camera。

 How cool is this And where is that table， It's right here in front of me。 There we go。

 There is the ashtray。 Now， a couple of things， guys。

 you can see that we have this Ui right here and we can actually use that to control a couple of things。

 for instance， on top， we have the lens settings。 So if we tap on that， we can zoom out。

 Now if the interface is too small on your phone， you can also just use your mouse and click here in a real engine itself to bring up certain settings and all mean。

 that is up to you。 And if you have an iPad， by the way。

 that might be like a better option since it's a little bit bigger。 But for now。

 we're using the iPhone。 if you tap it the way here on the bottom。

 we have that option here to bring up these joysick controls。

 This allows me to move around in the scene， go back and forward。

 we can see how sensitive these controls are So we can kind like position our camera better now。

 maybe rotate it a little bit。😊，There we go。 We can go a little bit more down。 It is super sensitive。

 So just play around with those joysticks until you have a framing that works well for you。

 a way to control the camera， I'm going to hide those joysticks on the right side we have some more options here。

 For example， the focus setting and we can use here like the manual focus and its a really useful tool that is going to like cut off anything from the scene that is not on focus。

 really nice。 so that way we can kind of like look for the focus other ashtray like this。

 We also have an autofocus， which is that little rectangle with a dot in the middle。

 if we enable that， we have this spot in the middle。

 which is going to make sure that always anything in that spot is in focus。

 So if I move my camera up to the back。 It will kind like rack focus to the back to a cactus or to that little corridor over there maybe back here to this thing or there little bottle right there really cool。

 really useful。 But now let's say it we don't want to use autofocus nor we want to use manual focus。

😊，Track a certain object So if I move backwards like that that ashtray stays in focus as well as if I move forwards。

 Well we've seen that previously in this class where we can set the focus to track a certain actor in our scene unfortunately we can't do that with the app so we're gonna have to do that here in and re itself。

 What I want to do here is locate my camera it's all the way on the bottom right here。

 the virtual camera and from there we have like all the normal options such as we can change the lens in here as well and we have the focus setting and you're going to notice that if you want to change here the focus method for manual to tracking that nothing really happens it's going to reset itself every time again and the reason for that is because the iPhone is kind of like overr that I'm just going lay this iPhone down for just a moment。

😊。

![](img/50e08815df0ae716b235ea18f8819618_9.png)

It's going to overwrite that every time。 So we're gonna have to say like， okay。

 don't overwrite the focus。Luckily， we can do that。 So don't worry about that。

 I'm gonna select my Vcam back in here and scroll down。

 You're gonna find a whole bunch of modifiers right here in the modifier stack。

 And it should be one in there called lens。 And this one here is going to control everything from the lens。

 such as the focus the zoom， the focal length and everything。

 the aperture So you want to disable that。 And once you've done that。

 we can select back like the roots。 the camera itself。 and then go over to the focus settings。

 right here。 And now we can set it to tracking， look at that。

 And now we are able to like use the pick to select that ashtray in the scene。 There we go。

 It seems like I have selected the bowl and not the asht。 So let me just look for tray。😊。



![](img/50e08815df0ae716b235ea18f8819618_11.png)

Should be。 I think it's this one。 There we go。 All right， so that is good。

 And we should still see the scene。 We can still like track， move forward backwards and everything。

 It's really cool。 you can actually like move back all the way like that。

 and then come forward again。 really nice feature。 All right， we are set。 Let's do a recording now。

 we already have our content voucher， like I said before we have that live animation sequence。

 And in which we have that bolt。 if I just like move ashtray。 I mean。

 So we just move to this site we can just like move that ashtray up。

 we can kind like follow it like this。 So what we want to do is actually record our movement of the camera into that sequence。

 and we can do that here from the take recorder， which is automatically going to be active。 In fact。

 I can't even close that window。 if I tried to do that。

 it's going to be warning me every time like hey， you can't close that。

 you don't want to do it because you have your iPhone connected。 So it should be open on your site。

 All right here on the top， we have a dropdown menu to select the sequence。😊。



![](img/50e08815df0ae716b235ea18f8819618_13.png)

![](img/50e08815df0ae716b235ea18f8819618_14.png)

![](img/50e08815df0ae716b235ea18f8819618_15.png)

That we went to record into。 And it's called the life animation sequence。

 which I have created before I started this lesson。 And for some reason。

 my actor to track is again set to that ball in the back and not to the ashtray。

 Like those are the typical bucks that you're going to run into while you're working with Vcam。

 So again， look for tray。😊。

![](img/50e08815df0ae716b235ea18f8819618_17.png)

The ashtray I want to focus on this one and not the bowl and the back。Alright， I hope it's good now。

 it's still working。 Okay， so now it's working。 There we go。 looking good。 Alright。

 we're almost there。 last step that we have to do is define what we're going to track。

 and we can do that from a take recorder right here， click on source and from there。

 choose the actor which you are planning to track。 or we can also very simply just go into the outliner。

 look for that virtual camera， drag it into the take recorder。 And now we can start recording。

 And normally we should be able to use a record button here in the app itself。

 We first have to unlock it and then we can start recording。 But unfortunately。

 that doesn't really work。 it will record something but it won't really play back my sequence where I have the animation of the ashray in。

 So we're gonna have to use a record button here all the way on the bottom here inside of my sequencer and from there。

 say start recording。 And as I do that， first is going to wire me like hey。

 dear you sure you want to start recording。 Yes， otherwise I didn't repress that button。

 And as I do that， it's going to countdown。😊。

![](img/50e08815df0ae716b235ea18f8819618_19.png)

![](img/50e08815df0ae716b235ea18f8819618_20.png)

There we go。 The countdown is started。 and my ashtray is going up。 and I can just kind follow that。

 with my iPhone looks really weird。 If you don't know what the person is doing。 There we go。

 we have record everything。 And here is one of the want to say first books。

 but we' will really encounter a couple Here's like one of the third or fourth books that we're running into。

 And that is that we're now lost kind of connection with Unal。

 every time that you are recording and you stopped recording。

 you want to select your camera again and you actually see here that we have two cameras now every time that you will record。

 it's going to create a new actor。 I find that very frustrating。 But anyways。

 you want to select either one of these doesn't matter。 go to Vcam。

 And then just basically set the output active off and back on。 There we go。

 And now everything works again。 So every time that you notice that your camera isn't really feeding through anymore or you're tracking doesn't work。

 just make sure to disable and。😊。

![](img/50e08815df0ae716b235ea18f8819618_22.png)

![](img/50e08815df0ae716b235ea18f8819618_23.png)

able one of those settings and it will restore back。 But okay， we don't meet that anymore。

 We have already done our recording。 So I'm just going to put my phone down。

 Let's have a look here at my sequence here what happened in here。

 I'm going to select here the camera cuts click that camera so that we can view what that looks like and you can see here that we beautifully follow that ashtray as I'm moving my camera So that is working perfectly really good。

 The problem though that we are having is that we still see the interface around it which is kind of weird And that's because the interface is something that we need to put on and off even when we are going to render this as a movie we will still see this interface。

 So of course we don't want that we're gonna have to change that in the original virtual camera。

 So not the one with the lightning icon to it which comes from the level sequencer。

 but this one here， the original one go over to Vcam scroll all the way down here where we were before where we set active off and back on you want to make sure actually that this is set off once。

😊。

![](img/50e08815df0ae716b235ea18f8819618_25.png)

A ready to do your final rendering Once that is being set off。

 you can see here now that the entire interface is gone and everything is still in there。

 So the entire camera movement and all， we can set our perspective and set to default viewports to cinematic viewport。

 Let's lay this back one more time。 look at that guys we have just done a real life camera tracking using our phone。

 Of course， I do have to mention that this is more of a toy in the industry filmmakers don't actually use their phone to do camera tracking and such they use pretty expensive equipment like a vicon system which costs at least like 50 or 60000。

 there's a reason for that because of course their phones not that trustworthy we are working over the wifi here。

 So there's some latency going on。 It's not that precise and all。

 But I think it's just really nice to like make online videos or something with or just to learn more about unrealreal engine and how all this tracking works without having to purchase。

😊，quiAllright， it's time to go to the next level with virtual production。

 because that is essentially what we're doing right now， doing real time capturing and all。

 And then the next lesson， we're going to do a real time green key。

 So that's going to be super interesting as well。😊。

