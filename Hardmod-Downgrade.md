Versiunea de autofirm în ghidul ăsta a fost modificat de la originalul lui [Raugo](https://gbatemp.net/members/356694/) de [Reboot.ms](https://www.reboot.ms/forum/threads/2403/), este rehostat [cu permisune](http://archive.is/KOrWp).

Dacă ești pe 11.0.0, trebuie să urmezi acest ghid pentru a face downgrade la NATIVE_FIRM folosind un Hardmod pentru a face dump la NAND și să dăm restore la NAND-ul modificat.    

Dacă ești mai jos de 9.2.0 ar trebui să urmezi [acest](https://github.com/DAVIDRO999000999/wiki/Update-ul-9.2.0) ghid pentru a updata.

Dacă ești între 9.0.0 și 10.7.0 poți să urmezi ghidul de [aici](https://github.com/DAVIDRO999000999/wiki/Get-Started).    

**Un ghid excelent pentru a face un hardmod se poate găsi [aici](https://gbatemp.net/threads/414498/).**

Asta este o implementație numită "FIRM partitions known-plaintext" detaliată [aici](https://www.3dbrew.org/wiki/3DS_System_Flaws).

Asta va merge și pe Old 3DS dar și pe New 3DS.

**După ce ai urmărit aceste instrucțiuni pe 11.0.0, trebuie să ai alt entrypoint ca în [Get Started](https://github.com/DAVIDRO999000999/Guide/wiki/Get-Started) pentru a lansa homebrew launcher și a face downgrade.**

#### De ce ai nevoie

* NAND-ul 11.0.0 extractat folosind [hardmod](https://gbatemp.net/threads/414498/)
* [Autofirm 11.0 - Ediția Reboot.ms](https://mega.nz/#!dl8ASTjB!2jsKbAYTAlspHhxYCt9Wzvia74xEvgtzGQxGLe3TJiM) ([mirror](https://drive.google.com/open?id=0BzPfvjeuhqoDRTlwYUQ1NDJoVlk))
* 10.4.0 și 11.0.0 NATIVE_FIRM decryptat CIA pentru deviceul tău:
    + [Old 3DS 10.4.0 - 0004013800000002 v23341](https://mega.nz/#!I5EmyCZC!pU-bG9Esg30LINlasTP43Sei6aDNnTIzh1ojwECKOrU) ([Mirror](https://drive.google.com/open?id=0BzPfvjeuhqoDUGxYbmkwVThSUHc))    
    + [Old 3DS 11.0.0 - 0004013800000002 v24368](https://mega.nz/#!AgUGAbKD!0iNXI1ioLM7mBzACfBrPLotYk8g-LzcdTgcuTsQCmHQ) ([Mirror](https://drive.google.com/open?id=0BzPfvjeuhqoDaG1jbERyQ1BGcHc))    
    + [New 3DS 10.4.0 - 0004013820000002 v23341](https://mega.nz/#!1xcEAApQ!anu5UenuD-uEm6z14n680rQThEgViAsytWh5ZuTa_hc) ([Mirror](https://drive.google.com/open?id=0BzPfvjeuhqoDRHlOTWJZNGtxVkk))
    + [New 3DS 11.0.0 - 0004013820000002 v24368](https://mega.nz/#!dk8BgZaJ!8EM0Wk4NHl6-_O4hhcatIpAx-vfkjMKZs7uQh__OKRw) ([Mirror](https://drive.google.com/open?id=0BzPfvjeuhqoDeVhnUU1semtNQjQ))

#### Instrucțiuni

1. Extractează arhiva `autofirm_Reboot_11.0.zip` într-un folder numit `autofirm_Reboot_11.0`
2. Pune o copie a backup-ului nand (numit `nand.bin`) în folderul `autofirm_Reboot_11.0`
4. Pune ambele NATIVE_FIRM CIA care corespund deviceului în folderul `autofirm_Reboot_11.0`
7. Rulează "autofirm_ENG.bat" și selectează pentru ce device este NAND backup-ul
8. Așteaptă
8. Dacă totul a mers, vei avea un `nand.bin` conținând 10.4.0 NATIVE_FIRM pe versiunea 11.0.0
9. Dă Flash la `nand.bin` folosind hardmodul tău

Numărul versiuni nu s-a schimbat dar exploitul a mers.

**Acum poți urmări restul ghidului de [aici](https://github.com/DAVIDRO999000999/Guide/wiki/Partea-1-(Homebrew)). Ține minte că tot îți trebuie un entrypoint ca în [Get Started](https://github.com/DAVIDRO999000999/Guide/wiki/Get-Started) pentru a acesa homebrew launcher și a face downgrade.**
