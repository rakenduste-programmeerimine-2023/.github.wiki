# ☀️ 18.10.2023

## Tunnis läbitud teemad

* Rääkisime projekti minimaalsetest nõuetest: https://github.com/rakenduste-programmeerimine-2023/.github/blob/main/profile/README.md#projekti-minimaalsed-n%C3%B5uded
* Tutvusime projekti vajalike etappidega step by step
* Tutvusime erinevate projekti ideede esitlustega eelmisest aastast
* Saime `Prettier`-i tööle erinevate `*.jsx`, `*.tsx` failidega (tuleb olla failis ja valida `Format Document` ja sealt valida faililaiendi jaoks `default formatter` ja `Prettier`). `PS❕` Võib tekkida `eslint`i ja `prettier`i vahel konflikt, ehk paigaldada ka https://nextjs.org/docs/app/building-your-application/configuring/eslint#prettier
* Käisime läbi näite, kuidas luua `feature branch` `main`i põhjal, kuidas commitida (mis commit message convention, see kirjas ka https://github.com/rakenduste-programmeerimine-2023/.github/blob/main/profile/README.md#kuidas-commitida) ja kuidas teha `pull request`i ja seda vastu võtta. Feature branch stiil, mis meeldis: https://dev.to/varbsan/a-simplified-convention-for-naming-branches-and-commits-in-git-il4 ehk `feature/issue-42/create-new-button-component`
* Samuti näitasin kuidas luua `projekt backlog`, `milestone`-e (sprintide põhjal), kuidas luua issuesid, kuidas saada neid automaatselt sulgeda kui lisada committi ja PR bodysse `closes #number`
* Samuti mis teha, kui ei jõua valmis sprindi jooksul taskidega => liiguvad taskd järgmisesse sprinti

## 🏠 Kodutöö

* Tuvuda mis vahe on `Merge`, `Squash and merge` ja `Rebase and merge` ja miks me kasutame projektis Rebase and merge - https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/incorporating-changes-from-a-pull-request/about-pull-request-merges

* Luua `1 external API call` ja fetchida andmeid ning kuvada oma lehel - otsida free API calls, kindlasti selle eest maksma ei pea. Võivad olla mingisuguste naljade API end point. Leiate siit ka näiteid https://api-ninjas.com/ või https://rapidapi.com 🙂
* Luua `uus tabel` `Supabase`-i ükskõik, mis teemal, kus oleks `vähemalt 5 välja` `k.a. user id` ja muud väljad võivad olla erinevad (string, number, boolean)
* Luua ka `RLS` tabelile `Supabase`-is, kus ainult sisse logitud kasutaja saab accessi
* Luua kõik `4 CRUD`i meetodit frontendist tabeliga interactimisel - lugemine, kirjutamine, muutmine ja kustutamine 🙂

**👉 Tähtaeg 01.11.2023**


# ☀️ 11.10.2023

## Tunnis läbitud teemad

Alustasime Next JS ja Supabase-i üles seadmist ja ühendamist.
1. https://vercel.com/ => `Templates` => `Framework` `Next.js` ja `Database` `Supabase` => `Supabase Starter` => `Deploy`
2. Valida uus projektinimi ja teha ka Supabase integration ära ning panna sama projektinimi ka Supabase-is, location võib olla Saksamaa Central Europe ja võib alustada projekti seed data-ga (linnuke peaks juba olemas olema)
3. Kõik tehtud, siis minna repositooriumisse ja kloonida repo endale arvutisse kasutades vajutades repos `<> Code` rohelist nuppu ja valides sealt `GitHub CLI` lingi. Selleks, et saada `gh` käski kasutada on vaja installida endale https://cli.github.com/
4. Pärast edukalt kloonimist minna projekti kausta (kus on `package.json`) ja kirjutada `npm install` (või `npm i`), mis installib meile `node_modules` kausta
5. Pärast seda vaadata main kataloogis `README` faili ja täita instruktsioone pealkirja alt `Clone and run locally` alates 4. punktist, kus on vaja renameda .env fail
6. Võib jooksutada `npm run dev` ja peaks minema ilusasti tööle
7. Paigaldada MUI https://mui.com/material-ui/getting-started/installation/ ja tutvuda https://mui.com/material-ui/guides/next-js-app-router/ lehega, kuidas teha setup. Põhimõtteliselt on vaja endale `components` kausta lisada ThemeRegistry kaust koos 3 seda sisaldava failiga (https://github.com/mui/material-ui/tree/master/examples/material-ui-nextjs-ts/src/components).
8. Siis on vaja `app/layout.tsx` `<body>` sisse wrappida kogu sisu `<ThemeRegistry> ... </ThemeRegistry>` -ga
9. Tutvuda https://nextjs.org/docs dokumentatsiooniga, et mida tähendavad failid, kuidas routing töötab, mis on server komponendid, kuidas teha vahet klient komponentidega, mis on cache ja kuidas see Next.js-is töötab. 
10. Tutvuda https://supabase.com/ > `Dashboard` > `projektinimi` > `Table Editor` > `New table` võimalustega, tutvuda, mis on `RLS`.
11. Minna `Tabel Editor` > `todos tabel` > ja paremalt `<> API` ja tutvuda erinevate võimalustega interactida tabeliga
12. `app/globals.css` faili sisu ära kustutada ja ka `layout.tsx` eemaldada `main`-i className-id ning asendada enda MUI layoutiga Reactist ehk lisada navigatsioon enda varem tehtust
PS! Võimalik, et siin tekib probleem client ja server komponentidega, abi saab Next.js dokumentatsioonist
13. Liigutada `app/page.tsx`-st loogika, millega saadakse `user` ja kuvatakse kas welcome või Login nuppu ja integreerida see enda headerisse/appBari
14. Edaspidi te võite kasutada Tailwind CSSi, aga praegu main setupi teeme MUI-ga, Tailwindi võite kasutada kõrvalisena õppimiseks soovi korral. Samuti jätame TypeScripti projekti, kui tahate õppida, aga võite samas uued komponendid ja vajalikud failid teha *.js/*.jsx lõpuga
15. Eemaldada `_examples`-i kaustast alakriips ja siis saate minna aadressile `localhost:3000/examples/server-component` ja peaks näitama tühja massiivi
16. Registreeruda enda `localhost:3000` ja peaksite saama sisse logida ning minna uuesti server-component aadressile ja seal peaks olema 3 todod näha JS objektidena.


## 🏠 Kodutöö

1. Tutvuda dokumentatsioonidega ja teha enda Next.js disain MUI komponentidega ehk lisada ka oma varem tehtud header ja appBar
2. Vaadake, et saate ka userit kuvada enda appbaril ja mitte logituna siis Login nuppu MUI disainiga. 
3. Samuti muuta `app/login/page.tsx` komponenti ja värskendada seda MUI elementidega.
4. Tutvuda `examples/server-component`-iga ja luua eraldi path `localhost:3000/todo`, mis kuvaks kõiki todo-sid.
5. Luua võimalused lisada todo-sid juurde ehk oleks eraldi leht või näiteks todode kuvamise all, mis avaks formi, läbi mille saab juurde lisada todo-sid

Lõpuks siis peaks olema kogu teie Next.js layout MUI-ga tehtud, implementeerida enda varem tehtud navigatsioon/app bar (endiselt võimalik probleem tekib server ja klient komponentidega, tutvuda Next.js dokumentatsioonis sellega ja otsida selle kohta) ja aadressil localhost:3000/todo peaks saama sisse loginud kasutaja siis näha kõiki enda todo-sid ja ka lisada juurde todo-sid 🙂

Kindlasti tutvuda ka projekti informatsiooniga https://github.com/rakenduste-programmeerimine-2023

Kellel see liiga kiiresti valmis, siis tekitada võimalus ka muuta ja kustutada todo-sid. Nendele operatsioonidele vastavalt on vaja lisada ka juurde RLS policy-d todo tabelis 🙂


**👉 Tähtaeg 18.10.2023**

# ☀️ 04.10.2023

## Tunnis läbitud teemad

Tegime frontendiga tööd
* Tutvusime minu lihtsa veebilehe MUI variandina, mis jäi eelmine kord kodutööna teha (siin on näha muudatused, mida tegin ja kuidas sisu ümber tõstsin: [commit](https://github.com/rakenduste-programmeerimine-2023/ideal-potato/commit/1f600b303c5bf6fc6e3788d2ab8118fdc7d39671))
* Tutvusime, miks `useEffect`iga on vaja returniga eemaldada võimalikud `eventListenerid` ja `subscriptionid`
* Tutvusime, et kuidas töötavad komponentidel `children renderdaime`, et kui tahta `<></>` tagide vahepeal paigaldada teisi komponente
* Tutvusime `conditional renderinguga` ja `truth tabeliga` (&&)
* Paigaldasime [`react-router-dom`](https://reactrouter.com/en/main) 'i CRA projekti ja oli vaja teha lihtne routing kasutades JSX-i (link: https://reactrouter.com/en/main/start/tutorial#jsx-routes). Kindlasti tutvuda dokumentatsiooniga ja vaja kasutada ka `<Outlet />` komponenti, mida on vaja importida oma root elementi 🙂

PS‼️ Kui te jooksustate frontendi `npm run start`, siis te tõenoliselt võite saada `404` errori pärast `react-router-dom` -i paigaldamist, see on lihtsalt sellepärast, et kui browseris avaneb link `localhost:3000`, siis ta läheb kohe `localhost:3000/projektinimi`, aga seda route-i pole olemas, ehk kustutage projektinimi ära sealt ja las olla lihtsalt localhost:3000 - siis peaks töötama 🙂

Tegime backendiga tööd
* Tekitasime uue folderi nimega näiteks `backend`
* Kasutasime käsku `npm init -y` ehk alustasime oma projekti loomist `package.json` loomisega
* Installisime `express` package (https://www.npmjs.com/package/express), mida hakkame kasutama backendina
* Copy-pastesime `Hello World` näite aadressilt https://expressjs.com/en/starter/hello-world.html. Tegime ka paar muudatust seal pordi osas, kuna muidu meie frontendi ja backendi port oleks sama. 
* Kirjutasime package.json faili uue scripti juurde ja nägi välja nii:
```js
"scripts": {
    "dev": "node index.js",
    "test": "echo \"Error: no test specified\" && exit 1"
  },
```
* Kirjutasime `backend` kaustas olles `npm run dev` ja siis saab minna aadressile `localhost:port` ja peaks saama oma `Hello World` näite teksti
* Installisime [Postmani](https://www.postman.com/), millega saame hakata proovida backendi APIsid ja mitte läbi browseri
* Installisime `nodemon` package (https://github.com/remy/nodemon) hetkel tavalise dependencina, pärast saame ümber installida devDependecina, kui saame aru, et miks 🙂
* Kirjutasime `package.json` -is dev scripti ümber nüüd mitte `node index.js` vaid `nodemon index.js`
```js
"scripts": {
    "dev": "nodemon index.js",
    "test": "echo \"Error: no test specified\" && exit 1"
  },
```
* Tutvusime, mis on meie endpointide `request` ja `response` ja mida saab teha näiteks `request.body` ja `request.params` -itega, samuti kasutasime url riba parameetreid ja lugesime neid ning saatsime tagasi kliendile
* Tutvusime, mis on middleware ja milleks seda kasutada (näiteks authentication)
* Tutvusime, mis tähendab `CRUD` (`create`, `read`, `update`, `delete`)
* Kui teha päring `localhost:port/cats` `get`-i, siis peaks saama errori `"Noup"` - leidsime üles, miks see tekkis, samuti leidsime lahenduse, et oli vaja Postmaniga saata kaasa `Body` > `Raw` > valida `Text` asemel `JSON` ja sisestada minimaalselt JSON sisu:
```js
{
    "name": "Omanimi"
}
```
* Tekitasime kasside näite `controllers/cats.controller.js`, `routes/cats.routes.js`, (pärast tundi refactordasin) `middlewares/cats.middlewares.js` ehk tõstsin middlewared routes-i seest välja ja panin eraldi, et routes fail hooliks ainult routesitest
* Muutsin ka semantilist tähendust `cat > cats`, kuna meil on pidevalt mitmete kassidega tegu
* Kirjutasime loogika `cats/controller.js` -i, et kuidagi võimaldada andmetega mängimist, hetkel andmebaasi asemel on meil lihtsalt massiiv, mis nullib igakord ära, kui server restarditakse

Minu CRA projekti näide asub: https://github.com/rakenduste-programmeerimine-2023/ideal-potato/

## 🏠 Kodutöö

Alustuseks teha refactordus ja liigutada sisu
* Luua enda projekti kaustas (mul `ideal-potato`) uus folder `frontend` ning liigutada sinna kõik kaustas olevad failid väljaarvatud peidetud `.git` kaust
* Liigutada oma backend kaust samuti enda `ideal-potato` kausta
* Projekti kaustas teha samuti `npm init -y` ja lisada `.gitignore` fail ka peakausta, kus sees oleks vähemalt `/node_modules`
* Kindlasti vaadata, et teil `frontend` ja `backend` kaustas oleksid ka oma `.gitignore` `/node_modules` sisuga
* Lisada backend kausta samuti `.prettierrc` fail sama sisuga, mis `frontend` kaustas
* Projekti kaustas installida [concurrently](https://www.npmjs.com/package/concurrently) käsuga `npm i -D concurrently`
* Projekti kausta package.json -isse lisada scriptid:
```js
  "scripts": {
    "frontend": "cd frontend && npm run start",
    "backend": "cd backend && npm run dev",
    "dev": "concurrently \"npm run frontend\" \"npm run backend\"",
```
* Nüüd saate projekti peamisest kaustast kävitida kas `npm run frontend`, `npm run backend` või mõlemad korraga `npm run dev`
* VSCode-is vaadake, et teil oleks mõistlik number faile jälgitud nt alla 80, kui teil on seal mingi mingisugune üle 200 või 10K, siis tähendab, et kusagil ei ole arvestatud `.gitignore` faili ja tahab laadida ka üles `/node_modules` kausta, mida me ei lae GitHubi üles 🙂

Lõpuks peaks siis teie github.com/kasutaja/projektinimi kaust välja nägema sarnaselt nagu minul https://github.com/rakenduste-programmeerimine-2023/ideal-potato, kus on kohe näha siis põhikaust + backend kaust + frontend kaust

Järgmiseks
* Tutvuda iseseisvalt, mis vahe on `require` ja `import from` (kuna meie frontend ja backend import/exportid on veidi erinevad, siis küsimus - miks?)
* Lõpetada `controllers/cats.controller.js` update ja delete. Update loogikana võite kasutada, et kui leiab vaste, et siis lisab näiteks ühe * nime lõppu.

Järgmiseks
* Luua todo kohta controller ja kõik CRUD routid, middleware ei pea lisama. 

Todo oleks samuti massiiv nagu catsides on, aga mitte stringi kujul, vaid objekt näiteks: 
```js
{ 
  id: "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
  title: "Bring milk",
  priority: 0,
  created: 1696588906169,
  updated: null,
  deleted: false 
}
```

* `id` genereerimiseks kasutada [uuid](https://www.npmjs.com/package/uuid) packaget (universal(ly) unique identifier), et ei peaks ise käsitsi neid looma 🙂
* `title` oleks stringi kujul
* `priority` saate ise välja mõelda, hetkel mul oleks 0 oleks kõige vähem tähtsam ja numbrid suureneksid vastavalt vajadusele
* `created` looksime todo luues timestampi praegusest hetkest kasutades `Date.now()`, tuleb näiteks kujul: `1696588906169` - miks oleks hea lisada näiteks timestamp ja mitte näiteks `new Date().toString()`, mis annaks "Fri Oct 06 2023 13:44:11 GMT+0300 (Eastern European Summer Time)" või isegi `new Date()`, mis tagastaks `Date objekti?`
* `updated` oleks defaultina null, et kui hakata pärast tegema put/update endpointi, siis seda saab fieldi saab uuendada
* `deleted` oleks defaultina false, et kui kustutame mingit TODO-d, et siis tegelikult ta ei kustuks, vaid lihtsalt otsustame näiteks get endpointina välja filtreerida kõik todo-d, mille deleted on true. Ehk "andmebaasi" otsekui jäävad kõik kirjed alati alles, lihtsalt muudame flagi true/false vahel. See võimaldab hiljem ka taastada andmeid paremini vajadusel ning hiljem võime lisada ka admin dashboardi kõikide andmete kuvamiseks frontendi.

* Postman-iga vaadake ja proovige teha kõik `CRUD` tegemised läbi 

* Kui see kõik on lihtne ja tehtav juba, siis võite ka frontendiga juba hakata testima, et luua eraldi kasside ja todo page-id ja komponendid, et kuvada andmeid, nendega manipuleerida läbi frontendi

⭐️ **Lisatud 07.10.2023 21:30** ⭐️
* Kui tekitada `post endpoint`, siis uue todo loomiseks oleks vaja `body` -ga kaasa saata `JSON` kujul:
```js
{
  "title": "Uus todo pealkiri",
  "priority": 0
}
```
See tähendab, et kliendi poolt tuleb ainult `title` ja `priority`, serveri poolt ise lisate `id`, `created`, `updated`, `deleted` väljad sellele objektile, mis salvestub massiivi 🙂
* `get` endpointiga lihtsalt vaja kuvada kõiki todo elemente, mille deleted on false. Ideaalis oleks vaja ka deleted väli peita, aga see pole praegu tähtis 🙂
* `put/update` endpointiga oleks vaja `body`-ga kaasa saata `id`, `title`, `priority` ehk backendis leiate `id` abil massiivist todo üles, kui leitud, siis uuendada `title` ja `priority`, `created` jääks samaks, `updated` uuendada backendis, `deleted` jääks samaks
* `delete endpointiga` oleks vaja `body`-ga kaasa saata `id`, ehk backendis leiate `id` abil massiivist todo üles ja siis muudate backendis `deleted` `true`-ks, ja siis saate ka vaadata, et `get`-iga enam seda todo-d ei tohiks tulla

**👉 Tähtaeg 11.10.2023**

# ☀️ 27.09.2023

## Tunnis läbitud teemad

* Jõudsime teemani, mis tähendab `SPA` (Single page application)
* Paigaldasime meie `CRA` projekti `MUI` (https://mui.com/)
* Kordasime veidi `CSS`-i üle kuidas ekraani keskele panna elemente.
* `Ternary operator` ehk kuidas Reactis kuvada vastavalt `boolean` väärtustele komponente
* Tekitasime komponente, et ühele anda edasi `propsidena` `useState` boolean väärtust ja teisele komponendile funktsiooni, et muuta boolean väärtust
* Tegime `form`i, tutvusime, kuidas vältida lehe reloadimist Reactis, mida meil ei ole vaja
* Kordasime üle eelmise tunni, et miks `setState(count + 1)` ei ole hea mõte kasutada ja miks kutsuda `setState(previousState => previousState + 1)` võimaldab ennetada anomaaliaid, kui tekivad `async` actionid
* Tutvusime kontseptsiooniga nagu `prop drilling` ja miks see võib olla väga ebaefektiivne viis liigutada andmeid komponentide vahel
* Tutvsuime `createContexti` ja `useContext`-ga ja kuidas läbi `context provider`i on võimalik kõikidele alamkomponentidele edasi võimaldada state-i jagamist
* Tutvusime `API` mõistega ja mis see tegelikult tähendab
* Tutvusime [JSONPlaceholder](https://jsonplaceholder.typicode.com/)-iga ja tegime ühe näite selle põhjal
* Kasutasime ka `.map()` funktsiooni JSONPlaceholderist andmete kuvamisel
* Samuti lõime dünaamilisemalt `Maths` komponendis nuppude loomise

Minu CRA projekti näide asub: https://github.com/rakenduste-programmeerimine-2023/ideal-potato/

27-09-2023 tunni tehtud muudatused on näha siin: https://github.com/rakenduste-programmeerimine-2023/lessons/blob/main/27-09-2023/README.md

3 erinevat committi on erineval ajal tehtud, et saate sammudena näha 🙂


## 🏠 Kodutöö

Luua endale App.js -i MUI-ga ennast ja enda huvisid tutvustav leht, kus oleksid:
* `App Bar` mingisuguse menüüga, mis ei pea kuhugi veel viima
* Tutvuda ja kasutada `Layout` komponentidega nagu `Box`, `Grid v2` 
* Teie nimi (seal kasutada `Typography` komponenti) 
* Huvide kuvamiseks kasutada dünaamiliselt `.map()` funktsiooni ja kuvada list-elemendid (`List` komponent näiteks)
* Vorm (võib olla kontakteerumise/tagasiside vorm), kus nupule vajutades `console.log`-iks välja inputide fieldid nimed ja väärtused (eelmise tunni teema ja `TextField` komponent, ja võite lisada ka `field validation`i mingisuguse)
* Ja ka `call to action` nupp (`Button`)

Luua ka eraldi komponent, millega fetchime [JSONPlaceholder](https://jsonplaceholder.typicode.com/) -ist andmeid, kuna JSONPlaceholder kasutab JSON Server -it, siis täpsem dokumentatsioon asub siin: https://github.com/typicode/json-server
* Genereerida 2 suvalist numbrit (1-100) ja pärida need 2 postitust, salvestada useState-iga data ja kuvada
* Samuti pärida 2 suvaliselt valitud postituse kommentaare ja kuvada kommentaarid õige postituse all 🙂

Neile, kellel soov rohkem omandada, siis:
* Kasutada `createContext` ja `useState` `App` tasandil
* Kasutada `context provider`-it, et wrappida kõik alamkomponendid ja anda edasi value-na setState
* Fetchimise komponendis kasutada `useEffect`iga ja kutsuda välja `setState`, et app tasandil uueneks state ja siis sama komponent saaks läbi `useContext`i kuvada globaalsesse contexti salvestatud andmeid (vastandlikult siis mitte kohalikku state-i, vaid kuhugi, kuhu oleks kõikidel App alamkomponentidel vajadusel juurdepääs)

**👉 Tähtaeg 04.10.2023**

# ☀️ 20.09.2023

## Tunnis läbitud teemad

Alustuseks lõime uue repo enda Githubis Reacti jaoks ilma README failita ja siis lõime CRA-ga eraldi folderisse (mitte meie rakenduste programmeerimise alla). Pärast määrasime CRA projekti kaustas remote origin urli ja pushisime üles kõik, et oleks näha teie repos kõiki CRA faile 🙂

Pärast seda installisime `dev-dependencina` `gh-pages`, et võimaldada Reacti failide deploymist ja kasutada `Github Pages` funktsionaalsust, et kuvada builditud versiooni meie äpist. Info package.json täiendamiseks on siin: https://github.com/gitname/react-gh-pages

Tegime ka deploy, nägime, et tekkis gh-pages branch meie reposse ja suunasime Github Page settingutest sellele branchile ja saime näha deployitud Reacti lehte. Edaspidi võib ka vajadusel hostida oma Reacti buildi ka seal, kui muud alternatiivi ei ole.

Paigaldasime `VSCode` extensionitest:

* `Prettier code formatteri` (blue checkmark, Prettier), et ei peaks hakkama käsitsi formattima koodi. Määrasime default formatteriks, VS Code settingutest panime ka linnukese "Format on Save". 

`.prettierrc` sisu kirjutasime üle järgnevaga:
```
{
  "semi": false,
  "tabWidth": 2,
  "printWidth": 80,
  "singleQuote": false,
  "jsxSingleQuote": false,
  "bracketSpacing": true,
  "bracketSameLine": false,
  "trailingComma": "none",
  "arrowParens": "avoid",
  "singleAttributePerLine": true
}
```

* `Quokka` (blue checkmark, Wallaby.js), millega on võimalik jooksvalt JS faile muutes näha outputi IDE-s. 
* `ES7+ React/Redux/React-Native snippets` (dsznajder)
* `Auto Import` (steoates)
* `Path Intellisense` (blue checkmark, Christian Kohler). 

Paralleelselt töötasime ja kordasime basic JS teemasid, tõenäoliselt suuremas mahus viimast korda. 

Läbitud teemad: 
* IIFE
* == ja === erinevus
* '1' stringi numbriks muutmise viisid
* Kahe muutuja väärtuste vahetamine
* Promisid ja async/await lühitutvustus
* Array deconstructing
* Object deconstructing
* Üherealine safeguard return, kui miski vajalik puudu

Läitud teemad: [quokka.js](https://github.com/rakenduste-programmeerimine-2023/lessons/blob/main/20-09-2023/quokka.js) ja [promises.js](https://github.com/rakenduste-programmeerimine-2023/lessons/blob/main/20-09-2023/promises.js)

Minu CRA projekti näide asub: https://github.com/rakenduste-programmeerimine-2023/ideal-potato/

20-09-2023 tunni tehtud muudatused on näha siin: https://github.com/rakenduste-programmeerimine-2023/ideal-potato/commit/e719827e43b7199d35557201545d37c9c66bac54


## 🏠 Kodutöö
* Kui te olete eelmise tundide asju vahele jätnud või ei ole järgi jõudnud tunnis läbitud asjadega ja kodutöödega, siis soovitan soojalt järgmiseks korraks kõik ära teha. Kui tunnis tekivad küsimused, mida me juba oleme läbinud kas tunnis või on olnud ülesanne kodutööna ära teha, siis see jääb teie vastutusele ise järgi jõuda. Iga tund ma eeldan, et olete kõik seni ära teinud ja kõik on arusaadav, kui ei ole arusaadav võite alati `Discord`is `#homework` kanalil üle küsida 🙂

* Kellel ei ole korda tehtud kaustad oma rakenduste programmeerimise kaustas, siis olge head ja tehke seda kohe 🙂

Näiteks: `rakenduste programmeerimise` kaust, seal all võiksid olla `homework` ja `lessons` eraldi kaustad ja nende mõlema all võiksid olla tundide põhjal eraldi kaustad (näiteks: [rakenduste-programmeerimine-2023/lessons](https://github.com/rakenduste-programmeerimine-2023/lessons)), mis sisaldavad kõiki faile, mida te nendes tundides tegite. Peamine eesmärk on selles, et kui eksamil tekib küsimus teie aine läbimise suhtes, et siis teil oleks korrektselt ette näidata, et mis teil on tehtud ja millal. Teine eesmärk on see, et kui hakkate tegema projekti, et siis teil ka endal parem järgi vaadata, et mis tundidel, mida me tegime ja kust vaadata korrektselt 🙂

* Vaadata üle kõik basic JS-i teemad, et kindel olla, et midagi ei jäänud arusaamatuks
* Kirjutada eraldi `README.md` faili `homework/20-09-2023` kausta, et mida tähendavad kõik `.prettierrc` faili conf settingud
* Kirjutada eraldi `README.md` faili `lessons/20-09-2023` kausta, et suunata edasi oma CRA projekti reposse (näiteks: [rakenduste-programmeerimine-2023/lessons/20-09-2023/README.md](https://github.com/rakenduste-programmeerimine-2023/lessons/blob/main/20-09-2023/README.md)), et oleks näha, et te tegite tunnitööd ja tunnitöö raames arendasite teist repot.

CRA loodud projektiga:
* Lisada `Maths` komponenti `state`-i muutmiseks `+1` `+10` `+100` ja `-1` `-10` `-100` nupud ning kontrollida, kas töötab
* Uurida, miks `setCount(count + 1)` kasutamisega võib tekkida probleeme
* Võtta eelmise kodutöö jooksul tehtud nimi + meeldivused + form + call to action ja tehke sellest komponent, võimalusel võite ka lisada propse sinna endal vabal valikul 🙂 Võite uurida ka, kui teil listis mitu elementi, siis kuidas võiks kasutada .map() funktsiooni, et kuvada paremini 🙂 Kuvage ka `App.js` -is oma komponent enne kolme `<Maths />` komponenti
* Luua enda vabal valikul uus komponent, mille funktsionaals määrake ise, aga peab kasutama `useState` -i. Uus komponent võtab vastu vähemalt 4 propsi ning kasutage kindlasti react arrow funktsiooni parameetrites object decontructionit, et vastu võtta propsid - kui miski on arusaamatu, küsige üle 🙂 Kuvage ka `App.js`-is oma komponent enne kolme `<Maths />` komponenti

**👉 Tähtaeg 27.09.2023**


# ☀️ 13.09.2023

## Tunnis läbitud teemad

Käisime peamiselt läbi basic JS-i iseärasused, mida meil võib vaja minna Reactiga töötades, ülesanded ja lahendused leiab: [lessons/13-09.2023/basics.js](https://github.com/rakenduste-programmeerimine-2023/lessons/blob/main/13-09-2023/basics.js).

Tutvusime [Create React App-iga](https://create-react-app.dev/) ja tekitasime endale projekti tänase tunni kausta, näidis: [lessons/13-09-2023/ideal-potato](https://github.com/rakenduste-programmeerimine-2023/lessons/tree/main/13-09-2023/ideal-potato)

Seejärel selgitasin, miks on vaja kõiki neid faile ja tutvusime `package.json` vajalikkusega. Tunni lõpus sai ka käivitatud scriptist (saab vaadata `README.md`-st õpetust) ja sai näidatud hot reloadi, kuidas automaatselt leht uueneb, kui muudatusi teha.

## 🏠 Kodutöö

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

# ☀️ 06.09.2023

## Tunnis läbitud teemad

Soovituslik on kasutada `Discordi` jooksvate küsimuste lahendamisel. Projekti tegemise faasis on Discordi kasutamine kohustuslik (kirjalikud standupid). Kindlasti panna täisnimi, sest vastasel juhul arvan, et see on keegi võõras, kes ei tea, et tuleb panna täisnimi 🙂

Soovituslikult soovituslik käia kaasas ainega, sest võib juhtuda, et kuu aja pärast tundub kõik olevat nagu raketiteadus ja siis hakkab vaevu järgi jõudmise mäng, ja igas muus aines lähevad ka asjad raskemaks 🙂

Mis on `javascript`? Mis tähendab `single threaded`, `non-blocking`, `asynchronous` and `concurrent` nature of JavaScript?

Kodutööd on enda jaoks, mina ei kontrolli neid, vaja teha õigeks kuupäevaks. Kui projekti esitamisel tekitav suuremad küsimused, siis vaatan järgi kodutööd, ja kui kodutööd on tehtud ja vajalikud asjad pole omandatud, siis on probleem minus 😀 Siiani 0 korda ette tulnud, tavaliselt, kes on maha jäänud, siis ei oska ka projekti ajal ja raskused, mis muidu oleksid olnud septembris-oktoobris kandusid projekti tegemisse ja pole enam aega projekti teha 🙂

Tähtis info, et `01.11.2023` on vaja projekt esitada, info tuleb https://github.com/rakenduste-programmeerimine-2023 esilehele jooksvalt. Kui projekti `Discordis` ei esita, siis on juba aine läbi kukutud selleks ajaks. Praegu pole väga tähtis, praegu pigem keskenduda õppimisele.

Installida arvutisse vaja:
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

## 🏠 Kodutöö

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

Järgmine tund

Lähme edasi juba rohkem JS-iga, värskendame HTMLi mälu, installime ka Reacti, proovime lihtsamaid asju ja tunnis lahendame erinevaid ülesandeid 🙂