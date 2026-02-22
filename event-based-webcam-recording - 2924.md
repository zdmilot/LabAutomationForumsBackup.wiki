# Event based webcam recording

- **Topic URL:** https://labautomation.io/t/event-based-webcam-recording/2924
- **Topic ID:** 2924
- **Total Posts:** 13

---

## [Question #1] Gareth Price (@Gareth)
*Posted: 2024-02-08T09:42:09.539Z*

Hi,  
Does anyone use a webcam to continuously record the deck, and when an error occurs, it saves the last X minutes? Like a car dash cam.  
Is there a Hamilton library for this?  
Thanks

---

## [Reply #2] Stefan Golas (@Stefan)
*Posted: 2024-02-08T20:15:37.305Z*

[@rickwierenga](/u/rickwierenga) made a library for this called pynopticon

---

## [Reply #3] Rick Wierenga (@rickwierenga)
*Posted: 2024-02-08T20:34:53.504Z*

[github.com](https://github.com/rickwierenga/pynopticon)

![](images/2924_001_4d706ec3080f947b8c3c2840fb547a0ed396d3ba_2_690x344.png)

### [GitHub - rickwierenga/pynopticon: Pynopticon is a video recording utility that saves...](https://github.com/rickwierenga/pynopticon)

Pynopticon is a video recording utility that saves the last n frames before an interesting event to disk

---

## [Reply #4] Gareth Price (@Gareth)
*Posted: 2024-02-08T23:12:03.364Z*

Thanks, this is interesting. Just a shame it needs python - have you tried compiling this to a exe?

---

## [Reply #5] Rick Wierenga (@rickwierenga)
*Posted: 2024-02-08T23:27:44.695Z*

easy to convert: [How can I make a Python script standalone executable to run without any dependency? - Stack Overflow](https://stackoverflow.com/questions/5458048/how-can-i-make-a-python-script-standalone-executable-to-run-without-any-dependen)

If you need to interface with this using external software, perhaps the included http api is useful to you.

---

## [Reply #6] Kalpesh Gupta (@Kalpesh)
*Posted: 2024-02-09T02:07:24.912Z*

At SLAS, Hamilton introduce there own built hardware and software for this particualr feature. My suggestion is to talk to Sales Rep

---

## [Reply #7] Dominik Buchner (@dominik.b)
*Posted: 2024-02-09T05:07:28.855Z*

Are you still maintaining this? I get a lot of module not found errors when I just pip install ![:confused:](https://labautomation.io/images/emoji/twitter/confused.png?v=12 ":confused:")

---

## [Reply #8] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-02-09T16:26:17.835Z*

Yes, we showcased the new Deck Watch tool at the Hamilton booth at SLAS this year. As soon as I have more information about its product launch and features, I will be sure to post about it on the forum. I am very excited that soon we will offer such a solution on our platforms!

We do have a custom library I mentioned in a previous thread that might be of use in the interim.

<https://forums.pylabrobot.org/t/on-deck-camera/297/6>

---

## [Reply #9] Rick Wierenga (@rickwierenga)
*Posted: 2024-02-09T16:27:25.975Z*

This was just an internal project for our lab and I’m not sure anyone outside of it is using it, but of course it should be maintained.

I just updated the PyPI version:

```
pip install pynopticon==0.0.8
```

I also made some dependencies optional depending on what you wanna use. Per the updated README:

```
pip install pynopticon            # basic
pip install 'pynopticon[all]'     # all
pip install 'pynopticon[mail]'    # mail
pip install 'pynopticon[yt]'      # yt
pip install 'pynopticon[server]'  # server
```

Thank you for reporting this and please let me know if you have any other issues!

---

## [Reply #10] LordNorm (@LordNorm)
*Posted: 2024-02-09T19:00:06.577Z*

There’s also [Labeye](https://www.robiotec.com/labeye) from Robiotec. Works with basically any USB webcam. You can have a shell command call within your method to start recording at a critical step, or what I liked to do was have it check the deck against a reference image of what it “should” look like after critical move steps or after an operator needs to load something and flag/pause the method if it didn’t match.

---

## [Reply #11] Kalpesh Gupta (@Kalpesh)
*Posted: 2024-02-12T00:40:46.485Z*

we are demoing it right now. happy to share experience

---

## [Reply #12] Gareth Price (@Gareth)
*Posted: 2024-02-12T09:42:31.910Z*

Thanks! I’ve seen this, I like the deck recognition feature! The thing is you only know when to start recording once an error has occurred, and at that point you should have already been recording for a few minutes! Deck watch looks really cool from Hamilton, we are talking to our local reps about this now.

---

## [Reply #13] Gareth Price (@Gareth)
*Posted: 2024-02-12T09:42:40.163Z*

Yes please ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=12 ":slight_smile:")

---
