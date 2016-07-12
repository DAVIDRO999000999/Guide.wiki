Această secțiune este pentru cei care vor să își schimbe regiunea.

**Trebuie să fi completat Partea 5 și să ai instalat arm9loaderhax pentru a face asta.**

**Ar TREBUI să ai o copie de rezervă NAND pentru arm9loaderhax care știi că merge (ca `sysNAND-A9LHAX.bin`) în caz că ceva dă greș.**

*Pentru ca eShopul să meargă (doar Old 3DS, New 3DS nu poate acesa eShop după region change), trebuie [să ștergi contul de eShop](http://en-americas-support.nintendo.com/app/answers/detail/a_id/74/~/how-to-delete-a-nintendo-eshop-account) înainte de a începe apoi dă format la sistem după ce ai completat toți pașii. Apoi trebuie să creezi un cont eShop nou. Vei pierde toate datele tale Jocuri, DLC, teme, și salvări (doar dacă nu faci o copie de rezervă cu [JK Save Manager](https://gbatemp.net/threads/413143/)).*
Notează că region change-ul este înca nou și poate cauza probleme.

**Region changing este aproape nefolositor deoarece Luma3DS acum suportă jocuri din altă regiune și [title region emulation](https://github.com/AuroraWright/Luma3DS/wiki/Options-and-usage) individual.**

#### De ce ai nevoie

* Ultima versiune de [sysUpdater](https://github.com/profi200/sysUpdater/releases)
* Ultima versiune de [FBI](https://github.com/Steveice10/FBI/releases)
* Ultima versiune de [GodMode9](https://github.com/d0k3/GodMode9/releases/)
* Fișierul cu 9.2.0 pentru modelul și regiunea consolei:    
**Notează că packurile pentru N3DS nu sunt la fel ca cele din Partea 2**
 +    [New 3DS 9.2.0 (Region Change) - EUR](https://mega.nz/#!Rg8XlZaR!-q7Xe_GHyt2MEWrLzKc3rxY2fE47QMFk-VN_3PE5i4w) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDSDdEY1d1Zkg3eDg/view?usp=sharing))    
 +    [New 3DS 9.2.0 (Region Change) - JPN](https://mega.nz/#!x0c3CKBA!zJCScD9i_pVyu3s35N8ap4nLLC6M0GmDyz_VdNunGms) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDTHlWNmlKaFRBM2s/view?usp=sharing))    
 +    [New 3DS 9.2.0 (Region Change) - USA](https://mega.nz/#!1oc0XASa!kAeUYyKEKFwdnE31c2hNHjvavSkE5HThDNLpMqXHH4o) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDUURZUmc2d0VSVW8/view?usp=sharing))    
 ~
 +    [Old 3DS sau 2DS 9.2.0 - EUR](https://mega.nz/#!xh0wCRYQ!AaxVlej5jG4YPthojiI403alEtYfrkqq4FfdTy10EcU
) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDT0oxaGxPSmJ5Rlk/view?usp=sharing))    
 +    [Old 3DS sau 2DS 9.2.0 - JPN](https://mega.nz/#!dxMUgTDL!sWvpVP4yWL_H66sOMG9VCJh3xMGG0_GgaX22gTpRE24
) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDNnNrXzh4UlFPNzQ/view?usp=sharing))    
 +    [Old 3DS sau 2DS 9.2.0 - USA](https://mega.nz/#!VsMTFDIR!-TfpWoCcCNEky-EfWHFDb1Cf6Ob0VJL0oF01J2YD2Cs) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDRVY4YWVsMjVqTkU/view?usp=sharing))    

#### Instrucțiuni

**Unele console au `SecureInfo_B` în loc de `SecureInfo_A`; este ok să folosești `SecureInfo_B` pentru pașii care sunt legați de `SecureInfo_A`.**    

1. Copie `GodMode9.bin` din arhiva GodMode9 în `/luma/payloads` pe cardul SD
1. Renumește `GodMode9.bin` în folderul `/luma/payloads` în `up_GodMode9.bin`
1. Copie `sysUpdater.cia` din arhvia sysUpdater la rădăcina cardului SD
1. Copie `FBI.cia` din arhiva FBI la rădăcina cardului SD
2. Șterge orice folder `updates` de pe cardul SD dacă este unul
3. Copie folderul `updates` din arhiva cu 9.2.0 la rădăcina cardului SD
4. Ejectează cardul SD și pune-l înapoi în 3DS
5. Folosește FBI pentru a instala `sysUpdater.cia` și `FBI.cia`
6. Du-te înapoi la home menu și pornește sysUpdater
7. Apasă Y pentru a face downgrade la versiunea pe care o vrei
11. Dacă primești o eroare înainte de instalare, închide 3DS-ul și încearcă din nou (asta poate lua multe încercări)
13. Dacă te blochezi la "Rebooting in 10 seconds" pentru mai mult de 10 secunde, este sigur să îți închizi 3DS-ul folosind butonul de putere
5. Pornește în arm9loaderhax GodMode9 ținând D-Pad sus la pornire  
**(Fi FOARTE atent cu scula asta, poți să faci brick cu ea, chiar și cu arm9loaderhax instalat!)**
14. Navigează la `SYSNAND CTRNAND` -> `rw` -> `sys`
15. Apasă Y pe `SecureInfo_A` pentru a copia fișierul
16. Apasă Y pentru a da paste la copie `SecureInfo_A`
17. Selectează "Copy path(s)"
18. Apasă A pentru a de-bloca SysNAND writing, apoi confirmă prin apăsarea butoanelor
20. Folosește D-Padul pentru a renumi fișierul în `SecureInfo_C`, apăsând A când ai terminat (dă overwrite la orice `SecureInfo_C`)
18. Dă scroll la `SecureInfo_C` la care ai dat paste
21. Apasă A pe `SecureInfo_C` apoi selectează "Show in Hexeditor"
22. Apasă A pentru a continua
23. Apasă A pentru a intra în edit mode
11. Du-te la începutul liniei 00000100 și apasă A pe ea
12. Ține A apăsat cât apeși Sus sau Jos pe D-Pad pentru a edita numărul
13. Schimbă prima pereche de numere 00000100 la perechea care corespunde cu *regiunea la care vrei să fi schimbat*:
    - "00" : JPN
    - "01" : USA
    - "02" : EUR
13. Apasă B pentru a ieși din edit mode, apasă B din nou pentru a te întoarce la folder
19. Ar trebui să vezi un `SecureInfo_A` și un `SecureInfo_C` dacă totul a mers cum trebuie. (`SecureInfo_C` este folosit în locul a `SecureInfo_A` când folosești Luma3DS dacă detectează fișierul la pornire)
16. Apasă Start pentru a reporni
11. Lansează FBI
12. Navigează la "Titles"

Dă scroll până ajungi la cele roșii. Acestea sunt titlurile instalate pe memoria flash internă, nu cardul SD. Mult, dar nu toate, din acestea vor avea un "Product Code" la vârful ecranului.

**Orice titlu care nu are un "Product Code", sau are Product Codeul "CTR-P-CTAP" ar trebui să fie ignorat pentru următoarele instrucțiuni!**

Uităte la lista asta și alege cea DINAINTE de a schimba regiunea.

+ "E" : USA
+ "J" : JPN
+ "P" : EUR

Folosește meniul FBI pentru a șterge orice titlu care se *termină* în litera corespondentă cu regiunea dinainte de a face schimbarea. Asta va șterge orice programe de sistem făcute pentru regiunea anterioară care vor cauză probleme dacă lăsate instalate.

**Ține minte că orice titlu de sistem roșu care nu are un Product Code, sau are Product Codeul "CTR-P-CTAP" (chiar dacă se termină în "P") ar trebui să fie ignorate!**

Acum poți face update la cea mai nouă versiune

Dacă ai buguri ciudate (dacă ai probleme cu Super Smash Bros sau Monster Hunter 4 pe O3DS), ar trebui să faci o copie de rezervă SysNAND, apoi o copie de rezervă la cardul SD, și să faci un format de sistem.

*Pentru ca eShopul să fie funcțional (doar pe Old 3DS, New 3DS nu poate acesa eShop după region change), trebuia să fi [șters contul eShop](http://en-americas-support.nintendo.com/app/answers/detail/a_id/74/~/how-to-delete-a-nintendo-eshop-account) înainte de a începe formatul acum că ai completat toți pașii. Apoi trebuie să faci un cont eShop nou. Îți vei pierde toate datele ca jocuri, DLC, teme, și salvări (doar dacă nu le faci o copie de rezervă cu [JK Save Manager](https://gbatemp.net/threads/413143/)).*
