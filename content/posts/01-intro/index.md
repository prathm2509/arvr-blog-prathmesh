+++
date = '2026-12-25T00:30:00+01:00'
draft = false
title = 'Hello! What this blog is about'
summary = 'A complete VR beginner, a parkour course full of coins, and one job: invent a new way to move through it.'
tags = ['intro']
ShowToc = false

[cover]
  image = 'cover.jpg'
  alt = 'The START banner of the course, seen through the headset'
  relative = true
  hiddenInSingle = true
+++

Hi, I'm Prathmesh, a student at TU Darmstadt. I am studying MSc Computer Science, and I am currently in my 1st semester. I am interested in LLMs and agents. Besides that, I am a huge football and basketball fan, and I love listening to different types of music.

This blog follows my work in *Interaction in Virtual and Augmented Reality*. I had almost zero prior experience in this domain and had never built anything for a headset before. This makes the course a great challenge for me, and I look forward to the rest of it. We are allowed to create with Claude Code, which is fantastic as I love trying to use it to develop applications that I have 0 experience with.

## The challenge

Everyone in the course starts from the same place: a small virtual town with a road running through it, 69 coins along the way, and a clock.

{{< figure src="course-in-headset.png" alt="The start of the course seen through the headset: a road, houses on both sides, and a timer" caption="The start of the course in my current version. The original has no snow. That's a story for a later post." >}}

We each have to design two things:

1. **A way to move.** Designing a locomotion technique is one of the 2 main things we are expected to do. The course's length is over 500 metres, but you are standing in your room. We need a way to map movement in the real world to movement in the virtual world.
2. **A way to handle objects.** Object interaction is the second task of this course. In the parkour course we have to move a T-shaped object and align it with another, translucent T-shaped object that remains fixed.

The course gives you a working example of each, and then asks you to come up with your own.

Designing the locomotion technique is tricky because it may cause motion sickness, skipped coins or fatigue. I had a lot of initial ideas that I decided to shelve for one of the reasons I mentioned above, or because they had been done too often.

## What you'll find here

I'll write about the whole path, including the parts that didn't work: the first idea I dropped, the versions that made me dizzy, and the bugs. I test on my own Meta Quest 3S, and I build with the help of Claude Code.
