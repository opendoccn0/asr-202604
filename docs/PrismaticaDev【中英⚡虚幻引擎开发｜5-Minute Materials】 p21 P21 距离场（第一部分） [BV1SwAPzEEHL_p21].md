# PrismaticaDev【中英⚡虚幻引擎开发｜5-Minute Materials】 p21 P21 距离场（第一部分） [BV1SwAPzEEHL_p21]

。🎼，🎼，🎼，🎼Off my seat please， that's where I sit。Excuse me。Excuse me。

🎼Hello and welcome back to  five minute Mater to the show where we demystify every node in the Unal Engine material graph today。

😊，🎼We are here to look at distance。🎼Fields so what is a distance field Well if we go into our scene up here where it says show we can hit that we're going go to visualize and we're going to click on mesh distance fields so now what we have here looks kind of spooky What we are looking at are some Raycasts that are done offline。

🎼they basically say how close are we to a surface so if we were to grab this windmill and we'll just chuck it way up in the sky little darling this is just a visual representation of you know where the distance fields are and how accurate they are to the mesh So what can these actually be used for today we're going to be talking about how materials can interact with distance fields so let's just go ahead and grab a cube？



![](img/c1c7c53668ce45d370c787b32d36124b_1.png)

![](img/c1c7c53668ce45d370c787b32d36124b_2.png)

Fantastic。🎼And we're going to create a new material we're going to pop that material onto the cube and we're going to open up this material I'm going to put its base color to zero for now and also it's speculateulator down to zero We now have a black cube fantasticastic The node we're going to be looking at is called distance。

🎼To nearest surface you don't have to plug anything into it although depending on what you're doing。

 you might want to use world position excluding material offsets but if we were to just plug this into the base color then you can see nothing useful is coming out of this right and the reason this is happening is because this cube itself is emitting a distance field so any material that is using distance fields in its shader calculation more often than not you don't want it to be emitting a distance field so let's go into here we're going to go effect distance field lighting unt that and now our cube is completely white Now the reason this cube is completely white is because it is more than one centimet away from a distance field so what we're going to do is this distance to nearest surface we're going to divide it by a number so this means that the gradient from black。



![](img/c1c7c53668ce45d370c787b32d36124b_4.png)

🎼to white is going to be as large as whatever we divide it by we want the gradient from black to white to be 100 units big instead of being a single unit big and now as we move this down you can see that the color changes from black being it's zero units away from a distance field to white meaning it is 1 hundred or more units away from a distance field so more often than not what you're going to want to do with this is to saturate it。

🎼And1 minus So now our cube is black by default and it becomes white as it approaches a distance field So your imagination is probably racing at this point thinking okay well what can I possibly use this for Well what do we usually use a black and white mask for you may ask a layer？

🎼Let's go to alert and we're going to put this mask into the alpha and we can just you know use two colors or something and yeah this is doing exactly what we'd expect it to do it's lurping between green and purple using the distance field EP so this is still pretty useless arguably so what if we were to do something like add time then put it through a sine wave？

🎼And then put that into the base color。🎼Okay， well now we have this sort of radiating。

🎼Effect coming from a distance field to prevent this part here from flashing white。

 we can just multiply the result from the sine wave by the initial mask。

🎼And so that's going to say okay， do this radiating effect except the bit that was usually black we're going to keep it black so now we have this if we wanted to make more bands we could multiply before the sign so if we say multiply by five and there's going to be five bands。

And if we wanted to slow it down， we could say divide time by。

🎼Let's just say three so this will be three times slower now So when I look at this first thing I think of is ripples in water imagine that this。

😡，🎼Peierer is our landscape。🎼And we have these ripples you know， doing their thing。

 I actually use this already。🎼In my water shader， if we were to exaggerate this effect by going into the material instance and turning the refraction of the ripples up。

🎼Then you can see very clearly that we're using distance fields to create ripples in the water from the shore so you know we can move this anywhere so we could take this water plane we could put it over this bridge and wherever the bridge intersects with the water it's going to create ripples you can actually see in my river material I create turbulence around。

🤢，🎼Distance fields and also create foam and I also do some stuff so that things behind the flow of water build up and then in front of the water it dips down a bit Another really wacky thing we could do is use this gradient。

🎼To kind of displace this mesh， so if we were to say maybe a distance of like 50 and if we were to get the vertex normal world space of this mesh。

And we'll mask it。🎼In the R& G， so it isn't the up and down null。

🎼And then what we could do is multiply it by a number。🎼And then multiply it by the result here。

 so you might be able to guess what this is going to do。🤢。

🎼Essentially what we've created now is like a blob， right so as it。🎼As it comes down to the ground。

 it just blobs outwards， you know， we can blue， blue， blue。

🎼YouYou could use this for like your slims or something， I guess， and so you know。

 this is pretty whack。🎼And it looks kind of weird。🎼But。

🎼Essentially this is how metas are created if we were to not mask the R and the G and just do all directions。

🎼Then you'll see that this tends to I guess like engulf anything that it comes near so it it's fun and I'm sure that you could find you know a way to implement this in your game so basically to recap a distance field is a field of distance around an object then a material can read from by dividing the distance near a surface by any number you can increase the gradient from0 to1 the length of it then one minus that it will flip it around so that it's white near the distance field and black when it's away from it which is usually more useful in most cases and then after that you are free to do whatever you want with it so what I'd suggest is plugging it into the base color to make sure that it's kind of doing what you want it to do and like reacting to the distance field however you want it to and then after you've visualized how it's interacting just going nuts do some wacky stuff with it so if you enjoyed today's video。

🎼And you want to help out these tutorials and stuff the best thing that you can do is to like the video and subscribe to the channel and if you want to stay up to date with all the future videos whenever they come make sure you that b if you have any questions at all about materialsd don't super mile supporting YouTube ands to our Patreon little as1 so with that。

I say goodbye。Goodbye。

![](img/c1c7c53668ce45d370c787b32d36124b_6.png)