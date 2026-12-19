# 🌊 Water Launcher

Un launcher pentru Android cu apă adevărată pe ecran: valuri când atingi, lumină care se mișcă pe fundul piscinei, ploaie când plouă afară, țurțuri iarna și plancton luminos noaptea.

## Descărcare

**[⬇ Descarcă WaterLauncher.apk](https://github.com/calexandrueugen/water-launcher/raw/main/WaterLauncher.apk)** — ediția recomandată

Merge pe Android 13 sau mai nou.

Există și o [ediție full, pentru avansați](#ediția-full-pentru-avansați): are pești pentru notificări, buline cu număr pe iconițe și blocare a ecranului cu dublu-tap, dar se activează mai greu.

## Instalare

Water Launcher nu e din Magazinul Play, așa că Google afișează un avertisment la instalare. E normal pentru orice aplicație din afara Play și nu înseamnă că a găsit ceva periculos.

1. Deschide fișierul descărcat. Dacă îți cere voie să instalezi din Chrome sau din Fișiere, apasă **Setări** și activează **Permite din această sursă**.
2. Dacă apare **Aplicație blocată** sau **Scanează aplicația**, apasă **Mai multe detalii → Instalează oricum**. Poți să o și scanezi întâi, dacă vrei.
3. După instalare, apasă butonul **Acasă** și alege **Water Launcher → Întotdeauna**.

Nu trebuie să dezactivezi Play Protect.

## Primii pași

- **Ține apăsat** pe ecran: setări, fundal, widgeturi.
- **Glisează în sus**: lista de aplicații.
- **Ține apăsat pe o iconiță** ca s-o muți, s-o pui într-un folder sau s-o scoți de pe ecran.
- În ⚙ → **Efecte de apă** poți porni sau opri ploaia, țurțurii, neonul, modul economic și vibrațiile.

## Actualizare

Descarcă din nou fișierul de la linkul de mai sus și instalează-l peste versiunea veche. Setările și aranjarea ecranelor rămân.

## Dezinstalare

Setări → Aplicații → Water Launcher → Dezinstalează. Telefonul revine la launcherul lui obișnuit.

---

## Ediția full (pentru avansați)

**[⬇ Descarcă WaterLauncher-full.apk](https://github.com/calexandrueugen/water-launcher/raw/main/WaterLauncher-full.apk)**

### Ce are în plus

- **Pești = notificări:** fiecare notificare necitită e un pește care înoată prin apă. Îl atingi și se deschide notificarea, îl arunci cu degetul și se închide.
- **Buline cu număr** pe iconițe și **unde** la notificări noi.
- **Neon pe marginile ecranului** la notificări, chiar și peste alte aplicații.
- **Controlul muzicii** din launcher.
- **Blocarea ecranului cu dublu-tap**, cu deblocare normală, inclusiv cu amprenta.

### De ce e „pentru avansați”

Funcțiile astea au nevoie de **acces la notificări** și de **Accesibilitate**. Android blochează aceste permisiuni la aplicațiile instalate din fișier („setări restricționate”), iar Play Protect e mai strict cu ele, pentru că aplicațiile de fraudă cer exact aceleași permisiuni.

Water Launcher nu trimite nimic pe internet din notificări. Le citește doar ca să știe ce aplicație ți-a scris și cât de importantă e notificarea. Totuși, dă aceste permisiuni doar aplicațiilor de la oameni în care ai încredere. E un obicei bun pentru orice aplicație.

### Instalare

1. Descarcă și deschide `WaterLauncher-full.apk`. Se instalează și **peste ediția standard**, iar setările rămân.
2. La avertismentul Google: **Mai multe detalii → Instalează oricum**.
   Dacă nu apare deloc „Instalează oricum”, instalează de pe calculator, cu ADB (vezi mai jos).
3. Apasă **Acasă** și alege **Water Launcher → Întotdeauna**.

### Pornește accesul la notificări (peștii, bulinele)

**Varianta A, direct de pe telefon** (merge pe multe telefoane):

1. Setări → **Notificări** → **Notificări pe dispozitiv și în aplicații** (sau caută „acces la notificări”) → **Water Launcher**.
2. Dacă butonul e gri sau apare **„Setare restricționată”**, apasă pe el o dată, ca Android să înregistreze încercarea.
3. Mergi la Setări → **Aplicații** → **Water Launcher** → **⋮** (sus, în dreapta) → **Permite setări restricționate** și confirmă cu amprenta sau PIN-ul.
4. Revino la pasul 1 și pornește accesul.

Dacă la pasul 3 nu există „Permite setări restricționate”, folosește varianta B.

**Varianta B, de pe calculator, cu ADB** (merge sigur):

1. Pe telefon, activează **Opțiuni pentru dezvoltatori**: Setări → Despre telefon → apasă de 7 ori pe **Numărul versiunii**.
2. În Setări → Sistem → **Opțiuni pentru dezvoltatori**, pornește **Depanare USB**.
3. Pe calculator, descarcă [Android SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools) și dezarhivează-l.
4. Conectează telefonul prin USB și apasă **Permite** la întrebarea „Permiți depanarea USB?”.
5. Deschide un terminal în folderul `platform-tools`. Pe Windows: în folder, Shift + clic dreapta → „Deschide în Terminal”. Apoi rulează:

```
.\adb devices
.\adb shell appops set ro.calexandrueugen.waterlauncher ACCESS_RESTRICTED_SETTINGS allow
.\adb shell cmd notification allow_listener ro.calexandrueugen.waterlauncher/ro.calexandrueugen.waterlauncher.NotifListener
```

Prima comandă trebuie să arate telefonul cu cuvântul `device`. Celelalte două nu afișează nimic dacă au reușit. Pe Mac sau Linux, scrie `./adb` în loc de `.\adb`.

Dacă Play Protect nu te-a lăsat deloc să instalezi aplicația, instalează-o tot de aici:

```
.\adb install -r WaterLauncher-full.apk
```

### Pornește blocarea cu dublu-tap (opțional)

După ce ai făcut pasul cu „setări restricționate” (varianta A sau B):

Setări → **Accesibilitate** → **Water Launcher** → pornit.

Apoi, în launcher: ⚙ → **Gesturi** → dublu-tap = blochează ecranul.

### Viteza animațiilor sistemului (opțional)

Launcherul poate face animațiile întregului telefon mai rapide (⚙ → Gesturi → viteza animațiilor). Pentru asta are nevoie, o singură dată, de comanda:

```
.\adb shell pm grant ro.calexandrueugen.waterlauncher android.permission.WRITE_SECURE_SETTINGS
```

### Verificare

Trimite-ți o notificare (de exemplu un mesaj pe WhatsApp de la altcineva) și apasă **Acasă**: ar trebui să vezi un pește intrând în apă.

Gmail nu dă notificare pentru emailurile trimise de tine către tine, deci nu te baza pe ele la test.
