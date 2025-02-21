### Ticket

[Constant Object Movement](https://github.com/users/abi-noel/projects/1/views/1?pane=issue&itemId=98008269&issue=abi-noel%7Cpouncing-cat%7C4)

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

I should've seen this comming. It only moves in cardinal directions. It doesn't ease up and down, it moves in a perfect diagonal until it reaches the x or y axis relative to the circle's center, and then moves along that axis. That's gross. We want the circle to be able to move along any arbitrary angle.

### Final Implementation



### Behavior
// video