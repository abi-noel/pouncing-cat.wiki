### Ticket

[Constant Object Movement](https://github.com/users/abi-noel/projects/1/views/1?pane=issue&itemId=98008269&issue=abi-noel%7Cpouncing-cat%7C4)

Parent: [Rudimentary Behavior](https://github.com/users/abi-noel/projects/1/views/1?pane=issue&itemId=97086437&issue=abi-noel%7Cpouncing-cat%7C3)

### Approach

I wanted to see if I could come up with this tracking behavior on my own before looking an answer up (asking ChatGPT). Granted, I knew whatever I came up with was gonna be horribly unoptimized and suboptimal, but I still wanted to try. Here's what I came up with.

Imagine you have this 100px by 100px canvas with a circle in the middle. Observe the cursors at different positions below.

<img src="https://github.com/user-attachments/assets/a96dd07d-25ea-4b8a-8832-9207522276c1" width="400" height="400" />

Based on where the circle is relative to the mouse, we want to move it a certain direction. If it's above the mouse, we want to move it down. If it's to the left, we want to move it right, and so on.

Going in order of the cursors labeled by number, the algorithm may look something like this

```
if circle.x >= mouse.x
    circle.x--
if circle.x <= mouse.x
    circle.x++
if circle.y >= mouse.y
    circle.y--
if circle.y <= mouse.y
    circle.y++
```

This code would run every animation frame, telling the circle what direction to move depending on the mouse's location. With this implementation, it would only move one pixel per frame.

Now, spoiler alert, Supreme Leader Chat dogged on this idea, saying it would cause an inconsistent diagonal movement speed. Instead, it suggested getting the distance between the two points, normalizing that vector, and multiplying that unit vector by the desired speed. Yeah, I guess that's more elegant. My main question with this though is that calculating the distance and performing vector operations may be more expensive. Then again, it's literally updating the position for only one object on the canvas, so "expensiveness" is not really a big deal in this case.

Regardless, lets try to implement the janky algorithm first and see what happens.

![image](https://github.com/user-attachments/assets/01c7b162-607a-4dce-8617-35ca960b38cb)

Ok, it's definitely janky, and not at all what I'm looking for, but it kinda works. I don't see the inconsistent speed issue that Chat brought up. Kicking up the speed from `++` to `+=4`, here's what it looks like.

https://github.com/user-attachments/assets/925a53ef-ff00-48f8-b620-38ae166ff36e

I should've seen this coming. It only moves in cardinal directions. It doesn't ease up and down, it moves in a perfect diagonal until it reaches the x or y axis relative to the circle's center, and then moves along that axis. That's gross. We want the circle to be able to move along any arbitrary angle.

### Final Implementation

Let's implement ChatGPT's suggestion. But, per the guidelines of this devlog, let us first explain to ourselves how it works.

Getting the distance between the circle and the mouse is easy-- just the pythogorean theorem.

<img src="https://github.com/user-attachments/assets/3d782eb6-4805-4b1b-92f8-85b5ce3cb396" width="650" height="400" />

But what do we do with this distance, and how can we get the circle to move a set amount along the vector connecting the two? How do we get the specific values (that land somewhere on the `distance` vector) that we need to add to the x and y coordinates of the circle in order to make it move?

Recall vector normalization. Normalizing means you
> take a vector of any length and, keeping it pointing in the same direction, change its length to 1, turning it into what is called a unit vector. 

We can change its length to 1 by dividing the vector by its length.

In code, normalizing the distance vector looks like this:

```typescript
const distanceX = this.mousePosition.x - this.circle.position.x;
const distanceY = this.mousePosition.y - this.circle.position.y;
const distance = Math.sqrt(distanceX ** 2 + distanceY ** 2);

// If the distance is greater than the pounce threshhold
let velocityX = (distanceX / distance) * this.velocity;
let velocityY = (distanceY / distance) * this.velocity;

this.circle.position.x += velocityX;
this.circle.position.y += velocityY;
```

Assuming `this.velocity` is defined as 4, this is what is produced:

WOW! That is looking great! Except actually... what is that jittering that occurs when the circle reaches the cursor? 

| Video Rescinded Due To Framerate Inconsistencies |
| ------------------------------------------------ |

Oh, never mind. The screen recording I tried to slap in here doesn't actually show the jittering because it moves so fast the Github framerate doesn't actually show anything happening. Basically, once the circle has reached the cursor, it doesn't stop moving. Rather, it rapidly jumps back and forth.

Consider this incredibly sophisticated artistic rendition of the edge case in question:

<img src="https://github.com/user-attachments/assets/51c4cb8d-477c-4c6f-b29d-c6d5427c2bbc" width="300" height="250" />

Notice that the distance is *less than* the velocity. What is the velocity even doing anyway? It is adding itelf to the position of the circle. In other words, every frame, the circle is going to be moving 16 pixels no matter what. When the distance between the two is less than the velocity, the circle will always overshoot its destination, rapidly jittering back and forth, back and forth, until the user moves the mouse away and continues the tracking animation.

We can solve this by adding a quick 

```typescript
if (distance > this.velocity) {
...
}
```

around the normalization and position-updating code. 

Now looky here, it works great!

https://github.com/user-attachments/assets/f50e2b21-b6d2-4fca-8915-d5c467967f11

It is true that, according to the ticket, we don't really care what it does when it reaches the cursor. In fact, we don't want it to reach the cursor at all. Let's add a threshhold of 200 for stopping movement instead of `this.velocity`. I know, we just spent all this time trying to make that work, but that was really just to get the satisfaction of understanding why a bug is happening instead of ignoring it and moving on.

With this modified `if` statement, we now have this behavior:

https://github.com/user-attachments/assets/9d176335-2600-46cf-af65-73249357194f

Well look at that! We've satisfied all the requirements of the ticket! But wait...

### Actual Final Implementation

An incomprehensibly smart-- and humble-- person like myself might say... all we are *really* doing here is *scaling down* the vector. Can't you do that without normalization, aka not scaling it down to 1 just to scale it back to 4? Great question, me! Absolutely you can. Here's where it gets cool.

You can scale a vector down without having to reduce it to a unit vector. I know, I literally just said that, but let me cook. What is a 2D vector? It's a line with an x component and a y component, with both direction and magnitude. We don't want to change the direction of the vector, we merely want the x and y components to become a *fraction* of what they currently are. 

Let's do away with the normalization jank anyway. What happens if you just multiply the x and y components by `0.012`? (Initially I just did `0.01` but I think I like `0.012` better upon experimentation). Observe the new code:

```typescript
// Get the distance between the mouse and the circle
const distanceX = this.mousePosition.x - this.circle.position.x;
const distanceY = this.mousePosition.y - this.circle.position.y;
const distance = Math.sqrt(distanceX ** 2 + distanceY ** 2);

// If the distance is greater than the pounce threshhold
if (distance > this.pounceThreshhold) {
  // Scale down the distance vector and add that to the circle's position
  this.circle.position.x += distanceX * 0.012;
  this.circle.position.y += distanceY * 0.012;
}

```

Let's have a look. Drumroll please...

https://github.com/user-attachments/assets/acce3208-42ef-410b-bbf7-b5c35e84dce3

YOOOOO WE GOT ACCELERATION? And dude, since we're dividing a distance variable (variable in the sense that it is ever-changing) by a constant, that acceleration is proportional to the distance?? That is so cool.

Remind me... what does this ticket say? 

\*Echoing ethereal memory-like version of Abigail's voice: \*
> *move an object at a constant rate toward the cursorrrr*

HECK NAW! I'm striking that from the ticket because the acceleration effect is cooler, and something I intended to implement later but to avoid scope creeping, thought it best to leave in the backlog for now. Turns out, acceleration ended up being much easier to implement than a constant rate of movement.

Ticket #4 ✔️ 