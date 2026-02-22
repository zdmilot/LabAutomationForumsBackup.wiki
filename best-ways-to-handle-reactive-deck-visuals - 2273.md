# Best Ways to Handle Reactive Deck Visuals?

- **Topic URL:** https://labautomation.io/t/best-ways-to-handle-reactive-deck-visuals/2273
- **Topic ID:** 2273
- **Total Posts:** 21

---

## [Question #1] Devin (@djunk)
*Posted: 2023-10-06T19:46:31.948Z*

Nearly every Venus method I make takes user parameters that influence how the user needs to load the deck. For example, maybe the users is specifying they are loading two plates for a bead cleanup, this means my method will expect two tip racks.  
Right now, I communicate these variable deck layout configurations with sometimes dozens of flags that control whether certain visual elements show up within dialog boxes (“visible” property taking “in” my “flag\_Show2TipBoxes”). These dialog boxes contain the visuals users will rely on to load the deck correctly.

Does anyone handle/create reactive reactive deck layout graphics in other ways? Are there libraries to help with this? Are there known tricks to make this work less tedious/error prone?

I do not exactly know what a solution would look like, I am just interested in hearing how people handle this step of the development process.

---

## [Reply #2] bowlineknot (@bowlineknot)
*Posted: 2023-10-06T20:33:58.727Z*

Huh, I’m not sure I’ve done dozens of flags for deck setup. Usually I have two flags, the text of what’s supposed to be loaded and the string of the deck loading image.

What I usually do is have an array of deck loading text that is passed to a temp var into the dialog, and another array of deck image string that is passed to a temp var into the dialog. Which index of the array that is selected is determined by the operator when they set up their run. For the image in dialog prompts you can load several images and the temp var can decide what image to display. This has worked well for me and has simplified the programming spaghetti.

EDIT: To add, I’ve also broken up the deck loading by carrier, tip carriers and then each plate carrier one at a time. That way the operator isn’t too confused with all the deck loading that’s happening at once.

---

## [Reply #3] Bradley Bare (@BirdBare)
*Posted: 2023-10-07T14:57:00.182Z*

I’ll save you some heartache. Use python to create a reactive deck loading dialog. Venus dialogs are just not advanced enough. You’ll be much happier ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=12 ":slight_smile:")

---

## [Reply #4] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-10-09T12:59:19.785Z*

You may want to check out the [Deck Loading Instructions smt library](https://download.hamiltonsupport.com/wl/?id=OWJZLEAs9qBgbXDk2jbixZ1UOW0ohIsd) that [@BrandonBare\_Hamilton](/u/brandonbare_hamilton) authored which can dynamically create custom dialogs in VENUS. The function reads through the deck layout and parses out all the carriers and labware that are on the carriers. The functions will display the carriers on the deck and labware that is loaded on them via custom dialogs.  

[![image](images/2273_001_904942c1a37e03f7ff192c4be4573ab467ae1e56_2_561x500.png)

image1029×916 146 KB](images/2273_001_904942c1a37e03f7ff192c4be4573ab467ae1e56_2_561x500.png "image")

Generally speaking though, I highly recommend reviewing input and output dialogs with the users who will have to interface with them every day. One can spend a lot of effort making great-looking and functional dialogs only to have them not meet their needs. Sometimes a balance must be found between too many or too few dialogs, too much or too little information, supportability, etc. It can vary quite a lot, but fortunately, the custom dialog editor in VENUS provides a lot of options.

One approach that I often implement that is easy to make and modify later is to have a picture of the system deck and numbers as images (rather than embed graphics with the system deck image). Then a simple text field is added to provide more detail. Using numbers as images and the text box makes modification simple and more supportable - especially if you are still in development mode and changes are likely to occur.

[![image](images/2273_002_c1985bd54125573312a31a5d6a8a697c308b5e49_2_690x480.jpeg)

image1171×815 178 KB](images/2273_002_c1985bd54125573312a31a5d6a8a697c308b5e49_2_690x480.jpeg "image")

I’ve uploaded a [zip file containing a bunch of numbers](https://download.hamiltonsupport.com/wl/?id=yVxJU7rNUISGdickLtypwDrcFqYYr1dW) with different colors and drop downs in case others might find it useful.

![image](images/2273_003_4bb01477658ca5ff117b23d5d335fddc53a8813c.png)![image](images/2273_004_c146da9aef025e3100ab49118b7469e884e477f4.png)![image](images/2273_005_b0e1ebd3d3a327c8b754d70a6b574e65a4acaaf5.png)![image](images/2273_006_1162375587589650574cb91f2a91c6f8296e1df3.png)

Interested to hear about other solutions people have worked on!

---

## [Reply #5] Devin (@djunk)
*Posted: 2023-10-09T17:23:27.332Z*

![](images/2273_001_48.png) bowlineknot:

> For the image in dialog prompts you can load several images and the temp var can decide what image to display. This has worked well for me and has simplified the programming spaghetti.

Using arrays is an interesting approach that would work nicely with some of my methods. If I am understanding correctly, you would have a pregenerated image of all your deck confirmations in this implementation. I have some methods that have > 2^7 possible combinations of deck layouts so using pregenerated images is not feasible. However, I currently show the entire deck in one graphic for the user. Breaking up the loading by carrier would drastically reduce the possible combinations.

---

## [Reply #6] Devin (@djunk)
*Posted: 2023-10-09T17:24:54.787Z*

Do have any resources or tips on what this implementation would look like? Any helpful libraries? I am very interested in a solution like this but would not know exactly where to begin. Have you built this tool in the past?

---

## [Reply #7] Devin (@djunk)
*Posted: 2023-10-09T17:26:40.582Z*

Thank you! Looking at the library now.

[@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) do you happen to have an example method that utilizes this library you are able to share? No worries if not.

---

## [Reply #8] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-10-09T18:42:52.118Z*

See [this link](https://download.hamiltonsupport.com/wl/?id=NwSs6Ietiudf1IHyeyMhHISAp1Lhfrrb) for a Deck Loading instructions demo method.

---

## [Reply #9] Devin (@djunk)
*Posted: 2023-10-09T19:26:03.223Z*

This .pkg only seems to import a .lay file (‘Deck Loading Instructions Example.lay’) and **no** method. I do get a warning that the package might not run on my version of Venus, maybe related? My colleague confirmed that she also only gets the .lay (she is on the same version of Venus as me).

Sorry for taking more of your time.

---

## [Reply #10] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2023-10-09T19:38:22.189Z*

Hi [@djunk](/u/djunk) ,

When you import the pkg and receive that warning, do you tell it to continue or to abort?

As long as you import using recovery mode and specify no to all for overwrite, the Method and Layout as well as libraries used will import just fine despite being exported from a newer version as long as you continue. The method will import to the same directory as the library.

![image](images/2273_001_3804142caf7a1508ae89053aed7d91852a91f192.png)

Please direct message me if you continue to be missing the method files.

---

## [Reply #11] Devin (@djunk)
*Posted: 2023-10-09T20:39:46.385Z*

This worked. Thank you [@BrandonBare\_Hamilton](/u/brandonbare_hamilton) . I was not importing in recovery mode but doing that seemed to be the fix. ![:+1:](https://labautomation.io/images/emoji/twitter/+1.png?v=12 ":+1:")

---

## [Reply #12] bowlineknot (@bowlineknot)
*Posted: 2023-10-09T21:57:17.208Z*

Yeah! You got the idea! Breaking up the loading by carrier would help eliminate the error where the operator that forgets to load that labware in the far off corner. It can also help with supporting the method, say you need to update the deck loading image or instructions, and since you broke up the loading, you just change the one prompt/image that’s affected, and you can leave the rest the same. However when you’re making a lot of changes it can get hard to keep track.

Either way you choose there’s an upfront amount of work you need to sink in,: taking images, editing images, and prompts. All approaches require work to get started. Try some and see what you and your operators like before choosing one approach and sticking with it.

---

## [Reply #13] Bradley Bare (@BirdBare)
*Posted: 2023-10-10T21:38:00.933Z*

I used python dash (This is the easy part…) to create a reactive webpage to simplify loading. I have the Vantage autoload remove a carrier then the loading dialog will show. Each position on the carrier has additional information as needed. Once the user accepts the loading I use a height test to ensure the correct labware was loaded (Our lab does not use barcoding effectively yet…) and use pressure LLD to confirm the volume is as expected.

---

## [Reply #14] Gareth Price (@Gareth)
*Posted: 2023-10-11T08:17:58.048Z*

For those resorting to python etc,would it be possible for you to show the loading prompts youre making? I genuinely haven’t found a need to go outside of the Venus dialog maker. Although it would be nice to be able to trigger flashing of different labware when events such as buttons are pressed…

---

## [Reply #15] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-10-11T12:11:56.053Z*

Just to keep topics organized on the forum, could the python approach be posted in its respective subcategory? The link to the thread can be posted here for context.

---

## [Reply #16] Stefan Golas (@Stefan)
*Posted: 2023-10-11T14:46:01.004Z*

Sure, let’s keep the discussion to Venus on this thread.

[@BirdBare](/u/birdbare) if you want you could make a new thread for your interface

---

## [Reply #17] Bradley Bare (@BirdBare)
*Posted: 2023-10-11T22:34:34.927Z*

I’ll see if I can cannibalize the dialogs for sharing. This is a proprietary dialog design within our company so sharing would be strictly prohibited. Once I know what I can share I will create the associated thread, unless of course someone else makes it first.

---

## [Reply #18] Yolan Weiler (@weiyolan)
*Posted: 2024-06-21T07:54:16.790Z*

Hi all. I like the idea of passing in an array to the custom dialog. Will try this approach and let you know if it turns out great. Does anyone have an update or other idea meanwhile? Thanks!

---

## [Reply #19] Yolan Weiler (@weiyolan)
*Posted: 2024-06-29T17:58:22.893Z*

Hey bowline knot, it seems I cannot figure out how to pass an array to a dialogue through a temp variable. It would be wonderful if you could elaborate on how you achieve it exactly. I’m trying it using the standard Custom Dialog gui from Hamilton. Thanks a lot in advance!

---

## [Reply #20] bowlineknot (@bowlineknot)
*Posted: 2024-06-30T18:05:43.766Z*

Hi weiyolan,

Here’s the basic outline:  

[![image](images/2273_001_9f58b64f4c3b99fed50b1e67b364acc59d367bda_2_690x412.png)

image2560×1530 204 KB](images/2273_001_9f58b64f4c3b99fed50b1e67b364acc59d367bda_2_690x412.png "image")

This is what the first dialog looks like (run config/selection)  

[![image](images/2273_002_665115f61fc057f12732552e66731fd035b090b1_2_690x422.png)

image1336×819 109 KB](images/2273_002_665115f61fc057f12732552e66731fd035b090b1_2_690x422.png "image")

  
Drop down menu with options, and the selected option is outputted as a variable/index and is used in the following assignment command for the string temp value.  

[![image](images/2273_003_0776226fa00b0bc7c37ddf34b5284196f4fb3df1.png)

image804×118 8.21 KB](images/2273_003_0776226fa00b0bc7c37ddf34b5284196f4fb3df1.png "image")

Deck loading dialog:  

[![image](images/2273_004_9a84476e0a256ed08303790c1f57c6d84f999e7c_2_690x401.png)

image1734×1009 188 KB](images/2273_004_9a84476e0a256ed08303790c1f57c6d84f999e7c_2_690x401.png "image")

string temp value is inputted into the image name. Must have images loaded/added to the image selection. Note that large image files can crash the Hamilton method editor.  

[![image](images/2273_005_c2c525460a30ae87e9250dde8f218e552da9d746.png)

image595×502 34.9 KB](images/2273_005_c2c525460a30ae87e9250dde8f218e552da9d746.png "image")

  
![image](images/2273_006_5dae553a758bd82842771bcf543d5e5920ce90b6.png)

Hope this helps.

---

## [Reply #21] Yolan Weiler (@weiyolan)
*Posted: 2024-07-01T09:47:29.330Z*

Hi Bowlineknot, that’s an amazing step by step tutorial. Clearer than water ! Thanks a lot

---
