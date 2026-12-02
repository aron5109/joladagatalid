# Jólagleði – jóladagatal starfsfólks

Gagnvirkt íslenskt jóladagatal með 24 gluggum. Allt er í einni skrá, `index.html`, með innbyggðu HTML, CSS og JavaScript. Engin ytri söfn, leturgerðir eða netþjónn eru notuð.

Hnappurinn **Opna glugga dagsins** opnar glugga dagsins samkvæmt íslenskum tíma (`Atlantic/Reykjavik`) frá 1. til 24. desember. Undir honum er **yfirlit yfir alla 24 gluggana**: liðnir dagar og dagurinn í dag eru opnir, svo hægt er að skoða glugga sem fóru framhjá manni, en framtíðardagar eru læstir. Dagurinn í dag er merktur með gylltum ramma og opnaðir gluggar verða ljósir með hak. Frá jóladegi eru allir 24 gluggarnir opnir, líka eftir áramót. Hvaða gluggar hafa verið opnaðir er vistað í `localStorage` vafrans undir lyklinum `jolagledi-opened`.

Til að prófa annan dag staðbundið: `http://localhost:8000/?previewDate=2026-12-18` (virkar aðeins á localhost).

Þemað er í rauðum jólalitum og snjókorn falla yfir síðuna (slökkt á þeim ef stillt er á minni hreyfingu í stýrikerfinu). Nokkrir gluggar fá litla skreytingu (mús með jólahúfu, vettlinga, jólatré, piparkökuhjarta og jólaköttinn), og frá 12. desember birtist jólasveinn dagsins á glugganum, frá Stekkjastaur til Kertasníkis. Allar teikningar eru SVG sem teiknaðar eru beint í `index.html`.

## Keyra staðbundið

Opnaðu `index.html` beint í vafra, eða keyrðu einfaldan vefþjón í möppunni:

```sh
python3 -m http.server 8000
```

og farðu á <http://localhost:8000>.

## Birting

Síðan er birt sjálfkrafa á GitHub Pages með GitHub Actions (`.github/workflows/deploy.yml`) í hvert sinn sem ýtt er á `main`, eins og Jólakexið. Í Settings → Pages þarf *Source* að vera **GitHub Actions**.

Vefslóð: <https://aron5109.github.io/joladagatalid/>
