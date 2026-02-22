# Venus 4 - HSL JSON & Extensions Error - TRACE_LEVEL_RELEASE & TRACE_LEVEL_DEBUG

- **Topic URL:** https://labautomation.io/t/venus-4-hsl-json-extensions-error-trace-level-release-trace-level-debug/4807
- **Topic ID:** 4807
- **Total Posts:** 5

---

## [Question #1] John (@Kastronaut)
*Posted: 2024-10-31T16:15:38.141Z*

Hi folks, looking for some help in setting up a new system. When I go to load some methods, I get the following errors. I have run the HSL Extensions installer, have imported HSLJson and to no avail, I still get these global errors for TRACE\_LEVEL\_RELEASE & TRACE\_LEVEL\_DEBUG. What can I do to remedy this? Thanks in advance!

```
2024-10-31 12:05:31> SYSTEM : Analyze method - start; Method file C:\Hamilton\hamilton\STAR Methods\SynBio Star\Step 3_Buffer Addition and Wash Plate\Protein_Bind_Bead_CleanUp.hsl
2024-10-31 12:05:31> SYSTEM : Execute method - error; An error occurred while running Vector.  The error description is: C:\Program Files (x86)\HAMILTON\Library\HSLExtensions\HSLExtensions\Framework\HSLExtensionsFramework.hsl(35) : failed to lookup identifier 'TRACE_LEVEL_RELEASE' in the symbol table (0x23 - 0x1 - 0x3) , 
2024-10-31 12:05:31> SYSTEM : Execute method - error; An error occurred while running Vector.  The error description is: C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(90) : failed to lookup identifier 'TRACE_LEVEL_DEBUG' in the symbol table (0x23 - 0x1 - 0x3) , 
2024-10-31 12:05:31> Microlab® STAR : Communication - progress; Connection to instrument is created.
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLExtensions\HSLExtensions\Framework\HSLExtensionsFramework.hsl(20) : error 1312: cannot open include file: 'ASWStandard/TraceLevel/TraceLevel.hsl'
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLExtensions\HSLExtensions\Framework\HSLExtensionsFramework.hsl(35) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLExtensions\HSLExtensions\Framework\HSLExtensionsFramework.hsl(849) : error 1302: 'TRACE_LEVEL_DEBUG' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLExtensions\HSLExtensions\Framework\HSLExtensionsFramework.hsl(866) : error 1302: 'TRACE_LEVEL_DEBUG' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLExtensions\HSLExtensions\Framework\HSLExtensionsFramework.hsl(867) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLExtensions\HSLExtensions\Framework\HSLExtensionsFramework.hsl(889) : error 1302: 'TRACE_LEVEL_DEBUG' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLExtensions\HSLExtensions\Framework\HSLExtensionsFramework.hsl(890) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLExtensions\HSLExtensions\Framework\HSLExtensionsFramework.hsl(917) : error 1302: 'TRACE_LEVEL_DEBUG' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLExtensions\HSLExtensions\Framework\HSLExtensionsFramework.hsl(918) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLExtensions\HSLExtensions\Framework\HSLExtensionsFramework.hsl(940) : error 1302: 'TRACE_LEVEL_DEBUG' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLExtensions\HSLExtensions\Framework\HSLExtensionsFramework.hsl(941) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLExtensions\HSLExtensions\Framework\HSLExtensionsFramework.hsl(972) : error 1302: 'TRACE_LEVEL_DEBUG' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLExtensions\HSLExtensions\Framework\HSLExtensionsFramework.hsl(973) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLExtensions\HSLExtensions\Framework\HSLExtensionsFramework.hsl(1006) : error 1302: 'TRACE_LEVEL_DEBUG' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLExtensions\HSLExtensions\Framework\HSLExtensionsFramework.hsl(1099) : error 1302: 'TRACE_LEVEL_DEBUG' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Hamilton\hamilton\Shared SubMethods\TesseraTools.hsi(7) : error 1312: cannot open include file: 'HSLHttp\HSLHttp.hsl'
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(22) : error 1312: cannot open include file: 'ASWStandard\TraceLevel\TraceLevel.hsl'
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(25) : error 1312: cannot open include file: 'ASWStandard\ASWGlobal\ASWGlobal.hsl'
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(90) : error 1302: 'TRACE_LEVEL_DEBUG' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(113) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(114) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(123) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(128) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(134) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(152) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(154) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(155) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(158) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(159) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(168) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(170) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(178) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(196) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(198) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(199) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(202) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(203) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(212) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(214) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(222) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(240) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(242) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(243) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(246) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(247) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(256) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(258) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(266) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(284) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(286) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(287) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(290) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(291) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(300) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(302) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(310) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(328) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(330) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(331) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(334) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(335) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(343) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(345) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(353) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(371) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(373) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(374) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(377) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(378) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(386) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(388) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(396) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(420) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(422) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(423) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(426) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(427) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(437) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(439) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(447) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(470) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(472) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(473) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(476) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(478) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(479) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(489) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(491) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(499) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(523) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(525) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(526) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(529) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(531) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(532) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(542) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(544) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(552) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(572) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(574) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(576) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(577) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(581) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(582) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(592) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(594) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(602) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:32> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(624) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(626) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(627) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(630) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(631) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(641) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(643) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
```

---

## [Reply #2] John (@Kastronaut)
*Posted: 2024-10-31T16:16:33.629Z*

Please note that this is a parsed file due to character limits, with the remainder shown here -

```
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(651) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(671) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(673) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(674) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(677) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(678) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(688) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(690) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(698) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(717) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(719) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(720) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(723) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(724) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(734) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(736) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(744) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(763) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(765) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(766) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(769) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(770) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(780) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(782) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(790) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(809) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(811) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(812) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(815) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(816) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(826) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(828) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(836) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(855) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(857) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(858) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(861) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(862) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(872) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(874) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(882) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(901) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(903) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(904) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(907) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(908) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(918) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(920) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(928) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(947) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(949) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(950) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(953) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(954) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(964) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(966) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(974) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(990) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(992) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(993) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1003) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1005) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1013) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1030) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1032) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1033) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1036) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1037) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1045) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1047) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1055) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1075) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1077) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1078) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1085) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1087) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1095) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1114) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1116) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1117) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1125) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1127) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1135) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1157) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1159) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1160) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1171) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1173) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1181) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1200) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1202) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1203) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1211) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1213) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1221) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1241) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1243) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1244) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1252) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1254) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1262) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1281) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1283) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1284) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1291) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1293) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1301) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1324) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1326) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1327) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1330) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1331) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1341) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1343) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1351) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1368) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1370) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1371) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1379) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1381) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1389) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1408) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1410) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1411) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1414) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1415) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1424) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1426) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1434) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1453) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1459) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1461) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1469) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1486) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1488) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1489) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1492) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1493) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1501) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1503) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1511) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1528) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1530) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1531) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1539) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1541) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1549) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1566) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1568) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1569) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1577) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1579) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1587) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1606) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1608) : error 1302: 'TRACE_LEVEL_RELEASE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1609) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1852) : error 1302: 'ASWGLOBAL::BOOL::FALSE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1853) : error 1302: 'ASWGLOBAL::BOOL::TRUE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1854) : error 1302: 'TRACE_LEVEL_NONE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLJson\HSLJson.hsl(1855) : error 1302: 'ASWGLOBAL::BOOL::FALSE' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Hamilton\hamilton\Shared SubMethods\TesseraTools.hsi(972) : error 1302: 'HSLHttp::Initialize' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Hamilton\hamilton\Shared SubMethods\TesseraTools.hsi(975) : error 1302: 'HSLHttp::SetRequestHeader' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Hamilton\hamilton\Shared SubMethods\TesseraTools.hsi(978) : error 1302: 'HSLHttp::ContentType_JSON' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Hamilton\hamilton\Shared SubMethods\TesseraTools.hsi(978) : error 1302: 'HSLHttp::HttpPOST' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Hamilton\hamilton\Shared SubMethods\generateOutputFile_[2.1].hsi(12) : error 1312: cannot open include file: 'HSLStatistics.hsl'
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Hamilton\hamilton\Shared SubMethods\generateOutputFile_[2.1].hsi(14) : error 1312: cannot open include file: 'HSLAppsLib\HSLAppsLib.hsl'
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Hamilton\hamilton\Shared SubMethods\generateOutputFile_[2.1].hsi(15) : error 1312: cannot open include file: 'FileHandling_HSLFiLibEx\HSLFilLibEx.hsl'
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Hamilton\hamilton\Shared SubMethods\generateOutputFile_[2.1].hsi(20) : error 1312: cannot open include file: 'C:\Users\Tessera\Desktop\HSLExtensions\Windows.hsl'
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Hamilton\hamilton\Shared SubMethods\generateOutputFile_[2.1].hsi(271) : error 1302: 'HSLExtensions::Windows::GetRegistryValue' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - progress; C:\Hamilton\hamilton\Shared SubMethods\generateOutputFile_[2.1].hsi(274) : error 1302: 'HSLExtensions::Windows::GetRegistryValue' undeclared identifier
2024-10-31 12:05:33> SYSTEM : Analyze method - error; An error occurred while running Vector.  The error description is: Method contains syntax errors (0x23 - 0x2 - 0x35) , 
2024-10-31 12:05:33> SYSTEM : Analyze method - complete with error; 
2024-10-31 12:08:21> SYSTEM : File checksum - written; $$author=lab$$valid=0$$time=2024-10-31 12:08$$checksum=9b50e34c$$length=132$$
```

---

## [Reply #3] Nick Healy (@NickHealy_Hamilton)
*Posted: 2024-10-31T16:54:10.371Z*

Hi [@Kastronaut](/u/kastronaut)

This particular VENUS installation has replicate libraries where they shouldn’t be, and creating problems with identical namespaces spread throughout method dependencies.

From what I can tell, you have a replicate HSLExtensions folder within the default Library\HSLExtenstions root folder. Delete that.

You also have a replicate ASW Standard folder. Check to see if there is a duplicate in your methods folder, or within the Library\ASW Standard root folder. Delete any replicates that exist.

During run compilation, most libraries only allow their namespaces (and contents) to be added to the symbol table once - which prevents other syntax issues (Variable function ID ##### already declared as an identifier). These replicate dependencies are being auto toggled by other libraries, and the parser is blocking them during compilation as their namespace has already been registered for runtime.

For future reference, you can share files on the forum via URL download links (dropbox etc) instead of resorting to pasting their contents into the body of a post.

Hope this helps.

-Nick

---

## [Reply #4] John (@Kastronaut)
*Posted: 2024-11-01T16:22:42.505Z*

Thanks a ton Nick, it had to do with that extra replicate as well as having libraries ported over via copy paste vs. downloaded and installed. Is there a reference anywhere that lists which library requires which?

---

## [Reply #5] Nick Healy (@NickHealy_Hamilton)
*Posted: 2024-11-01T20:19:04.363Z*

You could open the library’s .hsl and check for which dependent files are tethered via the #include directive. Whether you import or install a library, all required dependencies will be pulled in.

Thanks.

-Nick

---
