# Converting Old Venus 4 files to Venus 6

- **Topic URL:** https://labautomation.io/t/converting-old-venus-4-files-to-venus-6/4745
- **Topic ID:** 4745
- **Total Posts:** 3

---

## [Question #1] David Chiovitti (@DChiovitti)
*Posted: 2024-10-21T12:58:48.331Z*

Hi all,

I’m getting a new Hamilton soon and was wondering if anyone has experience porting stuff over from Venus 4 to Venus 6? I tried it on a laptop not connected to an instrument and I got some errors about Liquid Classes. I have some custom liquid classes in a few of my programs. The error message references it as an older version. Is this cause for concern? Is it just referring to that one class?

---

## [Reply #2] zachary.milot (@zachary.milot)
*Posted: 2024-10-22T22:12:21.489Z*

Did you copy over the liquid classes you need? I know that there is a new version of ASW Dialogs in Venus 6, but this is the only thing I have seen cause critical issues with any of my programs when upgrading!

Here are known incompatibilities:

![](images/4745_001_1720_2.png)
[New VENUS Software Release](https://labautomation.io/t/new-venus-software-release/1737/41) [Hamilton (Venus)](/c/hamilton-venus/7)

> Hi all,
> My apologies - in hindsight, I should have provided some information on known incompatibilities.
> VENUS 6 methods will not open in previous versions of VENUS
> VENUS 6 liquid classes will not open in previous versions as the VENUS 6 liquid class dataset now incorporates a new field for MagPip parameters.
> Legacy libraries:
> ASW 3.1 (obsolete) does not work with the new Run Control GUI
> ASW Custom Vector Dialogs <=1.1.2 does not work with the new Run Control GUI. [A compatible v1.1.4 versi…](https://download.hamiltonsupport.com/wl/?id=dRvBtM7Ko4e9GXsnBdU6u2PkAJsw2N3O)

---

## [Reply #3] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2024-10-23T13:52:44.571Z*

Hi [@DChiovitti](/u/dchiovitti) ,

Can you share the error that you are receiving? From VENUS 4 to 6 the liquid classes should not have compatibility issues. There are issues, however, from VENUS 6 to 4 if you are not importing using a pkg.

---
