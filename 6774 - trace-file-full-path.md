# Trace file full path

- **Topic URL:** https://labautomation.io/t/trace-file-full-path/6774
- **Topic ID:** 6774
- **Total Posts:** 6

---

## [Question #1] Automashe (@Automashe)
*Posted: 2025-10-24T17:58:02.122Z*

Hello, is there a library function to get the full path to the current trace file at run time? I see GetUniqueRunID in HSLUtilLib but wondered if there is something easier than concatenating that file path.

---

## [Reply #2] Patrick (@PatrickM)
*Posted: 2025-10-24T21:20:27.332Z*

I am not aware of an easier way. Mind you, I’d say concatenating three strings (log files folder, method name, run ID) is pretty straightforward already ![:slightly_smiling_face:](https://labautomation.io/images/emoji/twitter/slightly_smiling_face.png?v=14 ":slightly_smiling_face:")

---

## [Reply #3] Xianghua (@Xianghua)
*Posted: 2025-10-25T21:06:14.952Z*

Read the unique Run GUID for the latest execution from the Hamilton Vector Database (HamiltonVectorDB). Then, use this Run GUID to retrieve the full path of the trace log file of the corresponding run within the HAMILTON\LogFiles directory. The log file name follows the format: [Method Name]\_[Run GUID]\_Trace.trc.

---

## [Reply #4] Automashe (@Automashe)
*Posted: 2025-10-29T18:05:27.546Z*

Yes agreed it’s an easy concat. Our method names change with version, so it means the method name variable is something I’ll have to remember to update each time, was hoping I could just pull it automatically to have one less thing to button up ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=14 ":slight_smile:")

---

## [Reply #5] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-10-29T19:16:44.514Z*

Hi [@Automashe](/u/automashe) ,

Using some default libraries as well as the HSL Extensions: File library you can easily put the trace file path together:

[![image](images/6774_001_3542c7c9f743a8aa404ec50fd9a1beec246fbe87.png)

image554×226 10.8 KB](images/6774_001_3542c7c9f743a8aa404ec50fd9a1beec246fbe87.png "image")

```
{
   variable strMethodName;

   strMethodName = HSLExtensions::File::GetFileNameWithoutExtension(GetFileName());
   t_strTraceFile = t_strLogFile + "\\" + strMethodName+"_"+t_strUniqueID+"_Trace.trc";
   Trace(t_strTraceFile);
}
```

This will dynamically update as you change the name of the file.

---

## [Reply #6] Automashe (@Automashe)
*Posted: 2025-10-30T13:56:46.162Z*

Ah thank you Brandon! so GetFileNameWithoutExtension(GetFileName()) retrieves the current method name, this was the info I was looking for.

---
