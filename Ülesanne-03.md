## Ülesanne 03

**Mida tegin:**
Tegin kausta `~/Documents/ylesanne03` ja paigaldasin sinna 50 alamkausta,

<img width="964" height="148" alt="yl03 1" src="https://github.com/user-attachments/assets/cb2c7ced-d62a-4ebc-a430-1de0db29cdbf" />

igaühes 3 alamkausta. Vaatasin kausta sisu erinevate `ls` commandiga.
Seejärel kustutasin `kaust3`, tegin koopia `kaust5`-st ning liigutasin selle `kaust1` sisse.

**Miks tehti:**
Arusaada kuidas erinevaid commande kasutada bashis ja kuidas liikuda ringi Linuxis ilma graafilise liidesega

**Commandid:**
mkdir -p ~/Documents/ylesanne03/kaust{1..50}
```
mkdir -p ~/Documents/ylesanne03/kaust{1..50}/{alamkaust1,alamkaust2,alamkaust3}
```
ls ~/Documents/ylesanne03
```
ls -Flh ~/Documents
```
rm -r ~/Documents/ylesanne03/kaust3
```
cp -r ~/Documents/ylesanne03/kaust5 ~/Documents/ylesanne03/kaust5_arminallas
```
mv ~/Documents/ylesanne03/kaust5_arminallas/ ~/Documents/ylesanne03/kaust1/
```
ls -Flh ~/Documents/ylesanne03/
```

**Tulemus:**
Sai tehtud - `ylesanne03` kaust mis sisaldab 50 kausta, igaühes
3 alamkausta ja `kaust3` kustutati.
`kaust5` koopia nimega `kaust5_arminallas` liigutati edukalt `kaust1` sisse -
seda kinnitab `ls -Flh`


<img width="637" height="55" alt="yl3 2" src="https://github.com/user-attachments/assets/0cbab9eb-fe2e-41bb-9c8f-adc28c3d9848" />
<img width="935" height="996" alt="yl3 3" src="https://github.com/user-attachments/assets/bfd977a7-1135-44f5-a281-7c57a6e34fd9" />
