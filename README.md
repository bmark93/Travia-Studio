<p align="center">
  <img src="assets/icon_travia.png" width="160" alt="Travia Icon" />
</p>

<h1 align="center">Travia</h1>

<p align="center">
  <strong>3D TV Party Kvíz Játék</strong> + mobil böngészős kontroller élő AR szelfifilterrel, szabotázsokkal és Piramis fináléval.
</p>

<p align="center">
  <a href="https://github.com/bmark93/Travia-Studio/releases/latest">
    <strong>⬇️ Letöltés — v1.7.0 (macOS &amp; Windows)</strong>
  </a>
</p>

---

## Letöltések (v1.7.0)

Minden szükséges komponens (a 3D TV stúdió, a beágyazott szerver, a mobil kontroller és a **2,478 beépített magyar/angol kérdés**) benne van a csomagban. **Sem Node.js-t, sem Godot-ot, sem Terminalt nem kell telepíteni!**

| Platform | Fájl | Telepítés |
| :--- | :--- | :--- |
| **macOS** *(Apple Silicon M1–M4)* | [`Travia-v1.7.0-mac.dmg`](https://github.com/bmark93/Travia-Studio/releases/download/v1.7.0/Travia-v1.7.0-mac.dmg) | Nyisd meg a `.dmg`-t → húzd a **Travia** appot az **Applications** mappába → indítsd el! |
| **Windows** *(64-bit)* | [`Travia-v1.7.0-win64.zip`](https://github.com/bmark93/Travia-Studio/releases/download/v1.7.0/Travia-v1.7.0-win64.zip) | Csomagold ki a `.zip`-et egy tetszőleges mappába → indítsd el a **`Travia.exe`** fájlt! |

*(Korábbi kiadások: [Összes kiadás →](https://github.com/bmark93/Travia-Studio/releases))*

---

## Első indítás (aláíratlan app figyelmeztetés)

Mivel független hobby kiadásról van szó, az első indításkor a rendszer egyszer rákérdez:
- **macOS:** ha a Gatekeeper figyelmeztet → **Rendszerbeállítások → Adatvédelem és biztonság → Mégis megnyitom** *(vagy Terminal: `xattr -cr /Applications/Travia.app`)*.
- **Windows:** SmartScreen figyelmeztetésnél → **További információ (More info) → Futtatás mindenképp (Run anyway)**. Tűzfal felugrásnál engedélyezd a **Privát hálózatot** (port `3000` és `3443`).

---

## Csatlakozás telefonokkal (iPhone / Android + Élő AR Kamera)

1. A telefonok és a gép legyenek **ugyanazon a Wi-Fi hálózaton**.
2. Olvasd be a TV képernyőn megjelenő **QR-kódot** (a szerver automatikusan HTTPS címet indít az élő kamerához: `https://<LAN-IP>:3443`).
3. **Első csatlakozáskor iPhone Safariban (1× kell):** koppints → **Részletek / Details → Webhely megnyitása / Visit this website**.
4. Forgasd fekvő módba a telefont → koppints a **🎥 Élő AR Kamera** gombra!
5. **Tipp (teljes képernyő Safari sávok nélkül):** Megosztás → **Főképernyőhöz adás**.

---

## Funkciók

- **3D TV Stúdió & műsorvezető** — látványos 3D stúdió, **Bagoly műsorvezető** + 8 játszható karakter (7/8 teljesen új 2K PBR karakter: Űrhajós, Séf, Detektív, Tündér, Macska varázsló, Robot, Nyuszi popsztár), dinamikus kameramozgások, Piramis finálé.
- **Magyar & angol kérdésbank** — **2,478 beépített kérdés** (**2,318 magyar + 160 angol**, 10 kategóriában) + Touch Sorting & Linking kihívások + 20 Tudás Tekercse (100% offline működés).
- **Élő AR szelfifilter** — karakterre szabott valós idejű maszkok közvetlenül a telefon kameráján.
- **Szabotázsok (kétlépcsős választással)** — Takony, Fagyasztás, Bombák (támadó szelfi stun!), Betűevők, Cipzár.
- **Opcionális AI kérdések** — ha indításkor a környezetedben meg van adva a `DEEPSEEK_API_KEY` környezeti változó, egyedi AI kérdéseket is generál.
