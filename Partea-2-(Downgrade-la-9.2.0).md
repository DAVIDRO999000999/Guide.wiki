[**Toate** variantele de sysUpdater, *nu* doar PlaiSysUpdater, au o *foarte* mică șansă de a provoca un softbrick, odată ce downgradeul este complet și repornirea dispozitivului este efectuată. Acest lucru va face ca sistemul să pornească direct pe ecranul de eroare Nintendo instruind utilizatorilor să oprească alimentarea cu energie a dispozitivului.] (Https://github.com/Plailect/PlaiSysUpdater/issues/8#issuecomment-218588857)

[Motivul pentru aceasta este necunoscut, dar poate fi prevenită prin efectuarea unui format de sistem *inainte* de downgrade. Se pare că se întâmplă foarte des pe sisteme cu statut de ambasador sau care au instalat DSiWare.] (Https://github.com/Plailect/PlaiSysUpdater/issues/8#issuecomment-218588857)

[Odată ce se întâmplă această eroare, se poate *numai* să fie fixat folosind modul de recuperare (A + R + L + Sus pe D-Pad) pentru a actualiza la cea mai recentă versiune de sistem.] (Https://github.com/Plailect/PlaiSysUpdater/issues/8# issuecomment-218588857)

[În momentul în care acest ghid este scris, cea mai recentă versiune (11.0.0) a blocat complet toate metodele de downgrade a software-ului, iar dacă cineva se confruntă cu această eroare acestea vor fi blocate de orice reducere suplimentară, cu excepția cazului în care folosesc un hardmod.] (Https://github.com/Plailect/PlaiSysUpdater/issues/8#issuecomment-218588857)

---

* Dacă întâlniți această eroare și nu se poate utiliza în modul de recuperare, puteți modifica setările de conectare, atâta timp cât 3DS nu reușește să se conecteze la orice punct de acces (cum ar fi în cazul în care punctul de a fi în afara intervalului). *

Această versiune a PlaiSysUpdater (care este compatibilă cu sistemele> 9.2.0) utilizează un exploit instabil, de asta poate dura mai multe incercari doar pentru a încărca lista de butoane și ce fac.

În cazul în care se blochează PlaiSysUpdater în orice moment în timpul downgradeului (care se poate întâmpla ocazional), aveți posibilitatea să opriți sistemul ținând apăsat butonul de alimentare. Vei fi lăsat cu ceea ce se numește "downgrade parțial" sau "parțial", care poate fi recuperat.

Cu toate că un sistem parțial degradat poate arăta ca 9.2.0 versiunea de sistem, nu ați terminat. Trebuie să reporniți de la început și de downgrade a doua oară pentru a instala orice fișiere care nu au fost instalate. Browserhax va lucra pentru retrogradează parțială atâta timp cât utilizați versiunea recomandată de PlaiSysUpdater.

**TREBUIE downgrade cu pachetul corect pentru consola / regiunea dvs. sau vă veți strica consola.**

**Dacă sunteți pe versiunea 11.0.0, trebuie să fi folosit o retrogradare hardmod pentru a finaliza cu succes această parte.**

#### Prezentare generală a etapelor

3DS are doua procesoare integrate diferite, ARM9 și ARM11. Procesorul ARM11 este ceea ce se execută toate jocuri și aplicații care au nevoie de mult RAM, în timp ce ARM9 se ocupă de principalele caracteristici de securitate, cum ar fi gestionarea cheilor criptografie și verificarea semnăturilor.

În obținerea accesului la Homebrew Launcher, am încălcat cu succes stratul exterior al [sistemului de securitate al 3DS-ului] (https://smealum.github.io/3ds/32c3/#/19), al userland ARM11. Acest lucru înseamnă că putem opera acum cu aceleași privilegii ca și orice alt joc obișnuit sau aplicație. Hai să o luăm în continuare.

Ultimele nuclee ARM9 exploata lucrări similare fără a instala suplimentar pași sau hardware a fost patch-uri cu eliberarea de 9.3.0, ceea ce înseamnă că, pentru ca noi să obținem cele mai înalte niveluri de acces, care permit instalarea arm9loaderhax, noi trebuie să facem downgrade la o versiune mai jos de 9.3.0.

În acest caz, vom profita de un exploit de nucleu ARM11, poreclit ["svchax"] (https://github.com/aliaspider/svchax), pentru a obține capacitatea de a instala și titluri de sisteme de dezinstalate, care sunt componente ale sistemului de operare. Acest lucru ne permite să dezinstalați versiunile curente din titlu de sistem și să le înlocuiască cu cele mai mari pentru a redeschide exploatarea fixate anterior, cum ar fi <kernel 9.2.0 ARM9 exploit.

Pentru o explicație mai detaliată a securității 3DS, a se vedea [acest] (http://yifan.lu/2016/04/06/the-3ds-cryptosystem/) post pe blog de [yifanlu] (https://github.com/yifanlu/).
#### De ce ai nevoie

* Homebrew Launcher și un entrypoint instalat (ca menuhax)
* Ultima versiune de [PlaiSysUpdater](https://github.com/Plailect/PlaiSysUpdater/releases/)
* Ultima versiune de [EmuNAND9](https://github.com/d0k3/EmuNAND9/releases)
* Versiunea 9.2.0 stock pentru modelul dvs. de 3DS si regiunea:
 +    [New 3DS 9.2.0 - EUR](https://mega.nz/#!F4U32b4B!tPhl3G0HEmzg5Pd5zQ29ndf1icQqU_LBoogygSL13EY
) ([Mirror](https://drive.google.com/open?id=0BzPfvjeuhqoDOWpMTWdybzF3TUU))    
 +    [New 3DS 9.2.0 - JPN](https://mega.nz/#!VxcF3TIK!Bm5LgFxo5V4Nepe9ZlWnx7bichE1V7p7pR_HqwimU5M
) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDU2plUWwxa2gtV0E/view?usp=sharing))    
 +    [New 3DS 9.2.0 - USA](https://mega.nz/#!gslWiIoK!SF7uFk9rzWTK6oitCDoeAdvphcCzhKWsnTAMXw7zwOU
) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDbEV2aTRjb1oxekE/view?usp=sharing))        
~    
 +    [Old 3DS sau 2DS 9.2.0 - EUR](https://mega.nz/#!xh0wCRYQ!AaxVlej5jG4YPthojiI403alEtYfrkqq4FfdTy10EcU
) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDT0oxaGxPSmJ5Rlk/view?usp=sharing))    
 +    [Old 3DS sau 2DS 9.2.0 - JPN](https://mega.nz/#!dxMUgTDL!sWvpVP4yWL_H66sOMG9VCJh3xMGG0_GgaX22gTpRE24
) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDNnNrXzh4UlFPNzQ/view?usp=sharing))    
 +    [Old 3DS sau 2DS 9.2.0 - USA](https://mega.nz/#!VsMTFDIR!-TfpWoCcCNEky-EfWHFDb1Cf6Ob0VJL0oF01J2YD2Cs) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDRVY4YWVsMjVqTkU/view?usp=sharing))

#### Instrucțiuni

**Dacă ești deja pe 9.2.0-20, sari la pasul 22.**

1. **Acum este un moment bun pentru a folosi un [save manager](https://github.com/meladroit/svdt/releases) pentru a face o copie de rezervă la orice salvări (în caz că ceva nu merge bine)**
1. Copie folderul `3ds` din arhiva PlaiSysUpdater la rădăcina cardului SD
2. Copie folderul `3ds` din arhiva EmuNAND9 la rădăcina cardului SD
2. Șterge orice folder numit `updates` dacă există
3. Copie folderul `updates` din arhiva cu 9.2.0 la rădăcina cardului SD
4. Scoate cardul SD și pune-l în 3DS
5. Deschide Homebrew Launcher-ul (dacă ai urmărit ultima parte, poți face asta ținând D-Pad jos la pornire)    
**Dacă folosești supermysterychunkhax sau smashbroshax ca o cale de intrare, ar trebui să deschizi orice aplicație (ca menuhax_manager) și apoi să o închizi Homebrew Launcher (care va repara memoria folosită de joc). Dacă nu faceți asta, svchax nu va funcționa corect.**
6. Deschide PlaiSysUpdater
7. Dacă nu vezi o listă de butoane, închide 3DS-ul folosind butonul de putere și dute înapoi la pasul 7 (asta poate lua multe încercări)
8. Dacă vezi lista de butoane, continua
9. Apasă Y pentru a face downgrade la 9.2.0
7. Dacă ești blocat pe "HAX INIT", închide 3DS-ul folosind butonul de putere și re-încearca (asta poate lua multe încercări)
10. Așteaptă; nu apăsa nimic chiar dacă apare ca și cum s-ar fi blocatt
10. Dacă, după 30 de secunde, este tot blocat, este sigur să închizi consola și să mai încerci odată
11. Dacă primești o eroare înainte de instalare, închide 3DS-ul folosind butonul de putere și încearca din nou (asta poate lua multe încercări)
12. Dacă primești o eroare în mijlocul instalării, urmărește instrucțiunile de la început pentru un partial downgrade
13. Dacă te blocezi la "Rebooting in 10 seconds" pentru mai mult de 10 secunde, poți să închizi 3DS-ul folosind butonul de putere
14. Dacă primești un ecran negru după downgrade, [încearcă asta](https://github.com/Plailect/Guide/wiki/Troubleshooting#ts_sys_down)
14. Când a reușit să pornești, schimbăți tema în altceva, apoi schimb-o înapoi pentru a șterge vechea versiune de menuhax
14. Reinstalează menuhax folosind browserhax și HomeBrew Launcher (nu trebuie să reconfigurezi, doar apasă install în menuhax_manager)
15. Verifica setările de sistem, ar trebui să fi pe 9.2.0
16. Lansează Homebrew Launcher folosind calea de intrare aleasă (ca menuhax)
17. Deschide EmuNAND9 **(Asta poate lua câteva încercări)**
18. Du-te la EmuNAND Manager Options, apoi backup SysNAND to `sysNAND.bin`
20. Apasă Select pe meniul principal pentru a putea scoate cardul SD în siguranță
21. Pune cardul SD în calculator, apoi copie `sysNAND.bin` și `sysNAND.bin.sha` la o locație sigură; fă copii de rezervă în mai multe locații; aceste copii de rezervă te vor salva de la un brick în viitor **(copia de rezervă ar trebui să fie una dintre [aceste](https://github.com/Plailect/Guide/wiki/NAND-Size) mărimi; dacă nu este așa, ar trebui să îl ștergi și să faci altul!)**
22. Poți să ștergi `sysNAND.bin` și `sysNAND.bin.sha` de pe cardul SD după ce l-ai copiat
23. Pune cardul înapoi în 3DS, apasă Start pentru a restarta
