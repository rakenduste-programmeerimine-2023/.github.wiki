# 13.09.2022

## Tunnis läbitud teemad

Käisime peamiselt läbi basic JS-i iseärasused, mida meil võib vaja minna Reactiga töötades, ülesanded ja lahendused leiab: [lessons/13-09.2023/basics.js](https://github.com/rakenduste-programmeerimine-2023/lessons/blob/main/13-09-2023/basics.js).

Tutvusime [Create React App-iga](https://create-react-app.dev/) ja tekitasime endale projekti tänase tunni kausta, näidis: [lessons/13-09-2023/ideal-potato](https://github.com/rakenduste-programmeerimine-2023/lessons/tree/main/13-09-2023/ideal-potato)

Seejärel selgitasin, miks on vaja kõiki neid faile ja tutvusime `package.json` vajalikkusega. Tunni lõpus sai ka käivitatud scriptist (saab vaadata `README.md`-st õpetust) ja sai näidatud hot reloadi, kuidas automaatselt leht uueneb, kui muudatusi teha.

## Kodutöö

1. Tutvuda uuesti tunni ajal omandatud ülesannetega ja koduste tööde kaustas võib teha sama `basics.js`, kus proovite läbi funktsioonid, arrow funktsioonid, shorthand arrow funktsioonid, string literals, object literals, spread syntax, map/filter + proovige läbi ka reduce funktsioon. 

2. Lisaks: 
* Näidata läbi näidete `==` ja `===` erinevusi
* Mis on `async/await` ja kuidas kasutada
* Mis on `Promise`-d ja kuidas kasutada

Räägime ka nendest täpsemalt järgmises tunnis, on vaja, et te enne need läbite iseseisvalt 🙂

3. Luua uus CRA kodutööde alla ja muuta `projekti-nimi/src/App.js` sisu ja teha sinna lihtne lehekülg, kus oleks:
* Teie nimi ekraani keskel
* Teie nime all list vähemalt 12-st huvist (võivad olla huvid aine kohta, enda elu kohta - vaba valik)
* Kontaktvorm (3 input fieldi omal vabal valikul) ja ka submit nupp
* Näiteks Call To Action nupp kõige all

Funktsionaalsuseid nendel asjadel ei ole vaja, pigem HTML-i meeldetuletus 🙂

**👉 Tähtaeg 20.09.2023**

# 06.09.2022

## Tunnis läbitud teemad

Soovituslik on kasutada `Discordi` jooksvate küsimuste lahendamisel. Projekti tegemise faasis on Discordi kasutamine kohustuslik (kirjalikud standupid). Kindlasti panna täisnimi, sest vastasel juhul arvan, et see on keegi võõras, kes ei tea, et tuleb panna täisnimi 🙂

Soovituslikult soovituslik käia kaasas ainega, sest võib juhtuda, et kuu aja pärast tundub kõik olevat nagu raketiteadus ja siis hakkab vaevu järgi jõudmise mäng, ja igas muus aines lähevad ka asjad raskemaks 🙂

Mis on `javascript`? Mis tähendab `single threaded`, `non-blocking`, `asynchronous` and `concurrent` nature of JavaScript?

Kodutööd on enda jaoks, mina ei kontrolli neid, vaja teha õigeks kuupäevaks. Kui projekti esitamisel tekitav suuremad küsimused, siis vaatan järgi kodutööd, ja kui kodutööd on tehtud ja vajalikud asjad pole omandatud, siis on probleem minus 😀 Siiani 0 korda ette tulnud, tavaliselt, kes on maha jäänud, siis ei oska ka projekti ajal ja raskused, mis muidu oleksid olnud septembris-oktoobris kandusid projekti tegemisse ja pole enam aega projekti teha 🙂

Tähtis info, et `01.11.2023` on vaja projekt esitada, info tuleb https://github.com/rakenduste-programmeerimine-2023 esilehele jooksvalt. Kui projekti `Discordis` ei esita, siis on juba aine läbi kukutud selleks ajaks. Praegu pole väga tähtis, praegu pigem keskenduda õppimisele.

### Installida arvutisse vaja:
* Git
* VSCode
* Node

Teha `GitHub`is endale aine repo, kuhu hakata tunnitööd/kodutööd pushima. Selleks ka, et kui peate arvutit vahetama, et siis on kõik failid ja info ühest kohast saadaval.

Mis on `NPM`?

Rääkisime, miks lihtsalt package-te allalaadimine ei ole hea mõte ja kuidas võib igasuguseid üleliigseid asju saada, et parem minimaliseerida seda, mida vaja 🙂

Github - 
Lõime enda repo, kloonisime, ja tegime

```
git add .
git commit -m "informatiivne commit message, et pärast on täpselt aru saada, et mis muudetud on"
git push
```

Kellel sellega tekkis probleeme, siis https://docs.github.com/en/get-started/getting-started-with-git/about-remote-repositories#cloning-with-https-urls
macOSiga sain lahendatud installides endale https://github.com/git-ecosystem/git-credential-manager/blob/release/docs/install.md

## Kodutöö

1. Kindlasti proovivge üle ja lahendage võimalikud probleemid Githubiga
2. Enne järgmist muudatuse tegemist kirjutage `git pull`, et tõmmata alla kõik võimalikud muudatused, mis võisid vahepeal toimuda
3. Seejärel uuesti magic combo:

```
git add .
git commit -m "informatiivne commit message, et pärast täpselt aru saada, et mis muudetud on"
git push
```
4. Kes ei jõudnud, siis teha ka enda funktsioon `index.js` faili, et mis võtab sisse muutuja (meie näite puhul nime) ja `tagastab` selle. Eraldi välja printida funktsiooni tagastus kasutades `console.log`-i 🙂 Kui väljendan end ebaselgelt, küsige `Discordis` üle 🙂

5. Lisage oma projekti kausta ka uuesti siis näiteks `lessons` ja `homework` kaustad, neid saab üles pushida siis, kui neil on sisu olemas, ehk tunnitöö kaust tekib sinna kui see index fail näiteks on olemas ja kodutööga samamoodi 🙂

6. Kui veel see esialgne repo ülesseadmine küsimusi tekitav, siis tekitage mitu repot ja testige ja kustutage ära 🙂 võite proovida koos ja ilma README failita, et läbi teha erinevaid variante.

7. Javascripti kohta vaadata: [What the heck is the event loop anyway? | Philip Roberts | JSConf EU](https://www.youtube.com/watch?v=8aGhZQkoFbQ)

8. Vabatahtlikud vaatamised:
* [Asynchrony: Under the Hood - Shelley Vohr - JSConf EU](https://www.youtube.com/watch?v=SrNQS8J67zc)
* [Franziska Hinkelmann: JavaScript engines - how do they even? | JSConf EU](https://www.youtube.com/watch?v=p-iiEDtpy6I)

**👉 Tähtaeg 13.09.2023**

## Järgmine tund

Lähme edasi juba rohkem JS-iga, värskendame HTMLi mälu, installime ka Reacti, proovime lihtsamaid asju ja tunnis lahendame erinevaid ülesandeid 🙂