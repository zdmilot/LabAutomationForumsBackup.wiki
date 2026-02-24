# Struct objects

- **Topic URL:** https://labautomation.io/t/struct-objects/1919
- **Topic ID:** 1919
- **Total Posts:** 13

---

## [Question #1] Gareth Price (@Gareth)
*Posted: 2023-07-31T16:30:27.737Z*

Hi,

Maybe a bit of a strange query, but has anyone used `struct`s in HSL?

[![image](images/1919_001_ab13976b35bf820f388124efe942a1f0a00e9720.png)

image1274×422 7.2 KB](images/1919_001_ab13976b35bf820f388124efe942a1f0a00e9720.png "image")

I’ve tried stuff like the below, but can’t get it to work…

```
struct Person {
  char name;
} testPerson;

testPerson.name = "Gareth";
Trace(testPerson.name);
```

Thanks.

---

## [Reply #2] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2023-07-31T17:33:00.117Z*

Hi [@Gareth](/u/gareth),

See below for the three options for declaring your example structure. The Help file image you posted is a bit confusing, but what it is trying to get across is that the structure id can be either leading, trailing, or both. In the case of both, the ids need to match.

![image](images/1919_001_7e729e8ae2c334152150c806fb5c48a4c4ad097f.png)

![image](images/1919_002_7c77f54e462965168950b9d11b01829876fc74ac.png)

![image](images/1919_003_6d630011e5b634b5c617f51ddba3728b47a6880d.png)

Thank you,  
Dan

---

## [Reply #3] Gareth Price (@Gareth)
*Posted: 2023-07-31T18:10:09.446Z*

Thanks Dan, I’ll give that a go.  
Why does it need the first curly bracket?  
And does the struct work like the rest of the code I showed?  
I was surprised that none of the library files I had used a struct at all, is it not recommended?

---

## [Reply #4] Gareth Price (@Gareth)
*Posted: 2023-07-31T18:10:59.108Z*

How do you assign it to a variable?

---

## [Reply #5] Bradley Bare (@BirdBare)
*Posted: 2023-07-31T18:29:06.872Z*

I’m going to be that guy to provide fair warning.

I have tried and tried to understand and use Hamilton Sign Language (HSL) (Joke) in the past with much frustration. I would advise against it at all costs. If Hamilton provided more support in this area then I feel I would have been successful. You can check the programming manual for hints to write HSL but as far as I know that is the only help you will find.

Bradley

---

## [Reply #6] Gareth Price (@Gareth)
*Posted: 2023-07-31T19:01:36.439Z*

Hey Bradley, thank you for the warning. I agree, I wish the documentation was better around it, but I actually quite enjoy writing HSL from time to time. I’m hoping that we can add to the wiki using all the really useful help Dan, Nick etc have responded with like above to increase the documentation ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=12 ":slight_smile:")

HSL is not dissimilar to C, so I feel somewhat comfortable in it (although its been a while programming in C…). Not sure of your programming background but if you’re not used to those lower level languages I can understand it being frustrating.

I’d like to start using `struct`s, and if HSL had `enum`s that would also help (although of course there are alternatives to `enum`s)

---

## [Reply #7] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2023-07-31T19:04:01.389Z*

Hi [@Gareth](/u/gareth),

I’ve not seen the structure object used in any of the HSL files I’ve dug through in the past. This is likely due to limited use cases stemming from limited functionality offered by the structure object itself.

The first curly bracket in my image is there because I tested the code as in-line HSL in VENUS Method Editor, which requires open/close brackets when declaring objects, as those objects are made local to that in-line code block.

As for the remainder of your code, see below for the required modifications:  
![image](images/1919_001_425d4ea76b2ac8cc2fb9d028f923c780cff9fa4a.png)

This code traces the integer 71 (decimal ASCII for uppercase G). Note the single quotes around ‘Gareth’ as char is not a string, but is able to store the first character as an integer value. The default library, HSLStrLib, has a command for converting ASCII decimal to string values.

The code here allows assignment of the ‘name’ tag declaration to variable ‘testPerson’:  
![image](images/1919_002_47a811ba8e7be36723d68a1ab2801a8c23d0e540.png)

Both traces yield 71 in this case, too.

Thank you,  
Dan

---

## [Reply #8] Gareth Price (@Gareth)
*Posted: 2023-07-31T19:18:53.937Z*

Thanks [@DanHartman\_Hamilton](/u/danhartman_hamilton), that’s really helpful! Time to play around with it ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=12 ":slight_smile:")

P.s. I didn’t know about the open/close brackets rule when declaring objects in-line, that’s good to know!

Gareth

---

## [Reply #9] Bradley Bare (@BirdBare)
*Posted: 2023-07-31T19:24:57.905Z*

Hi Gareth.

It is a good point about taking the information and creating a wiki. I’ve worked in C and C++ in my past for microcontroller programming so not too bad. I just feel that working with a language without proper documentation can sometimes feel like a fools errand. Maybe if this forum generates interest in HSL then Hamilton will share more thorough documentation!

Best of luck to you!

---

## [Reply #10] Gareth Price (@Gareth)
*Posted: 2023-07-31T21:02:24.016Z*

You’re absolutely right, you know, and I didn’t properly consider that earlier. It is **not** like C in that C has so much documentation you could drown in it whereas the HSL docs are surprisingly thin and rely on external experience! It’s surprising given that Hamilton seem to have extensive documentation about pretty much everything, except for HSL it seems like…

---

## [Reply #11] Stefan Golas (@Stefan)
*Posted: 2023-08-01T00:57:06.610Z*

[@BirdBare](/u/birdbare) [@Gareth](/u/gareth)

Here is a post about a way to get documentation for some HSL functions

<https://forums.pylabrobot.org/t/ways-to-learn-hamilton-hsl-code/1156/2?u=stefan>

---

## [Reply #12] Bradley Bare (@BirdBare)
*Posted: 2023-08-01T03:42:10.400Z*

Very useful! I’ll check it out. Thank you!

---

## [Reply #13] Gareth Price (@Gareth)
*Posted: 2023-08-01T11:25:55.272Z*

Thanks Stefan. The screenshot I posted was from there, some of the documentation in there is a bit sparse however.

---
