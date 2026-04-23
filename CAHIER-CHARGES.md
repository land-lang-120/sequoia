# 📋 Cahier des charges — Sequoia

> **Carnet médical intelligent** — Le dossier de santé qui suit le patient, pas l'hôpital.
> Version : v0.1 (prototype HTML monolithique fidèle, mockup statique navigable)
> Dernière mise à jour : **2026-04-23**

---

## 1. Vision

**Sequoia est le carnet médical numérique unifié du patient africain (CEMAC d'abord, Cameroun pilote).**

En Afrique centrale, le dossier médical est éclaté : un dossier papier par hôpital, un autre par cabinet, rien chez le pharmacien, rien chez le proche. En cas d'urgence, l'équipe SAMU n'a aucune information sur les allergies, les traitements en cours ou les antécédents — perte de chance directe.

Sequoia rassemble dans un seul carnet — propriété du patient — :
- son **identité médicale** (groupe sanguin, taille, poids, IMC, antécédents personnels et héréditaires)
- ses **allergies critiques** (médicaments, alimentaires)
- ses **constantes du jour** (tension, glycémie, fréq. cardiaque, SpO₂)
- ses **ordonnances actives** + rappels d'administration + alertes interactions
- son **carnet vaccinal complet** (à jour / en retard / à venir, avec couverture %, dose history, lot, établissement)
- ses **consultations** (historique multi-année avec PDF de compte-rendu)
- ses **conversations** avec ses médecins traitants (chat sécurisé)
- une **fiche d'urgence** accessible par QR Code, même sans authentification

Le patient garde le contrôle : il décide finement ce que chaque corps de métier (médecin généraliste, urgentiste, pharmacien, infirmier, laboratoire) peut voir de son dossier, via un système d'autorisations à 3 niveaux (N1 / N2 / N3).

**Promesse :** *Mon dossier dans ma poche. Mon contrôle. Ma vie.*

---

## 2. Personas

### 2.1 Jean-Baptiste — Patient (cible primaire)
- 28 ans, Yaoundé, ingénieur télécom
- A+ · 175 cm · 72 kg · IMC 23.5
- Allergies : Pénicilline, Aspirine, Arachides (sévère)
- Antécédents : Asthme léger, HTA · Hérédité : Diabète T2, Cardiopathie
- Galère à se rappeler ses dates de vaccins, perd ses ordonnances papier, se sent vulnérable en voyage
- **Besoin :** un seul endroit qui regroupe tout, accessible en 2 taps

### 2.2 Dr. Atanga Paul — Médecin traitant
- Médecin généraliste, CHU Yaoundé
- Suit 600+ patients, dossiers papier perdus, anamnèses recommencées à chaque visite
- **Besoin :** consulter le dossier d'un patient avant la consultation, échanger via chat hors RDV (renouvellement ordonnance, conseil rapide)

### 2.3 Dr. Mboua Sylvain — Spécialiste référent
- Cardiologue libéral
- N'a accès qu'à son propre dossier, doit re-demander les antécédents à chaque RDV
- **Besoin :** lecture seule (avec accord patient) du dossier complet pour décision médicale éclairée

### 2.4 Marie Nkono — Proche / Tuteur
- Sœur de Jean-Baptiste, contact d'urgence principal
- Ne sait pas où sont les papiers médicaux de son frère en cas de problème
- **Besoin :** être référencée comme contact urgence, pouvoir alerter à distance, consulter la fiche urgence

### 2.5 Équipe SAMU — Accès Urgence
- Premier intervenant sur accident de la route, le patient est inconscient
- Pas de papier d'identité accessible, pas de connexion internet stable
- **Besoin :** scanner un QR Code (sticker autocollant sur la carte d'identité, le portefeuille, le bracelet) → afficher en moins de 5 secondes : nom, âge, groupe sanguin, allergies critiques, traitements en cours, contact d'urgence

---

## 3. Périmètre fonctionnel

### 3.1 Écrans (12 — état mockup)
| # | Écran | Rôle |
|---|---|---|
| 1 | `splash` | Logo Sequoia (Cormorant Garamond serif 44px) + 4 features grid (Dossier / Vaccins / Médicaments / Urgence) |
| 2 | `role-select` | "Qui êtes-vous ?" — 5 rôles (Patient 🧑‍⚕️ / Médecin 🩺 / Pharmacien 💊 / Proche 👨‍👩‍👧 / **Urgence 🚨** rouge isolé) |
| 3 | `dashboard` | Salutation + bandeau urgence + 2 cartes accès rapide + scroll constantes (4 vitales) + rappels meds + widget vaccination |
| 4 | `medications` | Programme jour (3 horaires 08/13/20) + 3 ordonnances actives (Amoxicilline 7/10j, Metformine continue, Vitamine D3) + alerte interaction Metformine+Alcool |
| 5 | `vaccination` | Hero ring SVG couverture 79% + 4 chips compteurs + filter pills (Tous/À jour/En retard/À venir/Incomplet) + 4 groupes (DT-Polio retard, HepB+Pneumo à venir, HPV 2/3, 7 vaccins à jour) + FAB ajout + export PDF |
| 6 | `chat-list` | 2 conversations (Dr. Atanga 2 unread / Dr. Mboua) + empty state |
| 7 | `chat-atanga` | Header médecin + thread bulles (me/them) + input message + envoi |
| 8 | `chat-mboua` | Idem chat-atanga, autre médecin |
| 9 | `profile` | Hero (avatar + nom + âge + ville + pill A+) + section rôle actuel (changement avec vérification 24-48h) + identité/mesures + allergies + antécédents + **gestion accès** 5 corps × 3 niveaux |
| 10 | `emergency` | Thème dark, bandeau "Fiche d'urgence" + nom serif XL + critiques (groupe/taille/poids) + 3 alertes critiques + contact d'urgence Marie + **QR Code SVG inline** + ID `SQ-2025-JBN-0042` |
| 11 | `consultations` | Filtres années (2025/2024) + liste consultations avec compte-rendus PDF |
| 12 | `explore-doctors` | Recherche + filtres spécialités + slider "Mes médecins" + suggestions + sheet "demande de suivi" |

### 3.2 Composants transverses
- **Bottom nav fixe 5 items** (Accueil, Médicaments, Vaccins, Messages, Profil) — masquée sur splash, role-select, emergency, chats, explore-doctors
- **Sheets bottom-up** : détail vaccin (`vsheet`), ajout vaccin (`asheet`), changement rôle (`rsheet`), vérification pro (`verifsheet`), demande de suivi médecin (`follow-sheet`)
- **Top bar** unifiée (titre serif 20px + icon-btn 36×36)
- **Badges colorés** : `red` (alerte), `green` (OK), `orange` (attention), `blue` (info), `gray` (neutre)
- **Tags** : neutres (gray-100), rouges (allergies), oranges (hérédité)

### 3.3 Système d'accès (3 niveaux × 5 corps)
| Niveau | Visibilité |
|---|---|
| **N1 — Identification** | Nom, âge, groupe sanguin |
| **N2 — Urgence** | + Allergies, traitements actifs, antécédents |
| **N3 — Dossier complet** | + Consultations, résultats labo, ordonnances historiques |

| Corps | Niveau par défaut (mock) |
|---|---|
| Médecin généraliste | N3 |
| Urgentiste / SAMU | N2 (accès QR sans auth) |
| Pharmacien | N1 (+ ordonnance active) |
| Infirmier | N2 |
| Laboratoire | N1 (+ ordonnance labo) |

Modifiable patient par patient via la section "Gestion des accès" du profil. Persistance : à brancher (actuellement modifié visuellement seulement via `selLvl()`).

### 3.4 Fonctionnalités hors périmètre v0.1
- Authentification réelle (mockup statique)
- Backend / sync cloud
- Intégrations laboratoires / hôpitaux / SESLA / EPI Cameroun
- IA (résumé médical, alerte interaction, ordonnance OCR)
- Téléconsultation vidéo
- Paiement consultations
- Multi-langue (français uniquement)

---

## 4. Architecture technique

### 4.1 État actuel — Prototype monolithique
```
apps/sequoia/
├── index.html      ← 1046 lignes (HTML + CSS inline + JS inline)
├── README.md
└── PROGRESS.md
```

### 4.2 Anatomie `index.html`
- **HTML structurel** : 12 `<div class="screen">` + 1 bottom-nav + 5 sheets bottom-up
- **CSS inline** (~360 lignes dans `<style>`) :
  - Variables CSS scoped : palette médicale (`--red:#C0192B`, `--red-soft`, `--red-mid`, `--red-text`), neutres `--gray-50` → `--gray-700`, sémantiques `--green/orange/blue` (chacune avec version `-soft`)
  - Composants : `.btn`, `.badge`, `.top-bar`, `.bottom-nav`, `.sheet-overlay`, `.info-row`, `.tag`, `.alert-row`, `.vacc-hero`, `.vital-card`, `.qr-box`, `.lvl-opt`...
  - Animations : `fadeIn` (transition écrans), `pulse` (pastille urgence), `slideUp` (sheets)
- **JS vanilla** (~65 lignes dans `<script>`) :
  - `goTo(id)` : routage écran avec masquage/affichage bottom-nav (liste `noNav`)
  - `navTo(id, el)` : routage + activation pill nav
  - `toggleAcc(hd)` / `selLvl(o, k, l)` : accordéons accès et sélection niveau (table `lT`/`lC`)
  - `fv(t, el)` : filtre vaccins par status (`done`/`pending`/`late`/`partial`)
  - `openVaccSheet(key)` : ouverture sheet détail vaccin avec données `vd[key]` + rendering historique doses
  - `openAddSheet`/`closeAS`, `openRoleSheet`/`closeRS`, `showVerif`, `openFollowSheet`/`closeFollowSheet`/`confirmFollow`
  - `addMsg(inp)`, `sendMsg(e, inp)`, `sendMsgBtn(btn)` : chat envoi message local DOM

### 4.3 Données de démonstration (hardcodées)
- **Patient** : Jean-Baptiste Nkono, 28 ans, Yaoundé, A+
- **Vaccins** (objet `vd` dans le JS) : `dt`, `hepb`, `covid`, `fievre`, `hpv` — chaque entrée avec `{name, disease, status, doses[], next, lab, org}`
- **Médecins** : Atanga Paul (Généraliste, en ligne, 2 unread), Mboua Sylvain (Cardiologue, hors ligne, 1 message lu)
- **QR Code** : SVG inline 138×138 statique avec ID `SQ-2025-JBN-0042`

### 4.4 Cible v1.0 — Vite + TypeScript + modules
```
apps/sequoia/
├── index.html              ← shell minimal (root + import script)
├── src/
│   ├── main.ts             ← bootstrap + router
│   ├── router.ts           ← gestion 12 écrans + nav bar
│   ├── data/
│   │   ├── patient.ts      ← types Patient, BloodType, Allergy
│   │   ├── vaccines.ts     ← seed vd + types Vaccine, DoseStatus
│   │   ├── meds.ts         ← types Prescription, Interaction
│   │   ├── access.ts       ← matrice 5 corps × 3 niveaux
│   │   └── doctors.ts      ← annuaire mock
│   ├── screens/
│   │   ├── Splash.ts
│   │   ├── RoleSelect.ts
│   │   ├── Dashboard.ts
│   │   ├── Medications.ts
│   │   ├── Vaccination.ts
│   │   ├── ChatList.ts
│   │   ├── ChatRoom.ts     ← générique (atanga / mboua)
│   │   ├── Profile.ts
│   │   ├── Emergency.ts
│   │   ├── Consultations.ts
│   │   └── ExploreDoctors.ts
│   ├── components/
│   │   ├── BottomNav.ts
│   │   ├── TopBar.ts
│   │   ├── InfoRow.ts
│   │   ├── Badge.ts
│   │   ├── Sheet.ts
│   │   ├── VaccineRing.ts  ← SVG ring SVG % couverture
│   │   ├── QRCode.ts       ← génération réelle (lib qrcode-svg)
│   │   ├── AccessLevelPicker.ts
│   │   └── ChatBubble.ts
│   ├── services/
│   │   ├── storage.ts      ← localStorage `sequoia_v1`
│   │   ├── interactions.ts ← détection interactions médicamenteuses
│   │   └── pdf-export.ts   ← export carnet vaccinal PDF (jsPDF)
│   └── styles/
│       ├── reset.css
│       ├── tokens.css      ← variables --red, --gray-*, --r
│       ├── components.css
│       └── screens.css
├── public/
│   ├── manifest.json       ← PWA standalone, theme #C0192B
│   └── sw.js               ← service worker offline-first
└── tests/
    ├── unit/               ← Vitest sur services/data
    └── e2e/                ← Playwright parcours patient
```

### 4.5 Backend cible (v2.0)
- **Firebase Auth** : OTP SMS (Cameroun = MTN/Orange) + email
- **Firestore** : `users/{uid}/{vaccines, prescriptions, consultations, vitals, allergies, accessGrants}`
- **Cloud Functions** :
  - Génération QR Code persistant avec ID `SQ-{year}-{initials}-{uid_short}`
  - Notification push J-7 / J-1 / J0 sur rappels vaccins et médicaments
  - Audit log accès dossier (qui a vu quoi quand) — exigence RGPD/Convention 108+
  - Génération PDF carnet vaccinal signé (filigrane)
- **Firebase Storage** : photos d'ordonnances scannées, comptes-rendus consultations PDF
- **Firebase Hosting** + custom domain `sequoia.health` (ou `sequoia.cm`)

### 4.6 Mobile (v2.5)
- **Capacitor 8** : APK Android + IPA iOS
- **Plugin contacts** : importer contact urgence depuis carnet d'adresses
- **Plugin local notifications** : rappels meds offline
- **Plugin camera** : scanner QR Code d'un autre patient (rôle médecin/urgentiste)
- **Plugin barcode** : scan boîte médicament → match base CIM/ATC
- **Wear OS / WatchOS** : QR urgence accessible depuis la montre

---

## 5. Charte UI / Design system

### 5.1 Tokens couleur
| Token | Valeur | Usage |
|---|---|---|
| `--red` | `#C0192B` | Couleur médicale primaire (alerte, urgence, accents) |
| `--red-soft` | `#F9EAEC` | Background alertes douces |
| `--red-mid` | `#F0C5CB` | Borders alertes |
| `--red-text` | `#9B1221` | Texte sur red-soft |
| `--black` | `#111318` | Texte primaire |
| `--gray-700` | `#4A4E5A` | Texte secondaire |
| `--gray-500` | `#7C8091` | Labels |
| `--gray-400` | `#9DA0AD` | Placeholders |
| `--gray-300` → `--gray-50` | dégradé | Borders, backgrounds, hovers |
| `--white` | `#FFF` | Surface |
| `--border` | `#E4E6ED` | Séparateurs |
| `--green` / `--green-soft` | `#1A9E6B` / `#E8F7F2` | OK, à jour |
| `--orange` / `--orange-soft` | `#D4690A` / `#FEF3E6` | Attention, vérification requise |
| `--blue` / `--blue-soft` | `#1A5FA8` / `#E8F0FA` | Info, à venir |

### 5.2 Typographie
- **Cormorant Garamond** (serif, 400/500/600/700) — titres, marques, hero, signature médicale
- **Outfit** (sans-serif, 300/400/500/600) — corps, UI, boutons
- Tailles : splash-name 44px, hero serif 22-30px, top-bar-title 20px, body 13-15px, label-xs 10-11px (uppercase letter-spacing 1.5-2.5px)

### 5.3 Géométrie
- `--r: 18px` (rayon principal — boutons, role-row, sheets bottom)
- 14px (cards info), 16px (vital-card, doc-ava), 11px (icon-btn)
- Sheets : bord supérieur arrondi 24px

### 5.4 Iconographie
- **Feather icons** (stroke 1.8px, lineCap round, lineJoin round) inline SVG — cohérence avec l'esthétique Outfit/Cormorant
- Emojis pour rôles (🧑‍⚕️ 🩺 💊 👨‍👩‍👧 🚨) et avatars médecins
- **Badge SVG croix médicale** intégré dans le QR Code (centre avec couleur `--red`)

### 5.5 Voix produit
- **Sobre, médical, rassurant** — pas d'exclamations, pas d'emojis dans l'interface (emojis OK pour avatars/illustrations)
- Style éditorial : titres serif majuscule discrète ("Carnet vaccinal", "Trouver un médecin")
- Microcopy : "Choisissez votre rôle", "Définissez ce que chaque corps de métier peut voir", "La révision prend 24–48h"
- Format : phrases courtes, voix active, ton de confiance ("✓ Actuel", "Vérification requise →")

### 5.6 Responsive
- Largeur max **430px** (mobile-first, format iPhone Pro)
- `100dvh` avec gestion `env(safe-area-inset-bottom)` pour bottom-nav
- Pas de viewport tablette/desktop (mobile-only par design — un dossier médical, c'est dans la poche)

---

## 6. Roadmap

### v0.1 — Mockup statique (✅ ACTUEL)
- 12 écrans HTML cliquables
- Routage `goTo()` JS vanilla
- Données démo Jean-Baptiste hardcodées
- 5 sheets bottom-up fonctionnelles
- Aucun backend, aucune persistance

### v0.2 — Décomposition (CRITIQUE)
- Setup Vite + TypeScript strict
- Décomposer `index.html` en `src/screens/`, `src/components/`, `src/styles/`, `src/data/`
- Types stricts : `Patient`, `Vaccine`, `Prescription`, `Doctor`, `AccessLevel`, `MedicalRole`
- Service `storage.ts` localStorage versionné `sequoia_v1`
- Tests Vitest unitaires sur logique pure (calcul couverture vaccinale, détection interactions, formatage dates)

### v1.0 — App fonctionnelle locale
- Persistance localStorage complète (édition profil, ajout/édition vaccin, message chat)
- Génération QR réel via `qrcode-svg` (payload JSON signé localement)
- Export PDF carnet vaccinal (`jsPDF`)
- PWA installable (manifest standalone + sw.js offline-first)
- Lighthouse ≥ 90 + WCAG AA (contraste rouge médical à valider)

### v1.5 — Intelligence locale
- Base de données médicaments embarquée (top 200 CEMAC) avec interactions connues
- Calcul automatique des prochains rappels vaccinaux selon calendrier OMS Afrique
- Alertes proactives "Vaccin en retard depuis X mois"
- Scanner caméra ordonnance (OCR Tesseract.js) → suggestion ajout traitement

### v2.0 — Backend cloud
- Firebase Auth OTP (MTN Mobile Money / Orange Money number = identifiant)
- Firestore sync multi-device + chiffrement E2E des champs sensibles
- Cloud Function : génération QR persistant avec endpoint public lecture seule N2
- Audit log accès dossier (RGPD)
- Rôles vérifiés (téléversement diplôme/carte pro → revue manuelle 24-48h)
- Chat médecin-patient sécurisé (Firestore + RTDB pour présence)

### v2.5 — Mobile natif + écosystème
- APK Android (Google Play) + IPA iOS (App Store)
- Wear OS / WatchOS : QR urgence + rappels meds notifications
- Stickers QR physiques (carte ID, portefeuille, bracelet) — partenariat imprimeur Cameroun
- Intégration laboratoires partenaires (Pasteur Yaoundé, Cité Verte) → résultats labo PDF auto-injectés
- Téléconsultation vidéo intégrée (Twilio / Daily.co)

### v3.0 — Plateforme régionale
- Multi-pays CEMAC (Gabon, Tchad, RCA, Congo, Guinée Eq.)
- Multi-langue : FR + EN + portugais (G. Eq.) + langues nationales (douala, ewondo, fang)
- Intégration EPI nationale (Programme Élargi de Vaccination) Cameroun
- Portail médecin web (consultation dossiers patients suivis)
- Marketplace assurance santé (devis express avec dossier pré-rempli)
- API B2B pour hôpitaux / cliniques (synchronisation bidirectionnelle dossiers)

---

## 7. Risques & questions ouvertes

### 7.1 Risques produit
| Risque | Impact | Mitigation |
|---|---|---|
| Adoption patient faible (méfiance données médicales) | 🔴 Critique | Open source côté client, audit sécurité indépendant publié, hosting souverain CEMAC |
| Adoption médecin faible (résistance changement) | 🔴 Critique | Workflow gratuit pour médecin, démo sur événement Ordre Médecins Cameroun, ambassadeurs CHU |
| QR urgence non scanné par SAMU (pas d'app installée) | 🟠 Important | Fiche urgence consultable par tout navigateur web (URL HTTPS publique sans auth requise pour N2) |
| Données vaccinales incohérentes (patient saisit faux) | 🟡 Moyen | Mode "vérifié par professionnel" (badge) vs "auto-déclaré", import EPI national à terme |

### 7.2 Risques techniques
| Risque | Impact | Mitigation |
|---|---|---|
| Décomposition monolithe 1046 lignes complexe | 🟠 Important | Refactor itératif écran par écran, tests Playwright en garde-fou |
| Firebase coûts à l'échelle (chats, photos ordonnances) | 🟡 Moyen | Quotas tier free + optimisation (photos compressées, pagination chat) |
| Offline-first complexe pour sync chat | 🟡 Moyen | Outbox local + replay au retour réseau (RxDB ou Y.js) |
| QR Code lisible par n'importe qui = leak données | 🔴 Critique | Payload chiffré, endpoint publique lecture seule N2 (pas de N3 sans auth médecin) |

### 7.3 Risques légaux
| Risque | Impact | Mitigation |
|---|---|---|
| Données de santé = catégorie spéciale (RGPD art. 9, Convention 108+ Conseil Europe) | 🔴 Critique | Hébergement HDS (Hébergeur Données Santé) si extension Europe, sinon hosting souverain Cameroun (par ex. Camtel Cloud) |
| Pas de cadre légal CEMAC clair sur dossier médical numérique | 🟠 Important | Veille réglementaire active, partenariat Ministère Santé Cameroun pour cadrage pilote |
| Responsabilité en cas d'erreur médicament (interaction non détectée) | 🔴 Critique | Disclaimer fort "outil d'aide, ne remplace pas l'avis médical", validation pharmacien obligatoire pour ajout traitement actif |
| Consentement éclairé patient (que peut voir chaque pro) | 🟠 Important | Onboarding pédagogique des 3 niveaux, possibilité tout révoquer à tout moment, audit log consultable par patient |

### 7.4 Questions ouvertes
- [ ] **Modèle économique** ? Patient gratuit / médecin freemium (chat illimité = paid) / B2B hôpitaux ? Sponsoring assurance ?
- [ ] **Identité du patient** : numéro CNI Cameroun ? numéro téléphone OTP ? les deux ?
- [ ] **Interopérabilité** : adopter le standard FHIR (HL7) dès v2 ? Ou format custom ?
- [ ] **Accompagnement urgentiste** : sticker QR sur un bracelet / carte ID / autocollant portefeuille ? Distribution partenariat avec assurances ?
- [ ] **Couverture vaccinale 79%** : valeur calculée comment ? (vaccins à jour / total recommandé OMS) — formaliser l'algo
- [ ] **Cas d'usage proche/tuteur** : peut-il modifier le dossier (parent d'enfant) ou seulement consulter ? Versioning lecture/écriture par lien familial ?
- [ ] **Multi-profil** : un seul compte peut-il gérer son propre dossier + ceux de ses enfants + son parent âgé ? Architecture profile switcher ?
- [ ] **Dossier d'animal de compagnie** : extension naturelle (vétos, vaccins animaux) ? Hors périmètre v1 ?

---

## 8. Conventions équipe

- Code en français (commentaires, identifiants UI), API/types en anglais
- Commits conventionnels : `feat:`, `fix:`, `refactor:`, `docs:`, `chore:`, `test:`
- Branches : `main` (prod), `dev` (intégration), `feat/<scope>` (features)
- Tests obligatoires sur logique pure (`services/`, `data/`) ≥ 70%
- Aucun secret en repo (Firebase config dans `.env.local` ignoré)
- PR review obligatoire à partir de v1.0

---

## 9. Résumé en 1 phrase

**Sequoia est le carnet médical numérique du patient africain : un dossier complet, sous son contrôle, accessible en urgence par QR Code, avec gestion fine des accès par corps médical (5 rôles × 3 niveaux), pensé d'abord pour le Cameroun puis l'espace CEMAC.**
