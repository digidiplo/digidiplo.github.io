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

They made a couple of key insights:
1. **Two antennae's better than one.** The authors found that my looking at both amplitude AND phase they would get more sensitive results.
2. **Falls have a distinctive signature.** They found that uncontrolled falling looked v different from a controlled sit. And they used a spectogram and a math technique called "Short-Time Fourier Transform (STFT)" to visualise it. They found there's an abrupt reduction in signal when someone falls. 

When they built their experiment, there wasn't much additional hardware and for the software they:
- **pre-processed the data** using interpolation to fill in gaps and band-pass filtering to remove less-relevant frequencies, note: frequencies between 5 and 10 Hz were the best signs of a fall.
- **segmentated** and establishing unusual events, then
- **classification** to establish what had happened, passing it into a machine learning model. They extracted 8 features from the sensor data, then fed it into a Support Vector Machine (SVM) to distinguish between categories. Thought: given this is almost 10 years ago, I wonder how this has developed since then?

While their system RT-Fall was better than WiFall, it had some pretty major limitations.

oving furniture (moving a single piece of furniture caused reduction in sensitivity from 89% to 57% - that's massive), multiple people in a room and a new room. So there are two distinct problems we'll need to overcome: (1) generalising for people, and (2) generalising across homes. 

They've proven the physical, but the commercialisation is the tricky part. This is starting to make me think if this is a bigger problem than I anticipated - but I do feel like we're getting somewhere. 
