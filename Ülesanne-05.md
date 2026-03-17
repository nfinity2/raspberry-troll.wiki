## Ülesanne 5

**Mida tehti:**
Tegin 3 kasutajat (kasutaja1, kasutaja2, kasutaja3) koos paroolidega
logisin sisse kasutaja1-ga, lõin grupi "harjutus5", lisasin kõik
kasutajad sinna, renameisin grupi "harj5"


**Miks tehti:**
Saada aru kuidas teha kasutajaid, kuidas panna neid gruppi ja anda erinevaid õigusi kuidas gruppi nime vahetada jne

**commandid:**
sudo groupadd harjutus5
```
sudo usermod -aG harjutus5 kasutaja1
sudo usermod -aG harjutus5 kasutaja2
sudo usermod -aG harjutus5 kasutaja3
```
```bash
sudo groupmod -n harj5 harjutus5
```
```bash
grep "kasutaja" /etc/passwd
```
```bash
groups kasutaja1
groups kasutaja2
groups kasutaja3
```
```bash
grep "harj5" /etc/group
```
```bash
journalctl | grep "kasutaja1"

```

**Tulemus:**
Tegin 3 kasutajat UID-dega 1001-1003, renameisin grupi
harjutus5 > harj5, lisasin kõik kasutajad sinna, journalctl
vaatasin et kasutaja1 login õnnestus

<img width="1242" height="593" alt="yl05" src="https://github.com/user-attachments/assets/d8312abb-c199-4812-b4e8-c4f3aa00ffcd" />


