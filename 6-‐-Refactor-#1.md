## Ticket
[
The different animation functions should probably be in circle.ts](https://github.com/users/abi-noel/projects/1?pane=issue&itemId=100881091&issue=abi-noel%7Cpouncing-cat%7C8)

Great name.

## Approach

This is going to be my "get back into it" ticket. It's been a couple months since I've looked at this project.

First, I'm going to skim through the code and put temporary comments detailing which sections should stay in `driver.ts`, and which sections should be moved to `circle.ts`.

I am also doing this at work right now because there is nothing to do. Shhhh.

I'm not sure if `mousePosition` vector would be better suited in the driver or in `circle.ts`. A circle/cat does not _have a_ `mousePosition`, but a window does. A cat does have a destination, though. Does it make sense to change the very obvious `mousePosition` vector to `destination`? I am being haunted by the ghost of Professor Zeil right now. I think that's stupid. I'm gonna put it in `circle.ts`, but leave its name as `mousePosition`. `driver.ts` does need renaming though.

While we're in the cleanup mood, I'm going to make a `helpers.ts` file and a `types.ts` file for the fun of it. I also decided to make the driver name `AnimationDriver` since it now only contains animation logic.

This was pretty easy, and I'm sure it's the first of many refactors to come (if I continue working on this). But for now, ticket #8 :heavy_check_mark:.