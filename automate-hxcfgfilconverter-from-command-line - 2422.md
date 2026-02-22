# Automate HxCfgFilConverter From Command Line

- **Topic URL:** https://labautomation.io/t/automate-hxcfgfilconverter-from-command-line/2422
- **Topic ID:** 2422
- **Total Posts:** 7

---

## [Question #1] Stefan Golas (@Stefan)
*Posted: 2023-11-12T02:22:10.214Z*

Hi,

It would be amazing if Hamilton could provide a version of HxCfgFilConverter that I can run from the command line to turn binary-encoded files into ascii.

e.g.  
`C:\Users\stefa>HxCfgFilConverter.exe deck.lay ascii`

Thanks!

---

## [Reply #2] Jason DesRosiers (@JDesRo)
*Posted: 2023-11-12T02:30:57.194Z*

It may already be capable of doing this Have you checked the “strings” with something like “Process Explorer”?

I’ve found many command line commands using this method.

---

## [Reply #3] Stefan Golas (@Stefan)
*Posted: 2023-11-12T02:51:07.706Z*

Ill check it out!

---

## [Reply #4] Huajiang Wei (@Huajiang)
*Posted: 2023-11-12T05:13:10.170Z*

You can use COM object of HxCfgFil to load, save and manipulate all these file

Also it is a file of dictionary like structure, you can write code to process it

---

## [Reply #5] Huajiang Wei (@Huajiang)
*Posted: 2023-11-12T06:52:33.025Z*

HXCFGFILLib.HxCfgFile has following functions

- LoadFile - load from file
- StoreFile - store ascii file
- SerializeFile - store to binary file

you can use other functions to read or write value. Use the COM boject you can write a C# app simply with several lines as follow, I also write this tool, you can download it from [githup](https://weihuajiang.github.io/LabAutomation/HxCfgFilConverter/HxCfgFilConverter.zip)

```
var cfg = new HxCfgFile();
cfg.LoadFile(@"pcr_L.rck");
cfg.StoreFile(@"pcr_L.rck.txt", 0);
cfg.SerializeFile(@"pcr_L.rck.rck", 0);
```

I am not familiar with python, I tried to write code to use this COM, but failed. I think it is easier for you to do it in python.

```
import win32com.client
o = win32com.client.Dispatch("HXCFGFILLib.HxCfgFile")
o.LoadFile("4mlTF_L.rck")
o.StoreFile("4mlTF_L.txt")
```

---

## [Reply #6] Bradley Bare (@BirdBare)
*Posted: 2023-11-12T18:42:04.482Z*

```
def __convert_to_ascii(file):
    process = subprocess.Popen([
        "C:\\Program Files (x86)\\HAMILTON\\Bin\\HxCfgFilConverter.exe",
        "/t",
        file],
        stdout=subprocess.PIPE,
        universal_newlines=True)
    process.communicate()
```

See repo for source: [GitHub - sniprbiome/PyVenus at d6c05bead1c87d58ee01e7e6645f6a59f2f9a2da](https://github.com/sniprbiome/PyVenus/tree/d6c05bead1c87d58ee01e7e6645f6a59f2f9a2da)

---

## [Reply #7] Benjamin Wohl (@benjaminwohl)
*Posted: 2023-11-15T08:15:03.749Z*

I was going to say the same. Thanks [@BirdBare](/u/birdbare) ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=12 ":slight_smile:")  
But nice to know there is a DLL as well.

Has anybody found a way to add the checksum to a file via a DLL? The only way I have found is to use the HSL function in one of the Util libraries.

---
