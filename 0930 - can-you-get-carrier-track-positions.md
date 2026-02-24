# Can you get carrier track positions?

- **Topic URL:** https://labautomation.io/t/can-you-get-carrier-track-positions/930
- **Topic ID:** 930
- **Total Posts:** 4

---

## [Question #1] Kaitlyn (@ScottK)
*Posted: 2023-01-10T23:37:50.848Z*

Is there a library that can grab the track positions of a certain carrier or labware ID on deck? I want to save these as a variable to display to the user. The same carrier may be in a different location on another Hamilton, so the track positions could change.

---

## [Reply #2] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-01-11T15:44:19.381Z*

[@ScottK](/u/scottk) - Yes, you absolutely can. I will wrap a library function for convenience and follow up with a link later today.

-Nick

---

## [Reply #3] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-01-11T18:01:57.429Z*

[@ScottK](/u/scottk) - Here is a download link for a pkg of a [SMT Library](https://download.hamiltonsupport.com/wl/?id=y8ym1CAjt7YnPmYIfwoXwDjo3MC3jibd) that accomplishes this.

This is configured to work with both plate (.rck) and carrier (.tml) labware defintions, the function will determine based off of the provided labware ID parameter and parse accordingly. I confirmed this works for both STAR and VANTAGE.

[![image](images/930_001_2e8f44ef7b6ba527bade79c0b51e27aa18c4fa79_2_690x297.png)

image934×403 61.5 KB](images/930_001_2e8f44ef7b6ba527bade79c0b51e27aa18c4fa79_2_690x297.png "image")

The function will retrieve both left and right track of a requested carrier, or the parent carrier of a plate, so long as the carrier is snapped to the deck.

-Nick

---

## [Reply #4] Kaitlyn (@ScottK)
*Posted: 2023-01-11T21:26:49.590Z*

This looks perfect! ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=12 ":slight_smile:") Can’t wait to start using it. Thank you!

---
