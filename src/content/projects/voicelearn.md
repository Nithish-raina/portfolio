---
title: "VoiceLearn"
description: "You learn best when you explain things out loud. Record yourself explaining any topic, get instant feedback on what you got right and what you missed, and review flashcards built from your weak spots."
image: "/images/projects/voice-learn.png"
tech:
  [
    "React",
    "React Router",
    "Node.js",
    "Express",
    "PostgreSQL",
    "Prisma",
    "Redis",
    "BullMQ",
    "Deepgram",
    "AWS S3",
  ]
github: "https://github.com/Nithish-raina/voice-learn"
live: "https://voicelearn.vercel.app/"
featured: true
---

## What is VoiceLearn?

You learn best when you explain things out loud. VoiceLearn lets you record yourself explaining any topic, then tells you what you got right, what you missed, and helps you remember it all.

## How It Works

1. **Pick a topic** — like "How HTTP Works" or "Photosynthesis"
2. **Hit record** and explain it like you're teaching someone
3. **Get instant feedback** — a score, what you nailed, what you missed
4. **Review flashcards** built from your weak spots

That's it. Record, learn what you don't know, fix it.

## Features

### Record and Explain

Choose a topic, a subject, and a difficulty level. Hit record and start talking.

### Instant Analysis

Once you stop recording, the app breaks down your explanation. It pulls out the key concepts you covered, checks them for accuracy, and figures out what important things you left out. You see results streaming in — no waiting for a loading screen.

### Score and Feedback

You get a score out of 10, a list of things you explained well (strengths), and a list of things you missed or got wrong (gaps). This is the part that actually teaches you — seeing the gap between what you think you know and what you actually know.

### Flashcards

The app generates flashcards automatically, and they specifically target the stuff you got wrong or forgot to mention. These aren't random cards — they're built from your actual knowledge gaps.

Cards are scheduled using spaced repetition. You'll see them again tomorrow, then in 3 days, then a week, and so on — depending on how well you remember them. Cards you struggle with come back more often.

### Library

Every recording is saved. You can search through past sessions by topic, filter by subject, and revisit your results anytime.

### Insights

Track your progress over time. See your score trends, which subjects you're strongest in, which topics need more work, your recording streak, and an activity heatmap.

### Works on Your Phone

The whole app works on mobile. On smaller screens, the sidebar turns into a bottom navigation bar and everything stacks nicely.

## Tech Stack

**Frontend:** React, React Router

**Backend:** Node.js, Express, PostgreSQL, Prisma

**Caching:** Redis

**Queue:** BullMQ

**Speech-to-Text:** Deepgram

**Realtime Bi-directional Communication:** Websocket

**Voice Recording Storage:** AWS S3
