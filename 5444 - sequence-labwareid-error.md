# Sequence LabwareID error

- **Topic URL:** https://labautomation.io/t/sequence-labwareid-error/5444
- **Topic ID:** 5444
- **Total Posts:** 5

---

## [Question #1] noname (@noname)
*Posted: 2025-01-29T13:57:22.533Z*

Hi all,

I’m having an issue with setting LabwareID for a new sequence. I’m trying to write over Matrix Rack with a new sequence parsed from Worklist.

[![image](images/5444_001_3f16445f9c050bafaf4c697668e99e3a821d621f.png)

image726×347 27.2 KB](images/5444_001_3f16445f9c050bafaf4c697668e99e3a821d621f.png "image")

I’m not sure why, but I think there is some issue getting the labwareID from the matrix tubes.

This is what the sequence looks like originally, just matrix rack sequence at all 96 positions.  

[![image](images/5444_002_df13d0ad0eab16a04637ee2f0b95011aa7f8f1fc.png)

image1311×255 5.72 KB](images/5444_002_df13d0ad0eab16a04637ee2f0b95011aa7f8f1fc.png "image")

However, after setting a new sequence I get this  

[![image](images/5444_003_ec816a996f8efe8bb50ace249d75a8f6f4ebeb3a.png)

image1261×644 9.3 KB](images/5444_003_ec816a996f8efe8bb50ace249d75a8f6f4ebeb3a.png "image")

The labwareID is missing, and then I get a vector error stating that LabwareID is invalid for the current deck layout. Any ideas? I know that the .lay file is dependent on an Environment file, but I’ve been running this method for a couple months now (using the default labware) and have not had any issues before this.

---

## [Reply #2] Sorro (@Sorro)
*Posted: 2025-01-29T14:10:27.175Z*

Hey,  
by calling the function “SeqRemoveAll” on your ML\_STAR.Matrix\_Tubes sequences removes the labware ID.  
And this is why you won’t get any labware ID in the subsequent SeqGetLabwareID command from that sequence.  
Just check it by tracing your variable I\_strLabID\_ASP right after assigning it.

---

## [Reply #3] noname (@noname)
*Posted: 2025-01-29T14:24:06.747Z*

Thanks that helped!

Am I supposed to be removing all properties from the labware instead? I’m now getting an error “The Position 1 is invalid for the current labware”, but that can be a variety of things. Maybe because the Position ID is from an array or the original sequence was not cleared from the labware?

---

## [Reply #4] Sorro (@Sorro)
*Posted: 2025-01-29T14:44:06.547Z*

I guess this error comes from the expected plate coordinate as positionID instead of a number.

---

## [Reply #5] noname (@noname)
*Posted: 2025-01-29T15:51:24.839Z*

Thanks that helped!

I think that converting to number messed up the position so I omitted the conversion steps and it was able to properly pipette from the alphanumeric coordinates

---
