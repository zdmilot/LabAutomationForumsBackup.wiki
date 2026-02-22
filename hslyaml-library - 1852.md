# HSLYaml library?

- **Topic URL:** https://labautomation.io/t/hslyaml-library/1852
- **Topic ID:** 1852
- **Total Posts:** 8

---

## [Question #1] Gareth Price (@Gareth)
*Posted: 2023-07-17T08:43:04.372Z*

Hi  
Is there a HSLYaml library for Venus? Something like the HSLJson library but for YAML instead?

Thanks in advance.

---

## [Reply #2] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-07-17T14:49:18.216Z*

Hi Gareth,

To my knowledge, HSLJSON and HSLXML are the closest options. I am unaware of any implementations specific to YAML files. I will let you know if I hear otherwise.

-Nick

---

## [Reply #3] Gareth Price (@Gareth)
*Posted: 2023-07-17T16:05:11.807Z*

Thanks Nick. I wondered if that would be the case. Might look into making my own…

---

## [Reply #4] Me (@luisvillaautomata)
*Posted: 2023-07-17T16:28:28.073Z*

That would be awesome. Wish we could “crowdfund” these small endeavors.

---

## [Reply #5] Dominik Buchner (@dominik.b)
*Posted: 2023-07-18T19:21:27.804Z*

Instead of doing this the hard way in HSL why not write a short python script that converts the yaml to JSON and then push it into VENUS. Let me know if I should give you an example of how to solve this, I think this should be a straightforward 10-liner at max. Actually a perfect example where HSL would be total overkill.

---

## [Reply #6] Gareth Price (@Gareth)
*Posted: 2023-07-18T19:46:53.562Z*

Thanks for your advice, but I disagree, installing python (especially as we would be installing this on regulated machines too) for this would be overkill. Yeah, the python script would be simple, but then I don’t think HSL would be too bad either, considering it could probably be a wrapper around a .dll like HSLJson is. There’s lots of ways the same goal came be achieved, but having a first party library would be preferable (again, especially in GxP world).

---

## [Reply #7] Will Turman (@WillTurman)
*Posted: 2024-03-18T20:23:31.956Z*

Hey Gareth, and anyone else interested, [@smohler](/u/smohler) perhaps?

![](images/1852_001_1250_2.png)[Venus feature requests](https://labautomation.io/t/venus-feature-requests/248/7)

> 4. YAML Library

How would you envision using Yaml in the context of Venus?

I’m definitely coming into this late ![:sloth:](https://labautomation.io/images/emoji/twitter/sloth.png?v=12 ":sloth:") but I took a crack at bringing YAML into Venus with with functions for Loading, Saving, and serializing/deserializing YAML + JSON with [YamlDotNet](https://github.com/aaubry/YamlDotNet).

![HSLYaml Venus Library Functions](images/1852_002_1e79d390d82ec2507ab39e500b8b7fc6ef4d4a23.png)

YAML Input:

```
---
title: "test yaml document property"
volume: "1000"
wtf: "123333"
baseball players:
  - "Willie Mays"
  - "Jackie Robinson"
  - "Ty Cobb"
basketball players:
  - "Larry Bird"
  - "Michael Jordan"
  - "Jesus Shuttlesworth"
plates:
  - barcode: 12345
    wells:
      - A1
      - A2
      - A3
      - A4
    volume: 10.01
  - barcode: 23456
    wells:
      - A1
      - A2
      - A3
      - A4
    volume:  10.01
```

JSON output:

```
{
  "title": "test yaml document property",
  "volume": 1000,
  "wtf": 123333,
  "baseball players": [
    "Willie Mays",
    "Jackie Robinson",
    "Ty Cobb"
  ],
  "basketball players": [
    "Larry Bird",
    "Michael Jordan",
    "Jesus Shuttlesworth"
  ],
  "plates": [
    {
      "barcode": 12345,
      "wells": [
        "A1",
        "A2",
        "A3",
        "A4"
      ],
      "volume": 10.01
    },
    {
      "barcode": 23456,
      "wells": [
        "A1",
        "A2",
        "A3",
        "A4"
      ],
      "volume": 10.01
    }
  ]
}
```

---

## [Reply #8] Gareth Price (@Gareth)
*Posted: 2024-03-20T18:18:38.474Z*

That’s awesome. I tried doing the same - would you be able to share the library? I’d love to see what we did differently as mine never worked, although I think it was a problem of compiling to a .NET framework version compatible with Venus…

I’m thinking of it as potentially useful for configuration, especially by those who we trust enough to edit yaml files but not HSL files ![:wink:](https://labautomation.io/images/emoji/twitter/wink.png?v=12 ":wink:")

---
