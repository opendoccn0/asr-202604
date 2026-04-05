# PrismaticaDev【中英⚡虚幻引擎开发｜5-Minute Materials】 p28 P28 双面符号节点 [BV1SwAPzEEHL_p28]

🎼Hello and welcome back to5 minute Mater， the show where we demystify every node in the our Engine material graph today we're looking at the two sided sign node。

😊，🎼Jumping straight in what does two sided sign do Now the first thing that we're going to need to do is go to the material and click two sided Bm。

😡。

![](img/c3d9981b3a49f3eeb4519df0d58ffac7_1.png)

🎼Now we're using a two sided material This is what you would do for you know fold edge cards or things where you you know they're like two dimensional they're like completely flat but you need both sides to show up so if we。

😡，🎼Grab a plane here and let's just apply this material so you can see on the front side it is white。

 it's returning one and on the back side it is black now it's not actually returning zero it's returning negative one and this will be useful information later on。

😡，So。😡，🎼What can we do with this Well， one thing that we could do is make the color of each face different depending on。

 you know， if it's the back or if it's the front， this could be handy for。😡。

🎼You know if you're doing something with leaves， often leaves are you know a different colour on top than they are on bottom。

 so what we can do is use a lup， a linear interpolation which I have a video on I'll put it up in the corner。

🎼And we're going to clamp this or saturate this， which is going to restrict it to zero and one。

 like the range of zero to one。🤢，🎼So that。🎼The side that is one will be one and the side that is not one。

 and it's negative one in this case will be zero。😡。

🎼So now if we look at our material we can see it's yellow on this side pink on that side。

 pretty cool so if we wanted to， for example，🎼Have two normal maps。🎼For you know。

 one for each side of the thing， then we just grab a normal map。

 we're going to get the mannequins normals and we're going to get a I don't know。

 terrain ground normal and then we're going to plug this in to our normal slut。

🎼And we have a dirt normal on this side and on this side we have the Un engine mannequins normal map very cursd。

 that is use case number one use case number two。🎼Is to smooth out the normals of our foliage by using two sided sign so if we have a look at this tree over here。

😡，🎼And we go to。🎼The buffer visualization mode， we're going to go to the world normal as you can see the normals on this tree look quite。

🤢，🎼They look like they're all nice and kind of， you know， uniform。

 they're all clumped together in like a nice kind of spherical direction if I was to go to the material where this lives。

🎼And I was to just plug in a regular old normal in there Now the reason that these normals look whack as hell is because the backside of the plane has the opposite normals to the front side so you can see this bit here yellow here and then it's opposite color。

🤢，🎼Is here so what we're going to do with the two sided sign node is we're going to multiply the front face by one and we're going to multiply the back face by negative one which is going to make this face this direction。

😡，🎼So if we go in here。🎼We go two sided sign and we multiply this outward facing normal by the two sided sign node。

 then you can see instantly our normals look a lot。🎼Nicer Now this is a really handy trick when。

 you know， your grass looks very dodgy sometimes， so for example。

 your grass might have upwards facing normals。😡，🎼Which， you know， makes it look good。🎼Um。

 but sometimes you'll get these really dark back faces now the reason for that is once again。😡。

🎼The normals on the back sides are facing directly down if we've made our regular normals face upwards so we look in well normal and you can see that these are completely opposite colour so what we're going to do is we are going to get this we are going to once again multiply it by。

😡，🎼Twod， two sided sign。Bam， chuck that in the normal。🎼And we'll hit save。And Taa。

🎼It all looks fantastic Now this is a good replacement for foliage subsurface so you can imagine like if we have our leaf here。

🎼And you know the light is hitting it in this direction and on the backside it's also going to be facing this way as though it was being lit from this side。

 so it's kind of as though the the light travels through it 100% All right so the very last thing that we're going to look at today。

😡。

![](img/c3d9981b3a49f3eeb4519df0d58ffac7_3.png)

🎼This one's a bit of a fun one， it probably won't come handy very often。

 but you can use it to flip the normals。🤢，🎼Of your one sided mesh。

 so if we put this on here on this cube and what we're going to do is we're going to turn this into a masked material。

😡，🎼Then we're going to get our two sided sign node and what we're going to do is we're going to multiply this by negative one and then saturate it。

😡，🎼And then put it into the opacity mask and now you can see that this cube。🎼Has its normals flipped。

 it's like a one sided material now， except。😡，🎼We only see the back。🎼Face instead of the front face。

🎼You know you can use this for like some interesting optical illusions。

 you could use it on spheres so we could chuck that in。🎼And you know。

 now we have a really trippy kind of， you know， those optical illusions where like the face is always like looking at you because it's like an inverted shell。

🤢，🎼That's kind of what this reminds me of so I mean you could use this for some pretty wacky effects and stuff。

 but it's the kind of thing that you know， if you were planning to do this you might just want to flip the normals in your 3D program of choice but you know？

😡，🎼It's a very interesting effect。😊，🎼That is the twosided side node what it does is on the front face of a two sided material it returns one on the back face it will return negative one。

 we can use it to make different colors on either side of the you know the two sided face we can use it to change the normals on either side you use a different texture or normal map or anything like that we can also use it to flip the normals of the back face so that you know it's as though the light is transmitting straight through it to get even lighting on foliage and that kind of stuff and we can also use it to invert the hull of any object if you wanted to do that for some reason so that's going to be it for today。

🎼Thank you very much for watching make sure you like and subscribe and stay up to datela videos blah bla。

 blah blah blah and if you do want to learn more about Unreal engine I do stream every day on Twitchtv/ Prismatic dev also want to shout out our patrons who are absolutely fantastic I really appreciate you guys for the support and if you want to join the Patreon you can do so for as little as $1 per month in the link in thebel so I guess with that。

😊，🎼We say goodbye？Goodbye。

![](img/c3d9981b3a49f3eeb4519df0d58ffac7_5.png)