# Sequence Count Vs Total

- **Topic URL:** https://labautomation.io/t/sequence-count-vs-total/1570
- **Topic ID:** 1570
- **Total Posts:** 2

---

## [Question #1] colin wehrhan (@cwehrhan)
*Posted: 2023-05-24T20:33:49.257Z*

Hi,

After a maddening dive into HSLExtenstions::Sequence library I came across the use of count vs max; where if they are concat’ing a sequence with used poistions they use the GetCount(); to set the end positions. However when they are concat’ing a full sequences together they use sequence.GetMax();

[![image](images/1570_001_65aae7c23b54685d591fefa4fe08979b8e5e8e6f_2_690x402.png)

image907×529 51 KB](images/1570_001_65aae7c23b54685d591fefa4fe08979b8e5e8e6f_2_690x402.png "image")

This indicates that count != max at times! Though I do not understand when that would be the case or what the difference is from the help  

[![image](images/1570_002_8c9c09ed0a021f1d322bb308d9bf1f094928b3f3.png)

image1363×939 30.3 KB](images/1570_002_8c9c09ed0a021f1d322bb308d9bf1f094928b3f3.png "image")

I have tried, incrementing and setting used positions but count does not change!  
![image](images/1570_003_6d6ca5964c589ab5900533ce59cacd9031624bac.png)

What is “count” vs max!

Thanks,  
cwehrhan

---

## [Reply #2] colin wehrhan (@cwehrhan)
*Posted: 2023-05-24T22:27:46.918Z*

I forgot that you have the option to set end position via the standard HSL sequence handling commands.  
![image](images/1570_001_17f85635ad7e85b64112d29eda8bce4d44176722.png)

You can set end positions this way, for example here set end positions to 300, this did not delete the unused positions in a sequence! This is where count != max. Tend to use the HSLSeq lib and just delete positions that are not in use, so forgot this functionality existed!  

[![image](images/1570_002_4e0b285c9017ff3ac013a42aee9c59d6a28886f9.png)

image744×214 6.73 KB](images/1570_002_4e0b285c9017ff3ac013a42aee9c59d6a28886f9.png "image")

---
