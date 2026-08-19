# Natural Beauty — a tulajdonossal egyeztetendő adatok

Ez a demó minden szöveges tartalma a briefben megadott, ellenőrzött adatokon alapul. Az alábbi pontok azok, amelyeket **nem találtunk ki**, hanem placeholderként/általános szövegként kezeltünk — a weboldal véglegesítése előtt ezeket a tulajdonossal kell tisztázni.

## Képek
- Minden jelenlegi fotó (hero, Rólunk, szolgáltatások, galéria) **ideiglenes, jogtiszta Unsplash stock kép** — nem a valódi szalont vagy valódi vendégeket ábrázolja. Cserélendő valódi szalonfotókra (belső tér, elkészült munkák) a végleges verzióban.
- A szakember-kártyákon (Kozsda Ágnes, Pecze-Kovács Fruzsina) szándékosan **nincs fotó**, csak monogramos placeholder — nem használtunk fel nem kért, valós személyt ábrázoló stock fotót az ő neveik alatt.

## Szakemberek
- Kozsda Ágnes és Pecze-Kovács Fruzsina bemutatkozó szövege placeholder ("Bemutatkozás egyeztetés alatt") — nincs megbízható forrás a szakmai múltjukról/végzettségükről.
- További munkatársak felvétele esetén új kártya könnyen hozzáadható a `#szakembereink` szekcióhoz (`index.html`).

## Facebook
- A gombot ("Kövess minket Facebookon") elhelyeztük a fejlécben/lábjegyzetben, de **link nélkül (href="#")**, mert nem áll rendelkezésre megerősített Facebook-URL. Egyeztetés után pótlandó `index.html` és a lábléc szekcióban (keresd a `TODO: pontos Facebook URL` kommentet).

## Időpontfoglalás
- Nincs megerősített online foglalási rendszer — az "Időpontot kérek" gombok jelenleg a Kapcsolat szekcióra/telefonhívásra mutatnak. Ha lesz online foglalórendszer (pl. Salonic, Foglalj.hu stb.), a gombok linkje frissítendő.

## Árak
- Sehol nem szerepelnek árak, ahogy a brief kérte — ha a tulajdonos szeretné feltüntetni őket, ahhoz külön egyeztetés szükséges.

## Jogi oldalak
- Az Impresszum és az Adatkezelési tájékoztató oldal **vázlat/placeholder** — cégjegyzékszám, adószám, tárhelyszolgáltató és a teljes GDPR-szöveg még hiányzik, ügyvédi/könyvelői egyeztetést igényel.

## SEO / doménnév
- A `<link rel="canonical">` és az Open Graph adatok egy ideiglenes `naturalbeauty-zuglo.hu` domént feltételeznek — a végleges domén ismeretében frissítendő.

## Google-térkép
- A beágyazott térkép és az "Útvonaltervezés" gomb a megadott cím (1149 Budapest, Egressy út 16.) alapján, kulcs nélküli Google Maps beágyazással működik — érdemes ellenőrizni, hogy a találat pontosan a szalont mutatja-e, illetve a hivatalos Google Business Profile linkre lecserélhető, ha az rendelkezésre áll.
