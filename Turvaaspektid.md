1) ### MIDA TEGIME?

Selleks, et veenduda, et meie rakendus püsib ja edukalt funktsioneerib isegi siis, kui kasutaja input'ina sisestame mõneid SQL lauseid, mis võiksid olemasolevaid tabeleid kustutada - kirjutame registratiooni vormi mõneid selliseid lauseid (täpsemalt DROP TABLE "hobby").

<img width="1680" alt="Screenshot 2019-03-21 at 10 23 29" src="https://user-images.githubusercontent.com/36757639/54740278-85fa7380-4bc3-11e9-8f90-2eafd6d65cce.png">
<img width="1680" alt="Screenshot 2019-03-21 at 10 23 51" src="https://user-images.githubusercontent.com/36757639/54740279-87c43700-4bc3-11e9-9e06-4bc5b6b23ca2.png">

Nagu pildi pealt on näha -> saaksime edukalt registreerida kasutajat nime ja perenimiga **DROP TABLE "hobby"**. Andmed olid edukalt tabeli lisatud ning tabel "hobby" ei olnud kustutatud.

### MIKS NII?

Selle vastu aitab võidelda jdbcTemplate (täpsemalt preparedStatement). Meie projekti puhul kasutame hibernate, mis võtab vastutust Java objekti mappingut relatsiooni andmebaasi enda peale ja sama moodi vatutab turvaaspektide eest.

2) ### MIDA TEGIME?
Kui tegu on kasutaja andmetega, on tähtis, et need ei saaks kasutada, muuta erinevates origin'is. Proovime teha päringut veebilehest, mis on URL http://localhost:8099/#/login.
<img width="1408" alt="Screenshot 2019-03-22 at 08 04 40" src="https://user-images.githubusercontent.com/47411907/54803748-72114900-4c79-11e9-878a-5bd808bfd061.png">

Proovime sisse logida.
<img width="1129" alt="Screenshot 2019-03-22 at 08 05 54" src="https://user-images.githubusercontent.com/47411907/54803755-763d6680-4c79-11e9-9020-561272488c00.png">

On näha, et päringu staatus kood on 403 ehk forbidden, mis tähendab seda, et sellisest origin'ist on võimatu teha päringut. 

## MIKS NII?
Rakendus kasutab CORS, see tähendab seda, et CORS võtab päringud ainult meie rakenduse origin'st. Praegu origin on http://localhost:8098.

<img width="823" alt="Screenshot 2019-03-22 at 08 04 53" src="https://user-images.githubusercontent.com/47411907/54803750-73db0c80-4c79-11e9-8458-8f39d8691813.png">

Proovime sisselogida rakendusse, kui CORS konfiguratsioonis on origin vahetatud http://localhost:8099.

<img width="680" alt="Screenshot 2019-03-22 at 08 12 00" src="https://user-images.githubusercontent.com/47411907/54803920-30cd6900-4c7a-11e9-9606-34cad02958b6.png">

Päring on õnnestunud, sellega CORS konfiguratsioon töötab.

3) ### MIDA TEGIME?
Rakenduses, kus on sisselogimine ja tegutsed andmetega on oluline, et rakendust saaksid kasutada ainult need, kes on registreerinud ja kelle andmed on andmebaasis. Proovime minna profiil lehele ja kuvada andmeid ilma sisselogimiseta.

<img width="1379" alt="Screenshot 2019-03-22 at 08 21 20" src="https://user-images.githubusercontent.com/47411907/54804281-85251880-4c7b-11e9-88b4-e9a1362a30d8.png">

## MIKS NII?
Rakendus kasutab JWT(Json Web Token). See tähendab seda, et kui klient logib sisse, siis ta saab tokenid, mida lisatakse igas päringus Autorization header'isse. Kui tokenid pole, siis päring on keelatud. Tokenid ei küsita URL'ist /login, / ja /register.

<img width="590" alt="Screenshot 2019-03-22 at 08 31 59" src="https://user-images.githubusercontent.com/47411907/54804695-18128280-4c7d-11e9-8429-c3e49c483725.png">

Proovime nüüd sisse logida ja kuvada andmeid.
<img width="1379" alt="Screenshot 2019-03-22 at 08 21 20" src="https://user-images.githubusercontent.com/47411907/54804281-85251880-4c7b-11e9-88b4-e9a1362a30d8.png">
<img width="529" alt="Screenshot 2019-03-22 at 08 26 47" src="https://user-images.githubusercontent.com/47411907/54804500-61ae9d80-4c7c-11e9-956b-9b8d3c74da0d.png">

Saime tokenid, mida on vaja tulevikus kasutada.

<img width="722" alt="Screenshot 2019-03-22 at 08 27 09" src="https://user-images.githubusercontent.com/47411907/54804502-63786100-4c7c-11e9-95c3-ecaf8c417970.png">
<img width="532" alt="Screenshot 2019-03-22 at 08 27 43" src="https://user-images.githubusercontent.com/47411907/54804548-902c7880-4c7c-11e9-9403-af44f12a1afe.png">

On näha, et päring õnnestanud, sellega JWT töötab.

Lisaks, meie rakendus vaatab, kas klient on sisse loginud ja kui ei, siis ei lase kasutajat edasi lehele /profile jne.
<img width="398" alt="Screenshot 2019-03-22 at 08 32 26" src="https://user-images.githubusercontent.com/47411907/54804801-7dff0a00-4c7d-11e9-8130-e29e4cdc3ecd.png">

