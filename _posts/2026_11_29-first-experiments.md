---
title: "First experiments"
image: /assets/img/BMJ research.png
published: false
---

Spent a few hours this weekend building the idea a bit further. 

**What I learned**
- Managed to get the entire flow working, from radar to laptop to phone, in about a minute.
- Where you mount it matters more than anything else. It worked great on the ceiling but not as good pointing down from a height at 45 degrees.
- The sensor expects 2.4 m of height - mine only go to 2.3 m so this is going to be trick
- It reports falls about 20 to 30 seconds late, I think it's waiting to see any further movements.
- Testing it with others and leaving it running didn't alert it.

**What I did today**
1. Connected the Seeed MR60FDA2 60 GHz radar kit to my Wi-Fi and had Claude write a Python logger that records what it sees (presence and falls) to a spreadsheet.
2. Added phone alerts through a Telegram bot. When a fall is reported, it waits 30 seconds and alerts me if someone is still there.
3. Fixed two early bugs: a false alarm at startup, and alerts blocked by a security-certificate error.
4. an tests in different spots:
- **Kitchen**, sensor at 75 cm facing sideways, normal activity: about 18 false alarms an hour.
- **Bedroom**, 2.1 m up and angled down: caught 4 of 7 falls onto the bed, but only 1 of 6 falls onto the floor.
- Checked the radar could see me lying on the floor. It could, so the problem was its fall detection, not its view.
- Found the radar's settings. Its lowest install height is 2.4 m, but my ceiling is only 2.3 m.
- Stuck it to the ceiling, pointing down: caught 4 of 4 floor falls (one by my brother), with no false alarms

- 
