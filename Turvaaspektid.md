1) ### MIDA TEGIME?

Selleks, et veenduda, et meie rakendus püsib ja edukalt funktsioneerib isegi siis, kui kasutaja input'ina sisestame mõneid SQL lauseid, mis võiksid olemasolevaid tabeleid kustutada - kirjutame registratiooni vormi mõneid selliseid lauseid (täpsemalt DROP TABLE "hobby").

<img width="1680" alt="Screenshot 2019-03-21 at 10 23 29" src="https://user-images.githubusercontent.com/36757639/54740278-85fa7380-4bc3-11e9-8f90-2eafd6d65cce.png">
<img width="1680" alt="Screenshot 2019-03-21 at 10 23 51" src="https://user-images.githubusercontent.com/36757639/54740279-87c43700-4bc3-11e9-9e06-4bc5b6b23ca2.png">

Nagu pildi pealt on näha -> saaksime edukalt registreerida kasutajat nime ja perenimiga **DROP TABLE "hobby"**. Andmed olid edukalt tabeli lisatud ning tabel "hobby" ei olnud kustutatud.

### MIKS NII?

Selle vastu aitab võidelda jdbcTemplate (täpsemalt preparedStatement). Meie projekti puhul kasutame hibernate, mis võtab vastutust Java objekti mappingut relatsiooni andmebaasi enda peale ja sama moodi vatutab turvaaspektide eest.

2) ### MIDA TEGIME?