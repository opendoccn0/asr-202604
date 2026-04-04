# PrismaticaDev【中英⚡虚幻引擎开发｜5-Minute Materials】 p22 P22 距离场（第二部分） [BV1SwAPzEEHL_p22]

🎼Hello and welcome back to five minute Ma， the show where we demystify every Northern oil energy material graph Today we're going to be looking a little bit deeper into distance fields。

 particularly the distance field gradient node so let's jump in to our little sash We've got a Charlie ball We're going to create a new material we're going plotp that on we're going to open up this bad boy So first thing we're going do is we're going grab the distance field gradient node。

😊，🎼And let's just plug that into the base color。🎼Now you'll see straight away that nothing is really showing up。

🎼Kin of looks like a bit of a useless node， but that's just because the data that this is receiving。

 I guess， is just very， very low or close to zero so there are a few ways that we can get。😡。

🎼This information to a more useful level the first is to normalise it so normal means that its R G and B values will add to one at all times unless it is very close to zero in which case it will output zero So what that looks like is that the sphere is blue when it is in the positive Z direction of this cube。

😡，🎼And then over here， it's going to turn green， very good。🎼And if we were to put it over here。😡。

🎼It would be red Now if we went over to here it would appear black same with here and same with underneath the cube the reason it's appearing black is because it's using negative values now another way that we can get usable information out of this node and this is my preferred method for some things I guess is to just multiply it by 100 and then。

😡，Camp。🎼Negative one to one so basically that' was just going to like increase the intensity of it without actually normalizing it which can be useful in some cases so you can see here it's basically doing the exact same thing but the sort of crossover points are a lot smoother as well as the edge here so if I was to look at this normalized instead then you can see that the edges are super super。

🎼Hard， I guess。 so by using this rather than normalize。

 we can tell if something is both above and to the side of something。

 rather than being half above and half to the side。 If that makes sense。

 So what can we actually do with this information。 Well。

 we could combine this with a distance to near a surface node。

 you could say distance to nearer surface divided by。🎼Let's go 200 so when we're 200 units away。

 we want to start doing the thing。🎼We will saturate that and also one minus it。

🎼If you don't know what I'm doing here you can watch the first video on distance fields I'm guessing you've probably already watched it if you're looking at this one。

 so if we plug this in you'll see that we now get this white mask so what we can do with this。

🎼Is we can multiply this black and white mask by。😡，🎼You know， a big value or any value that we want。

 let's just say100 for now。🎼And then multiply the result。😡。

🎼by the direction of the nearest distance field so let's put this into the well position offset and what this is going to say is when you start to get close to a distance field deform in the direction of that distance field so for example you can see that as I move to this corner。

🤢，🎼It kind of deforms around this， this thing because。🎼It's saying okay， down here deform that way。

 up here to form that way at the corner because I'm using this normalize rather than multiply。😡。

🎼To form， you know， diagonally basically let's say we were doing something funky like making this object glow really brightly when it comes near you know。

 a surface of some sort so let's make it glow red。😡。

🎼At 100 luminosity so what we're seeing here is when we put this sphere close to a distance field it's going to glow super super brightly but using the distance field gradient we can say to it only glow when you are in a certain direction of this cube so this is somewhere where I would just multiply this and clamp it。

😡，🎼So that we get an unorized vector and then we can mask this。

🎼In the B channel and then what we would do is multiply this mask by this。

 I guess it's like an exclusion that we've set up Okay。

 so now that we've done that you'll see that nothing has changed yet。😡。

🎼Untilil we put this down on the side so you can see it isn't glowing super brightly when it's down at the side only when it's at the top and that's because in here we're masking the B channel which goes from negative one to one and it's zero at the side and we're basically saying only do this thing。

😡。

![](img/1807f811ab72c746fe9cd4dcce0ce267_1.png)

🎼When we're close to the surface and when we're in a positive B value for the distance field gradient。

 if we wanted it to do this when both above and below this cube。

 we could use an absolute node after the B channel mask。

🎼And that's going to make all of the negatives positive， but keep the positives positive。

 so now you can see when we're below it。😡，It's glowing， when away to the side， it's not glowing。

 when we're above it， it's glowing。🎼So that's one way that you can use distance field gradient you can use it to mask out specific directions for your distance field effects So the last little thing I'm going to show you is something that I use in my river material so that。

🎼Things that have a distance field along a certain direction of the object are affected differently to the you know the sides and stuff like that。

 you can see here in this snippet the water rises behind the object and the water dips in front of the object in the direction of the river flow。

 So what we're going do is we're basically just going to keep the setup that we have currently but we're going to use the red channel instead So you can see now that we've changed this to be the red direction or the X direction instead of the Z B up and down direction we're getting our you know glowing bright effect but it's in the world's positive X direction We want it in the。

🎼Object X direction so you can imagine you know this might be a river or something that's flowing in a particular direction and we want things to only you know effect in the drag so what we're going to do is we're going to get the distance field gradient and we're going to transform it from worldspace。

🎼The local space， maybe？🎼Yes， okay， so you can see when I rotate this cube。😡。

🎼The direction from an object with distance fields。😡，🎼Is。Getting masked。

🎼In the object X direction if that makes sense kind of hard to explain I know I'm doing an absolutely shit job of explaining this but I hope this kind of speaks for itself so you can imagine if this was a big river or something and we wanted to create ripples only in the direction that the river was flowing this is how we would do it and this is how I have done it and we can kind of you know adjust the cone of it by doing an offset value after this multiply so that way we can kind of isolate a certain area now if instead we were using normalise we might get better results。

🤢，🎼So you can see here I can kind of yeah isolate it anywhere along this。

🎼This bit now if I do turn this around， if something has you know， sharp geometry like this。

 you can see that this gets thinner。🎼So you know it's wider here it's thinner here whereas if we weren't using normalize and instead we were just you know getting a bigger value and clamping it it kind of maintains its size even if the directions a little bit funky so that's something to consider I guess just try both methods see what works for you and so that's kind of how I achieve that effect of the rivers you know creating foam behind you know objects in the water and that kind of stuff so I hope that that kind of。

😡，🎼Help you a little bit understand what this node is and how it's used and what it can be used for。

 it is very， very finicky and it will take a lot of experimentation and you know just kind of visualizing it through using base color and visualizing what all the masks are doing in order to be able to use it。

😡，🎼I guess effectively but the option to use it is there and it can be a very powerful tool when you know used in the right way Now if you're interested in a few more little use cases for this node。

 I do have a tutorial about my falling sand shader which you can find here in which we use distance fields and distance field gradient you know direction stuff in order to kind of stick。

🎼Like a flat plane to any object so that we can have sand fall down you know and it conforms to the object and that kind of thing it's pretty cool I advise checking it out and if you're also interested in seeing a bit more of my river shader stuff there's a video on that here in which I kind of showcase how we do the ripples you know downstream and that kind of stuff but other than that I think we're gonna call it there if you did enjoy this video you' found it educational and or entertaining make sure you hit the thumbs up button down below and if you have a question about this tutorial or any tutorial or anything about unrealreal Engine or Game dev in general feel free to join our discord there's a bunch of help people there and they will answer all of your questions If you' like to go one step further in supporting the channel and the tutorials you can look at our Patreon which is linked in the description below so I guess with that。

I say goodbye。Goodbye。

![](img/1807f811ab72c746fe9cd4dcce0ce267_3.png)

![](img/1807f811ab72c746fe9cd4dcce0ce267_4.png)