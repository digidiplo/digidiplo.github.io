---
title: "Wifi Sensing, and latest developments"
image: assets/img/Vintage Torn-Paper Spiral Collage.png
published: true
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

![Fig. 9. Spectrogram for a series of different activities](assets/img/spectogram.png)

While their system RT-Fall was better than WiFall, it had some pretty major limitations:

- **Moving furniture.** Moving a single piece of furniture caused reduction in sensitivity from 89% to 57% - that's massive! Once the model was re-trained, it was fine again. So this is telling me that you'd need a system that recognises when there's been a movement of furniture in a room and then automatically recalibrate. I'm not sure how long that would take, but there would be time where the system is out of commission, but it would at least be aware that something had changed. But surely it could recognise this quite simply - so I think this could be overcome.
- **Moving into another house (generalisation across homes).** We'd need a system that would be able to calibrate itself in a new room without the person having to simulate falls. Perhaps this is something new software is capable of achieving. Generalisation across homes is going to be difficult. I think the way we can get over this is to see how AI has developed over the passed decade and see if there are some solutions we could identify.
- **Multiple people and generalisation across people.** The system can't reliably understand the signals when there are two people moving about the room. I think we could solve this since, if there's another person there, the system could recognise this and pause - because the system is meant to work when someone is alone! So if someone else is in the room, they'd be able to help the person if they fall. So I don't think this is a major problem.
- **False alarms (the base rate problem).** Ye old faithful! It seems no matter how good a system is, there will always be false positives. Falls will be rare compared to regular activities, so we're going to need a system that is well acquanted with regular activities.

They've proven the physical, but the commercialisation is the tricky part. This is starting to make me think if this is a bigger problem than I anticipated - but I do feel like we're getting somewhere. 

# Latest developments
It was then researching how this tech has developed that I came across Better Stack's video [*I Turned My Wi-Fi Into a Surveillance System*](https://www.youtube.com/watch?v=9Tihk9_jUyo&t=73s) which introduced me to [RuView](https://github.com/ruvnet/ruview). Andress has also built a Wifi kit which I think I'll get and experiment with next weekend. And funnily enough later in the video he highlights this idea I have (which seems lots of others have had too) and RuView already has a fall detection feature built into it.

Andress also mentions an official WiFi standard which includes WiFi LAN sensing. 

All this is telling me there is a moment, and that moment is now to look into this. 
