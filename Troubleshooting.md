Daca nu poți să îți pornești 3DS-ul, uităte la secțuinea potrivită și continuă cu ghidul.

(Această secțiune este destul de lungă, încearca să folosești Ctrl+F pentru a îți căuta problema.)

**Dacă tot nu poți să îți rezolvi problema, te rog să copii fișierele .log de la rădăcina cardului SD într-un [Gist](https://gist.github.com/), apoi vino pentru ajutor pregătit cu o descripție detaliată a problemei și ce ai încercat.**

## <a name="ts_browser" />Un exploit de browser nu merge
Exploituri bazate pe browser (ca browserhax sau 2xrsa) sunt instabile și au crashuri frecvent, dar uneori pot fi reparate prin urmarea a următorilor pași.

1. Deschide browserul, apoi setarile
   1. Dă scroll și apasă pe Initialize Savedata (s-ar putea să fie numit și Clear All Save Data) 
   2. Încearca exploitul din nou până merge.

## <a name="ts_safe_a9lh" />Sistemul pornește direct în SafeA9LHInstaller
Ai copiat versiunea greșită de `arm9loaderhax.bin` pe cardul tău SD (trebuia să copii doar folderul `3ds` și `SafeA9LHInstaller.dat` din SafeA9LHInstaller.zip).

1. Folosește `arm9loaderhax.bin`-ul corect.
   1. Copie `arm9loaderhax.bin` din fișierul zip Luma3DS la rădăcina cardului SD.
   2. Restartează ținând Select apăsat și continuă.

## <a name="ts_safe_a9lh_screen" />SafeA9LHInstaller arată un ecran glitchuit 
Se întâmplã ocazional , cauza este necunoscută. Butoanele încă merg, doar ecranul arată rău

1. Urmează instrucțiunile
   1. Apasă select și arm9loaderhax va fi instalat
   2. Consola se va restarta

## <a name="ts_bs_rednand" />Ecran negru când lansez RedNAND

1. Încearcă să resetezi configul
   1. Șterge `/luma/config.bin` de pe cardul SD
   2. Setează opțiunile când încerci sa pornești RedNAND.
2. Încearca să d-ai restore la o copie de rezervă. *(Ar trebui să ai una)*

## <a name="ts_otphelper_verify_fail" />OTPHelper nu poate să îmi verifice NAND-ul

Fă pași pentru eroarea pe care o primești.

####"FIRM0 hash mismatch!"

1. **STOP; NU ATINGE NIMIC!; UN RESTART AR PUTEA SĂ STRICE CONSOLA!**
3. Descarcă [firm.bin] 2.1.0 (https://mega.nz/#!R0NHBBhZ!R8EjGr9aL5iL_OFoGmDpXxtoIk4bLlFxE68ioo4zLEQ) ([mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDVm55N1dhNmsyZjQ/view?usp=sharing))
2. Pe 3DS, apasă B până vezi meniul principal
3. **Atent** apasă **SELECT** pentru a putea scoate cardul SD
4. **FARA A ÎȚI ÎNCHIDE 3DS-UL** scoate cardul SD și pune-l în calculator
5. Copie `firm.bin` la rădăcina cardului SD
6. Pune cardul SD înapoi în 3DS
7. Apasă **B** până vezi meniul principal
8. Selectează "FIRM Dump & Inject..."
9. Selectează "EmuNAND FIRM0 Inject" din `firm.bin`
11. Selectează "EmuNAND FIRM1 Inject" din `firm.bin`
12. Apasă B până vezi meniul principal
13. Apasă "One Click Setup"
14. Dacă tot nu merge, dă restore la SysNAND din `sysNAND_original.bin`, dă restore la RedNAND din `emuNAND_formatted.bin` și re-încearca Partea 4 - Secțiunea IV - Pasul 9.

####"Validation Stage 1: FAILED" și "Validation Stage 2: FAILED"  

Ar trebui să d-ai restore la SysNAND din `sysNAND_original.bin`, restore la RedNAND din `emuNAND_formatted.bin` și să re-încerci Partea 4 - Secțiunea IV - Pasul 9.

####"Validation Stage 1: SUCCESS" and "Validation Stage 2: FAILED"

Asta se va întâmpla din cauza unui NAND fragmentat (cauzat de 'rxTools' FBI injection sau niște programe Gateway). OTPHelper nu poate să verifice fișierele unui NAND fragmentat, dar dacă ai primit "Validation Stage 1: SUCCESS" apoi "Validation Stage 2: FAILED" rar va fi altceva decât o pozitivă-falsă.

Poți să dai flash la SysNAND la propriul risc, sau să încerci să d-ai defragment la NAND folosind Decrypt9 pentru a da dump la partiția CTRNAND, apoit montând-o pe calculator folosind ceva de genul [OSFMount](http://www.osforensics.com/tools/mount-disk-images.html) și defragmentând acel CTRNAND montat folosind ceva ca [Defraggler](https://www.piriform.com/defraggler/download/standard).

## <a name="ts_otp_helper" />OTPHelper/Decrypt9 nu dă restore / nu îmi poate găsi copie de rezervă NAND

1. Fi sigur că nu ai nici un folder numit "Decrypt9" pe **rădăcina** cardului SD
1. Încearcă să re-descarci și să re-copi fișierele pentru OTPHelper
3. Încearca să verifici file systemul cardului tău SD folosind ceva de genul `fsck.vfat <locația partiției>` (pe *nix) sau `CHKDSK <litera cardului SD> /F` (pe Windows)
2. Încearca să faci o copie de rezervă la toate fișierele de pe cardul SD, formateaza cardul, și copiăle înapoi
5. Încearca un card SD diferit.

## <a name="ts_sys_down" />Ecran negru pe SysNAND după downgrade

1. Încearca să pornești fară cardul SD, și pune-l înauntru dupa ce ai bootat.
   1. Închideți 3DS-ul folosind butonul de power.
   2. Scoate cardul SD.
   3. Pornește 3DS-ul.
   4. Când ecranul principal apare poți să pui cardul SD inapoi.
2. Dacă ai un hardmod și o copie de rezervă NAND, dă flash la copia de rezervă pe SysNAND.
3. Încearcă să pornești în recovery mode și să faci update.    
   *Probabil nu va merge pe un O3DS pe 2.1.0*    
   **Acest lucru probabil va strica un N3DS pe 2.1.0**
   1. Închideți 3DS-ul folosind butonul de putere.
   2. Țineți apăsat L+R+A+Up.
   3. Deschideți 3DS-ul.
   4. Dacă intrați în safe mode, updatați-vă 3DS-ul *doar dacă poți să acesezi Homebrew pe cel mai now FW și este posibil să faci downgrade* și încearcă să faci downgrade din nou.
4. 3DS-ul tău s-ar putea să fie stricat. Pentru suport în timp real, contactează-mă sau orice alt operator de canal pe [#3dshacks on Rizon IRC](https://qchat.rizon.net/?channels=3dshacks&uio=d4).

## <a name="ts_sys_a9lh" />Ecran negru pe SysNAND după instalarea arm9loaderhax

1. Fi sigur că ai un payload care funcționeaza.
   1. Verifică dacă `arm9loaderhax.bin` există în rădăcina cardului SD.
2. Încearcă să resetezi configul Luma și să repari opțiunile
   1. Șterge `/luma/config.bin` din rădăcina cardului SD
   2. Setează opțiunile la boot.
2. Încearcă să pornești Hourglass9
   2. Pe Luma3DS, ține apăsat Start la pornire
2. Încearcă [acest payload de test](https://mega.nz/#!YxMiGDhB!VZLv2XPSqFFzEhf4kGMXAdQtSpIGvnp2vu2W1j4o7cc/) ([mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDanVaR3FTUTFqNFU/view?usp=sharing)).
   1. Renumește `/arm9loaderhax.bin`, dacă există în altceva.
   2. Pune `arm9loaderhax.bin` din linkul de mai sus în rădăcina cardului SD
   3. Introduce cardul SD în 3DS-ul tău și pornește consola.
   4. Apasă A. 3DS-ul ar trebui să se închidă; asta înseamna că arm9loaderhax merge și altceva este stricat; 3DS-ul **nu** este stricat permanent.
3. 3DS-ul tău s-ar putea să fie stricat. Pentru suport în timp real, contactează-mă sau orice alt operator de canal pe [#3dshacks on Rizon IRC](https://qchat.rizon.net/?channels=3dshacks&uio=d4).

## <a name="ts_sys_blue" />Ecran albastru la deschidere (eroare bootrom)

1. 3DS-ul tău este stricat.
2. Îți va trebui un [hardmod](https://gbatemp.net/threads/414498/) sau să repari 3DS-ul / să cumperi un nou 3DS.
