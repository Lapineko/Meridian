<p align="center">
  <a href="https://github.com/Lapineko/Meridian">
    <img src="../../assets/meridian.png" alt="Logo Meridian" width="100" height="100">
  </a>
</p>

<h1 align="center">Meridian</h1>

<p align="center">
  <strong>Au-delà des frontières, votre propre cap.</strong><br>
  <em>Your place Your pace</em>
</p>

<p align="center">
  <a href="../../LICENSE"><img src="https://img.shields.io/badge/License-GPL--3.0--or--later-blue.svg?style=flat-square" alt="Licence : GPL-3.0-or-later"></a>
  <a href="https://github.com/Lapineko/Meridian/releases"><img src="https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011%20x64-0078D6?style=flat-square&amp;logo=windows" alt="Plateforme : Windows 10 / 11 x64"></a>
  <a href="../architecture.md"><img src="https://img.shields.io/badge/UI-C%2B%2B%2020%20%7C%20Win32%20%2B%20GDI%2B-25513E?style=flat-square&amp;logo=cplusplus" alt="UI : C++20, Win32, GDI+"></a>
  <a href="../verification.md"><img src="https://img.shields.io/badge/iOS-17.4%2B-black?style=flat-square&amp;logo=apple" alt="iOS : 17.4 ou ultérieur"></a>
  <a href="../../SECURITY.md"><img src="https://img.shields.io/badge/Privacy-Local--First%20%7C%20Zero--Telemetry-brightgreen?style=flat-square" alt="Confidentialité : local d'abord, zéro télémétrie"></a>
</p>

<p align="center">
  <a href="../../README.md">简体中文</a> · <a href="zh-TW.md">正體中文</a> · <a href="en.md">English</a> · <strong>Français</strong> · <a href="de.md">Deutsch</a> · <a href="ja.md">日本語</a> · <a href="es.md">Español</a> · <a href="ko.md">한국어</a>
</p>

---

<p align="center">
  <img src="../screenshot.png" alt="Fenêtre principale de Meridian" width="850">
</p>

## Présentation

**Meridian** est un outil de simulation et de débogage de la localisation iOS destiné aux développeurs et testeurs d'applications mobiles, exécuté sur poste de travail Windows. Basé sur le protocole de débogage officiel DVT (Developer Tools) d'Apple, il transmet via USB une coordonnée WGS 84 spécifiée comme position simulée à un iPhone ou un iPad, afin de déboguer le comportement LBS des applications, l'affichage cartographique et la logique des fuseaux horaires selon les régions géographiques.

L'interface est dessinée nativement en **C++20 + Win32 + GDI+**, sans dépendre d'environnements d'exécution comme Electron, Qt ou WebView2 ; la communication avec l'appareil est assurée par un moteur Python figé dans un processus séparé, épinglé à `pymobiledevice3 11.12.5`. L'interface dessine sa propre carte vectorielle du monde (données Natural Earth) et intègre 9 préréglages de sites Apple. L'application propose son interface en chinois simplifié, chinois traditionnel et anglais (détection automatique selon la langue de Windows) ; les intitulés de boutons cités dans ce document correspondent à l'interface anglaise.

> Meridian est un outil open source indépendant, sans aucune affiliation officielle avec Apple Inc.

## Fonctionnalités principales

- **Natif et léger** : interface dessinée en C++20 / Win32 / GDI+, liée statiquement au runtime GCC, sans dépendance à un runtime UI tiers.
- **Carte vectorielle dessinée maison** : données terrestres Natural Earth 1:110m intégrées ; un clic sur la carte choisit un point. Les coordonnées utilisent le système WGS 84.
- **Préréglages de sites** : 9 sites Apple dans le monde intégrés (voir la section « Lieux prédéfinis » ci-dessous), ou saisie manuelle de toute latitude/longitude.
- **Interface de débogage standard** : utilise le canal RSD / DVT de pymobiledevice3 pour appeler l'interface système de simulation de localisation (Location Simulation), une capacité de débogage développeur standard.
- **Assistance au mode développeur** : détecte l'état du mode développeur de l'appareil et peut lui envoyer une demande d'activation (la confirmation finale se fait sur l'appareil).
- **Restauration au niveau de la session** : la fin d'une session ou la fermeture de la fenêtre efface activement la localisation simulée ; si la restauration n'est pas confirmée par l'appareil, l'interface affiche un avertissement persistant au lieu de faussement déclarer un succès.
- **Confidentialité d'abord** : zéro télémétrie, aucun envoi de journaux ; les identifiants de l'appareil ne franchissent jamais la frontière entre processus — l'interface ne dialogue avec le moteur que par des jetons temporaires aléatoires.
- **Interface multilingue** : chinois simplifié / chinois traditionnel / anglais, sélectionnés automatiquement selon la langue d'affichage de Windows, avec commutation manuelle.

## Aperçu de l'interface

| Espace de travail | Guide de connexion | À propos et confidentialité |
| :---: | :---: | :---: |
| ![Espace de travail](../screenshot.png) | ![Guide de connexion](../guide.png) | ![À propos et confidentialité](../privacy.png) |

## Démarrage rapide

### Prérequis

- **Système d'exploitation** : Windows 10 ou Windows 11 (x64).
- **Pilotes** : installer l'application officielle [Apple Devices](https://apps.microsoft.com/detail/9np83lwlpz9k) ou la dernière version d'iTunes pour obtenir le pilote USB Apple Mobile Device.
- **Câble** : un câble USB supportant le transfert de données (original ou certifié MFi).

### Étapes

1. Télécharger `Meridian-0.1.0-windows-x64.zip` depuis la page [Releases](https://github.com/Lapineko/Meridian/releases) de ce dépôt.
2. **Extraire complètement** l'archive dans un dossier quelconque, en conservant `Meridian.exe` à sa place relative aux dossiers `engine/`, `data/` et `assets/`.
3. Double-cliquer sur `Meridian.exe` pour le lancer (la langue de l'interface suit le système ; le bouton de langue situé à gauche de la barre d'onglets supérieure permet de la changer).
4. Connecter l'iPhone au PC avec un câble USB, déverrouiller le téléphone et toucher **« Faire confiance à cet ordinateur »** dans la boîte de dialogue.
5. Vérifier que le mode développeur est activé sur l'appareil (voir la section « Mode développeur » ci-dessous), puis cliquer sur **« Scan Devices »**.
6. Sélectionner l'appareil dans la liste déroulante, puis cliquer sur un préréglage de site, cliquer sur **« You Are Here »** pour remplir une coordonnée approximative issue du réseau actuel, ou saisir directement des coordonnées WGS 84, et enfin cliquer sur **« Start Simulation »**.
7. Ouvrir l'app Plans intégrée à l'iPhone pour observer le changement de position.
8. Une fois terminé, cliquer sur **« Restore Real Location »** et vérifier dans Plans que la position réelle est revenue.

## Mode développeur

La simulation de localisation exige que l'appareil soit en mode développeur. Sous Windows, deux méthodes sont possibles :

**Méthode 1 : activation manuelle sur le téléphone (recommandée)**

Aller dans **Réglages → Confidentialité et sécurité → Mode développeur** de l'iPhone, activer l'option et redémarrer lorsque le système le demande.

**Méthode 2 : demande d'activation envoyée par Meridian**

Le logiciel peut envoyer une demande d'activation du mode développeur à l'appareil sélectionné via le service AMFI ; l'appareil redémarre ensuite, et la confirmation finale se fait toujours sur l'écran du téléphone.

> [!IMPORTANT]
> En raison des mécanismes de sécurité d'iOS, la demande est refusée par le système tant qu'un code de verrouillage est défini (le logiciel affiche une erreur correspondante). Pour utiliser cette méthode, désactivez d'abord vous-même temporairement le code de verrouillage dans **Réglages → Face ID et code** du téléphone (Face ID est également désactivé temporairement). **Meridian ne lit, n'enregistre ni ne stocke votre code.** Après l'envoi de la demande, l'iPhone redémarre automatiquement ; confirmez « Activer le mode développeur » sur l'écran du téléphone, puis **réactivez immédiatement votre code et Face ID**. Les appareils déjà en mode développeur n'ont pas besoin de désactiver le code.

## Portée, limites et compatibilité

- **Principe de fonctionnement** : l'outil appelle l'interface système de simulation de localisation via le protocole DVT standard, en modifiant la coordonnée GPS simulée rapportée par l'appareil. Un appel d'interface réussi signifie seulement que le flux du protocole s'est terminé — **ce n'est pas une vérification indépendante de la position réelle de l'appareil**.
- **Versions du système** : le code source impose **iOS 17.4 ou ultérieur** (les versions antérieures sont explicitement refusées). La disponibilité sur les versions plus récentes dépend de la prise en charge par `pymobiledevice3 11.12.5` et de l'image disque de développement personnalisée (DDI) correspondante ; la première connexion peut nécessiter le téléchargement via le réseau d'une image correspondant à la version iOS actuelle.
- **État de la vérification** : les tests unitaires s'exécutent sur des appareils simulés et couvrent la validation des coordonnées, la découverte anonyme d'appareils, la restauration de session, la détection de déconnexion, etc. ; **le comportement GPS réel et la compatibilité avec les dernières versions d'iOS n'ont pas été vérifiés sur du matériel réel** — voir [docs/verification.md](../verification.md). Ce document ne constitue aucune garantie de compatibilité ou de réussite.
- **Restrictions des services régionaux** : simuler des coordonnées GPS **ne déverrouille pas, et ne promet pas de déverrouiller, de service système soumis à des restrictions régionales** (comme Apple Intelligence). La disponibilité de ces fonctions dépend de la puce de l'appareil, de la version d'iOS, de la langue du système, des réglages Siri et des politiques côté serveur d'Apple. Selon la [documentation officielle d'Apple](https://support.apple.com/fr-fr/121115), sur les iPhone achetés en Chine continentale, des fonctions comme Apple Intelligence ne sont pas disponibles ; cet outil **ne modifie pas la région du compte Apple, n'altère pas la région de vente du matériel et ne peut pas contourner l'autorisation système ou côté serveur**.
- **Restauration de la position** : la fermeture normale de la fenêtre ou un clic sur « Restore Real Location » efface activement l'état simulé. En cas de déconnexion inattendue, de plantage ou de terminaison forcée, la restauration peut ne pas avoir pris effet — l'interface continue alors d'avertir ; reconnectez et cliquez sur restaurer, ou redémarrez simplement l'iPhone (un redémarrage réinitialise la localisation simulée).
- **Apple Watch** : les accessoires appairés comme l'Apple Watch peuvent théoriquement être affectés de manière synchronisée, mais l'auteur ne possède pas de tel appareil pour une vérification pratique et n'a pas écrit de routines spécifiques à la Watch ; les contributions de la communauté pour de telles adaptations sont bienvenues.

## Lieux prédéfinis

Les préréglages sont définis dans [`data/presets.json`](../../data/presets.json) ; les coordonnées proviennent des pages publiques d'Apple (données structurées des pages de magasins ; Apple Park est un centre approximatif du campus). Les préréglages ne servent qu'à choisir rapidement des lieux représentatifs — toutes les coordonnées sont équivalentes au niveau du protocole. Pour un point précis, saisissez directement des valeurs WGS 84.

| Région | Site | Latitude | Longitude |
| :--- | :--- | ---: | ---: |
| États-Unis | Campus Apple Park | 37.334643 | -122.008972 |
| États-Unis | Apple Park Visitor Center | 37.332890 | -122.005200 |
| Hong Kong, Chine | Apple ifc mall | 22.284630 | 114.159172 |
| Japon | Apple Marunouchi | 35.680176 | 139.763855 |
| Royaume-Uni | Apple Regent Street | 51.514240 | -0.142140 |
| Allemagne | Apple Kurfürstendamm | 52.503630 | 13.328650 |
| France | Apple Champs-Élysées | 48.872217 | 2.301233 |
| Singapour | Apple Marina Bay Sands | 1.283286 | 103.857547 |
| Australie | Apple Sydney | -33.868890 | 151.206780 |

## Confidentialité et transparence réseau

- **Zéro télémétrie, local d'abord** : aucun nom d'appareil, numéro de série, UDID, trace de localisation ou journal de plantage n'est enregistré ; aucun processus résident en arrière-plan, système de compte ou mécanisme de remontée de données.
- **Isolation entre processus** : les identifiants de l'appareil ne sont utilisés qu'à l'intérieur du processus moteur en arrière-plan ; l'interface ne dialogue que par des jetons temporaires aléatoires, sans écriture sur disque ni dans les journaux ; les sorties brutes et les textes d'exception des bibliothèques tierces sont jetés.
- **Comportement réseau transparent** :
  - Toutes les modifications de localisation s'effectuent dans le canal USB entre votre PC et votre propre appareil.
  - Le montage initial d'une image disque de développement personnalisée (DDI) peut nécessiter une connexion aux serveurs officiels d'Apple pour télécharger une image signée correspondante.
  - Un clic sur **« You Are Here »** effectue une requête HTTPS en lecture seule auprès de services publics de géolocalisation IP (ipapi.co / ipwho.is) pour remplir une coordonnée de référence approximative ; cette requête ne transmet aucun identifiant matériel et ne conserve aucun journal de localisation.

## Architecture

- **Interface** : `src/main.cpp` — application mono-fenêtre C++20 / Win32 / GDI+ à carte et contrôles dessinés maison, compatible DPI.
- **Moteur** : `backend/bridge.py` — figé avec PyInstaller dans `engine/meridian-engine.exe` ; communique avec l'interface via des tubes anonymes en JSON Lines (commandes sur stdin / événements sur stdout), sans shell et sans ouvrir d'écoute réseau.
- **Canal appareil** : découverte USB → vérification de l'appairage et du mode développeur → montage de la DDI personnalisée → UserspaceRsdTunnel → DVT LocationSimulation ; la présence USB est vérifiée toutes les 2 secondes pendant une session, et chaque étape possède une limite de temps, à quelques exceptions près comme le téléchargement de la DDI.
- Pour la conception détaillée, voir [docs/architecture.md](../architecture.md).

## Compilation depuis les sources

### 1. Compilation croisée de l'interface C++ sous WSL

Recommandé : Ubuntu 24.04 (WSL 2) avec cross-compilation MinGW-w64 :

```bash
sudo apt-get update
sudo apt-get install -y g++-mingw-w64-x86-64-posix cmake ninja-build
cd /mnt/c/path/to/meridian
bash scripts/build-wsl.sh
```

Le résultat est écrit dans `.build/windows/Meridian.exe`, lié statiquement au runtime GCC.

### 2. Figement du moteur Python et empaquetage sous Windows

Exécuter dans Windows PowerShell (Python 3.12 x64), dans l'ordre :

```powershell
py -3.12 -m venv .build/venv
.build/venv/Scripts/python.exe -m pip install -r requirements-lock.txt pyinstaller==6.19.0
.build/venv/Scripts/python.exe -m unittest discover -s tests -v
./scripts/package.ps1 -Python .build/venv/Scripts/python.exe
```

`scripts/package.ps1` effectue, dans l'ordre : la suite complète de tests unitaires → le figement du moteur dans `release/Meridian/engine` → les auto-tests du moteur et de l'interface (`--self-test`) → les audits de confidentialité et d'informations sensibles → la production de `Meridian-0.1.0-windows-x64.zip`, de l'archive source et d'un manifeste de sommes SHA256, suivis d'un test de fumée du paquet portable. Le workflow CI se trouve dans [.github/workflows/build.yml](../../.github/workflows/build.yml).

### 3. Outils en ligne de commande et auto-tests

- `ios_location_tool.py` : interface en ligne de commande optionnelle, par ex. `python ios_location_tool.py --preset 1`, `python ios_location_tool.py --lat 37.334643 --lon -122.008972` ou `--clear` (nécessite l'installation préalable des dépendances de `requirements.txt`).
- `diagnose_system.py` : affiche un auto-contrôle des dépendances au format JSON (système, versions de Python et de pymobiledevice3, résultat de validation des coordonnées).
- `Meridian.exe --self-test report.json` : exécute l'auto-test de l'interface native ; `Meridian.exe --render-preview out.png [page 0-2] [langue 0-2]` : rend un aperçu de l'interface hors écran.
- `engine/meridian-engine.exe --self-test` : auto-test d'importation seule du moteur figé (ne connecte aucun appareil).

## Contribuer

Les améliorations de compatibilité, d'accessibilité, d'interaction cartographique et de rédaction sont bienvenues ; voir [CONTRIBUTING.md](../../CONTRIBUTING.md) pour les conventions. Points clés :

- La sortie stdout du backend ne doit transporter que des événements JSON anonymes ; ne pas ajouter d'exceptions brutes, d'UDID, de noms d'appareils ou de journaux de commandes complets.
- Ne jamais écrire « commande envoyée » à la place de « position physique vérifiée » ; les échecs de restauration doivent être visibles dans l'interface.
- Après toute modification de la logique appareil, exécuter `python -m unittest discover -s tests -v`.
- Les rapports de bogue ne doivent contenir que la version d'iOS, la classe d'appareil, la version de l'application, le code d'erreur anonyme et les étapes de reproduction ; ne soumettez pas de dossiers d'appairage, d'identifiants Apple, de numéros de série ou d'informations de localisation personnelles (voir [SECURITY.md](../../SECURITY.md)).

## Avertissement et usage acceptable

> [!IMPORTANT]
> Ce projet est un outil open source de test de développement mobile et de recherche technique.

1. **Usage prévu** : exclusivement pour le débogage de scénarios LBS par des développeurs d'applications mobiles, le test du comportement cartographique entre régions, et la recherche académique sur les protocoles de communication de bas niveau.
2. **Abus interdits** : le logiciel ne doit pas être utilisé pour toute activité violant les lois et règlements, portant atteinte aux droits légitimes de tiers ou nuisant à la loyauté de la concurrence, y compris mais sans s'y limiter :
   - fausses prises de commande, accaparement de courses ou fraude à la répartition sur les plateformes de VTC, de fret ou de livraison instantanée ;
   - fausse localisation et fraude au pointage dans les logiciels de présence en entreprise ;
   - triches, robots ou fermes à profits nuisant à l'équité des jeux en ligne ;
   - contournement de politiques de régulation ou violation des conditions de service (ToS) de tiers.
3. **Limitation de responsabilité** : les auteurs et contributeurs déclinent toute responsabilité pour les litiges juridiques, sanctions administratives, bannissements de comptes, pertes de données ou défaillances matérielles subis par toute personne ou organisation du fait de l'utilisation ou de la diffusion directe ou indirecte de ce logiciel. Télécharger, cloner, compiler ou exécuter ce logiciel vaut acceptation de ces règles.

## Licence et crédits

- Ce projet est open source sous la licence **[GPL-3.0-or-later](../../LICENSE)**.
- Le protocole de communication avec l'appareil est basé sur [pymobiledevice3](https://github.com/doronz88/pymobiledevice3) 11.12.5 (GPL-3.0-or-later).
- L'analyse JSON utilise [nlohmann/json](https://github.com/nlohmann/json) 3.12.0 (MIT, intégré dans `third_party/`).
- Les données cartographiques utilisent les données terrestres 1:110m de [Natural Earth](https://www.naturalearthdata.com/) (domaine public).
- Pour les autres dépendances tierces et les textes intégraux des licences, voir [THIRD_PARTY_NOTICES.md](../../THIRD_PARTY_NOTICES.md) et le répertoire `licenses/` dans le paquet de publication.
- Meridian est un outil open source indépendant, non affilié à Apple Inc. et non approuvé par celle-ci.
