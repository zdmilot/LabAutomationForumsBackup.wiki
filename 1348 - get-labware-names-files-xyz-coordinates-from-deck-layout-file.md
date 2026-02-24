# Get labware names, files, xyz coordinates from deck layout file

- **Topic URL:** https://labautomation.io/t/get-labware-names-files-xyz-coordinates-from-deck-layout-file/1348
- **Topic ID:** 1348
- **Total Posts:** 17

---

## [Question #1] bowlineknot (@bowlineknot)
*Posted: 2023-04-06T21:15:57.611Z*

Hello,

I am working on parsing the xyz coordinates and labware names from the deck layout file, and I was able to have a script get that into a results file. I’m having trouble figuring out if I could get the labware file name/location information via running the Venus method and generating a results file. Is there a way to do this? The purpose of this project is to keep track of the xyz coordinates in our methods across instruments.  
![image](images/1348_001_cc01335d213b34b023e14109d7808fcbf4c45cf9.png)

---

## [Reply #2] Rick Wierenga (@rickwierenga)
*Posted: 2023-04-06T22:23:57.534Z*

Maybe the PyLabRobot implementation is helpful:

[github.com](https://github.com/PyLabRobot/pylabrobot/blob/main/pylabrobot/resources/hamilton/hamilton_decks.py#L164)

#### [PyLabRobot/pylabrobot/blob/main/pylabrobot/resources/hamilton/hamilton\_decks.py#L164](https://github.com/PyLabRobot/pylabrobot/blob/main/pylabrobot/resources/hamilton/hamilton_decks.py#L164)

```
154. for og_resource in self.children:
155. og_x = cast(Coordinate, og_resource.location).x
156. og_y = cast(Coordinate, og_resource.location).y

158. # A resource is not allowed to overlap with another resource. Resources overlap when a
159. # corner of one resource is inside the boundaries of another resource.
160. if any([
161. og_x <= resource_location.x < og_x + og_resource.get_absolute_size_x(),
162. og_x < resource_location.x + resource.get_absolute_size_x() \
163. < og_x + og_resource.get_absolute_size_x()
164. ]) and any(
165. [
166. og_y <= resource_location.y < og_y + og_resource.get_absolute_size_y(),
167. og_y < resource_location.y + resource.get_absolute_size_y() \
168. < og_y + og_resource.get_absolute_size_y()
169. ]
170. ):
171. raise ValueError(f"Location {resource_location} is already occupied by resource "
172. f"'{og_resource.name}'.")

174. return super().assign_child_resource(resource, location=resource_location, reassign=reassign)
```

---

## [Reply #3] bowlineknot (@bowlineknot)
*Posted: 2023-04-07T00:17:08.257Z*

Thanks! I’ll take a look.

---

## [Reply #4] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-04-07T13:30:07.822Z*

[@bowlineknot](/u/bowlineknot) - Yes, you can parse out labware definition files as well as deck coordinates from deck layouts using VENUS commands. Linked below are a couple posts that provide more context:

Retrieving deck coordinates via labware ID:  
<https://forums.pylabrobot.org/t/extracting-labware-coordinates-on-from-the-deck-layout/1098>

Retrieving labware definition file path via labware ID:  
<https://forums.pylabrobot.org/t/library-downloads-requests/40/79?u=nickhealy_hamilton>

By whatever programmatic preference, you would compile the labware IDs of the deck positions you are interested in, and use the above tools to retrieve the relevant data which could then be written to a file.

-Nick

---

## [Reply #5] bowlineknot (@bowlineknot)
*Posted: 2023-04-07T17:57:59.474Z*

Thanks Nick! That was very helpful. Is there a easy way to retrieve the position of the labware within the carrier?  
I’m looking at using this  

[![image](images/1348_001_6093b470e0161d297f4a91d91bfa4250cae8dc80_2_690x104.png)

image3175×482 25 KB](images/1348_001_6093b470e0161d297f4a91d91bfa4250cae8dc80_2_690x104.png "image")

or this  

[![image](images/1348_002_3500c763a4e1aa2941e0c190bdbbc9618099c7f2_2_690x190.png)

image3185×880 90.5 KB](images/1348_002_3500c763a4e1aa2941e0c190bdbbc9618099c7f2_2_690x190.png "image")

and this together.  

[![image](images/1348_003_e3aea5c6b3a21355ae38578625783603af28001f_2_690x157.png)

image2743×626 27.9 KB](images/1348_003_e3aea5c6b3a21355ae38578625783603af28001f_2_690x157.png "image")

---

## [Reply #6] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2023-04-07T18:17:59.529Z*

[@bowlineknot](/u/bowlineknot) can you confirm what you mean by “position of the labware within the carrier”?

If you’re referring to the carrier (template) Site ID, then the Labware Access library [@NickHealy\_Hamilton](/u/nickhealy_hamilton) linked is your best bet. It contains the following command, which will perform exactly that:

![image](images/1348_001_19d8bd5f98a94841b61b4ce8264b57950c37b4f8.png)

I suggest downloading, installing, and taking a look through. The Labware Access library does a good job of simplifying a lot of the processes from the HSLDevLib, and is a great tool when doing any sort of Deck Layout modification or information gathering at run time.

Thank you,  
Dan

---

## [Reply #7] bowlineknot (@bowlineknot)
*Posted: 2023-04-07T18:25:21.158Z*

Thanks Dan for the suggestion! What I mean by the position of the labware within the carrier is: i.e. the position of a rack of tips (labware) on a tip carrier is returned by the script to be Position 1 of 5 Pos Tip Carrier 1. Hope that makes sense, I think we are on the same page.

I haven’t used the Labware Access library much compared to the DevLib. Hamilton Venus has a lot of libraries!  
Once again thanks for pointing me in the right direction!

---

## [Reply #8] bowlineknot (@bowlineknot)
*Posted: 2023-04-10T18:02:05.545Z*

Thanks for the help everyone! [@DanHartman\_Hamilton](/u/danhartman_hamilton) [@NickHealy\_Hamilton](/u/nickhealy_hamilton) [@rickwierenga](/u/rickwierenga) Some late in the evening scripting got me this. (a sample)  

[![image](images/1348_001_d3bd916d24d084f03552784a5d28acf9377c6d99_2_690x18.png)

image2277×61 6.74 KB](images/1348_001_d3bd916d24d084f03552784a5d28acf9377c6d99_2_690x18.png "image")

---

## [Reply #9] Gareth Price (@Gareth)
*Posted: 2024-05-09T15:20:50.570Z*

Sorry for bumping an old thread, but what’s the best way to get a list of labware IDs and sequence IDs? Most of the functions in HSLDev, HSLLabwrAccess, LPQ need either one of them…

If the answer is to use GetLabwareIDsAndTemplateSiteIDsForTemplateID and then GetDefaultSequenceForLabwareID, then how do you get a list of template IDs…

---

## [Reply #10] Nick Healy (@NickHealy_Hamilton)
*Posted: 2024-05-09T15:34:26.048Z*

Hi Gareth,

Is your intent to collect all template IDs from a deck? Or simply to identify the parent template ID for a rack that is bound to one of it’s sites?

Thanks.

-Nick

---

## [Reply #11] Gareth Price (@Gareth)
*Posted: 2024-05-09T15:54:15.049Z*

I’m essentially wanting to replicate what bowlineknot did. I’ve got all the labware given an array of template ids, and I can get sequences given the labware, but at the moment the array of template ids is hard-coded…

---

## [Reply #12] Nick Healy (@NickHealy_Hamilton)
*Posted: 2024-05-09T16:21:17.206Z*

Is your array of template IDs supposed to represent all the templates used for the deck layout?

I am unclear if the request is to get the coordinates of all racks in the layout, or a specified subset.

Thanks.

-Nick

---

## [Reply #13] Gareth Price (@Gareth)
*Posted: 2024-05-09T16:27:39.793Z*

The aim is to get an array of labware IDs for all labware in the deck layout.

This works, but I’d like the arrLabwareIds to be dynamic (or use another way of getting all labware ids):

[![image](images/1348_001_fab17923cb8be53b93eca2c63c494c3822baadd8_2_485x500.png)

image1099×1131 95.3 KB](images/1348_001_fab17923cb8be53b93eca2c63c494c3822baadd8_2_485x500.png "image")

I’d also like to get an array of all sequences in a deck layout (not just default sequences).

---

## [Reply #14] Alvaro (@AlvaroCuevas_Hamilton)
*Posted: 2024-05-09T19:05:48.856Z*

Hi Gareth, Give this one a try: [GetLabIDsAndSeqNames\_Library\_and\_Demo.zip :: Hamilton](https://download.hamiltonsupport.com/wl/?id=WMtI47BaeRsxxpGqfwTSwAt5fbOUZTZO)

It´s an .smt with one function that will return all labware IDs and Sequence Names.  

[![image](images/1348_001_c8bfc56f2b08949226c34d84bc742543853644e0.png)

image704×116 3.13 KB](images/1348_001_c8bfc56f2b08949226c34d84bc742543853644e0.png "image")

Then you can use HSLDev > DevGetSequence to get a copy of the deck sequence from a given name.

![image](images/1348_002_834b6755820a6428ada1774ff8a051e89a10bc59.png)

---

## [Reply #15] Gareth Price (@Gareth)
*Posted: 2024-05-10T09:18:29.229Z*

Thank you Alvaro! Really appreciate it.

The HSL is interesting to me. Is there any documentation about the `IEditDeckLayout5` and `HXPARAMSLib.HxPars` objects? It seems the `HxPars` is a dict-like object?

---

## [Reply #16] Alvaro (@AlvaroCuevas_Hamilton)
*Posted: 2024-05-10T13:18:12.472Z*

Unfortunately there´s no external documentation available. The HxPars is a propietary type of dictionary used in the VENUS code base and it´s not a friendly format.

We have other custom libraries that offer dictionary functions:

1. Install this [ASW Standard v16.zip :: Hamilton](https://download.hamiltonsupport.com/wl/?id=uQgYM4dZbUhr7nLOv59MzPhSwSQdu2ZU)
2. Then install [HSLExtensionsSetupv110.zip :: Hamilton](https://download.hamiltonsupport.com/wl/?id=gpH0o3ExvtWTsG4GkpY5IYazydkfUfMz)

#2 provides an extended framework (\Library\HSLExtensions) including a Dictionary library, and uses libraries installed by #1 (\Library\ASWStandard)

---

## [Reply #17] Gareth Price (@Gareth)
*Posted: 2024-05-13T08:32:10.567Z*

Ah ok, that’s a shame.

I knew about the dictionary libraries - but am interested in the objects like you used to get more information about the method/deck!

---
