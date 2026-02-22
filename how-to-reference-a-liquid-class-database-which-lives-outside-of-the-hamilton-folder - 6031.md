# How to reference a liquid class database which lives outside of the Hamilton folder

- **Topic URL:** https://labautomation.io/t/how-to-reference-a-liquid-class-database-which-lives-outside-of-the-hamilton-folder/6031
- **Topic ID:** 6031
- **Total Posts:** 4

---

## [Question #1] Brad  M. (@Brad)
*Posted: 2025-05-13T18:26:09.786Z*

Hi All,

Has anybody here solved the problem of the liquid class database being on the local PC when deploying methods at scale via network drives?

I know one way to tackle this is to have a synched Hamiltons folder that is pushed from a master repo to the system endpoint, however I am interested in if anybody has found a different way to reference the same .mdb for the liquid classes, say if that .mdb lives on a network drive.

TL;DR, how can we reference a different liquid class database? Where is that reference set up in the configuration?

Along these lines, I’d love to get into a deeper thread for discussing tips and tricks, stories of success and failure, when deploying methods at scale.

Thanks!  
Brad

---

## [Reply #2] bowlineknot (@bowlineknot)
*Posted: 2025-05-13T19:00:22.200Z*

I think there’s a library in the LVK method that “rolls back” edited Liquid Class settings.  
Maybe one application of this, would be in the method you define the liquid class settings you want. Grab a Liquid Class specific to your method to modify and then use. Hope that makes sense.  

[![image](images/6031_001_2cec3b593076a9dee7d7259d1f87a4312b4d72bf.png)

image829×638 61.6 KB](images/6031_001_2cec3b593076a9dee7d7259d1f87a4312b4d72bf.png "image")

---

## [Reply #3] Roooo (@Roooo)
*Posted: 2025-05-13T21:02:05.261Z*

In C:\Program Files (x86)\HAMILTON\Config\ML\_STARType.cfg there are a couple keys that look like they would specify the location of the database, but I’ve never tried pointing them to a file in another directory  
StandardLiquidDbName, “‪ML\_STARLiquids.mdb”,  
StandardLiquidDbPath, “”,

Another potential option is to have your methods call the liquid class editor from the command line to import the liquid classes from the network file  
HxCoreLiquidEditor.exe /instrumentclass ML\_STAR /import “”

---

## [Reply #4] Oliver Sanderson (@OliverSanderson)
*Posted: 2025-05-13T23:27:19.932Z*

If I’m understanding the question correctly and you want identical liquid class databases on each instrument PC with no ability to edit them locally, you should be able to replace the liquid class .mdb file whole cloth instead of referencing a different db. I would likely either create a symlink from the local PC to the .mdb on the network drive (so that the robot can pretend it’s a local file) or initialize a git repo in the HAMILTON/Config folder that gitignores everything except the liquid class db.

There may be edge cases that this approach misses and I’m sure it’s not the officially sanctioned way to do things, but it’s worked for me when I’ve tested it in the past (though haven’t deployed at scale).

---
