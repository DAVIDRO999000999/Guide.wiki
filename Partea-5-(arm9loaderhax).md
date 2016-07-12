**Nu poți folosi OTP de la altă consolă sau vei avea un softbrick GARANTAT.**

Ultimul pas al acestui ghid este să instalăm arm9loaderhax și să setam Luma3DS așa în cât să ruleze milisecunde în pornire. Asta este reușit folosind SafeA9LHInstaller de [AuroraWright](https://github.com/AuroraWright/).

Asta va folosi [Forkul făcut de AuroraWright](https://github.com/AuroraWright/arm9loaderhax) de arm9loaderhax.

Acest ghid folosește "Updated SysNAND" mode, în care copiem RedNAND la SysNAND (pentru a păstra jocuri și altele) și instalăm arm9loaderhax pentru a avea SysNAND hax permanent fără RedNAND.

O să și setăm abilitatea de a lansa diferite payloaduri folosind arm9loaderhax, dândune ablitatea de a repara un brick pe SysNAND.

#### Prezentare generală a etapelor

În această secțiune, vom merge prin procesul care toți ceilalți pași ne au ajutat să ajungem la: instalând arm9loaderhax.

Aceast exploit este aproape cel mai bun tip posibil deoarece este instalabil permanent în NAND, și rulează înainte de restul sistemului, cea ce înseamnă că nu doar functionează pe **toate** versiunile odată ce este instalat, dar ne poate ajuta și în cazul unui softbrick.

Fișierul `arm9loaderhax.bin` este fișierul lansat de arm9loaderhax după ce este încărcat de pe NAND, și poate fi orice payload ARM9 valid. Acest fișier poate fi înlocuit la orice timp, deși Luma3DS ne lasă să lansăm alte payloaduri prin ținerea butoanelor configurate la pornire(ca menuhax doar că de vro **100x** mai rapid).

În acest caz, folosim Luma3DS de [AuroraWright](https://github.com/AuroraWright/) pentru a porni un SysNAND patchuit direct, cea ce înseamnă că nu ne mai trebuie RedNAND, și simplifică folosirea 3DS-ului și salvează spațiu deoarece ștergem RedNAND la final.

Odată ce arm9loaderhax este instalat și Luma3DS este setat cu setările corecte, facem o copie de rezervă la cardul SD și îl formatăm folosind EmuNAND9 pentru a șterge, acum învechit RedNAND și să recăpătăm spațiul SD folosit.

În acest proces, noi instalăm și porgrame ca **FBI** *(instalează fișiere CIA)*, **Luma3DS Updater** *(ne ajută să facem update la CFW ușor)*, **Decrypt9** *(Ne ajută să reparăm un 3DS stricat și multe altele)*, **Hourglass9** *(o versiune mai minimalistică a Decrypt9)*, și **EmuNAND9** *(ne ajută cu RedNAND)*.

arm9loaderhax screeninit deschide ecranul înainte de a da control la arm9loaderhax.bin (fiind sigur că merge cu toate fișierele arm9loaderhax.bin), dar noscreeninit arm9loaderhax nu face asta (dând voie la arm9loaderhax.bin să controleze chestii ca lumina la pornire). Poți să folosești oricare.

#### De ce ai nevoie

* [data_input**_v2**.zip](https://mega.nz/#!RwUDVL5T!65gKJHAAVFk3R0jCA7zRFC5q5QTsL5CLoRUoqhET-WI) ([mirror](https://drive.google.com/open?id=0BzPfvjeuhqoDaU53U0MtSHlkTDA))
* [aeskeydb.bin](https://mega.nz/#!lhMnnDRJ!1ss7wJNU6ep02nCzEBHLytZd6he79UAnvq7G9hzL2uk) ([mirror](https://drive.google.com/open?id=0BzPfvjeuhqoDdGRPbzltTzJTRzg))
* Ultima versiune de [arm9loaderhax](https://github.com/AuroraWright/arm9loaderhax/releases)    
   + Vezi paragraphele de mai sus pentru explicații între "screeninit" și "noscreeninit"
* Ultima versiune de [SafeA9LHInstaller](https://github.com/AuroraWright/SafeA9LHInstaller/releases)
* Ultima versiune de [hblauncher_loader](https://github.com/yellows8/hblauncher_loader/releases)
* Ultima versiune de [Luma3DS](https://github.com/AuroraWright/Luma3DS/releases)
* Ultima versiune de [Hourglass9](https://github.com/d0k3/Hourglass9/releases)
* Ultima versiune de [EmuNAND9](https://github.com/d0k3/EmuNAND9/releases)
* Ultima versiune de [Decrypt9WIP](https://github.com/d0k3/Decrypt9WIP/releases)
* Ultima versiune de [Luma3DS Updater](https://github.com/Hamcha/lumaupdate/releases)
* Ultima versiune de [DspDump](https://github.com/Cruel/DspDump/releases)

#### Instrucțiuni

##### Secțiunea I - Preparații

1. **Copie `emergency_SecureInfo_A`, `emergency_movable.sed`, `emergency_title.db`, `emergency_ticket.db`, `NCSD_header_[o/n]3ds.bin`, și `firm0firm1.xorpad` de la rădăcina cardului SD pe calculatorul dvs.; ele nu înlocuiesc copii de rezervă NAND, dar în caz de copii de rezervă NAND pierdute te pot salva de la pierdere totală a datelor (după ce se mai face un pic de căutări)**
2. Șterge `emergency_SecureInfo_A`, `emergency_movable.sed`, `emergency_title.db`, `emergency_ticket.db`, `NCSD_header_[o/n]3ds.bin`, și `firm0firm1.xorpad` de la rădăcina cardului SD
2. Șterge folderul `EmuNAND9` de la rădăcina cardului SD dacă ai așa un folder
3. Copie folderul `a9lh` din arhiva `data_input_v2.zip` la rădăcina cardului SD
3. Copie `payload_stage1.bin` și `payload_stage2.bin` din arhiva arm9loaderhax în folderul `a9lh` la rădăcina cardului SD
2. Copie `arm11.bin` și `arm9.bin` din arhiva SafeA9LHInstaller la rădăcina cardului SD
3. Copie `hblauncher_loader.cia` din arhiva hblauncher_loader la rădăcina cardului SD
4. Copie `lumaupdate.cia` din arhiva Luma3DS Updater la rădăcina cardului SD
1. Copie `arm9loaderhax.bin` și folderul `luma` din arhiva Luma3DS la rădăcina cardului SD
7. Copie `Hourglass9.bin` din arhiva Hourglass9 în `/luma/payloads/` și renumește `Hourglass9.bin` în `start_Hourglass9.bin`
7. Copie `EmuNAND9.bin` din arhiva EmuNAND9 în `/luma/payloads/` pe cardul SD și renumește `EmuNAND9.bin` în `y_EmuNAND9.bin`
7. Copie `Decrypt9WIP.bin` în folderul `/luma/payloads/` pe cardul SD și renumește `Decrypt9WIP.bin` în `x_Decrypt9WIP.bin`
1. Copie `aeskeydb.bin` la rădăcina cardului SD
2. Copie `DspDump.3dsx` în folderul `/3ds/` pe cardul SD
2. Copie `emuNAND_original.bin` și `emuNAND_original.bin.sha` din Secțiunea II Partea 4 la rădăcina cardului SD

##### Section II - Instalând arm9loaderhax

12. Pune cardul SD înapoi în 3DS-ul dvs.
14. Mergi la `http://dukesrg.github.io/2xrsa.html?arm11.bin` pe 3DS
    + Dacă primești o eroare, [citește asta]
(https://github.com/DAVIDRO999000999/Guide/wiki/Troubleshooting#ts_browser)
    + Dacă vezi un ecran glitchuit, [citește asta](https://github.com/DAVIDRO999000999/Guide/wiki/Troubleshooting#ts_safe_a9lh_screen)
14. Selectează Full Install
15. Instalatorul va instala arm9loaderhax pe 3DS (asta este foarte rapid)
18. După asta, pornirea la un ecran negru este normal (Luma3DS nu poate lansa un NAND de 2.1.0).
18. Copie fișierul specific consolei numit `OTP.bin` din folderul `/a9lh/` de pe cardul SD pe un loc sigur în calulatorul dvs. și în locații online(acest fișier este **EXTREM** de important în caz de un exploit nou)

##### Secțiunea III - Configurând Luma3DS

1. Ține select la pornire pentru a intra în meniul Luma3DS.     
  + Dacă primești un ecran negru, [citește asta]
(https://github.com/DAVIDRO999000999/Guide/wiki/Troubleshooting#ts_sys_a9lh).    
  + Dacă pornești direct în SafeA9LHInstaller, [citește asta](https://github.com/DAVIDRO999000999/Guide/wiki/Troubleshooting#ts_safe_a9lh).
1. Folosește A și D-Padul pentru a porni următoarele opțiuni:    
 + "Autoboot SysNAND"
 + "SysNAND is updated"
 + "Force A9LH detection"
 + "Show current NAND in System Settings"
 + "Show GBA boot screen in patched AGB_FIRM"
2. Dacă folosești un New3DS, *ar trebui* să pornești următoarele opțiuni:
 + "New 3DS CPU" to "Clock+L2(x)" pentru performanță mai bună în jocuri
2. Apasă Start pentru a salva și a restarta
18. După asta, pornind la un ecran negru este normal (Luma3DS nu poate porni un NAND de 2.1.0).

##### Secțiunea IV - Copiiând informațiile RedNAND pe SysNAND

1. Deschide Hourglass9 din arm9loaderhax folosind Start la pornire
1. Du-te la "SysNAND Backup/Restore..."
2. Selectează "SysNAND Restore"
3. Confirmă și dă restore la `emuNAND_original.bin`
4. 3DS-ul ar trebui să poată porni normal din nou.
  + Dacă primești un ecran negru, [citește asta](https://github.com/AuroraWright/Luma3DS/wiki/FAQ-and-Troubleshooting#i-get-a-black-screen-on-boot-with-an-old-3ds-which-has-been-downgraded-from-the-gateway-menu-in-the-past)

##### Secțiunea V - Ștergând RedNAND de pe cardul SD

2. Apasă Select pe meniul principal pentru a scoate cardul SD
4. Șterge `emuNAND_original.bin` și `emuNAND_original.bin.sha` de pe rădăcina cardului SD
3. **Copie toate fișierele de pe cardul SD pe calculator, toate fișierele vor fi șterse în următorul pas**    
(dacă ai urmărit partea 3 a ghidului, poți să ștergi copia de rezervă de acolo - asta o va înlocui)
0. Pune cardul înapoi în 3DS.
2. Ține Y la pornire pentru a lansa EmuNAND9
4. Du-te la "SD Format Options", apoi "Format SD..."
5. Selectează "Format SD (No EmuNAND)"
6. Apasă Select pe meniul principal pentru a ejecta cardul SD
9. Pune cardul SD înapoi în calculator, copie toate fișierele înapoi pe el

##### Secțiunea VI - Terminând Setup-ul

14. Pune cardul SD înapoi în 3DS
15. Încă din EmuNAND9, du-te în EmuNAND Manager Options și fă o copie de rezervă la SysNAND în `sysNAND.bin`
14. Apasă Select pe meniul principal pentru a ejecta cardul SD, apoi pune-l în calculator
17. Renumește `sysNAND.bin` în `sysNAND-A9LHAX.bin`, `sysNAND.bin.sha` `sysNAND-A9LHAX.bin.sha`, și copie ambele la o locație sigură pe calculator; acesta este o copie de rezervă SysNAND conținând arm9loaderhax **(Copia de rezervă ar trebui să fie una dintre [aceste](https://github.com/DAVIDRO999000999/Guide/wiki/Mărimi-NAND) mărimi; dacă nu este așa ar trebui să o ștergi și să faci alta!)**
15. Șterge `sysNAND-A9LHAX.bin` și `sysNAND-A9LHAX.bin.sha` de pe cardul SD
7. Reintrodu cardul SD în 3DS și apasă Start pentru a reporni
6. Fă Update la CFW SysNAND(dacă nu este deja)
8. Deschide Health and Safety (care este acum FBI)
9. Selectează "SD"
9. Navigează la `hblauncher_loader.cia` și apasă A pentru a instala
9. Navigează la `lumaupdate.cia` și apasă A pentru a instala
10. Ieși cu butonul de home
10. Lansează homebrew launcher folosind iconița
12. Selectează "DSP Dump"
13. Apasă Start când ți se zice
14. Restartează!

Dacă totul a mers ca la plan, arm9loaderhax este instalat, RedNAND este acum SysNAND, nu îți va mai trebui RedNAND, acum vei avea un instalator CIA, și vei putea să lansezi Homebrew Launcher folosind o iconiță. 3DS-ul acum va porni direct în CFW SysNAND.

Acum poți folosi Luma3DS updater pentru a updata Luma3DS la ultima versiune *(Asta nu este același lucru ca un system update.)*

Nu vei mai putea să pornești fară cardul SD, este normal.
Acum vei porni într-un Custom Firmware bazat pe SysNAND.    
Acum poți tine Select apăsat la pornire pentru a lansa ecranul de configurare Luma3DS.    
Acum poți tine Start apăsat la pornire pentru a lansa Hourglass9. 
Acum poți tine Y apăsat la pornire pentru a lansa EmuNAND9.  
Acum poți tine X apăsat la pornire pentru a lansa Decrypt9.  

Poți să updatezi instalația arm9loaderhax în viitor folosind [această](https://github.com/DAVIDRO999000999/Guide/wiki/Updating-arm9loaderhax/) pagină.

Pentru a folosi [NTR CFW](https://github.com/44670/BootNTR/), ia `ntr.bin` din arhiva corecta pe [acest](https://github.com/44670/BootNTR/releases) github și copie-l la rădăcina cardului SD, apoi instalează `BootNTR.cia` de pe [această](https://github.com/astronautlevel2/BootNTR/releases/) pagină.

Poți șterge orice fișiere extra de pe cardul SD care nu sunt în imagine.    

![SD Card](http://i.imgur.com/TbXejSM.png)