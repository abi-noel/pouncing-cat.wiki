### Ticket

[Pouncing Behavior]()

Parent: [Rudimentary Behavior]()

### Approach

I can't lie, I have not really thought much about how to accomplish this... or really any of the secondary animations. 

Let's say I'm in `animate()` and want to start the pouncing animation. I call a function called `pounce()` or `startPounce()` or something. How does that function continue the animation? Can it have another instance of `requestAnimationFrame()`? If it did, does these mean we now have two `requestAnimationFrame()` calls scheduled on the stack? Is that bad? If I'm in `pounce()`, and the user moves the mouse out of range, can I force an early return from the function to stop the pounce and continue chasing?

I know I said I wanted to try to figure out as much of this project as I could on my own, it's looking like I gotta ask Chat.

Ok, I didn't go into much detail with Chat but looks like I was sort of overthinking it. We should be able to have an enum containing the names of the animations we want to perform. For now, it'll just be `'chase'` and `'pounce'`. This will take some refactoring of our `animate()` function to have a `switch` testing `currentAnimation`. 

Maybe we could do something like this:
- If the conditions for pouncing are met, set `currentAnimation` to `pounce`
- Else, leave `currentAnimation` set to `chase`
- If the current animation is `'chase'`, continue chasing by calling `chase()`
- If the current animation is `'pounce'`, continue pouncing by calling `pounce()`

Man bro my brain is not braining right now.

![Patrick Dumb](https://media1.tenor.com/m/pOoMWxAP86oAAAAC/spongebob-patrick.gif)

How are `pounce()` and `chase()` going to remember their place in the animation? Wait I take it back, this is not relevant until I start using sprites (Abigail from the Future: Nope). Spoiler alert-- I think I can use a count variable that keeps track of the number of times each method has been called and resets once it renders all the frames of a particular animation.

The cat (circle) should probably keep track of its current animation. Let's make it a property.

Ok, that went very smoothly. Here's what I have added:

```typescript
// In circle.ts
export enum AnimationType {
  CHASE = "chase",
  POUNCE = "pounce",
}

export class Circle {
...
  public currentAnimation: AnimationType = AnimationType.CHASE;
...
}
```

My animation function now looks like this:

```typescript
public animate = () => {
  // Schedule animate() for the next frame
  requestAnimationFrame(this.animate);

  // Clear canvas
  ctx!.clearRect(0, 0, innerWidth, innerHeight);

  // Enter the relevant animation
  switch (this.circle.currentAnimation) {
    case AnimationType.CHASE:
      this.chase();
      break;
    case AnimationType.POUNCE:
      console.log("pounce");
      break;
    default:
      throw new Error(
        `Invalid Animation Type: ${this.circle.currentAnimation} `
      );
  }
};
```

All the logic we previous discussed is now in `chase()`. We also need to update that logic to change `currentAnimation` when the circle is within the pounce threshhold. 

```typescript
if (distance > this.pounceThreshhold) {
  // Scale down the distance vector and add that to the circle's position
  ...
} else {
    this.circle.currentAnimation = AnimationType.POUNCE;
}
```

Ok. Now if all goes well, the moment the circle stops moving when it enters the pounce threshhold, we should see the `pounce` output in the console and the circle should stop moving indefinitely since we aren;t resetting `currentAnimation` anywhere. Let's see...

Yep! All is as expected, except that the circle actually disappears instead of staying frozen because it's not getting drawn at all.

Hm... tiny problem. I've added a `pounce()` method that just speeds up the movement once it reaches the pounce threshhold. The behavior looks like this:

https://github.com/user-attachments/assets/0216c15a-63e6-423b-87d7-17db4a21c488

The little pounce looks good, but I can't just reset the `currentAnimation` to `'chase'` after that because `chase()` will simply set it right back to `pounce()` since it is within the pounce threshhold still after having pounced on the mouse. This is why the circle continues to chase at `pounce` speed even after pouncing. I need a way to monitor that a pounce has already happened and implement some kind of... cooldown, if you want to call it that.

Before I ask Chat-- here is my prediction: we need to implement frame tracking sooner than I thought. I think this might be the solution because not only do we want to monitor when the animation is over, but we also want to stall the pounce animation for a few frames before it jumps. We need to give it time to do the little shimmy that cats do right before they pounce. 

Supreme Leader agrees with my analysis 🎉. Let's get into it.

We need a `frameCount` variable to hold the number of elapsed frames. This count will be incremented every time `animate()` is called.

Lets start with setting some arbitrary frame counts for each animation. I did a quick console log test to get the fps for my display, and it was always around 60. In the future we will likely standardize this framerate, but that's not this ticket.

```
'chase': indefinite
'pounce': 60
'cooldown': 60
```

Right now, we aren't worried about the little delay before pouncing for the shimmy animation, or the requirement to refrain from pouncing if the mouse has not moved, or really anything other than getting the pounce/chase behavior to be able to reset and cooldown.

So we keep track of the frames with `frameCounter`... then what? We need a way to monitor the start time of a pounce and the amount of frames that have elapsed since that start. Man I need to write this down somewhere. I'm going to pretend I'm a debugger, monitor the locals in a table (I had to do a Google search to remember what that window was called), and I'll get the Rocketbook notes pasted in here with my findings.

![image](https://github.com/user-attachments/assets/d4ca60ec-f7b6-4bd6-9fa0-57ad0535bcc0)
![image](https://github.com/user-attachments/assets/6f352c0c-7a84-45ba-8156-c7942f28fee2)
![image](https://github.com/user-attachments/assets/9658aac3-9701-41bc-81f0-f78d5ddb8916)
![image](https://github.com/user-attachments/assets/3c5a7b1a-fb4d-46b9-9bb6-556572159f27)

Let's say it takes 5 frames to reach the cursor:

![image](https://github.com/user-attachments/assets/08aa49af-2d8f-48f4-af7a-553e727a7b89)


Here are the requirements I jotted down on this ticket:
- [ ] Maybe we should have the pouncing behavior start at < 300px and only get cut off if the mouse exits 350px or something.
- [ ] Cat should pounce if mouse is within threshhold 
- [ ] Cat should not pounce if mouse is not moving
- [ ] Cat should not pounce if mouse is out of range
- [ ] Cat should not pounce if mouse is too close
- [ ] Cat pounce destination should be set once it begins leap (i.e. user should be able to anticipate the pounce and move the mouse out of the way)
- [ ] Cat pounce velocity should be constant (maybe add acceleration in future iterations)
- [ ] Cat should stall for a bit before pouncing