---
title: "Wifi Sensing - a possible route?"
image: /assets/img/IMG_2830.jpg
published: false
---

I've been a rough two weeks - taken down by the flu that spreading everywhere and had a gremlin weekend. Was tempted to do it again this weekend, but concerned I'll go a little mad. So on with the research. Note: while I'm doing my own research, in the background I'm reaching out to potential customers to get their personal experience - the best there is!

Had a great evening in London this week where I tested the idea, including with some CTOs. Lots of good feedback and new avenues to explore. Most importantly, why do you even need a physical device? Couldn't you harness sensors that already exist to make a start?

So I've tweaked my hypothesis a little: 

> Falls can be reliably detected by combining signals from technology already present in the home, reducing the need for dedicated hardware and eliminating dependence on wearable devices.

# How it works
Could ordinary routers detect human movement and falls? For a start this [has already been explored](https://ieeexplore.ieee.org/abstract/document/7458198). It's a 9yo paper, but I don't think much has changed since then. It identifies the challenges I have also found when talking to potential customers:
- **wearable sensors:** you can't guarantee that their parents/gparents will also wear a device.
- **ambient devices:** require dedicated installation and lots of false positives
- **computer vision:** privacy concerns, require line-of-sight and real-time processing

There are a couple of components to how wifi works: **Wi-Fi** transfers the information through "multipath propagation" (waves of signals going out in lots of directions and bouncing off things), and **CSI** or Channel State Information is the measurement of how the environments effects that Wi-Fi transmission. 

The CSI considers the amplitude (strength) and phase (change in position) of the radiowave. These are both affected when people move about in a room. And there isn't just one wave, there can be 30 "subcarriers" which the router antennae pick up. 


While their system RT-Fall was better than WiFall, it had some pretty major limitations:
- moving furniture
- multiple people in a room
- a new room

They've proven the physical, but the commercialisation is the tricky part. This is starting to make me think if this is a bigger problem than I anticipated - but I do feel like we're getting somewhere. 
