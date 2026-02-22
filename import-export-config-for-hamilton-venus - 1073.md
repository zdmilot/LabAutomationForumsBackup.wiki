# Import/Export config for Hamilton Venus

- **Topic URL:** https://labautomation.io/t/import-export-config-for-hamilton-venus/1073
- **Topic ID:** 1073
- **Total Posts:** 5

---

## [Question #1] Daniel Yip (@DanielYip)
*Posted: 2023-02-14T11:31:24.293Z*

It’s been a while since I last exported configs on my Hamilton. But how do you export everything? Containers, racks, carriers, liquid classes - all of it. And then import this into a new Hamilton?

Tecan has this Import/Export software which does it quite easily. But I forgot where to find this or something similar in the Hamilton.

---

## [Reply #2] Kyle Cook - www.GeNovu.com (@KyleCook_GeNovu)
*Posted: 2023-02-14T12:50:18.616Z*

When you export a method, Venus will include all liquidclasses, labwares, and libraries that are part of your method but NOT original Hamilton components that came with the install. To grab everything including original Hamilton files, check this box when exporting.  

[![image](images/1073_001_d4e0b1d8bd5567ea6ecc7569b636c57be3225e7f.png)

image500×507 4.98 KB](images/1073_001_d4e0b1d8bd5567ea6ecc7569b636c57be3225e7f.png "image")

Likewise if you want to override original Hamilton files when you import, check this box.  

[![image](images/1073_002_e8a8b2abbec1292a369236f4c43dffa1453e2ab3.png)

image500×507 23.5 KB](images/1073_002_e8a8b2abbec1292a369236f4c43dffa1453e2ab3.png "image")

Liquid classes can be tricky, if you want to make sure that they override liquid classes of the same name I usually delete them from the target machine prior to importing the package.

---

## [Reply #3] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-02-14T13:21:14.374Z*

Just to add to what Kyle shared, here is a [Quick Guide for Importing/Exporting Method](https://download.hamiltonsupport.com/wl/?id=y55hFdqfCum6gasMLTXoMptoQfOMtpTi)s that walks you through the basic steps.

---

## [Reply #4] Daniel Yip (@DanielYip)
*Posted: 2023-02-14T14:41:39.800Z*

Fantastic thanks for the quick response [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) and [@KyleCook\_GeNovu](/u/kylecook_genovu)

---

## [Reply #5] Zach (@Zach)
*Posted: 2024-02-08T02:27:26.826Z*

Hi Eric,

Thanks for this. I have question about one of the import options.

What exactly does “Import into Subdirectories of Default Directories” do?

For example, I assume that library files would be imported under something like `HAMILTON\Libraries\<METHOD_NAME>`.

However, what about liquid classes? These are integrated into the `HAMILTON\Config\MLSTAR_LiquidClasses.mdb` file. Will there be a subdirectory containing `HAMILTON\Config\<METHOD_NAME>\MLSTAR_LiquidClasses.mdb`? Or will the liquid classes be imported into `HAMILTON\Config\MLSTAR_LiquidClasses.mdb`?

---
