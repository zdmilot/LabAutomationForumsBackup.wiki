# Accessing C++ standard library in HSL?

- **Topic URL:** https://labautomation.io/t/accessing-c-standard-library-in-hsl/5300
- **Topic ID:** 5300
- **Total Posts:** 12

---

## [Question #1] cbcbcbc (@cbcbcbc)
*Posted: 2024-12-24T14:16:26.025Z*

Namely, is it possible and how is it done if so?

---

## [Reply #2] zachary.milot (@zachary.milot)
*Posted: 2024-12-30T05:38:32.733Z*

HSL is a c-based language. Any registered dynamic link libraries can be controlled through Venus by defining an object type.

I prefer C# and it is designed with C# in mind. All SiLA libraries are C# and compiled into a DLL and registered upon installation.

Let me know if you need further guidance on this/if a tutorial or walk through on how to get this up and running would be useful!

---

## [Reply #3] max (@max)
*Posted: 2024-12-30T19:05:30.428Z*

[@zachary.milot](/u/zachary.milot),  
I am sure that many users in this forum would be interested in a detailed tutorial

---

## [Reply #4] cbcbcbc (@cbcbcbc)
*Posted: 2025-01-01T15:24:42.679Z*

Agreed with Max - if you can give an example or explain a bit further I’d be thrilled

---

## ~~[Reply #5] zachary.milot (@zachary.milot)~~
*Posted: 2025-01-25T00:17:40.370Z*

~~Sorry for the delayed response—things have been quite hectic at the start of the year! but here is the how to guide:~~

~~# Guide to Setting Up COM Libraries in Visual Studio~~

~~There are a few ways to make COM Libraries, but I’ll guide you through the basic C# setup in Visual Studio:~~

---

## ~~Step 1: Install .NET Components~~

~~In Visual Studio, ensure you have the .NET components installed and are running .NET Framework 4.8 or above. If you’re unsure what packages are installed, follow these steps:~~

~~1. Open Visual Studio and select **Continue without code**:~~

~~[![Open recent](images/5300_001_28611cac38384045b803dc038ce0c683aeb89018_2_690x468.jpeg)~~

~~Open recent2106×1430 231 KB](images/5300_001_28611cac38384045b803dc038ce0c683aeb89018_2_690x468.jpeg "Open recent")~~

~~2. Go to **Tools → Get Tools and Features…**:~~

~~[![Screenshot 2025-01-24 at 6.35.00 PM](images/5300_002_43d82a7dd716f36252968f4e72e6af2a5a6c7453_2_690x423.png)~~

~~Screenshot 2025-01-24 at 6.35.00 PM1476×906 103 KB](images/5300_002_43d82a7dd716f36252968f4e72e6af2a5a6c7453_2_690x423.png "Screenshot 2025-01-24 at 6.35.00 PM")~~

~~3. Ensure that **.NET desktop development** is installed, and install it if not:~~

~~[![Screenshot 2025-01-24 at 6.35.49 PM](images/5300_003_7f5ce2aa1531e37aa4e6de75acee36f5a3f24367_2_690x386.png)~~

~~Screenshot 2025-01-24 at 6.35.49 PM2570×1438 508 KB](images/5300_003_7f5ce2aa1531e37aa4e6de75acee36f5a3f24367_2_690x386.png "Screenshot 2025-01-24 at 6.35.49 PM")~~

---

## ~~Step 2: Create a New Project~~

~~1. Open Visual Studio and create a new project:~~

~~[![Visual Studio 2022](images/5300_004_421b85f3a4a84d6a6194a687d61f649e58f49dc0_2_690x465.jpeg)~~

~~Visual Studio 20222098×1414 242 KB](images/5300_004_421b85f3a4a84d6a6194a687d61f649e58f49dc0_2_690x465.jpeg "Visual Studio 2022")~~

~~2. Select the **.NET Class Library** template. Ensure you select **C#** if you intend to use it, rather than Visual Basic:~~

~~[![Create a new project](images/5300_005_830cbbe3f4ba5e8f4937acbbba56fe56d27c0454_2_690x459.png)~~

~~Create a new project2080×1384 432 KB](images/5300_005_830cbbe3f4ba5e8f4937acbbba56fe56d27c0454_2_690x459.png "Create a new project")~~

~~3. Use a framework version of 4.8 or above to access features such as threading and efficiency improvements. Choose a **unique project name** to avoid conflicts. For instance, instead of “PlottingLibrary,” use something like “HSLPlotLib”:~~

~~[![Configure your new project](images/5300_006_9e71a095f15aace976e81545200e02518847b123_2_690x465.jpeg)~~

~~Configure your new project2074×1398 222 KB](images/5300_006_9e71a095f15aace976e81545200e02518847b123_2_690x465.jpeg "Configure your new project")~~

~~**WARNING:** Ensure your project name is unique, and no copies with the same name exist on your local system. Subsequent steps may overwrite anything with the same name.~~

---

## ~~Step 3: Add Example C# Code~~

~~Here’s an example of C# code that explicitly defines a GUID and ProgID. These identifiers must be unique to your system and will be used later in Venus.~~

~~```~~
~~using System;~~
~~using System.Runtime.InteropServices;~~

~~namespace ExampleCOMLibrary~~
~~{~~
~~    // Explicitly assign a GUID and ProgID~~
~~    [Guid("12345678-ABCD-1234-EFAB-1234567890AB")]~~
~~    [ProgId("ExampleCOMLibrary.AlphabetConverter")]~~
~~    [ComVisible(true)]~~
~~    public class AlphabetConverter~~
~~    {~~
~~        // Public method exposed via COM to return a letter's position in the alphabet~~
~~        public int GetLetterPosition(string letter)~~
~~        {~~
~~            if (string.IsNullOrEmpty(letter) || letter.Length != 1 || !char.IsLetter(letter[0]))~~
~~            {~~
~~                throw new ArgumentException("Input must be a single letter.");~~
~~            }~~

~~            char uppercaseLetter = char.ToUpper(letter[0]);~~
~~            return uppercaseLetter - 'A' + 1;~~
~~        }~~
~~    }~~
~~}~~
~~```~~

~~Use an online GUID generator, like <https://www.guidgenerator.com> to generate a unique GUID.~~

---

## ~~Step 4: Build the Solution~~

~~1. Build the solution. By default, your `.dll` will be located in the `bin → Debug → net48` folder of your project.~~
~~2. If you use dependencies from NuGet, they’ll be listed here. Consider using the `ILMerge` and `ILMerge.MSBuild.Task` NuGet packages to create a single `.dll` with all dependencies included.~~

---

## ~~Step 5: Register the DLL~~

~~We need to register the DLL in Windows so it can be used by multiple processes.~~

~~**WARNING:** Ensure your GUID and ProgID are unique and no duplicates exist on your local system. This will overwrite anything with the same name.~~

~~1. Use the **Global Assembly Cache (GAC)** for registration. This allows your object to be shared across processes.~~
~~2. Run `RegAsm.exe` (for 32-bit applications) from the following path:~~

~~   ```~~
~~   C:\Windows\Microsoft.NET\Framework\v4.0.30319\RegAsm.exe~~
~~   ```~~
~~3. Register your DLL using the following command (run Command Prompt as Administrator):~~

~~   ```~~
~~   "C:\Windows\Microsoft.NET\Framework\v4.0.30319\RegAsm.exe" /codebase "C:\Path\To\Your\DLL\PlotLibrary.dll"~~
~~   ```~~

~~Once registered, the code can be used immediately. If you update the `.dll`, you don’t need to re-register it as long as the file path remains unchanged.~~

~~**To Unregister:**  ~~
~~If needed, you can unregister the DLL using:~~

~~```~~
~~"C:\Windows\Microsoft.NET\Framework\v4.0.30319\RegAsm.exe" /codebase /unregister "C:\Path\To\Your\DLL\PlotLibrary.dll"~~
~~```~~

---

## ~~Step 6: Call the COM Object from Venus~~

~~Define the COM object from the DLL in Venus. Below is an example HSL code snippet:~~

~~```~~
~~namespace hslAlphabet~~
~~{~~
~~    // Object in Venus to define the COM object~~
~~    object comObject;~~

~~    // Function declaration~~
~~    function convertNumberToLetter(variable xyz) variable~~
~~    {~~
~~        variable strReturn;~~
~~        // Create an instance of the COM object~~
~~        comObject.CreateObject("ExampleCOMLibrary.AlphabetConverter");~~

~~        // Call the method and store the result~~
~~        strReturn = comObject.NumberToLetter(xyz);~~

~~        return(strReturn);~~
~~    }~~
~~}~~

~~namespace _Method~~
~~{ ~~
~~    method main() void~~
~~    {~~
~~        // Initialize xyz to 3~~
~~        variable xyz (3);~~

~~        // Trace outputs the result as a string~~
~~        Trace("The value of ", xyz, " is: ", hslAlphabet::convertNumberToLetter(xyz));  ~~
~~    } ~~
~~}~~
~~```~~

~~**WARNING:** Venus will use system resources for any compiled code run from COM libraries. If your program is resource-intensive, consider using an intermediary COM object or alternatives such as data piping, shared memory, or REST APIs.~~

---

~~Let me know if you’d like further details about intermediary COM objects. Happy building, and as always, sandbox and test before deploying!~~

---

## [Reply #6] Stefan Golas (@Stefan)
*Posted: 2025-01-25T02:44:38.604Z*

This is really useful! Visual Studio is awesome

---

## [Reply #7] zachary.milot (@zachary.milot)
*Posted: 2025-01-25T04:22:20.078Z*

I might do a follow-up on how to implement piping, but I’m excited to see if anyone comes up with cool libraries using this! A ton of HSL libraries already use these connectors as a way to interact with system components, and this is a way to extend the reach of Venus outside the Hamilton ecosystem.

**Reminder:** Make sure you’re using **Visual Studio 2022** (not **Visual Studio Code**). Microsoft has a habit of confusing naming conventions, so double-check you’re working in the right environment.

---

### Common Default COM Objects in Windows

Windows has plenty of built-in COM libraries you can leverage. Here are some of the most common ones:

#### **Windows Script Host (WSH)**

- **`Scripting.FileSystemObject`**

~~  - **ProgID:** `Scripting.FileSystemObject`~~
~~  - **Purpose:** Provides access to the file system (e.g., reading/writing files, folder management).~~
~~- **`WScript.Shell`**~~

~~  - **ProgID:** `WScript.Shell`~~
~~  - **Purpose:** Interact with the Windows Shell (e.g., registry, environment variables, running commands).~~
~~- **`SAPI.SpVoice`**~~

~~  - **ProgID:** `SAPI.SpVoice`~~
~~  - **Purpose:** Text-to-speech functionality.~~

---

~~#### **Shell COM Objects**~~

~~- **`Shell.Application`**~~

~~  - **ProgID:** `Shell.Application`~~
~~  - **Purpose:** Interact with the Windows Shell (e.g., launching applications, opening files/folders).~~
~~- **`WindowsInstaller.Installer`**~~

~~  - **ProgID:** `WindowsInstaller.Installer`~~
~~  - **Purpose:** Manage Windows Installer packages.~~

---

~~#### **Microsoft Office (if installed)**~~

~~- **`Excel.Application`**~~

~~  - **ProgID:** `Excel.Application`~~
~~  - **Purpose:** Automate Microsoft Excel.~~
~~- **`Word.Application`**~~

~~  - **ProgID:** `Word.Application`~~
~~  - **Purpose:** Automate Microsoft Word.~~
~~- **`Outlook.Application`**~~

~~  - **ProgID:** `Outlook.Application`~~
~~  - **Purpose:** Automate Microsoft Outlook.~~

---

~~Let me know if there’s any interest for a guide on making a GUI Windows form app/a how to on piping data to another system process.~~

---

## ~~[Reply #8] max (@max)~~
*Posted: 2025-01-30T06:41:05.262Z*

~~Hi Zac,  ~~
~~impressive guide, thank you very much on behalf of all the users around here.  ~~
~~One disadvantage of Com libraries as far as I know is that they contradict self-contained publishing. How could this be avoided, is there an alternative? This is important, for example, if you want to develop a completely encapsulated solution  ~~
~~Cheers  ~~
~~Max~~

---

## ~~[Reply #9] zachary.milot (@zachary.milot)~~
*Posted: 2025-01-30T13:41:44.206Z*

~~You’re welcome! It defines took me a little bit to make sure I included every step by step detail to make sure it’s easy to follow.~~

~~You bring up a fantastic point. If you notice most distributed libraries which are feature rich are not in a static copy/paste library but most rely on installers.~~

~~Inno Setup is used heavily within this library building, and is fairly simple to use and build an instruction guide to paste the files and register the com objects to the global assembly cashe.~~

~~I can absolutely post a guide on how to do this/encapsulate the solution for distribution if you think that would be helpful for the community!~~

---

## [Reply #10] William Eborall (@WillEb)
*Posted: 2025-08-04T10:26:21.863Z*

Hi Zachary,

Thank for producing this guide! I found it really useful and have almost finished building my first library as a result. Whilst following your guide I noticed that the function you create in your class library and the function you access in your HSL code are different in your examples (GetLetterPosition in class library and NumberToLetter in HSL).

Can I ask what tools you or others are using to produce help files for your libraries please? It looks like Microsoft have abandoned the use of HTML Help without creating a replacement.

Many thanks,  
Will

---

## [Reply #11] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2025-08-13T13:24:13.856Z*

Hi Will,

See [this link](https://download.hamiltonsupport.com/wl/?id=jjLoev0kkx79Ccs8LNxhEmNd2C3tnaRm) for the new Hamilton Help Maker.

~~This tool automatically generates .chm help files from any given HSL or Sub-method library.~~

~~[![image](images/5300_001_677e082db80b29c402a755a0a03259b06a52535d.png)~~

~~image501×375 9.46 KB](images/5300_001_677e082db80b29c402a755a0a03259b06a52535d.png "image")~~

~~[![image](images/5300_002_c4a8dd7674a60b6852ec8c786ce6b948744661ec.png)~~

~~image619×500 41.8 KB](images/5300_002_c4a8dd7674a60b6852ec8c786ce6b948744661ec.png "image")~~

~~Functions:~~

~~- Create help file from .hsl or .smt~~
~~- Create new blank help file~~
~~- Edit existing .chm files~~
~~- Editable navigation tree~~
~~- Content editor and HTML code editor~~
~~- Copy/Paste images, Excel and Word formatted data~~

~~Notes:~~

~~- No installation needed, just extract the .zip and run ***Hamilton\_Help\_Maker.exe***~~
~~- If Microsoft HTML Help Workshop is not installed when clicking “Create Help”, the app will try to install it. If your IT policy blocks this process, you can manually run the installer from ***\HTML Help Workshop\htmlhelp.exe***~~

~~Many thanks to [@AlvaroCuevas\_Hamilton](/u/alvarocuevas_hamilton) for this new tool!~~

~~Best regards,~~

~~Eric~~

---

## ~~[Reply #12] William Eborall (@WillEb)~~
*Posted: 2025-08-14T07:44:30.991Z*

~~Thank you so much [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) and [@AlvaroCuevas\_Hamilton](/u/alvarocuevas_hamilton) - that tool is exactly what I was after. I’ll let you know how I get on with it when I’ve had a chance to play.~~

~~Cheers,  ~~
~~Will~~

---
