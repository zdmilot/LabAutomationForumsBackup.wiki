# Library «GetExcelInfo» and RunMacro function

- **Topic URL:** https://labautomation.io/t/library-getexcelinfo-and-runmacro-function/6532
- **Topic ID:** 6532
- **Total Posts:** 4

---

## [Question #1] Hans-Otto (@yunghans)
*Posted: 2025-09-05T11:11:03.494Z*

Hey all,

Great Library «GetExcelInfo», but unfortunately Little documentation.  
Has anyone Else used this Library to run Excel Macros?

I Get it to run, but seems like there are some issues with the «PERSONAL» workbook which are a bit annoying.  
So in the end it would be easier to run the macro in Excel. However, not if someone can help with getting this function to run smooth without user interaction.

Thanks!![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=14 ":slight_smile:")

---

## [Reply #2] Hans-Otto (@yunghans)
*Posted: 2025-09-10T08:11:32.709Z*

Main Error is that i Get the message ‘File is already open’…  
Help appreciated

---

## [Reply #3] Daniel Leach (@Optimize)
*Posted: 2025-09-10T12:07:02.588Z*

have you tried running macro via HSL code ??

{  
object fso;  
object xlApp;  
object xlWorkbooks;  
object xlWorkbook;

fso.CreateObject(“Scripting.FileSystemObject”);

```
  onerror goto Unexpected;
  xlApp.CreateObject("Excel.Application");

  //Open workbook
```

xlWorkbooks = xlApp.Workbooks;  
xlWorkbook = xlWorkbooks.Open(str\_MacroFilePath);

xlApp.Run(“ExportTADM3”, str\_ExportFilePath, str\_SourceDataFile, str\_CurveName, str\_TabName, i\_int\_CurveNumber, l\_strImageFileName);

xlWorkbook.Close;  
<//xlApp.Quit>;

Unexpected:  
{  
xlApp.ReleaseObject();  
xlWorkbooks.ReleaseObject();  
xlWorkbook.ReleaseObject();  
xlApp.ReleaseObject();  
}  
}

---

## [Reply #4] Hans-Otto (@yunghans)
*Posted: 2025-09-10T13:47:56.192Z*

Not yet - but Thank you so much, I will try this tomorrow! ![:blush:](https://labautomation.io/images/emoji/twitter/blush.png?v=14 ":blush:")

---
