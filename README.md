# Pod napětím – dotazník k demu

Statická stránka s dotazníkem pro testery dema hry Pod napětím.
Běží na GitHub Pages: https://xdanyi00.github.io/pod-napetim-dotaznik/

Hra ke stažení je v [Releases](https://github.com/xdanyi00/pod-napetim-dotaznik/releases) jako příloha
(`PodNapetim-0.1.0-demo.exe` + `NAVOD.txt`), ne v gitu. Zdrojový kód hry je v soukromém repozitáři.

- Nic neodesílá na server. Tester vyplní dotazník, stránka v prohlížeči vytvoří PDF
  a tester ho pošle na info@automatizacedanyi.com (sdílení na mobilu, stažení + e-mail, nebo text).
- Rozepsané odpovědi se ukládají jen do `localStorage` prohlížeče testera.
- PDF obsahuje odpovědi i ve strojově čitelné podobě (JSON v metadatech „Keywords“) pro pozdější souhrn.

## Soubory
- `index.html` – celý dotazník (otázky v poli `Q`)
- `og.png` – náhled odkazu (WhatsApp, e-mail)
- `promo.mp4`, `promo.jpg` – upoutávka na hru a její náhled (vyrábí `tools/promo` v repozitáři hry, `npm run promo`)
- `vendor/` – pdfmake 0.3.16 (MIT, viz `pdfmake-LICENSE.txt`) s písmem Roboto (Apache License 2.0)
