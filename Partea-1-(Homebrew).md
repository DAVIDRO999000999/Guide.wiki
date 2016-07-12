Hombrew Launcher are multe căi de lansare, sau multe metode de lansare. Dar cel mai comun este browserhax, care lansează Homebrew Launcher folosind doar browserul. Asta poate fi folosit pentru a instala menuhax, care te lasă să ți apăsat un buton la pornirea consolei pentru a lansa Homebrew Launcher înainte de restul sistemului.

9.0.0 - 9.8.0: Urmează ghidul, dar sari peste schimbarea dății și Initialize Save Data de la început

9.9.0 - 10.5.0: Urmează ghidul ca și scris.

10.6.0 - 11.0.0, au o versiune browser (Ultimul număr în versiune, ca 11.0.0**-33**) mai mică decât **-20**:    
Folosiți următoarele instrucțiuni pentru alte căi de intrare *în loc de* Partea 1 (ca Browserhax și menuhax care au fost rezolvate cu 10.6.0 și nu va mai funcționa și versiuni mai mici de -20 nu pot fi folosite cu Browserhax.)
    
+ [Ninjhax](http://smealum.github.io/ninjhax2/) (îți trebuie Cubic Ninja)    
+ [smashbroshax](https://gbatemp.net/threads/397194/) (îți trebuie Super Smash Bros. **și funcționează doar pe New3DS**) 
+ [oot3dhax](https://github.com/yellows8/oot3dhax) (îți trebuie Ocarina of Time 3D și powersave-uri sau alt 3DS cu homebrew)       
+ [supermysterychunkhax](https://smd.salthax.org/) (îți trebuie Pokemon Super Mystery Dungeon și alt 3DS cu homebrew)
+ [freakyhax](http://plutooo.github.io/freakyhax/) (îți trebuie Freakyforms Deluxe)
+ [basehaxx](http://mrnbayoh.github.io/basehaxx/) (îți trebuie Pokemon Omega Ruby/Alpha Sapphire ver 1.0/1.4 cu abilitatea de a avea o bază secretă si alt 3DS cu homebrew)

**11.0.0: Iți trebuie un hardmod pentru a completa Partea a II-a.**

<9.0.0: poți găsi instrucțiuni pentru a face update la 9.2.0-20 [aici](https://github.com/DAVIDRO999000999/Guide/wiki/9.2.0-Update). Browserhax nu suportă versiuni mai mici de 9.0.0.

Dacă folosești un joc pentru hax, va trebui să folosești același joc pentru a intra în Homebrew Launcher folosind-ul în locul lui browserhax sau menuhax cât sunteți pe 10.6.0/10.7.0. După ce ați completat downgrade-ul la 9.2.0, nu vă mai trebuie jocul pentru a completa restul ghidului.

#### Pașii

Această secțiune vă va duce prin descărcarea unui homebrew starter pack făcut de [smea](https://github.com/smealum) care include fișierele necesare pentru a rula homebrew launcher('boot.3dsx') și alte aplicații ('/3ds/')
Toate exploiturile de varietatea *hax (care sunt cele mai folosite ca Ninjhax, oot3dhax, menuhax, și browserhax), după ce își setează codul de exploit, lansează un fișier numit `boot.3dsx`, care este homebrew launcher în acest caz. Fișierul poate fi orice homebrew dar homebrew launcher este preferat deoarece ne lasă să lansam *alt* homebrew odată ce rulează.
Acest ghid folosește browserhax, care lansează homebrew launcher printr-un site exploit, dupaia instalăm menuhax, care este o temă exploatată și rulează Homebrew Launcher la pornire. Ambele exploituri au fost rezolvate cu updateul 10.6.0, și dacă folosiți 10.6.0 sau mai sus, vă va trebui un joc de mai sus.

Orice versiune mai sus de 9.9.0 includ o verificare de versiune odată ce lansați browserul și nu vă va lăsa să mergeți pe orice site fără a fi pe cea mai nouă versiune, asta înseamnă că ar trebui să updatezi pentru a rula browserhax, dar asta ar însemna să rezolvam problema pe care browserhax o folosește.

[Rezolvarea](https://yls8.mtheall.com/3dsbrowserhax.php) pentru asta, descoperit de [yellows8](https://github.com/yellows8), este să schimbăm data la data de mai jos, apoi să dăm initalize save data rapid (*înainte* ca 3dsul să se conecteze la serverele Nintendo și să verifice versiunea browser). La acest punct, poți continua să folosești browserul normal până ce ceasul ajunge la o zi mai târziu sau închizi browserul.

Urmărind asta, când instalăm menuhax (o tema cu un exploit) pentru a lansa `boot.3dsx` (în acest caz Homebrew Launcher) când ținem D-Pad jos la pornire.

#### De ce ai nevoie

+ Homebrew [Starter Kit](http://smealum.github.io/ninjhax2/starter.zip)
+ O conexiune internet pe 3DS

#### Instructions

1. Copie fisierele folderului `starter` din arhiva `starter.zip` la rădăcina cardului SD, apoi pune cardul SD înapoi în 3DS
2. Deschide meniul cu teme, schimbă tema la orice altă temă, apoi schimb-o înapoi. Asta va da initialize la theme data și este necesar
3. Deschide aplicația de setări
4. Schimbă data la `January 1, 2000`
5. Schimbă ora și minutul la `00:00`
6. Deschide browserul, apoi deschide browser settings cât de rapid posibil
7. Dă scroll până jos și apasă Initialize Savedata (s-ar putea să fie numit și Clear All Save Data) cât de rapid posibil
8. Navigează la `http://yls8.mtheall.com/3dsbrowserhax_auto.php` sau scanează codul QR pe 3ds 3DS (dacă primești o bară, dă zoom foarte tare pe ea, apoi apasă marginea din dreapta; asta poate lua câteva încercări)    
![browserhax_auto](https://yls8.mtheall.com/3dsbrowserhax_auto_qrcode.png)
    + Dacă primești o eroare, [uităte aici]
(https://github.com/DAVIDRO999000999/Guide/wiki/Troubleshooting#ts_browser)
9. Consola ar trebui să încarce meniul homebrew
10. Deschide menuhax_manager.
11. Apasă A pentru a instala, s-ar putea să apară niște erori dar este ok dacă arată "Success" la final
12. Du-te înapoi la meniul menuhax_manager, și selectează "Configure/check haxx trigger..."
13. Apasă A pentru a continua, apoi selectează "Type1"
14. Ține apăsat jos pe D-Pad, apoi atinge ecranul de jos; acesta este butonul recomandat pentru a lansa menuhax în acest ghid deoarece nu interferează cu alte funcțiuni a alte scule pe care le vom folosi
15. Du-te înapoi la meniul principal menuhax, apoi apasă B, urmat de Start pentru a ieși inapoi la Homebrew Launcher
16. Folosește butonul de Start pentru a reporni
17. Acum poți ține D-Pad jos cât sistemul pornește pentru a lansa homebrew launcherul
