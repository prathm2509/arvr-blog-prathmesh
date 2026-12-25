+++
title = 'Final project'
summary = 'A VR parkour course you get through by exercising.'
draft = false
ShowToc = false
hideMeta = true
+++

My final project turns the course's parkour into a workout. You row to move, curl a virtual stone to charge a slingshot, and the frozen world around you melts where you row fast. It runs on a Meta Quest 3S with its two controllers and no extra sensors.

*This is the state of mid-December 2026. I'm still working on it.*

## Moving: row, curl, launch

- **Row:** hold the grip and pull your hands to your chest. Each pull adds speed, and you glide like a boat.
- **Curl:** pick a 2, 5 or 10 kg stone. Bicep curls with it fill a power bar. The weight isn't real: the stone hangs below your hand and trails behind it, which makes it look heavy.
- **Launch:** spend that power on a slingshot that sends you flying through coins high in the air.

{{< figure src="slingshot.jpg" alt="Aiming the slingshot at a glowing coin in the sky" caption="Aiming the slingshot at a coin above a jump pad." >}}

## Handling objects: lock the T

At three stations you line up a T-shaped object with a see-through copy. Instead of getting everything right at once, you lock one corner at a time. After the first lock, the T can only swivel. After the second, it swings like a door. The third lock finishes it.

{{< figure src="lock-the-t.jpg" alt="Holding the coloured T with a controller next to its see-through target" caption="Lining up the T with its target at the first station." >}}

## A world that answers your effort

The course starts in deep winter. Rowing fast melts the snow around you, and it stays melted, so your green trail shows where you worked hardest.

{{< figure src="thaw.jpg" alt="Green ground showing through the snow, with coins still frozen in ice" caption="Green ground where the snow has melted. The coins are still frozen in ice." >}}

## Built with

Unity, the Meta XR SDK and C#, with help from Claude Code. The town, the coins and the original T task come from the [course's parkour project](https://github.com/TU-Darmstadt-HCI-Lab/VR-locomotion-parkour) by the TU Darmstadt HCI group. The weight effect builds on *Breaking the Tracking* (Rietzler, Geiselhart, Gugenheimer and Rukzio, CHI 2018).

The posts tell the story of how it got here, starting with [the first one]({{< ref "/posts/01-intro" >}}).
