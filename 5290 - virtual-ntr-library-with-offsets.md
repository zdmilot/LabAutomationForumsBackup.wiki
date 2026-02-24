# Virtual NTR Library with Offsets

- **Topic URL:** https://labautomation.io/t/virtual-ntr-library-with-offsets/5290
- **Topic ID:** 5290
- **Total Posts:** 3

---

## [Question #1] Nat (@Nat)
*Posted: 2024-12-19T19:05:08.222Z*

Hello everyone,

Is there a way to use offsets in the Virtual NTR Library? I am processing a lot of plates with the MPH96 that needs a lot of tips on deck (NTR). However, some plates may be partially processed (i.e. half plates) compared to others (full plates).

I got the library to work if I am only processing full plates but I am struggling when trying to implement offsets. My initial thought was to combine with the STAR MPH96 Tools but it seems incompatible?

Below is the screenshot of my protocol using both libraries. In the first loop, it transfers the NTR to the tip support, offsets, and then performs the aspiration and dispensation steps just fine.

[![Screenshot 2024-12-19 at 1.52.33 PM](images/5290_001_1c7a2913593e4f27237e13ab74db5855a8f5a530.jpeg)

Screenshot 2024-12-19 at 1.52.33 PM726×638 78.1 KB](images/5290_001_1c7a2913593e4f27237e13ab74db5855a8f5a530.jpeg "Screenshot 2024-12-19 at 1.52.33 PM")

However, when it loops back for the second time, this error appears, presumably from the MPH\_TipCounter\_Write step? Not sure if there is a way around this or an alternative approach.

![Screenshot 2024-12-19 at 1.17.19 PM](images/5290_002_9b13ad0d3f6e1b947d42283932efcda541f58634.png)

Any advices, suggestions or feedbacks are always welcomed!

-Nat

---

## [Reply #2] Pascal Houtzager (@Pascal)
*Posted: 2024-12-23T14:56:22.966Z*

Can you check if you increment the sequence? If LabwareID is not available it’s either because the sequence is used or non-existent

---

## [Reply #3] Nat (@Nat)
*Posted: 2025-02-05T17:53:42.421Z*

Hi everyone,

I wanted to provide an update to this forum in case anyone runs into this problem. Without diving into too much detail, from what I gathered, the tip counters in the **Visual\_NTR\_library** and **STAR MPH96 Tools** are sorted and counted differently from each other. There are other issues with the compatibility but that’s just one of them. Instead, I created my own library to serve my purpose.

I called it the **NTR\_Offset\_library** that needs to be used with the **Visual\_NTR\_library**. The library is *definitely* not as fancy as the **STAR MPH96 Tools** library with the limitation of only offsetting by rows (as I don’t have the need to do column offsets yet). How the library works is that it utilizes three sequences: the NTR stacks, tip support, and an empty blister rack.

The NTR stack is where the MPH will pick up fresh tips to reload for tip offsets, if needed. Basically, it will transfer tips from the stack to the tip support for offset. If no tips need to be offset (aka full plate), then it will skip this step.

Tip support is where offset happens, though you could also replace it with an empty fixed NTR depending on your deck layout.

An empty blister rack is where extra tips are condensed and held as backup. You only need one as it will use every backup tips when needed. Likewise, you can also use an empty, fixed NTR instead depending on your deck layout.

I’m surprised there isn’t an official library for this, but I made it possible for my case. Happy library building everyone! ![:blush:](https://labautomation.io/images/emoji/twitter/blush.png?v=12 ":blush:")

![Screenshot 2025-02-04 at 4.43.34 PM](images/5290_001_ffa15a4e6916d248d8b0f524a86843e3c2c6d5fa.png)

[![Screenshot 2025-02-05 at 12.50.39 PM](images/5290_002_054b424ffd5f782e57a2a174b3186a4958dd5916_2_345x228.jpeg)

Screenshot 2025-02-05 at 12.50.39 PM1184×784 128 KB](images/5290_002_054b424ffd5f782e57a2a174b3186a4958dd5916_2_345x228.jpeg "Screenshot 2025-02-05 at 12.50.39 PM")

[![Screenshot 2025-02-05 at 12.49.52 PM](images/5290_003_ff8e3ba17821bbc14862438a7cc02d2d42299ac4_2_292x250.jpeg)

Screenshot 2025-02-05 at 12.49.52 PM1080×922 141 KB](images/5290_003_ff8e3ba17821bbc14862438a7cc02d2d42299ac4_2_292x250.jpeg "Screenshot 2025-02-05 at 12.49.52 PM")

[![Screenshot 2025-02-05 at 12.50.08 PM](images/5290_004_ccf684059fb69bf7869bef1564a8d434af2c846f_2_292x250.jpeg)

Screenshot 2025-02-05 at 12.50.08 PM1080×922 95.1 KB](images/5290_004_ccf684059fb69bf7869bef1564a8d434af2c846f_2_292x250.jpeg "Screenshot 2025-02-05 at 12.50.08 PM")

[![Screenshot 2025-02-05 at 12.50.21 PM](images/5290_005_9b6c220e1d635cab9600d7fd620a8a8116e356f4_2_292x250.jpeg)

Screenshot 2025-02-05 at 12.50.21 PM1080×922 152 KB](images/5290_005_9b6c220e1d635cab9600d7fd620a8a8116e356f4_2_292x250.jpeg "Screenshot 2025-02-05 at 12.50.21 PM")

---
