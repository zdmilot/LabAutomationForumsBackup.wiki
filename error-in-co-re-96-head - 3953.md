# Error in CO-RE 96 Head

- **Topic URL:** https://labautomation.io/t/error-in-co-re-96-head/3953
- **Topic ID:** 3953
- **Total Posts:** 7

---

## [Question #1] automation_viome (@automation_viome)
*Posted: 2024-07-05T15:43:14.603Z*

Hi everyone, I am trying to start daily maintenance  
and the program will not start. Instead, this error is popping up. Anyone know what this means?

[![Screenshot 2024-07-05 084025](images/3953_001_6043f39b158dcc4e8f05d148b26b8672130e55df.png)

Screenshot 2024-07-05 084025841×361 25.3 KB](images/3953_001_6043f39b158dcc4e8f05d148b26b8672130e55df.png "Screenshot 2024-07-05 084025")

---

## [Reply #2] Gareth Price (@Gareth)
*Posted: 2024-07-05T15:59:15.211Z*

We had an EEPROM error recently and we needed a Hamilton engineer to reset it for us. He used the STARService program, if you have that…

---

## [Reply #3] automation_viome (@automation_viome)
*Posted: 2024-07-05T16:37:58.652Z*

Thank you!

---

## [Reply #4] Brad  M. (@Brad)
*Posted: 2024-07-05T17:32:20.405Z*

We had this in the past. When we had the Field Service Engineer come out all he had to do was simply open STARService and connect to the machine to clear the error so I’d try that first before you call and have to wait for an engineer.

After looking at a lot of COMtrace logs and run logs I suspect that the instrument had yet to finish its cleanup when it was powered off. Just my suspicion as to what caused our H0 error, may or may not actually be the case ¯\_(ツ)\_/¯

---

## [Reply #5] Pascal Houtzager (@Pascal)
*Posted: 2024-07-08T09:21:41.970Z*

Contact your local support to help you with this. Just for interest I tell you how it works. But you should contact your local support anyway.

Basically there is an error state on your MPH. It’s easy to reset via the service software, but it means something triggered this error. Clearing the error is indeed 5 second work and did that quite some times. But I would always contact support to understand what caused your error in the first place? Did you have maintenance? Did you update firmware? Has the head been calibrated recently? Crashes?

If you need to remove the error, hamilton can do that easy by phone. But in the service software you can find that with a connected system via below image.

[![image](images/3953_001_df66275fea3a9db11c559b7a7691cb288fea2a25_2_690x353.jpeg)

image1315×674 96.3 KB](images/3953_001_df66275fea3a9db11c559b7a7691cb288fea2a25_2_690x353.jpeg "image")

---

## [Reply #6] automation_viome (@automation_viome)
*Posted: 2024-07-08T21:12:56.205Z*

Thank you so much!!

---

## [Reply #7] automation_viome (@automation_viome)
*Posted: 2024-07-08T21:13:02.379Z*

Thank you!!

---
