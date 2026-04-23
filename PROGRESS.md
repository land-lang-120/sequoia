# 📊 sequoia — Suivi

> Voir aussi : [CAHIER-CHARGES.md](CAHIER-CHARGES.md) (vision/spec complète)
> Mis à jour : **2026-04-23**

| | |
|---|---|
| **Stack** | HTML monolithique (1046 lignes dans `index.html`, ~360 lignes CSS inline + ~65 lignes JS vanilla) |
| **Statut** | 🔴 Prototype mockup (12 écrans navigables, 0 backend, 0 persistance) |
| **Type** | Carnet médical numérique — gestion dossier patient + vaccins + ordonnances + chat médecin + fiche urgence QR |
| **Tagline** | Mon dossier dans ma poche. Mon contrôle. Ma vie. |
| **Cible** | Patient cameroun/CEMAC (Yaoundé pilote) |

---

## ✅ Fait

### Découverte produit (cette session)
- Rétro-engineering complet du mockup : la PROGRESS précédente disait "produit non défini", mais l'app est en réalité un **Carnet Médical** sophistiqué et bien spécifié
- Identification des 5 personas (Patient, Médecin, Pharmacien, Proche, Urgence/SAMU)
- Catalogage des 12 écrans + 5 sheets bottom-up
- Identification du système d'accès 3 niveaux × 5 corps de métier
- Identification du design system (palette rouge médicale `#C0192B`, typo Cormorant Garamond + Outfit)

### Écrans implémentés (mockup statique)
- **Splash** : logo serif + 4 features cards (Dossier / Vaccins / Médicaments / Urgence)
- **Role Select** : 5 rôles cliquables (🧑‍⚕️ Patient, 🩺 Médecin, 💊 Pharmacien, 👨‍👩‍👧 Proche, 🚨 Urgence isolé en rouge)
- **Dashboard** : salutation prénom + bandeau urgence pulsant + 2 quick cards (Consultations / Mon Médecin) + scroll horizontal 4 vitales (Tension 120/80, Glycémie 5.4, FC 72, SpO₂ 98%) + 2 rappels meds + widget vaccination (rappel DT-Polio retard, Hep B à venir)
- **Médicaments** : programme jour 3 horaires (08/13/20) + 3 ordonnances actives (Amoxicilline 7/10j Dr. Atanga, Metformine continue 90% adhérence, Vitamine D3 saisonnière) + alerte interaction Metformine+Alcool
- **Carnet vaccinal** : ring SVG couverture 79% animée + 4 chips (11 à jour / 2 à venir / 1 retard) + filter pills (Tous/À jour/En retard/À venir/Incomplet) + 4 groupes de vaccins :
  - ⚠ EN RETARD : Rappel DT-Polio (2 mois)
  - À VENIR : Hépatite B dose 3/3 (28 Avr 2025), Pneumocoque rappel (Juin 2025)
  - SÉRIE INCOMPLÈTE : HPV 2/3 doses
  - À JOUR : COVID-19, Fièvre Jaune, Hépatite A, Méningocoque ACYW, ROR, BCG, Grippe — 7 vaccins
  - FAB ajout vaccin + bouton export PDF
- **Chat List** : 2 conversations (Dr. Atanga 2 unread, Dr. Mboua hier) + empty state pédagogique
- **Chat Atanga / Mboua** : header médecin + bulles me/them + input message + envoi DOM local
- **Profile** : hero (avatar + nom Cormorant 22px + 28 ans Yaoundé + pill A+) + section rôle actuel + identité (DDN, taille, poids, IMC 23.5 normal, groupe A+) + ⚠ allergies (Pénicilline/Aspirine/Arachides) + antécédents (Asthme/HTA + hérédité Diabète/Cardio) + **🔒 Gestion accès 5 corps × 3 niveaux** avec accordéons et radio buttons N1/N2/N3
- **Emergency** : thème dark, header noir, hero "Fiche d'urgence" avec nom Cormorant 30px, 3 chips critiques (Groupe A+ / Taille 175 / Poids 72), 3 alertes critiques (Allergie médic / Allergie alim / Antécédents), contact urgence Marie Nkono (sœur) avec bouton call, **QR Code SVG inline** 138×138 avec croix médicale rouge centrale + ID `SQ-2025-JBN-0042`
- **Consultations** : top bar + filtres années (Toutes/2025/2024)
- **Explore Doctors** : barre recherche + filtres spécialités + slider "Mes médecins" (Dr. Atanga online, Dr. Mboua offline) + suggestions

### Composants transverses
- Bottom nav fixe 5 items (Accueil/Médicaments/Vaccins/Messages/Profil) avec liste `noNav` pour masquer sur splash, role-select, emergency, chats, explore-doctors
- 5 sheets bottom-up : `vsheet` (détail vaccin), `asheet` (ajout vaccin avec form complet), `rsheet` (changement rôle), `verifsheet` (vérification pro 24-48h), `follow-sheet` (demande suivi médecin)
- Animations `fadeIn` (transition écran), `pulse` (pastille urgence), `slideUp` (sheets)

### Logique JS embarquée
- `goTo(id)`, `navTo(id, el)` : routage 12 écrans + activation pill nav
- `toggleAcc(hd)` + `selLvl(o, k, l)` : accordéons gestion accès, table `lT`/`lC` pour rendu badges
- `fv(t, el)` : filtre vaccins par status (`done`/`pending`/`late`/`partial`)
- `openVaccSheet(key)` : rendering dynamique sheet détail vaccin depuis objet `vd` (5 vaccins de démo : DT, HepB, COVID, Fièvre Jaune, HPV)
- Sheets open/close avec event delegation `closeXX(e)`
- `addMsg(inp)`, `sendMsg(e, inp)`, `sendMsgBtn(btn)` : chat envoi message DOM (pas de persistance)

### Design system
- Variables CSS scoped (`--red:#C0192B`, palette grise complète, sémantiques avec versions soft)
- Typo Google Fonts : Cormorant Garamond (titres serif) + Outfit (UI sans-serif)
- Iconographie SVG inline stroke 1.8px lineCap round (style Feather)
- Largeur max 430px mobile-first, `100dvh` + `env(safe-area-inset-bottom)`

### Documentation
- **CAHIER-CHARGES.md** rétrospectif complet (vision, 5 personas détaillés, 12 écrans périmètre, architecture monolithe → cible Vite/TS, charte UI, roadmap v0.1 → v3.0, risques produit/tech/légaux RGPD-Convention 108+, questions ouvertes modèle éco/identité/FHIR/multi-profil)

## 🔄 En cours

- Aucun (mockup figé, prêt pour la phase de décomposition)

## 📋 À faire (priorité décroissante)

### Critique
1. ~~Créer `CAHIER-CHARGES.md`~~ ← fait dans cette session
2. **Décomposer `index.html` (1046 lignes)** en `src/` modulaire :
   - 12 modules `screens/` (Splash, RoleSelect, Dashboard, Medications, Vaccination, ChatList, ChatRoom, Profile, Emergency, Consultations, ExploreDoctors)
   - Composants partagés `components/` (BottomNav, TopBar, InfoRow, Badge, Sheet, VaccineRing, QRCode, AccessLevelPicker, ChatBubble)
   - Styles thématiques `styles/` (tokens.css, components.css, screens.css)
   - Données mock typées `data/` (patient.ts, vaccines.ts, meds.ts, access.ts, doctors.ts)
3. **Setup Vite + TypeScript strict** + types métier (`Patient`, `Vaccine`, `DoseStatus`, `Prescription`, `Interaction`, `MedicalRole`, `AccessLevel`, `Doctor`, `Consultation`)
4. **Décision modèle économique + identité patient** (cf. questions ouvertes cahier-charges) → bloquant pour Firebase v2

### Important
5. **Persistance localStorage versionnée** `sequoia_v1` :
   - Édition profil patient
   - Ajout/édition/suppression vaccins (avec form `asheet` fonctionnel)
   - Modification niveaux d'accès (5 corps × 3 niveaux) — actuellement uniquement visuel
   - Messages chat (ajouter persistance par médecin)
6. **Génération QR Code réel** via `qrcode-svg` (payload JSON signé localement avec ID stable)
7. **Export PDF carnet vaccinal** via `jsPDF` (bouton "PDF" écran vaccination déjà présent UI)
8. **Tests Vitest ≥ 70%** sur logique pure :
   - `vaccines.ts` : calcul couverture %, regroupement par status, prochains rappels
   - `interactions.ts` : détection interactions médicamenteuses (base embarquée top 50 CEMAC)
   - `access.ts` : matrice permissions, qui peut voir quoi
9. **PWA installable** : manifest standalone (theme `#C0192B`, icons 192/512), sw.js offline-first
10. **Audit Lighthouse ≥ 90** + accessibilité WCAG AA (contraste rouge médical à valider sur fonds soft)

### Backend (cible v2.0)
11. **Firebase Auth** OTP SMS Cameroun (MTN/Orange)
12. **Firestore** sync multi-device + chiffrement E2E champs sensibles (allergies, antécédents)
13. **Cloud Functions** : génération QR persistant, notifications push J-7/J-1/J0 vaccins+meds, audit log RGPD
14. **Firebase Storage** : photos ordonnances scannées + comptes-rendus PDF
15. **Rôles vérifiés** : téléversement diplôme/carte pro → revue manuelle 24-48h (UI déjà présente : `verifsheet`)

### Mobile (v2.5)
16. **Build APK Capacitor** + soumission Play Store (recette chrome-messenger)
17. **Build IPA** + soumission App Store
18. Wear OS / WatchOS : QR urgence accessible depuis montre + rappels meds notifications
19. Plugin camera : scanner QR Code patient (rôle médecin/urgentiste)
20. Plugin barcode : scan boîte médicament → match base CIM/ATC

### Nice to have (v3.0+)
21. Multi-langue : FR + EN + portugais (G. Eq.) + langues nationales (douala, ewondo, fang)
22. Multi-pays CEMAC (Gabon, Tchad, RCA, Congo, Guinée Eq.)
23. Intégration EPI nationale (Programme Élargi Vaccination Cameroun)
24. Téléconsultation vidéo intégrée (Twilio / Daily.co)
25. Marketplace assurance santé (devis express avec dossier pré-rempli)
26. Stickers QR physiques (carte ID, portefeuille, bracelet) — partenariat imprimeur
27. Multi-profil familial (parent + enfants + parent âgé sur 1 compte)
28. Page promo dédiée dans clonex-studio (à créer)
