Instalarea efectivă a arm9loaderhax în sine este format din fișiere de sarcină utilă instalate în partițiile de firmware de pe cip NAND al dispozitivului, care este sudat la placa de bază în sine. Aceste sarcini utile sunt actualizate rar și servesc doar într-adevăr, în scopul de a lansa `arm9loaderhax.bin` de pe card SD, care este, în cazul nostru, Luma3DS.

Până în prezent, arm9loaderhax în sine a fost doar actualizat major doar odată.

Vechea versiune a arm9loaderhax (denumit uneori "v1", deoarece a fost instalat folosind SafeA9LHInstaller v1) a fost cea mai recentă versiune a [aplicarea inițială a lui Delebile] (https://github.com/delebile/arm9loaderhax).

Noua versiune a arm9loaderhax (denumit uneori "v2", deoarece acesta este instalat folosind SafeA9LHInstaller v2 sau FIRM81 datorită utilizării sale a fișierelor 8.1 a firmware-ului pentru a face loc pentru sarcini utile mai mari) este cea mai recentă versiune a unui [Fork de AuroraWright] (https : //github.com/AuroraWright/arm9loaderhax) a [aplicarea inițială a lui Delebile] (https://github.com/delebile/arm9loaderhax).

Avantajele actualizării în acest moment sunt foarte mici și să se asigure numai într-adevăr compatibilitatea cu `fișierele arm9loaderhax.bin`, și ca atare este complet opțională.

Utilizatorii CtrBootManager9, trebuie să utilizați [forkul OperationNT414C de CtrBootManager] (https://github.com/OperationNT414C/CtrBootManager/releases/tag/V7), care este compatibil cu v2 arm9loaderhax.

Screeninit sarcini utile arm9loaderhax porniți ecranul înainte de a preda controlul la arm9loaderhax.bin (asigurându-vă că funcționează cu toate arm9loaderhax.bin fișiere), în timp ce sarcinile utile arm9loaderhax noscreeninit nu (permițând arm9loaderhax.bin pentru a controla lucruri cum ar fi luminozitatea în timpul de boot). Puteți alege să utilizați fie (ghidul de utilizat pentru sarcinile utile, numai că au screeninit).

#### De ce ai nevoie

* [data_input**_v2**.zip](https://mega.nz/#!RwUDVL5T!65gKJHAAVFk3R0jCA7zRFC5q5QTsL5CLoRUoqhET-WI) ([mirror](https://drive.google.com/open?id=0BzPfvjeuhqoDaU53U0MtSHlkTDA))
* Ultima versiune de [arm9loaderhax](https://github.com/AuroraWright/arm9loaderhax/releases)
* Ultima versiune de [SafeA9LHInstaller](https://github.com/AuroraWright/SafeA9LHInstaller/releases)

#### Instrucțiuni

2. Copie `arm9loaderhax.bin` din arhiva SafeA9LHInstaller în folderul `/luma/payloads` pe cardul SD
1. Renumește `arm9loaderhax.bin` în folderul `/luma/payloads` în `down_safea9lhinstaller.bin`
3. Copie folderul `a9lh` din arhiva `data_input_v2.zip` la rădăcina cardului SD
4. Copie `payload_stage1.bin` și `payload_stage2.bin` din arhiva arm9loaderhax în folderul `a9lh` pe cardul SD
5. Pune cardul SD înapoi în 3DS
6. Pornește device-ul ținând D-Pad jos la pornire
7. Apasă Select pentru a updata arm9loaderhax
8. Oprește deviceul și pune cardul SD înapoi în calculator
9. Șterge folderul `a9lh` de la rădăcina cardului SD
10. Șterge `down_safea9lhinstaller.bin` din `/luma/payloads`
11. Pune cardul SD înapoi în 3DS și pornește
