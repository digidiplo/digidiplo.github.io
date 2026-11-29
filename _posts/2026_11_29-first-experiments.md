---
title: "First experiments"
image: /assets/img/IMG_2830.jpg
published: true
---

Spent a few hours this weekend building the idea a bit further. 

**What I learned**
- **Managed to get the entire flow working, from radar to laptop to phone, without too much pain.** The MR60FDA2 connected to the wifi pretty simply, and I was able to connect with it via the terminal without much difficulty. I essentially followed Claude's instructions and it worked perfectly. Also asked it to explain some of the code to me and what it was doing. Nothing too complicated. 
- **Where you mount it matters a lot.** It worked great on the ceiling, it caught each time I "fell" when placed on the ceiling with a power brick, but not as good pointing down from about 2.1 m height at 45 degrees. It picked up me flopping onto the bed, but not falling onto the floor. It sensed my presence the entire time, but wasn't able to distinguish it with a fall. So it needs to be on the ceiling (which Seeed says it needs to be anyway). 
- **The sensor expects 2.4 m of height** - mine only go to 2.3 m so this is going to be tricky for smaller homes like mine. Interestingly, the average height of a ceiling in the UK is 2.4 m, though the standard is 2.3 m like mine. This might make tools like the MR60FDA2 less effective in many homes around the UK. 
- **It reports falls about 20 to 30 seconds late,** I think it's waiting to see any further movements. I need to look into this a bit further to establish why it does this. I think the idea is, it double-checks to see if someone is still there before sending an alert, so it's not as though someone just left the room.

!["45 degree, 2.1 m height"](assets/img/IMG_2830.jpg)
!["ceiling, 2.3 m height"](assets/img/IMG_2832.jpg)

**What I did today**
1. Connected the Seeed MR60FDA2 60 GHz radar kit to my Wi-Fi and had Claude write a Python logger that records what it sees (presence and falls) to a spreadsheet.
2. Added phone alerts through a Telegram bot. When a fall is reported, it waits 30 seconds and alerts me if someone is still there.
3. Fixed two early bugs: a false alarm at startup, and alerts blocked by a security-certificate error.
4. an tests in different spots:
- **Kitchen**, sensor at 75 cm facing sideways, normal activity: about 18 false alarms an hour.
- **Bedroom**, 2.1 m up and angled down: caught 4 of 7 falls onto the bed, but only 1 of 6 falls onto the floor.
- Checked the radar could see me lying on the floor. It could, so the problem was its fall detection, not its view.
- Found the radar's settings. Its lowest install height is 2.4 m, but my ceiling is only 2.3 m.
- Stuck it to the ceiling, pointing down: caught 4 of 4 floor falls, with no false alarms

**Next steps**
- I want to build the floor vibration now too. My thinking is, if there's a way for the system to establish there was definitely a fall through another sensor, then I think this will support accuracy. But I'll need to keep the MVP simple.
