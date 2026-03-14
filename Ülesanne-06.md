## Ülesanne 6 — File Permissions ja Õiguste Haldus

**Mida tehti:**
Tegin kataloogi `oigused`, genereerisin sinna faili `who` commandiga,
muutsin file permissione chmod-iga ja kontrollisin erinevate useri õigusi.

**Miks tehti:**
Kasutasime chmod et teada saada mis see on ja kuidas seda kasutada
chmod on tööriist millega saad vahetada kas filei voi directory õigusi kasutades numbritega või tähtedega

**commandid:**
```bash
mkdir ~/oigused
cd ~/oigused
who > oluline_fail.txt
ls -la
```
> <img width="553" height="184" alt="yl06 1" src="https://github.com/user-attachments/assets/34b44114-d554-48b3-8fad-351df1e824b4" /> kaust ja fail loodud, default õigused `-rw-rw-r--`

```bash
ls -la
ls -l oluline_fail.txt
```
> <img width="570" height="160" alt="yl06 2" src="https://github.com/user-attachments/assets/f970ad45-4a43-4bae-acfc-c897c37c79f0" /> õigused kinnitatud `-rw-rw-r--`
```bash
chmod go-rwx oluline_fail.txt
ls -l oluline_fail.txt
```
><img width="553" height="160" alt="yl06 3" src="https://github.com/user-attachments/assets/a8b9893d-6b00-490c-8cbb-db71d40043d5" /> teiste õigused eemaldatud, tulemus `-rw-------`
```bash
chmod u-r oluline_fail.txt
ls -l oluline_fail.txt
cat oluline_fail.txt
```
> <img width="497" height="133" alt="yl06 4" src="https://github.com/user-attachments/assets/c1bb3bb7-d368-4c43-9c3f-e57f048d180e" /> omanikult lugemisõigus eemaldatud, cat annab Permission denied
```bash
cat oluline_fail.txt
sudo cat oluline_fail.txt
```
> <img width="482" height="106" alt="yl06 5" src="https://github.com/user-attachments/assets/0c3d2731-053c-4453-86e0-fc890350eb49" /> tavauser saab Permission denied, root saab sudo-ga lugeda
```bash
chmod 770 ~/oigused
chmod 640 oluline_fail.txt
ls -la ~/oigused
ls -l oluline_fail.txt
```
> <img width="571" height="203" alt="yl06 6" src="https://github.com/user-attachments/assets/705a8cc4-2c8a-48a5-9bdb-dbcd9aa89ba5" /> õigused `rw-r-----`
```bash
chmod 0777 ~/oigused
ls ~/oigused
cd ~/oigused
rm oluline_fail.txt
ls -la ~/oigused
```
><img width="670" height="479" alt="yl06 7" src="https://github.com/user-attachments/assets/b2378c60-9394-4c7d-955d-1f91c62eed8f" /> 0777 järel kaust fully accessible, fail kustutatud successfully

**Tulemus:**
Sain edukalt Linux permission süsteemi. sümboolse (`go-rwx`, `u-r`)
ja numbrilise (`640`, `770`, `0777`) mõlemad töötasid õigesti.
Root saab alati faili lugeda, tavauser sai
Permission denied. chmod 0777 järel omanik sai kausta sisu näha,
sinna siseneda ja faili kustutada.