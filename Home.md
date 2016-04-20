# Laisiangthou Wiki

***
## Further Development
It is intended that development should continue, and bug fixes as they occurred, would continue to be done. The ultimate aim in uploading the complete sourcecode here is so that somebody would be willing to takeup further development as I won't be able to spare as much time as necessary updating this in the future.
***
## Current Status
1. Version 3.0 is about to be finalized.
2. Expect some changes in the User Interface this time too.
3. In an effort to strive for a better, faster and more fluid user experience, code optimization will be done.
4. Will try to fix whatever resources or layout parameters that contributes to the perceivable lag in the app.

***
## Guide
### _Hiai sourcecode zang a paudang a laisiangthou na bawl ut leh hiai a nuai a dan ana zui leteh:_

1. Amasa in a poimoh pen hiai [app/src/main/res/raw](https://github.com/maktaduai/Laisiangthou/tree/master/app/src/main/res/raw) ah lut leteh hiai mun a files omte, **eaa, eab, eac, ead, eae leh eaf** banah **laa, lab, lac, lad leh laf** kichi neinoi te khah database files ahi ua, hilele a ki split ahi uh. Huai a **e** a kipante ESV ahi ua, **l** a kipante Paite pau a Laisiangthou ahi uh. Hiaite copy khia inla hiai [Cygwin kichi](http://cygwin.com/setup-x86_64.exe) download in. 32-bit version hiai ah [Cygwin 32-bit](http://cygwin.com/setup-x86.exe).
2. Hiai Cygwin Terminal open inla atung a files te na save na folder ah navigate in, hiai dan in: `cd E:\ **enter** DBFILESAVENAMUN **enter**`. CMD command zattheih ahi. Linux te CMD ahi achi uh Cygwin khah :smile:. Aleh, hiai command zangin database files ki split-te join non in: `cat ea_*>esv.db` or `cat la_*>bible.db`. Hiai a sqlite database files te na gawmkik theih aleh, hiai pen Sqlite Browser khat peuhpeuh in open inla, a thute nang mahni pau in kheng leteh. Hiai khah a step poimoh pen ahi.
3. A thute pen na deih dandan a na edit khitchiang in hiai command zang in split non in: `split --bytes=1024k bible.db xa`. Huaizoh **raw** folder sung ah guanglut non. Tu'n Android Studio ah load inla, build and run.

***

### Playstore a upload ut maw?

Na upload ut aleh bel na bawlthak ngai ding ahi. Laisiangthou chih min zang a chuh upload theihlou ding, aziakbel 'double' hong hita ding, banah hiai sourcecode' package min zang a leng upload theilou ding na hihziak in na Bible app bawl amin leh a package minte na khek ngai ding. Playstore a na upload dek chiah na app bawl name and package a kibatpih a om hiam chih check masa di'n chin, a om kei aleh pai mai ding ahi e.

Huai a akibatpih a omlouh na di'n hichia hih ahoih pen di chuh: Android Studio ah New Project bawlthak inla, a package min leh a app min nang deih dandan in khek in. Etsaknadi'n: com.koupau.koupauabible (app/koupau/koupauabible) chihtoh kibang ahi. Hiai te, `**package name leh app name**`, na khek khit aleh chuh adang te ahi bangbang in copy suk leteh le poi kenteh.

***
Hiai atung a te chiang zou nasak ke'h hong [contact](mailto:tglalphualte@gmail.com) in, ka hihtheih dandan in ko'n panpih man leh ko'n panpih sawm di chu.