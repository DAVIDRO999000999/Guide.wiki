##[AGE (a9lh guide enhancement)](http://bob.me.tz/age/)

[Para visitar este tutorial en Español, pulsa aquí (traducido por Fernando51 e Armastan).](https://github.com/Armastan/Guia/wiki)    
[Pour visiter ce tutoriel en français, cliquez ici (traduit par Ginkyway).](https://github.com/Ginkyway/Guide/wiki/Accueil)    
[Para visitar este tutorial em português, clique aqui (traduzido por HenryLeon e asaver).](https://github.com/HenryLeonheart/Guide_Portuguese/wiki)     
[Für den Deutschen Guide klickt hier (Übersetzt von Konsolenumbau.Expert).](https://github.com/KonsoleHL/Guide/wiki)    
[如需查看本教程的中文版，请点击这里（由majia67翻译）](
https://github.com/majia67/3DS-ARM9LoaderHax-Guide/wiki/)

#### Citiți toate paginile introductive înainte de a continua.

**Înainte de a începe ghidul, trebuie să se cunoască riscurile: De fiecare dată când modificați sistemul dumneavoastră, există întotdeauna potențialul pentru o consolă iremediabilă. Sunt rare, dar încă o posibilitate astfel încât asigurați-vă că urmați toate direcțiile EXACT.**

Acest ghid este conceput pentru a ajuta un utilizator să ia un 3DS complet nemodificat din firmware stock complet la firmware-ul bazat pe arm9loaderhax(ceea ce permite un control aproape complet al dispozitivului pentru lucruri cum ar fi instalarea software-ului la meniul de start).

**A existat o oarecare confuzie în rândul utilizatorilor cu privire la dispozitivele pe care le dețin și numele acestora. Vedeți [aceasta](https://github.com/DAVIDRO999000999/Guide/wiki/Device-Info) pagina pentru imagini cu fiecare tip de 3DS.**

Acest ghid funcționează pentru New 3DS, 3DS vechi, și 2DS în EUR, JPN, și regiunile din SUA privind firmware-ul 11.0.0 sau mai jos.

Acest ghid utilizează arm9loaderhax, cea mai nouă și cea mai bună metodă de firmware care ne oferă un control complet al sistemului doar milisecunde în pornirea lui, care este similar cu efectul BootMii pentru Wii. Beneficiile acestui fapt sunt numeroase, și, ca atare, se recomandă utilizarea acestui ghid asupra oricărei alte care se bazează pe software depășite (cum ar fi menuhax sau rxTools). (Noi folosim rxTools în ghidul de update la 9.2.0, deoarece nimic altceva suporta versiuni de software foarte vechi.)

Acest ghid vă va duce prin etapele de a obține un punct de intrare Homebrew Launcher, retrogradarea la 9.2.0 pentru a reactiva problema de securitate in ARM9-kernel, care au fost blocate, retrogradarea la versiunea 2.1.0 pentru a obține un OTP unic, apoi instalarea arm9loaderhax + Luma3DS pentru homebrew permanent pe SysNAND și un firmware custom.

**Dacă totul merge conform planului, Nu veți pierde nimic și ghidul se încheie cu tot ceea ce ai început (jocuri, salvări, etc vor fi păstrate).**

Cele China, Coreea, Taiwan și regiunile livrate împreună cu versiunea 4.X, care este, după blocaj OTP, și, ca atare, nu se poate face retrogradare suficient de mult pentru a obține OTP lor sau pentru a folosi arm9loaderhax.

O mare parte din acest ghid presupune crearea unor multiple copii de rezerva a NAND-ului,precum si multiple retrogradari,astfel încât întregul proces poate dura mai multe ore grație procesorului lent al 3DSului

C, K, T și regiunile pot fi în măsură să treacă la U, E sau J temporar, dar care se află în afara domeniului de aplicare al acestui ghid.

Acest ghid a fost scris de mine cu procesul de rafinat și software-ul dezvoltat de cei de la [#Cakey pe FreeNode] (http://webchat.freenode.net/?channels=%23Cakey). A se vedea pagina de credite pentru creditele complete, acest ghid nu ar exista acei oameni.

Sha256Sum | Zip File
:---: | :---:
<sub>5736ec8d40303b549f11c06b3811817531e17646a91ee2bb0d94afff69cf3a4e</sub> | <sub>2.1.0E(Full).zip</sub>
<sub>95520c64f3b42a13b8bf266b86edbef9e3ec5e32643ebb6c97f846c2a2647980</sub> | <sub>2.1.0J(Full).zip</sub>
<sub>919e4423a45e019b1984ca7da341ac39282e7992fae62ea37d385b37a8ac621f</sub> | <sub>2.1.0U(Full).zip</sub>
<sub>e7fbaf4ee01b81a3c2297028ef3fddc002f6933bfd20c2453bc6137bda89e5fd</sub> | <sub>9.2.0-20E(Full)_n3DS.zip</sub>
<sub>79407686741732f90db30cd591254f1c591df2dbd9787be78a03b1aceef9f2fe</sub> | <sub>9.2.0-20E(Full).zip</sub>
<sub>9ba7bc4eeab39b484e710d7ad05bfeae3b143812d85bbe128f283a79aa1ba80b</sub> | <sub>9.2.0-20J(Full)_n3DS.zip</sub>
<sub>14c74b462f2db9ba0bdcf1060bfd89345ac9cf863a35092baadd503d6040b837</sub> | <sub>9.2.0-20J(Full).zip</sub>
<sub>38ea53d81763408178d796492d6397cfc1eae422a8a2a4b1270678e1ab30043c</sub> | <sub>9.2.0-20U(Full)_n3DS.zip</sub>
<sub>ff6e7ced330120cdc34cba4536e4ec6609653234d5414f2a727263dfabfe46a3</sub> | <sub>9.2.0-20U(Full).zip</sub>
