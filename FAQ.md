+ <a name="faq_latestfw" />**Q:** *Sunt pe cea mai recentă versiune de firmware, este aparatul meu hackable?*    
  **A:** Vedeți [asta](https://www.reddit.com/r/3dshacks/comments/4iry4s/).

+ <a name="faq_n3ds" />**Q:** *Trebuie să fac ceva diferit pentru New 3DS vs și Old 3DS sau 2DS?*    
  **A:** Toate modelele de dispozitiv sunt efectuate în același mod; OTPHelper automat detectează modelul pe care îl utilizați și face acțiunea corectă pentru ea atunci când selectați One Click Setup, inclusiv RedNAND unbricking pe New 3DS.

+ <a name="faq_updatecfw" />**Q:** *Cum pot actualiza Luma3DS?*    
  **A:** Folosiți updater-ul Luma3DS

+ <a name="faq_rednand" />**Q:** *Care este diferența dintre RedNAND și EmuNAND?*    
  **A:** RedNAND și EmuNAND sunt ambele tipuri diferite de [redirecționare NAND] (http://3dbrew.org/wiki/NAND_Redirection), cu mici diferențe în modul în care sunt tratate în spatele scenei. Principalul avantaj de a utiliza RedNAND în loc de EmuNAND este că RedNAND va * intotdeauna * utiliza cea mai mică [dimensiune NAND] (https://github.com/Plailect/Guide/wiki/NAND-Size) ofertele de dispozitiv, indiferent de dimensiunea de cip SysNAND. De exemplu, un utilizator nou 3DS cu un cip 1.8GB intern NAND va trebui să utilizeze numai 1.2GB pentru toate copiile de rezervă RedNAND.

+ <a name="faq_gatewaysky" />**Q:** *Am auzit despre acest lucru(Gateway, Sky3DS, etc), este nevoie de așa ceva?*    
  **A:** Nu. Arm9loaderhax este o metodă superioară de încărcare hax care ruleaza devreme în încărcare și deschide oportunitatea pentru lucruri, cum ar fi firmware adevărat.

+ <a name="faq_gatewaysaves" />**Q:** *Cum pot muta salvări de la o configurație de Gateway existentă la jocuri instalate pe dispozitiv?*    
  **A:** Vedeți [asta](https://gbatemp.net/threads/425743/)

+ <a name="faq_need" />**Q:** *De ce am nevoie pentru a face acest ghid?*    
  **A:** Acest ghid poate fi complet realizat cu software-ul liber și **(dacă sunteți pe 10.6.0 sau 10.7.0)** un joc compatibil
     * Notă: Dacă utilizați un joc pentru hax, va trebui să introduceți homebrew lansator folosindu-l în loc de browserhax sau menuhax. După parcurgerea inițială 9.2.0 downgrade, nu mai este nevoie de joc pentru a finaliza restul ghidului.*

+ <a name="faq_risky" />**Q:** *Cât de riscant este să îmi modez consola mea?*    
  **A:** Cărămizile sunt acum * practic * imposibile, cu excepția cazului în care ignorați toate controalele de siguranță.

+ <a name="faq_piracy" />**Q:** *Pot pirata jocuri cu asta?*    
  **A:** [Da](https://github.com/Cruel/freeShop/releases). Nu-mi pune întrebări suplimentare legate de piraterie decât sunt răspunse aici, există o mulțime de alte resurse pentru asta.

+ <a name="faq_piracy_online" />**Q:** *Pot juca on-line, cu jocuri piratate, fără a fi banat?*    
  **A:** Dacă ați instalat fișierul CIA, nu veți primi ban. În cazul în care utilizați un flashcart, s-ar putea să fiți.

+ <a name="faq_piracy_header" />**Q:** *Am nevoie de acest lucru am auzit despre, numit un header privat?*    
  **A:** Acestea sunt necesare doar pentru flashcarturi, nu pentru jocuri instalate cu fișiere CIA.

+ <a name="faq_homebrew" />**Q:** *Pot rula homebrew minunat și emulatoare cu asta?*    
  **A:** Da! Firmware-ul nu numai că permite Homebrew Launcher, dar, de asemenea, vă va da hacks pe toate versiunile, ceea ce înseamnă că păstrați-l pentru totdeauna, chiar și cu actualizări.

+ <a name="faq_regionfree" />**Q:** *Pot folosi aceasta pentru a juca jocuri din alte regiuni?*    
  **A:** Luma3DS sprijină patchuri de region-free, care le permite utilizatorilor să instaleze jocuri din orice regiune, fără nici o modificare suplimentară sau pași.

+ <a name="faq_updates" />**Q:** *Este sigur pentru a actualiza CFW SysNAND?*    
  **A:** Da, dar dacă vă simțiți neliniștiți puteți aștepta până când există confirmarea că funcționează.

+ <a name="faq_support" />**Q:** *În cazul în care îmi trebuie, unde trebui să mă duc pentru sprijin?*    
  **A:** Pentru sprijin, contactați-mă sau orice alt operator de canal de la [# 3dshacks de pe Rizon IRC] (https://qchat.rizon.net/?channels=3dshacks&uio=d4).

+ <a name="faq_le4gbsd" />**Q:** *Pot face acest lucru cu un card de 4GB (sau mai mic)?*    
  **A:** S-ar putea sa fiți capabili de a face acest lucru cu 4GB, dar orice este mai mic împinge limitele, pentru că emuNAND în sine va lua aproximativ 1GB de spațiu și NAND backup-uri sunt mari. Poate fi necesar să demonteazi cardul SD pentru a transfera fișiere către sau de la computer mai frecvent decât ghidul instructează. Daca faci acest lucru ești pe propriul risc.

+ <a name="faq_ge128gbsd" />**Q:** *Pot să folosesc un card SD de 128 de GB(sau mai mare)?*    
  **A:** Da, Dar unii utilizatori au raportat reducerea vitezei atunci când se utilizează astfel de dimensiuni mari. Rețineți că nu puteți formata cardul cu exFAT; trebuie să-l formatați cu FAT32.

+ <a name="faq_movesd" />**Q:** *Cum pot să mă mut la un nou card SD la sfârșitul acestui ghid?*    
  **A:** Doar copie toate fișierele la un nou card SD.

+ <a name="faq_NNID" />**Q:** *Pot sa îmi păstrez propriul NNID?*    
  **A:** Dacă începi cu un NNID și urmezi fiecare pas, vei avea NNID-ul tau la sfârșit.

+ <a name="faq_systransfer" />**Q:** *Pot să fac transfere de sistem?*    
  **A:** Odată ce ați completat acest ghid, puteți să faceți transfer de la un sistem cu arm9loaderhax exact cum ai face cu o consolă nouă sau EmuNAND (vei pierde orice joc ne-legitimat/teme/DLC în transfer; salvarile se vor păstra chiar și pentru jocurile care au fost pierdute în transfer).

+ <a name="faq_nopc" />**Q:** *Pot să fac asta fără un calculator (e.x. un telefon Android)?*    
  **A:** S-ar putea să poți completa până la partea a III-a a ghidului (făcând un emuNand). Dar, la partea a-IV-a, la timpul scriieri este necesar să ai un calculator pentru a injecta FBI în Health & Safety.

+ <a name="faq_problem" />**Q:** *Ajutor! Ceva rău s-a întâmplat și acum nu pot s-a bootez...*    
  **A:** Te rog să te uiți la [[troubleshooting guide|Troubleshooting]].
