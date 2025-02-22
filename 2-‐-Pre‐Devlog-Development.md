### Current State of Project

This devlog was started 2/21/2025. This entry is to serve as a catching-up on its current state (there's not much to be caught up on).

#### Github Projects

I chose to use Github Projects as a little task board for this project. I tend to get overwhelmed with all the things that need to be done in a coding project, which causes me to never start them or never move forward. A task board will help me focus on the next right step-- planning my project accordingly instead of keeping my eyes on the unreachable horizon of the final product.

As of 2/21/2025, I have about 11 tickets in the backlog for some basic functionality and animation, one of which is a draft ticket entitled `Ideas Ticket`. 

`Ideas Ticket` will hopefully fulfill my insatiable thirst for daydreaming extra, far off features and enhancements to the project. These ideas range from doable to completely delusional. But hey, huge pro is that at least it's written down somewhere so I don't have to suffer the pang of forgetting a great idea. The con is that I can't use my forgetfulness as an excuse for having never implemented it. 

All things considered, let's hope this task board helps me keep the main thing the main thing.

#### VSCode + WSL

Not much to this one. I'm on Windows, so I use WSL since Linux is what I learned in college. Is that a good decision? I have no idea. Jank absolutely consumes memory.

For my editor, I will be using raw Vim, no plugins. Kidding, jeez. I'm pretentious, but I'm not *that* pretentious. I'm using VSCode. I know, big surprise based on the subtitle for this section.

I'm afraid if any regular HTML Canvas animator looked at my code, they would be mortified. I don't have any legit reason for this, I'm just not confident in any code I write 😐. I'm using TypeScript instead of JavaScript. In all the videos I've watched, I've never seen anyone do this. I also write TypeScript like I'm writing Java, with every class in its own file and imported to one "driver" class. I don't know if that's weird, but that's what I'm doing.

#### Curremt State

Right now, the project does the following:

- Grab and resize the canvas element
- Draw a circle
- Track the mouse's position
- Set the circle's position to the mouse's position

https://github.com/user-attachments/assets/c1fa631b-b7ab-499d-a0f7-0888e555f25f

Next steps:

- Spawn the circle in at a random spot on the canvas
- Have it move towards the cursour at a constant rate