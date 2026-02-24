# Venus 4.5/Star: Spread Out Channel

- **Topic URL:** https://labautomation.io/t/venus-4-5-star-spread-out-channel/5556
- **Topic ID:** 5556
- **Total Posts:** 5

---

## [Question #1] bryank (@bryank)
*Posted: 2025-02-13T19:35:46.274Z*

Hi is there a command to spread out the channel as a manual step, similar to what happens during the instrument cleanup process? I checked the Single Step command ‘1000ul Channel Move to Position’ but that doesn’t seem to have the option. I have all the ML\_STAR steps visible. Thanks

---

## [Reply #2] Ben (@bp11)
*Posted: 2025-02-15T01:45:13.808Z*

Hi Bryan,

My lab requested this as well for weekly maintenance to more easily wipe the channels down. One solution is to add virtual labware(s) to the deck, create a sequence with the number of positions of your channel and use ‘1000 uL Channel Move to Position’ to move to that sequence. I would suggest using some of the SMP\_CAR that come standard with any Venus install, such as the SMP\_CAR\_24 and only add every 3rd position to your new sequence (assuming you have 8 channels).

I am not sure of your application, but be aware that when the method has ended or is aborted, the channels will go back to their standard position (which is not spread out as you desire). The fix for our lab was to prompt the user to power off the instrument after the channels moved to their spread sequence.

---

## [Reply #3] bryank (@bryank)
*Posted: 2025-02-15T08:55:54.776Z*

Hi bp11 thanks for the great suggestion, I think that should work for what we’re doing. Also found some interesting possibilities in STAR Channel Tools lib

---

## [Reply #4] Jason DesRosiers (@JDesRo)
*Posted: 2025-02-15T15:57:46.863Z*

Sending the firmware command “C0JE” (Zero not an O) will spread the pipetting channels as you are describing. You should be able to do this with the “Send Firmware Command” step in Venus.

---

## [Reply #5] bryank (@bryank)
*Posted: 2025-02-15T17:27:33.743Z*

JDesRo perfect thanks!

---
