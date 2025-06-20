## Ticket

[Replace circle with basic sprite](https://github.com/users/abi-noel/projects/1/views/1?pane=issue&itemId=98008941&issue=abi-noel%7Cpouncing-cat%7C12)

## Approach

We're going to take a very chill approach to this. First, I want to get the sprite sheet in the project, and draw it on the screen to verify it's wired up correctly. Then, I want to draw just the first sprite. Next, I'd like to get the sprite following the cursor without any frame iteration whatsoever-- just a static cat following the cursor. Once this is set up, we can jump into the actual frames of the sprite sheet, and how to detect when the left, right, up, or down sprites should be activated.

As I stated in a previous devlog, I will almost certainly redo these sprites. Solving this ticket will prove to myself that this project is possible, and will get most of the logic I need into the code.

### Step 1: Getting the Sprite Sheet

First, we dropped the sprite sheet png into the project repo. 

Following a few different articles ([this one](https://dev.to/martyhimmel/animating-sprite-sheets-with-javascript-ag3) and [this one](https://www.kirupa.com/canvas/sprite_animations_canvas.htm)), I put the image source into a variable in `circle.ts` (soon to be `cat.ts`).

In order to do this, I created a private variable `spriteSheet` of type `HTMLImageElement` in `circle.ts`:

```typescript
public spriteSheet: HTMLImageElement = new Image();
```

In the `init()` function of `Circle`, I waited until the image was loaded, and stored the image source with:

```typescript
  this.spriteSheet.onload = () => {
    // start mouse position event listener
    this.trackMouse();
  };
  // store the image source
  this.spriteSheet.src = "./Sprite-0001-Recovered.png";
```
I thought the `onload` was overkill since I'm just loading a locally stored file from the proejct, but Chat said I had to. It worked without it though.

Next, I verified that the variable was correctly defined by drawing it to the screen with `ctx.drawImage()`. We gucci.

### Step 2: Static Frame Following Cursor

I know what the general idea is here-- `drawImage` has a bunch of parameters, and a couple of them allow you to specify a subset of the image to draw. My frames for this sheet are 32px x 32px, so I only want to draw the upper left square on the sheet.

Let's talk about the parameters for `drawImage()`, because they aren't exactly the most intuitive names. There are a few overloads for this function, but we will be using the longest one:

```typescript
drawImage(image, sx, sy, sWidth, sHeight, dx, dy, dWidth, dHeight)
```
- `image`: The `HTMLImageElement` we defined above.
- `sx`: "The x-axis coordinate of the top left corner of the sub-rectangle of the source `image` to draw into the destination context." - mdn web docs. :neutral_face: . This is the x distance from the top leftmost point of the image, the starting point of the sub-rectangle you are about to draw.
- `sy`: The y distance from the top leftmost point of the image, the starting point of the sub-rectangle you are about to draw.
- `sWidth`: The width of the sub-rectangle you are about to draw.
- `sHeight`: The height of the sub-rectangle you are about to draw.
- `dx`: The x-axis coordinate in the destination canvas at which to place the top-left corner of the image.
- `dy`: The y-axis coordinate in the destination canvas at which to place the top-left corner of the image.
- `dWidth`: The width to draw the image in the destination canvas. This allows scaling of the drawn image.
- `dHeight`: The height to draw the image in the destination canvas. This allows scaling of the drawn image.

Quick reference visual representation:

![image](https://github.com/user-attachments/assets/a99d6e13-b865-4985-9b38-6bbf59b5764d)

Let's replace the code in our `draw()` function to draw the first frame.

```typescript
public draw(): void {
  ctx?.drawImage(
    this.spriteSheet,
    0,                // sx - we want the top leftmost frame
    0,                // sy - we want the top leftmost frame
    32,               // sWidth - width of the frame
    32,               // sHeight - height of the frame
    this.position.x,  // dx - x position on the canvas to draw it (randomly generated)
    this.position.y,  // dy - y position on the canvas to draw it (randomly generated)
    64,               // scale up 100% because that jank is tiny on my work monitor
    64                // same thing
  );
}
```
Pause here-- the scale of the sprites should probably be dynamic in the future. On tiny screens, maybe no scaling. On big screens, more scaling. Moving on

Now, the rest of our animation functions use `this.draw()` at the end, so we should have this single frame following the cursor now.

[Screencast from 2025-06-04 11-02-58.webm](https://github.com/user-attachments/assets/538b93e3-eb9f-4e5b-b5b3-ad5013f419bf)

(I'm not really sure why my cursor isn't showing up, I clicked "show cursor" on the screencast modal. Oh well.)

Well you can't really tell, but since the cat's position is measured as the top leftmost point of the image, it pounces to that point. That'll have to be fixed once we get the frame cycling up. But for now, that was easy! Looking good so far.

Before we move on, let's do some brainstorming on how the frame cycling and direction detection is gonna work.

#### Frame Cycling Brainstorm

This seems easy... in concept. Each frame is 32 pixels tall and wide. If we detect that the cat should move right, we begin cycling through the first row of sprites. Side note: kinda nervous about what the default framerate is gonna look like.

So if we are chasing to the right, draw the top left frame on the first `chase()` call.

Every subsequent call to `chase()` should increment the `sx` by 32 pixels. On every 8th frame, provided it is still chasing right, return `sx` to zero.

I think that makes sense, right? Would it be crazy to put the offsets or other drawing information in an array for each row? I can't tell yet. It might make the code prettier, but I'll just start with the ugly way first and then refactor it later if needed.

#### Direction Detection Brainstorm

This is just gonna take some math. But I can't immediately figure out the dividing lines between left/right and north/south.

How do we know if the cursor is to the _right_ of the cat? Well, if the cursor's x-coordinate is greater than the cat's x-coordinate (ignoring for now that the x-coordinate of the right-facing cat is its tail lol).

Similarly, how do we know if the cursor is north of the cat? If the cursor's y-coordinate is less than the cat's y-coordinate. 

Most of the time, the cursor will be both north and east of the cat. It'll rarely be due north or due east. So how do we decide when to switch from east to north, and north to east? I'VE GOT IT.

I just had to sketch it out real quick in my notebook to visualize it-- it's really simple.

```
-----------------------------------------------------------------------------------
|                                       |                                         |
|                                       |                        ^                |
|                                       |                        |                |
|                                       |                        |                |
|                                       |                        |                |
|                                       |                        |                |
|                                       |                        | 80px           |
|                                ^      |                        |                |
|                                |      |                        |                |
|                                | 20px |                        |                |
|        O-----------------------|      |           0------------|                |
|                   100px               |                55px                     |
|                                       |                                         |
-----------------------------------------------------------------------------------
```

If `distanceX` is greater than or equal to (tie-break goes to this guy) `distanceY`, use the right-facing sprite.
If `distanceY` is greater than `distanceX`. use the north-facing sprite.

Of course, all other quadrants (left, south) will follow this pattern. I know I keep interchanging east with right, but I'm bad at cardinal directions so give me a break. Imma use east when I want to and right when I want to.

Ok. Uh. Is it time?

### Frame Cycling

I think we're gonna have to do a similar frame tracking mechanism to what we did with `pounce`. I don't know how else we could do this otherwise honestly. This means we'll have a `chaseAnimationStarted` to store the first frame that a `chase` starts alongside `pounceAnimationStarted`.

--------

So Imma be honest, I got in the _zone_ yesterday and ended up doing some crazy code (at least crazy to me). I need to try to remember my thought process on all this.

I had decided that I needed frame tracking. We need to detect every time we enter `chase` for the first time. We've done this before. Create a `chaseAnimationStarted` and initialize it to 0. If we enter `chase` and it is still 0, we know we're on the first frame. Store `frameCount` in that variable.

We also need to know the amount of frames that have passes since `chase` started. So the code for these small updates looks like this:

```typescript
public chase(...): void {
  // If the start frame hasn't been initialized, set it to the current frame count
  if (this.chaseAnimationStartedFrame === 0) {
    this.chaseAnimationStartedFrame = this.frameCount;
  }
  // Calculate how long we have been in this animation
  let framesSinceChaseStart =
    this.frameCount - this.chaseAnimationStartedFrame;
...
```

This is where I stalled out for a little. I knew what I needed to do, but the code didn't come to me right away. I was thinking I'd need to do something with `framesSinceChaseStart % 8 === 0`, because every time the `chase` frame count is divisible by 8, we need to restart the frame cycle. Except technically not when it is divisible by 8, but 7, since we want a zero-based number to use for frames. 

I also made an `offsets` `readonly` array of `number`s that just held the different pixel offsets (0, 32, 64, 96, 128, 160, 192, 224) for now. I might keep this, I might change it, we'll see.

I stared at this for awhile. As long as I could think of a way to increment the frames and cycle infinitely from 0 to 7, then this would be a piece of cake. I could use that as the index accessor for the array. There was definitely a way to get this working if I stayed on the same track, but I had an epiphany.

JavaScript Generator Functions.

Dude, I had just read about these earlier in the day. I was looking at MDN's Baseline Widely Available list for 2025, and saw something about generators. I saw the syntax and had a PTSD panic attack (`function*`), but once I got over that, I did some research and watched a video on them, because there was nothing else to be doing at work.

I learned that they were basically useless. Or so I thought. They were basically RxJS Observables but less cool. The only sorta cool use case I remembered was that they could be used as iterators and to help your computer handle infinite loops.

Now, don't get me wrong, I never understood iterators, even in C++. I mean, they were easy to use, but when do I use one over a `for` loop? I guess when you had a more complex data structure. But still. I didn't understand their use cases. College sadly never answered that question for me.

Fast forward to yesterday. I needed a way to track frames, but this mechanism had to be separate from the `animate()` function. It had to be able to remember its place, but not execute the whole loop right then. It needed to support infinite looping as long as the cat was still chasing. It was here that my brain exploded, and I saw the universe untangle before my very eyes.

![homer-simpson-levitating](https://github.com/user-attachments/assets/45ea28d7-753a-4e21-8be8-0c969d902894)

Look at the switch-up:

![image](https://github.com/user-attachments/assets/d5592c03-15ac-4075-8c79-ab98d754b45b)

![image](https://github.com/user-attachments/assets/e6bb6926-b399-43f2-841d-d7065ae4a36a)

Alright, so how does this work?

I decided to put the generator-iterator in the `helpers.ts` file, either though it's not technically a helper. Is it? Idk. 

Anyway, I need this function to emit the numbers 0-7 on a loop. That's easy.

```typescript
export function* offsetIterator(): Generator<number> {
  let count = 0;
  while (true) {
    if (count < 7) count++;
    else count = 0;

    yield count;
  }
}
```

We got an infinite loop, incrementing `count` as long as it is less than 7, and resetting it if it's 8. `yield` is crazy to me. It's not often I use a brand new keyword in a language. This function, whenever called, just resumes wherever it left off last time. So good.

So now, in `chase()`, I can just do this

```typescript
if (this.offsetIndex === -1) {
  this.offsetIndex = this.offsets[0];
}

offsetIndex = this.iterator.next().value;
```

instead of the whole `chaseAnimationStarted === 0` check. `offsetIndex` is initialized to -1, and set back to -1 at the end of a `chase`, same principle as we did before. So on the first frame, `offsetIndex` is initialized to 0, because the first emition of the generator is 0. And on and on and on it goes.

### Direction Detection Implementation

In concept this was really simple, but the code is currently gross. I have a ticket to refactor all this later. In `chase()` after storing the `offsetIndex`, I want to check the position of the cursor against the position of the cat. We already talked about how to detect this above, so here is the very rough first iteration of the very rough code.

```typescript
if (
  this.position.x <= this.mousePosition.x &&
  !(absDistanceY >= absDistanceX)
) {
  this.yOffset = 0;
} else if (
  this.position.x >= this.mousePosition.x &&
  !(absDistanceY >= absDistanceX)
) {
  this.yOffset = 32;
  } else if (
  this.position.y >= this.mousePosition.y &&
  !(absDistanceX >= absDistanceY)
) {
  this.yOffset = 64;
  } else if (
  this.position.y <= this.mousePosition.y &&
  !(absDistanceX >= absDistanceY)
) {
  this.yOffset = 96;
  } else {
  this.yOffset = 0;
}
```

I had to get the absolute value of `distanceX` and `distanceY` because after logging them out I realized they are often negative. In plain English, if the cat is to the left of the cursor and the `x` distance exceeds the `y` distance, walk right; or if the cat is to the right of the cursor and the `x` distance exceeds the `y` distance, walk left; or if the cat is below the cursor and the `y` distance exceeds the `x` distance, walk up; or if the cat is above the cursor and the `y` distance exceeds the `x` distance, walk down.

Without further ado, here is the first working iteration of Pouncing Cat (better name pending):

https://github.com/user-attachments/assets/45919199-39a8-4ffc-be51-7c80a1690bd2

Now I have some smaller fixes/refactors I need to make.
- Make cat pounce land on cursor instead of the tail being the primary coordinate for it
- Add comments
- [Normalize frame rate](https://github.com/users/abi-noel/projects/1/views/1?pane=issue&itemId=98287111&issue=abi-noel%7Cpouncing-cat%7C13)
- [Frame flickering after pounce](https://github.com/users/abi-noel/projects/1/views/1?pane=issue&itemId=114032327&issue=abi-noel%7Cpouncing-cat%7C16)
- [Miscellaneous refactoring](https://github.com/users/abi-noel/projects/1/views/1?pane=issue&itemId=113987280&issue=abi-noel%7Cpouncing-cat%7C14)

After some very shallow thought, I think I'm going to leave adding iterators for `pounce` and `tryShimmy` for whenever I get full sprites in for them. It's hard for me to visualize it right now and I'm wondering if I even need one for `pounce` since it's not supposed to loop like `chase`.

But I did go ahead and normalize the frame rate. I initially only called `cat.selectAnimation()` every frame, which occurred 10 times per second. This meant the cat was only drawn 10 times per second, which in turn meant that the cat position was only updated 10 times per second. The sprite frames had slown down, but so did the velocity of the cat.

To fix this, I simply tried increasing the `CHASE_SPEED` and `POUNCE_SPEED`. But this caused choppy movement between animation frames since the cat jumped forward too far each frame. Instead, I allowed the cat to be drawn on each call of `requestAnimationFrame`, but only advanced the `offsetIterator` 10 times per second. 

Side note: I'm just now realizing that I still need to "normalize the frame rate". This whole time I've been thinking adjusting the FPS would fix the rapid frame cycling, but I need to normalize them both in their own ways:

- The animation frame rate should be 60 FPS on all displays
- The sprite frame rate should be 10 FPS on all displays

First, let's normalize the global framerate. This is very similar to how we track frames for `pounce()`. The logic will be in `animationDriver.ts`.

We need two variables (I just relearned that if you have a constant member variable it should be static):

```typescript
// how often to shift spritesheet frames per second
private static readonly GLOBAL_FPS = 60;

// how many milliseconds should pass per spritesheet frame
private static readonly MS_PER_GLOBAL_FRAME =
  1000 / AnimationDriver.GLOBAL_FPS;
```

Then, in the beginning of `animate()` we're going to measure the time passed using `window.performance.now()`. If the time passed is less than `MS_PER_GLOBAL_FRAME`, then we'll force an early return. If it's not, we'll store the system time as the previous global frame.

```typescript
public animate = () => {
  // the epoch time at the time that this function was called
  let msNow = window.performance.now();

  // how many milliseconds have passed since the previous global frame was drawn
  const msPassedGlobal = msNow - this.prevGlobalFrameMs;

  // schedule the next animation frame
  requestAnimationFrame(this.animate);

  // if ms passed hasn't exceeded the max global ms per frame
  if (msPassedGlobal < AnimationDriver.MS_PER_GLOBAL_FRAME) return;

  // if the function didn't return early, store the global ms frame
  this.prevGlobalFrameMs = msNow;

  ...
```

It's basically the same principle for the sprite frame rate, except instead of returning early, we're gonna set a flag that determines if the sprite frame should advance or not:

```typescript
// if the ms passed hasn't exceeded the max ms per sprite frame
if (msPassedSprite < AnimationDriver.MS_PER_SPRITE_FRAME) {
  // the sprite should not advance
  this.shouldAdvance = false;
} else {
  // set prev sprite frame ms to the current time as the last time the sprite advanced
  this.prevSpriteFrameMs = msNow;

  this.shouldAdvance = true;
}
```

Then, in `chase()`, we only increment the iterator if this flag is true.

```typescript
if (this.shouldAdvance) {
  this.offsetIndex = this.iterator.next().value;
}
```