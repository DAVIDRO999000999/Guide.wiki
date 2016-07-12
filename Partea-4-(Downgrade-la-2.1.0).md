**Dacă te-ai blocat cumva pe 2.1.0, citiți toate informațiile privind [asta](https://github.com/DAVIDRO999000999/Guide/wiki/3DS-Stuck-(2.1.0-Without-Functional-Browser)) pagina înainte de a încerca ceva. S-ar putea să te salveze de la un softbrick! **

OTP-ul este o regiune de memorie unica din care sunt derivate chei unice pentru fiecare consolă, dar metoda nu este cunoscută incă.

OTP este o cerință de a utiliza arm9loaderhax, care devine, printre altele, rata de 100% de boot, viteza de boot RedNAND aproape la fel de rapid ca SysNAND regulat (folosind ceva de genul Luma3DS), si acces foarte rapid la ARM9. In viitor, acest lucru va permite rularea a lucruri ca Decrypt9 să te salvezi de la un brick fără hardmod și alte programe bazate pe arm9loaderhax.

De la versiunea 3.0, OTP este blocat devreme în pornirea SysNAND. Există un exploit doar pe New3DS, care funcționează pe 9.6, dar este nevoie de hardware suplimentar. Soluția pe care o folosim este de a retrograda RedNAND (pentru a ne asigura că nu facem downgrade parțial) la 2.1, apoi flash RedNAND la sysNAND pentru a obține OTP.

Dacă aveți un EmuNAND existent, aveți posibilitatea să urmați această parte fără a comuta la RedNAND urmând toți pașii RedNAND ca și în cazul în care au spus EmuNAND.

Mai multe informații [aici] (https://github.com/DAVIDRO999000999/Guide/wiki/OTP-Info) și [aici] (https://3dbrew.org/wiki/OTP_Registers).

**RedNAND SecureInfo_A dvs. trebuie să fie la fel ca SecureInfo_A de pe SysNAND sau veți avea softbrick. Dacă ați modificat regiunea RedNAND sau ați făcut o modificare la SecureInfo_A, să creați un nou RedNAND sau veți avea softbrick.**

**TREBUIE downgrade cu pachetul corect pentru regiunea dvs. consolă sau veți avea brick.**

*Dacă utilizați ReiNand, trebuie să utilizați cea mai recentă versiune (v4.1 sau mai sus) sau va fi în imposibilitatea de a retrograda NATIVE_FIRM pe EmuNAND / RedNAND și PlaiSysUpdater va eșua 100% din timp.*

#### Prezentare generală a etapelor

În această secțiune, vom fi face downgrade la 2.1.0, în scopul de a beneficia de o supraveghere în 2.1.0 în scopul extragerii [OTP] (https://github.com/DAVIDRO999000999/Guide/wiki/OTP- info) unic pentru fiecare consola. Acest fișier de OTP este necesar pentru a instala arm9loaderhax, și **nu** poate fi partajat cu alte console.

Acest lucru este realizat prin a face copii de siguranță ale ambelor RedNAND și SysNAND, apoi pregătindu-le pentru downgrade. Ne pregătim pentru downgrade prin punerea a toate fișierele pentru diverse aplicații necesare pe cardul SD (inclusiv prin injectare FBI, care este un program de instalare pentru aplicații în format CIA), apoi formatarea RedNAND.

Noi folosim RedNAND pentru procedura actuala a retrogradării, mai degrabă decât SysNAND, pentru că, dacă ceva se instalează în mod abuziv sau nu merge bine, atunci suntem lăsați cu un RedNAND stricat (care poate fi mai ușor de restaurat decât SysNAND), mai degrabă decât să fie lăsat cu un SysNAND stricat, care ar fi o caramida (consola nefuncțională).

Înainte de a face downgrade la RedNAND, îl vom formata mai întâi de două ori (după efectuarea unei copii de rezervă). Formatarea în sine se face pentru a evita orice conflict cu titluri de utilizator instalate și de a crește și mai mult siguranța procesului.

Motivul pentru care am formatat de doua ori, mai degrabă decât doar o dată, se datorează faptului că RedNAND și SysNAND sunt determinate să fie legate în cazul în care ambele au fost formatate același număr de ori (de la crearea RedNAND).

În cazul în care cei mai mulți utilizatori, din moment ce ai formatat SysNAND în partea 3, formatarea RedNAND va aduce contorul de format pentru fiecare NAND la 1 format care le va reconecta și a le determina să citească din aceleași foldere de card SD. În testele noastre, NAND-urile se comportă ciudat legate în timpul procesului de retrogradare la 2.1.0, și din cauza acestui fapt formatat RedNAND a doua oară pentru a le deconecta din nou.

Odată ce am terminat cu pregătirile, RedNAND este apoi retrogradat la Old 3DS 2.1.0. Noi folosim apoi OTPHelper, un instrument la îndemână încă o dată creată de [d0k3] (https://github.com/d0k3/), pentru a face restul de configurare 2.1.0 rulând un singur clic.

Această configurare verifică mai întâi pentru a vedea dacă consola este un nou 3DS, iar în cazul în care constată una se aplică niște pași unbricking (swapping un NAND header și fixare tipuri de criptare) pentru a permite un New3DS să ruleze un firmware de O3DS (deoarece New 3DS a fost livrat cu firmware-ul 8.1.0).

După această verificare a New 3DS, ea apoi (pe toate consolele) verifică hash-uri de aplicare, în RedNAND pentru a se asigura că downgrade-ul 2.1.0 s-a finalizat cu succes înainte de a copia RedNAND-ul nostru de SysNAND. Ea apoi face unele controale finale pentru a se asigura că tot sa terminat cu suces, atunci vă permite să reporniți.

La pornirea 2.1.0, folosim un nucleu ARM9 bazat pe un browser exploit ([ "2xrsa"] (https://github.com/b1l1s/2xrsa) de [Bilis] (https://github.com/b1l1s)) să pornim OTPHelper și să d-ăm dump la OTP înainte de a restabili SysNAND noastre de rezervă pentru a merge înapoi la 9.2.0.

#### De ce ai nevoie

* Un RedNAND funcțional și CFW (ar trebui să ai asta dacă ai urmat Partea 3)
* Cea mai nouă versiune de [Decrypt9WIP](https://github.com/d0k3/Decrypt9WIP/releases/)
* Cea mai nouă versiune de [PlaiSysUpdater](https://github.com/Plailect/PlaiSysUpdater/releases/)
* Cea mai nouă versiune de [TinyFormat](https://github.com/javimadgit/TinyFormat/releases)
* Cea mai nouă versiune de [OTPHelper](https://github.com/d0k3/OTPHelper/releases/)
* Cea mai nouă versiune de [FBI](https://github.com/Steveice10/FBI/releases/)
* Cea mai nouă versiune de [Universal Inject Generator](https://github.com/d0k3/Universal-Inject-Generator/archive/master.zip)
* 2.1.0 Stock pentru modelul de 3DS și regiunea:
 +    [New 3DS / Old 3DS or 2DS 2.1.0 - EUR](https://mega.nz/#!MhcxXJKA!xcx62RvFiu7oKzCveqxUlDX1icv9UI-7BB1MoiWfn-Q) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDajdOM1QyQlhjRUk/view?usp=sharing))    
 +    [New 3DS / Old 3DS or 2DS 2.1.0 - JPN](https://mega.nz/#!Ix9Fnb6Q!33ujhZnFLL48aY6mE_jEXuMFtCB7cugdg1eRH1geK94) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDYzBIckVEcW5IcW8/view?usp=sharing))   
 +    [New 3DS / Old 3DS or 2DS 2.1.0 - USA](https://mega.nz/#!EpExwB6K!jfMSznN3_aT14N7LyM_BDBonBQz0mQTs0fx5pURoneU) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDWWtBODVzQWxpZ3c/view?usp=sharing))    

#### Instrucțiuni

##### Secțiunea I - Muncă de Pregătire

1. **Acum este un moment bun să folosești un [save manager](https://github.com/meladroit/svdt/releases) pentru a face o copie de rezervă la orice salvări (fă pașii 10 - 18 apoi instalează [hblauncher_loader](https://github.com/yellows8/hblauncher_loader/releases) CIA) (în caz că ceva nu merge ca la plan)**
1. Copie folderul `OTPHelper` din arhiva OTPHelper și folderul `Decrypt9WIP` din arhiva Decrypt9 în folderul `/3ds/` pe cardul SD
2. Copie `PlaiSysUpdater.cia` din arhiva PlaiSysUpdater, `TinyFormat.cia` din arhiva TinyFormat, și `arm11.bin` și `arm9.bin` din arhiva OTPHelper la rădăcina cardului SD
18. Pune cardul SD în 3DS, apoi pornește RedNAND cu orice CFW (dacă ai urmărit Partea 3, poți să faci asta folosind Luma3DS din Homebrew Launcher)
11. **FI SIGUR CĂ EȘTI ÎN RedNAND (DACĂ AI URMĂRIT PARTEA 3, FI SIGUR CĂ VEZI "EMU" ÎN FAȚA VERSIUNI)**
10. Fă update la **RedNAND** dacă nu este deja (**NU INTRA ÎN SD CARD MANAGMENT / IEȘI DIN SYSTEM SETTINGS DEOARECE ASTA TE VA PUNE ÎNAPOI ÎN SYSNAND**)		
12. Restartează în SysNAND
3. **Fi sigur că ai internetul pornit (nu a fost închis din SysNAND home menu settings)**
2. Intră în Homebrew Launcher pe SysNAND prin calea preferată
11. Deschide Decrypt9 **(Asta poate lua câteva încercări)**, apoi du-te la "EmuNAND Options", apoi "Miscellaneous...", apoi selectează "Health & Safety Dump" pentru a da dump la Health & Safety într-un fișier numit `hs.app` **(Poți folosi sus, jos / stânga, dreapta pentru a schimba numele)**
12. Apasă Select pentru a ejecta cardul SD, apoi pune-l în calculator
13. Extractează Universal Inject Generator, apoi copie `hs.app` de pe cardul SD și `FBI.cia` din arhiva FBI în folderul `input` 
14. Dublu Click `go.bat` *(sau execută `go.sh` cu Terminal pe Linux, sau double click `Mac_inject_launcher.app` pe Mac)*
15. Copie `FBI_inject_with_banner.app` la rădăcina cardului SD și introdu cardul SD în 3DS.
16. Apasă B pe Decrypt9, apoi du-te la "EmuNAND Options", apoi "Miscellaneous...", și selectează opțiunea "Health & Safety Inject"
17. Apasă jos odată pentru a selecta `FBI_inject_with_banner.app`, apoi apasă A și confirmă pentru a injecta
18. Du-te la meniul principal, apoi apasă Start pentru a restarta

##### Secțiunea II - Copii de rezervă NAND

19. Intră în Homebrew Launcher pe SysNAND folosind calea preferată
20. Deschide OTPHelper (asta poate lua câteva încercări)
21. Du-te la "NAND Backup & Restore"
19. Fă o Copie de rezervă la EmuNAND în `emuNAND_original.bin` **(poți să folosești Sus și Jos / Stânga și Dreapta pentru a schimba numele)**
29. Fă o Copie de rezervă la SysNAND în `sysNAND_original.bin`
7. Apasă Select pe meniul principal pentru a ejecta cardul SD
8. Pune cardul SD în calculator, apoi copie `sysNAND_original.bin`, `emuNAND_original.bin`, `sysNAND_original.bin.sha`, și `emuNAND_original.bin.sha` într-un folder sigur pe calculator, îți vor trebui mai târziu **(Copiile de rezervă ar trebui să fie una dintre aceste [mărimi](https://github.com/DAVIDRO999000999/Guide/wiki/NAND-Size); dacă nu sunt, ar trebui să le ștergi și să faci altele!)**
9. Șterge `emuNAND_original.bin` de pe cardul SD
9. Dacă ai un card SD mic și îți trebuie spațiu, șterge și `sysNAND_original.bin` de pe cardul SD

##### Section III - Preparați RedNAND

18. Pune cardul SD card înapoi în 3DS, apasă Start și dreapta în același timp pentru a restarta, apoi pornește 3DS-ul în RedNAND folosind orice CFW(dacă ai urmărit Partea 3, poți să faci asta folosind Luma3DS din Homebrew Launcher)
19. Lansează Health and Safety (care este acum FBI) pe RedNAND
20. Navigează la SD apoi `TinyFormat.cia` și apasă A pentru a instala TinyFormat
21. Apasă home pentru a ieși din FBI, apoi lansează TinyFormat folosind iconița de pe home menu
7. Apasă Y pentru a formata **RedNAND**
8. Restartează înapoi în RedNAND și completează setup-ul inițial *fară* a intra un Nintendo Network ID
  + Fii răbdător, aceasta pornire după formatare a fost raportată să ia chiar și doua minute!
9. **Repetă pașii 1-6, asta nu este opțional (în alte cuvinte trebuie să folosești TinyFormat pe RedNAND de două ori - dacă nu faci asta, ai o șansă **mult** mai mare să ai un softbrick)**
10. Șterge orice modificări TWL_FIRM sau PlaiSysUpdater va da o eroare      
(dacă nu ai idee ce este asta, nu te gândi; cei mai mulți utilizatori nu trebuie să facă asta)    
    + Pentru a face asta folosește [3DNUS](https://github.com/zoltx23/3DNUS/releases) pentru a descarcă TWL_FIRM stock sub formă de cia, apoi instalează-l
    + New 3DS TWL_FIRM Title ID: `0004013820000102`
    + Old 3DS / 2DS TWL_FIRM Title ID: `0004013800000102`
19. Lansează Health and Safety (care este acum FBI)
20. Navigează până la SD, apoi `PlaiSysUpdater.cia` și apasă A pentru a instala

##### Section IV - Downgrade
26. Restartează în SysNAND, apoi intră în Homebrew Launcher folosind calea preferată
27. Deschide OTPHelper, apoi du-te la "NAND Backup and Restore", și selectează "EmuNAND Backup"
28. Fă o copie de rezervă la RedNAND cu numele `emuNAND_formatted.bin`
29. Apasă Select pe meniul principal pentru a ejecta cardul SD
23. Pune cardul SD în calculator, apoi copie `emuNAND_formatted.bin` și `emuNAND_formatted.bin.sha` într-o locație sigură
24. Șterge orice folder numit `updates` de pe cardul SD care poate să fi rămas de la un downgrade sau update
25. Copie folderul `updates` din arhiva 2.1.0 firmware la rădăcina cardului SD
27. Pune cardul SD înapoi în 3DS, apasă Start și dreapta în același timp pentru a restarta, apoi pornește 3DS-ul în RedNAND folosind orice CFW
28. Deschide PlaiSysUpdater **pe RedNAND**
29. Apasă X pentru a face downgrade la RedNAND la versiunea 2.1.0    
  + **Dacă ai o eroare în timpul downgrade-ului care se referă la NFIRM, fii sigur că ai citit toate informațiile deasupra "Prezentare generală a etapelor" și ai făcut toate instrucțiunile**
30. Dacă ai orice eroare în timpul downgrade-ului, dă restore la copia de rezervă RedNAND din `emuNAND_formatted.bin` folosind OTPHelper prin Homebrew Menu pe SysNAND. Dupaia, poți să re-încerci downgrade-ul pe RedNAND, dând restore în caz de eroare până merge. *Acest proces de downgrade poate lua multe încercări!*     
31. **RedNAND va fi stricat din cauza downgrade-ului pe New 3DS (nu pe Old 3DS), dar nu vei putea să intri oricum deoarece nici un CFW curent nu suportă un RedNAND de 2.1.0 (un ecran negru când încerci să intri în RedNAND este noraml)**
32. Restartează în SysNAND, apoi intră în Homebrew Launcher folosind calea de intrare preferată
33. Deschide OTPHelper
33. Selectează "One Click Setup" și confirmă (nu îți trebuie o copie de rezervă dacă te întreabă, dar ar trebui să verifici că ai copiat o copie de rezervă pe calculator deoarece **vei** avea nevoie de ea mai târziu). Asta poate lua mult timp.         
**(Dacă nu merge sau îți dă o eroare nu continua sau poți să faci un softbrick; ar trebui [să urmezi această pagina](https://github.com/DAVIDRO999000999/Guide/wiki/Troubleshooting#ts_otphelper_verify_fail))**
35. Roagăte la orice Zeu în care crezi că merge
36. Restartează
37. Dacă vezi un ecran negru, încearcă să pornești fără un card SD și să îl pui înapoi cand vezi ecranul principal. Dacă asta nu merge, [poți încerca asta](https://github.com/DAVIDRO999000999/Guide/wiki/Troubleshooting#ts_sys_down)

*(Pe 2DS la 2.1.0, ecranul fiind întins este ok)*

**Au fost câteva raporturi că un New 3DS pe 2.1.0 lăsat în sleep mode pentru mult timp a cauzat o cărămidă cu două ecrane. Din cauza asta, ar trebui să eviți să lași 3DS-ul în sleep mode și să completezi Partea V cât de repede posibil.**
