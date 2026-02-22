# HSL functions with arbitrary number of parameters

- **Topic URL:** https://labautomation.io/t/hsl-functions-with-arbitrary-number-of-parameters/1050
- **Topic ID:** 1050
- **Total Posts:** 9

---

## [Question #1] Gareth Price (@Gareth)
*Posted: 2023-02-10T11:48:00.252Z*

Hi

There are some examples of functions in HSL that can take any number of arguments. For example, `Trace()` can accept as many arguments as required.

When creating an HSL function, how can we designate that we would like similar behaviour? Pre-defining X number of arguments and then requiring the user to put “” for arguments they don’t need is a bit cumbersome…

Thanks.

---

## [Reply #2] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-02-10T14:00:03.409Z*

[@Gareth](/u/gareth) - I don’t believe it is possible to construct functions in HSL (or method editor) that don’t have a defined number of parameters. The native element and library functions available in HSL that support variable argument lists adhere to different rules than custom functions written by a programmer.

Your best bet might be to provide an array as a parameter, where your function can then retrieve a variable number of parameters as element values.

If that doesn’t work, let me know what type of function you are trying to write, and I may be able to provide further suggestion.

-Nick

---

## [Reply #3] Gareth Price (@Gareth)
*Posted: 2023-02-10T14:06:05.528Z*

Ah, that’s what I was concerned about - that’s a shame, but thank you for the confirmation. I guess the workaround is writing a .dll that is then used in the HSL, which seems like a lot of work for little gain.

I’m essentially trying to create a logging system (akin to [logging — Logging facility for Python — Python 3.13.0 documentation](https://docs.python.org/3/library/logging.html), [Logging | Apple Developer Documentation](https://developer.apple.com/documentation/os/logging) etc), but ideally dont want lots of LogX() functions that take X arguments, which then are a pain when you need to add an extra argument afterwards.

Maybe arbitrary argumets (like VBA paramarrays) are something to add to the feature requests for a future version of Venus? Or even better tracing along the logging frameworks I mentioned?

Thank you again [@NickHealy\_Hamilton](/u/nickhealy_hamilton)

---

## [Reply #4] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-02-10T14:32:09.056Z*

I can relay your request to the product manager.

Regarding the additional tracing/logging, what type of data are you wishing to capture?

---

## [Reply #5] Gareth Price (@Gareth)
*Posted: 2023-02-13T13:27:25.950Z*

Thanks Nick.

In terms of data logging, I suppose it’s just normal debugging info and documentation info really, but we want a bit more control over how it is presented. Probably would need to talk privately more about this - maybe at SLAS?

---

## [Reply #6] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-02-13T14:12:52.365Z*

I will not be in attendance this year at SLAS, but [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) and the product management team will be!

They will be happy to arrange a discussion.

-Nick

---

## [Reply #7] Gareth Price (@Gareth)
*Posted: 2023-02-14T22:35:16.319Z*

Awesome, I’ll get in touch with [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) et al to organise something, my colleague and I are certainly wanting to have a chat with you guys!

---

## [Reply #8] hoai nguyen (@chips-a-hoai)
*Posted: 2023-02-15T23:50:41.816Z*

One way to get around it is to reference a database or separate file, e.g. .csv or excel file for those parameters

---

## [Reply #9] Gareth Price (@Gareth)
*Posted: 2023-02-17T09:40:20.759Z*

Yeah, you can, but that’s even more overhead than just having the ability to have any number of arguments… It’s strange that HSL doesn’t have this feature to be honest.

---
