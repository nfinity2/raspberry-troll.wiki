## Ülesanne 2 — Võrgutestimise käsk `ping`

**Mida tehti:**
Kasutasin ping commandi
Pingisin enda arvutit 192.168.30.104 
Pingisin metshein.com
Siis kasutasin 
(`-i`, `-c`, `-a`, `-s`) et täpsemalt pingida ehk
ping -i 3 (intervall) -c 3 (Pakettide arv) -a -s 1024 (-a heli pingi korral,-s 1024 on paketi suurus ) metshein.com

**Miks tehti:**
`ping` saab kontrollida, kas seade on võrku ühendatud ja kas sihtpunkt on kättesaadav.

**commandid:**
```bash
ip a
```
```bash
ping 127.0.0.1
```
```bash
ping 192.168.30.104
```
```bash
ping metshein.com
```
```bash
ping -i 3 -c 3 -a -s 1024 metshein.com
```

**Tulemus:**
Kõik pingimised õnnestusid nii nagu need pidid ja all olev pilt on tõestuseks

-----------------------------------------------------------------------------

<img width="926" height="762" alt="yl02" src="https://github.com/user-attachments/assets/9c9c650a-2f49-4453-8e48-909e3ffb23e5" />

