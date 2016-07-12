Această parte a ghidului se va folosi doi termeni cu care trebuie să fiți familiarizați, în scopul de a înțelege ce se întâmplă: SysNAND și RedNAND (numit pentru NAND redirecționat). Termenul se referă la SysNAND un cip fizic în interiorul 3DSului dvs., care conține tot software-ul de sistem, sistemul de operare, bootloader, și așa mai departe (jocuri, teme și salvări pentru jocurile instalate sunt stocate și criptate de pe cardul SD). A face ceva rău la SysNAND tău, chiar dacă este doar eliminarea unui titlu din sistem, poate avea ca rezultat un 3DS cu softbrick.

Din acest motiv, vom păstra 9.2.0 SysNAND așa cum este, dar noi îl copiăm într-o partiție de pe cardul SD, apoi redirecționăm către acesta, atunci când este lansat orice firmware personalizat (CFW). Folosind această metodă, aveți posibilitatea să deconectați aceste două NAND-uri și au un sistem complet de exploatat pe versiunea 9.2.0, care poate lansa un sistem de operare secundar la cea mai recentă versiune care este apoi patch-uit pentru a permite multe exploituri.

În cazul în care SysNAND este stricat vreodată, aveți un sistem stricat, dar dacă RedNAND este stricat, va fi stricat doar RedNAND, care este ușor de rezolvat. Un brick SysNAND poate fi recuperat decât prin lipire a componentelor interne și a scrie o copie de rezervă SysNAND existent de pe computer în memoria internă (sau prin utilizarea arm9loaderhax), dar cărămizi RedNAND pot fi recuperate doar prin utilizarea unei aplicații homebrew, cum ar fi EmuNAND9 pentru a restaura RedNAND-ul de rezervă.

RedNAND, deoarece este complet separat de SysNAND dvs. poate fi actualizat la cea mai recentă versiune, permițându-vă să joace toate jocurile de pe un sistem exploatat.

**Din păcate, RedNAND are propriul set de [înapoieri](https://www.reddit.com/r/3dshacks/comments/49qj9w/arm9loaderhax_if_you_dont_like_sysnand_permahax/d0ud80d), motiv pentru care luăm doar un avantaj de ea în scopul de a obține în condiții de siguranță OTP înainte de a configura arm9loaderhax și CFW SysNAND, care este mult mai superior.**

Această parte a ghidului vă va lua prin procesul de creare a RedNAND și un CFW pe cardul SD și dispozitiv, apoi prin procesul de formatare unul dintre NAND-uri pentru a le deconecta unul față de celălalt.

Rețineți că termenii EmuNAND și RedNAND se referă la diferite implementări ale [aceluiași concept] (http://3dbrew.org/wiki/NAND_Redirection).

#### Prezentare generală a etapelor

Această secțiune vă va duce prin etapele de creare a unui CFW ("firmware custom"), Luma3DS în mod specific de [AuroraWright] (https://github.com/AuroraWright/), care poate porni-o partiție RedNAND de pe cardul SD. Acest lucru necesită acces la nucleul ARM9, și este unul dintre motivele pentru care am retrogradat la 9.2.0 mai devreme.

Crearea propriu-zisă a RedNAND este manipulat de către o aplicație numită EmuNAND9 de [d0k3] (https://github.com/d0k3/) ce formatează cardul SD pentru a conține o partiție pentru RedNAND, care găzduiește o copie a memoriei interne a sistemului dumneavoastră (NAND Chip).

NAND *nu* conține oricare din conținutul dvs. de utilizator (jocuri, salvări, DLC, teme, etc), mai degrabă doar toate titlurile de sistem, unele fișiere de console unice, și un "link" în dosarul de pe cardul SD, care *nu* conține tot conținutul de utilizator. Acest "link" este ceea ce este înlocuit în timpul unui format de sistem, cauzând 3DS să se uite într-un dosar nou pentru conținut (cu o cheie de criptare diferită, astfel incat alte NAND-uri nu se pot folosi de acel folder).

În acest proces, vom copia NAND-ul care conține această legătură RedNAND și formatăm SysNAND apoi efectuăm un proces numit "nand unlink", care este atunci când formatați un NAND pentru a separa complet NAND-urile unul față de celălalt, asigurându-vă că nu încercați să utilizați același director pe cardul SD, care poate provoca multe efecte secundare ciudate.

Ca urmare a acestui fapt, vom actualiza RedNAND, dar nu SysNAND deoarece ne trebuie 9.2.0 pentru a instala un exploit ARM9.
#### De ce ai nevoie

* Cea mai nouă versiune de [EmuNAND9](https://github.com/d0k3/EmuNAND9/releases)
* Cea mai nouă versiune de [TinyFormat](https://github.com/javimadgit/TinyFormat/releases)
* Cea mai nouă versiune de [Luma3DS](https://github.com/AuroraWright/Luma3DS/releases)

#### Instrucțiuni

2. Copie `Luma3DS.dat`, folderul `3ds`, și folderul `luma` din arhiva `Luma3DS` la rădăcina cardului SD
1. Copie folderul `3ds` din arhiva EmuNAND9 la rădăcina cardului SD
2. Copie folderul `3ds` din arhiva TinyFormat la rădăcina cardului SD
3. **Copie toate fișierle de pe cardul SD pe un folder pe calculatorul dvs., următorul pas va șterge tot cardul SD**
4. Pune cardul SD înapoi în 3DS, lansează Homebrew Launcher
5. Deschide EmuNAND9 **(Asta poate lua câteva încercări - dacă tot nu merge după multe încercări poți să re-încerci downgrade-ul)**
6. Selectează "Complete RedNAND setup"
9. Ignoră mesajul cu `starter.bin` și apasă A pentru a continua
9. Confirmă și așteaptă până este gata
8. Apasă Select pe meniul principal pentru a scoate cardul SD
9. Pune cardul SD în calculator, copie toate fișierele înapoi pe el
10. Reintorduce cardul SD în 3DS și apasă Start pentru a restarta.
11. Intră în Homebrew Launcher cu calea aleasă
12. Deschide Luma3DS (asta poate arăta și un ecran negru, încearcă până merge)
14. Activează "Show current NAND in System Settings"
15. Apasă Start pentru a porni RedNAND     
  + Trebuie să lansezi Luma3DS din Homebrew Launcher de fiecare dată când vrei să intri în RedNAND
  + Fi răbdător, pornirea inițială a fost raportată să ia chiar și două minute!
13. Dacă ajungi în ecranul principal al 3DS-ului, ai lansat RedNAND cu succes
16. Restartează în SysNAND și intră în Homebrew Launcher folosind calea preferată (menuhax tot timpul va lansa Homebrew Launcher din SysNAND)
17. Deschide TinyFormat
18. Apasă Y pentru a formata SysNAND (Nu te speria, toate lucrurile sunt încă pe RedNAND)
19. Mergi prin setup fară a face un Nintendo Network ID, vrei să rămână facut doar pe RedNAND pentru a nu avea probleme
19. Reinstalează menuhax pe SysNAND pentru că format-ul a șters menuhax
14. Pornește RedNAND
14. Deschide System Settings
15. Fii sigur că setările DNS sunt setate pe Auto-obtain
13. **Dacă nu vezi "Emu" în fața versiuni, nu ești pe RedNAND. NU UPDATA, GĂSEȘTE CE NU A FUNCȚIONAT**
10. Fă update la **RedNAND** folosind System Settings (**După ce ieși din System Settings / SD Card Management vei fi pus înapoi în SysNAND, fii sigur că intri în RedNAND înainte de a face update!**)
15. Cum 3DS-ul este setat, trebuie să lansezi Luma3DS din Homebrew Launcher de fiecare dată când vrei să intri în RedNAND; la sfârșitul ghidului vei porni în CFW SysNAND făra a folosi RedNAND
