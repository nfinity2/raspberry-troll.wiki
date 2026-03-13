## Ülesanne 4

**Mida tehti:**
Kasutasin grep commandi et leida kõik sudo read, sort ja viia see file Documents kausta.
Avasin faili nanos et lisada sinna oma nimi ja kuupäev ja peale seda kasutasin cat commandi et näha filei sisu

**Miks tehti:**
Vaja oli kasutada grep ja mida see teeb
Kuidas nano kasutada
Kuidas ja mis asi on cat command

**commandid:**

```
grep "sudo" ~/.bash_history | sort -r > ~/Documents/aallas_ylesanne04.txt
```
nano ~/Documents/aallas_ylesanne04.txt
```
cat ~/Documents/aallas_ylesanne04.txt
```


**Tulemus:**
File `aallas_ylesanne04.txt` Faili tippu lisasin oma
nime ja kuupäeva.
File näitab kõik sudo käsud sorted order-is. 
<img width="764" height="248" alt="yl04" src="https://github.com/user-attachments/assets/9db75e41-47f3-420c-b346-354a7e17c373" />

