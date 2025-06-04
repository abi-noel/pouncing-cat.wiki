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
    // store the image source
    this.spriteSheet.src = "./Sprite-0001-Recovered.png";

    // start mouse position event listener
    this.trackMouse();
  };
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