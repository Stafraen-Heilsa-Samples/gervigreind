# Gervigreindarstefna og notkun

Stofnunin nýtir gervigreindartól að miklu leyti til að hafa eftirlit með kóðaskilum á lausnum.

Verkefnateymi sem vinna fyrir stofnunina eru mörg og mikið af kóða er skilað inn til útgáfu í prófunar- eða raunumhverfi í viku hverri. Gervigreindin aðstoðar okkur við eftirlit á slíkum skilum.

Þessi geymsla birtir skipanirnar (e. prompts) sem notaðar eru við yfirferðina, svo verksalar geti lesið nákvæmlega eftir hverju er farið og yfirfarið eigin kóða áður en honum er skilað.

## Á hverju byggir yfirferðin

Efni eftirfarandi handbóka sem stofnunin gefur út er notað sem leiðarvísir fyrir gervigreindina:

- Þróunarhandbók
- Hönnunarhandbók
- Rekstrarhandbók
- Tæknistefna
- Gæðahandbók

Auk þess tekur gervigreindin mið af öryggis- og persónuverndarsjónarmiðum sem skilgreind eru af öryggisstjóra stofnunarinnar og persónuvernd. Skipanirnar vísa í kafla handbókanna við hverja reglu og sama tilvísun fylgir hverri athugasemd, svo hægt sé að rekja hana.

Handbækurnar eru ávallt gildandi heimild: https://island.is/s/stafraen-heilsa/stefnur

## Hvernig yfirferðin fer fram

1. **Sjálfvirk yfirferð á pull request.** Verkflæðið `00-pr-review.yml` í hverri kóðageymslu vísar á þá skipun sem á við um tæknistaflann. Yfirferðin keyrir á PR frá `feature/`, `bug/` og `hotfix/` greinum (Handbók um afhendingu hugbúnaðar, kafli 8.1). Þar sem nýja afhendingarferlið hefur verið virkjað (í innleiðingu) hefst yfirferðin þegar allar aðrar athuganir á PR eru búnar og grænar.
2. **Umfang.** Farið er yfir nýjan og breyttan kóða í PR, og eldri skrár aðeins ef breytingin snertir þær beint. Gervigreindin les einnig fyrri umræðu á PR.
3. **Yfirferðarskjal verður alltaf til.** Skipanirnar krefjast þess að yfirferðarskjal og mæliskjal séu útbúin þó engar athugasemdir finnist; skjalið er formleg skráning á yfirferðinni. (Undantekning: eldri Next.js skipunin svarar aðeins „Everything looks good!“ ef ekkert finnst.)
4. **Athugasemdir með alvarleikastigi**, flokkun (`Org-Policy`, `Best-Practice`, `Security-Standard`), staðsetningu í kóða, tillögu að lagfæringu og tímamati.
5. **Niðurstaða.** Ein athugasemd af stiginu Critical þýðir að staðan er „NOT READY FOR PRODUCTION“.
6. **Hvar niðurstaðan birtist.** Samantekt er birt sem athugasemd (comment) á PR. Þar sem nýja afhendingarferlið er virkt er yfirferðarskjalið auk þess skrifað inn á grein PR-sins.

### Alvarleikastig

| Stig | Skilgreining í skipununum |
| --- | --- |
| Critical | Stöðvar útgáfu eða brýtur bindandi kröfu; PR er hafnað þar til lagfært. |
| High | Verulegur galli eða frávik sem verður að laga; tímasetning og forgangur samkvæmt samkomulagi aðila. |
| Medium | Ætti að laga en stöðvar ekki útgáfu. |
| Low | Minniháttar ábending; ekki skilyrði fyrir samþykki. |
| Unknown | Notað þegar upplýsingar vantar til að staðfesta athugasemd; skipunin lýsir þá hvað vantar. |

Í eldri Next.js skipuninni gilda sérreglur: athugasemd sem byggir eingöngu á handbókarkröfu (`Org-Policy`) fær aldrei Critical og stöðvar ekki útgáfu, heldur fer í flutningsskuld (migration backlog). Raunverulegir gallar, öryggisveikleikar og brot á WCAG 2.2 A/AA stöðva útgáfu eins og annars staðar.

### Einkunnir

Hver yfirferð gefur þrjár einkunnir á kvarðanum 1–5, þar sem 1 er verst og 5 best:

1. **Viðhald** (Maintenance) – hversu auðvelt er að viðhalda kóðanum til lengri tíma, einnig fyrir nýja forritara.
2. **Rekstur** (Operations) – hversu auðvelt er að reka lausnina; eru villuboð skýr og gagnleg. (Í pakkaskipuninni: hversu auðvelt er að taka pakkann í notkun og uppfæra hann.)
3. **Flækjustig** (Complexity) – flækjustig kóðans og hvort athugasemdir í kóða skýri flókna hluta.

Framendaskipunin bætir við einkunn fyrir endursmíðanleika (Rebuild) og eldri Next.js skipunin fyrir flutningshæfni (Migration readiness).

### Sjálfvirkar lagfæringar

- Gervigreindin lagfærir sjálf þau atriði sem hún hefur mikla vissu um: öll atriði af stærðinni Small og þau Medium atriði sem hún er viss um. Aðeins einfaldar, vélrænar lagfæringar; ekki breytingar á högun eða hönnun.
- Lagfæringarnar koma sem **eitt commit** beint á grein PR-sins, með titli sem byrjar á `devin-autofix:`. Saga forritarans er aldrei endurskrifuð og PR er aldrei sameinað (merge) af gervigreindinni.
- Lagfæringin er **skyldubundin**. Á PR birtist athugasemdin „Devin auto-fix applied (mandatory)“ með hakboxi merktu `DEVIN-AUTOFIX-OPT-OUT`.
- **Að hafna lagfæringu:** eigandi PR afturkallar commitið (`git revert <sha>`), hakar í `DEVIN-AUTOFIX-OPT-OUT` boxið og svarar athugasemdinni með ástæðu. Þá ýtir gervigreindin engu frekar á greinina, en eigandinn tekur ábyrgð á sambærilegri lagfæringu og athugasemdirnar standa áfram opnar.
- Afturköllun **án** haks telst ekki höfnun: lagfæringin er sett inn aftur við næstu yfirferð og skráð sem High athugasemd.
- Ef ekki tekst að ýta á greinina er breytingin birt sem diff í athugasemd á PR og eigandinn setur hana inn sjálfur.
- Á `hotfix/` greinum eru engar sjálfvirkar lagfæringar gerðar. Þar fylgir hverri athugasemd aðeins tillaga að lagfæringu (Handbók um afhendingu hugbúnaðar, kafli 8.4).

### Undanþága prófunarkóða

Verkefni undir `Tests/` eru undanþegin gæðahliðum sem gilda um kóða sem keyrir í raunumhverfi (warnings-as-errors, greiningarpakkar, reglusett, stílreglur, skjölunarkröfur). Slakari stillingar í prófunarverkefnum eru ekki athugasemd. Einu gæðakröfurnar sem gilda um prófunarkóða eru þekjumörkin (≥80% á nýjum og breyttum kóða, ≥65% í heild og má ekki lækka milli útgáfa) og að hverri villu- eða afturfararlagfæringu fylgi nýtt próf.

## Skipanir

| Tæknistafli | Skipun | Hvenær á hún við |
| --- | --- | --- |
| .NET bakendi | [dotnet](kóðaskil/dotnet/devin-dotnet-release-review.prompt) | Þjónustur og API í C#/.NET – samþykkti bakendastaflinn. |
| ASP.NET framendi | [aspnet-frontend](kóðaskil/aspnet-frontend/devin-aspnet-frontend-release-review.prompt) | **Gildandi framendayfirferð.** Framendi hýstur í ASP.NET lausninni: Razor Pages + HTMX („Leið A“) eða React („Leið B“ – React-einingar eða hýst React-viðmót). |
| Next.js / React (eldri lausnir) | [nextjs-react](kóðaskil/nextjs-react/devin-nextjs-react-release-review.prompt) | **Aðeins eldri lausnir.** Next.js, NestJS og sjálfstæðir Node.js framendar eru óheimilir í nýrri þróun; skipunin metur eldri lausnir og fylgist með flutningsskuld. |
| React/TypeScript pakkar | [react-package](kóðaskil/react-package/devin-react-package-release-review.prompt) | Dreifanlegir íhluta- og hjálparpakkar sem gefnir eru út í pakkasafn. |
| Node.js bakendi | [node-backend](kóðaskil/node-backend/devin-node-backend-release-review.prompt) | Utan samþykkts tæknistafla; aðeins með skriflegri, fyrirfram samþykktri undanþágu. |
| Python | [python](kóðaskil/python/devin-python-release-review.prompt) | Utan samþykkts tæknistafla; aðeins með skriflegri, fyrirfram samþykktri undanþágu. |
| Android (Kotlin) | [android](kóðaskil/android/devin-android-release-review.prompt) | Native snjallforrit; aðeins með skriflegri, fyrirfram samþykktri undanþágu. |

Skipanirnar eru í tveimur hlutum, aðskildum með línunni `---FOLLOWUP---`: fyrri hlutinn lýsir hlutverki, umfangi og lagfæringarstefnu, sá seinni nákvæmum yfirferðarreglum og sniði niðurstaðna. Skipanirnar vísa hver í aðra með slóðum sem byrja á `qa/`; þær samsvara möppunni `kóðaskil/` hér.

## Gervigreindarverkfæri

- Devin er notað til sjálfvirkrar yfirferðar á kóða; skipanirnar hér eru skrifaðar fyrir það.

## Um birtu útgáfuna

Skipanirnar eru afrit af þeim sem stofnunin notar, með úrfellingum:

- Innri afhendingarskref (hvert niðurstöður eru sendar og hvar þær eru geymdar) eru felld út og merkt `[Internal delivery steps omitted from the published version.]`.
- Heiti innri kerfa og kóðageymsla eru almennt orðuð, t.d. `<internal-repository>`, `<argo-infra-repo>`, `<vault-secret-path>`, `<sh-metrics-label>` og `<internal-system-port>`. Rétt gildi fást hjá tækniteymi stofnunarinnar.
- Breyturnar `GITHUB_REPO_NAME` og `GITHUB_PR_NUM` eru tómar; þær eru fylltar út sjálfvirkt við keyrslu.

Yfirferðarreglur, alvarleikastig, undanþágur og snið niðurstaðna eru óbreytt. Ef misræmi er milli skipana og handbóka gilda handbækurnar.

## Sjálfsmat fyrir skil

Veldu skipunina sem á við þinn tæknistafla og lestu hana alla áður en þú opnar PR; hver regla nefnir alvarleikastig og handbókarkafla. Byrjaðu á því sem stöðvar útgáfu: reglum merktum Critical, þekjumörkum, skjölun og `.agent/` möppunni. Þú getur einnig keyrt skipunina með eigin gervigreindartóli á greinina þína, með `GITHUB_REPO_NAME` útfyllt og án afhendingarskrefa; niðurstaðan er til leiðbeiningar og kemur ekki í stað formlegrar yfirferðar stofnunarinnar. Notaðu aldrei raunveruleg heilbrigðis- eða persónugögn við slíka keyrslu.

Viðmiðunarútfærslur eru í lausnabankanum (`Stafraen-Heilsa-Samples`): `dotnet-backend-reference`, `dotnet-frontend-reference` og `dotnet-nuget-reference`.
