# VoyageNova Pro v1.0.0

**Suite complète pour Agences de Voyages (Catégories A & B), Billetterie, Omra & Hajj, Réseau Multi-Bureaux & Fiscalité Tunisie**  
*Édité par **NovaSuite** — [novasuite-apps.com](https://novasuite-apps.com)*

[![Télécharger la dernière version](https://img.shields.io/badge/T%C3%A9l%C3%A9charger-Windows%2010%2F11%20x64-0C4A6E?style=for-the-badge)](https://github.com/ISK1DER/VoyageNova-Pro/releases/latest)
[![Format](https://img.shields.io/badge/Base-SQLite%20WAL%20%2B%20FTS5-EA580C?style=for-the-badge)](https://novasuite-apps.com)
[![Langues](https://img.shields.io/badge/Langues-FR%20%7C%20AR%20RTL%20%7C%20EN-0284C7?style=for-the-badge)](https://novasuite-apps.com)

---

## Pourquoi VoyageNova Pro ?

Conçue spécifiquement pour les agences de voyages et opérateurs **Omra & Hajj** en Tunisie et à l'international, **VoyageNova Pro** élimine les abonnements lourds en devises et la dépendance totale à Internet :

- **100 % hors-ligne & réseau local LAN** (`< 30 ms`, base SQLite WAL + recherche plein texte FTS5).
- **Arithmétique entière stricte (`BigInt`)** sur 4 devises (`TND` millimes, `EUR`/`USD`/`SAR` centimes) avec taux de change figé au dossier — zéro erreur d'arrondi flottant.
- **Trilingue intégral** : Français, Arabe (**RTL complet** sur écrans et PDF) et Anglais.
- **Données 100 % souveraines** : stockées sur vos postes et protégées par sauvegarde chiffrée **`.voybackup` AES-256-GCM** + **Mode Lecture Seule à vie**.

---

## Les 10 Modules Complets (Piliers A → J)

### 1. Tableau de Bord Exécutif & Mode Démo 1-clic
- KPIs temps réel consolidés ou filtrables par bureau : **CA du mois (DT)**, **Marge nette réelle**, **Départs de la semaine**, **Tranches & impayés en retard**, **Alertes passeports / visas expirant dans moins de 6 mois**.
- Graphiques de performance CA/Marge, comparatif inter-bureaux cliquable et échéances BSP/IATA à venir.
- **Mode Démo 1-clic** complet et isolé (4 bureaux Tunisie, 20 clients/familles/B2B, 2 campagnes Omra, 15 dossiers, 10 factures & échéanciers, 4 offres vitrine TV) avec purge propre.

### 2. Clients, Familles, Entreprises B2B & Coffre-fort Passeports
- Fiche client **360°** avec liens familiaux, historique des voyages, solde client et préférences.
- **Coffre-fort chiffré AES-256-GCM** (`VNVLT1`) : scans/photos Passeport, CIN, Visa, Carnet de vaccination, Photo d'identité.
- **Alerte automatique visuelle & bloquante** dès que la date d'expiration du passeport est inférieure à **6 mois** par rapport à la date du jour ou à la date de départ du dossier.

### 3. Réseau Multi-Bureaux & Liaison Inter-Agences (Siège ↔ Succursales)
- Conçu pour les agences disposant de plusieurs bureaux (ex. **Siège Tunis ↔ Sousse ↔ Sfax ↔ Djerba**).
- **Synchronisation Hub Siège Direct signée HMAC-SHA256** (fusion transactionnelle idempotente, tolérance d'horloge 5 min) + **Paquet delta hors-ligne chiffré `.vnbranchsync`** (gzip + PBKDF2 + AES-256-GCM).
- **Numérotation de dossiers sans collision** préfixée par bureau (`DOS-TUN-2026-0001`, `DOS-SFX-2026-0001`).
- Workflow complet de **transferts inter-bureaux** (passeports vers le Siège pour visas, quotas Omra, reprise de dossiers, remises caisse) + **messagerie interne inter-agences**.

### 4. Billetterie, Hôtels, Transferts, Devis Multi-Options & Vouchers PDF
- Dossiers complets : **Vols** (PNR auto-agrégé, compagnie, multi-segments, bagages), **Hôtels** (chambres, pensions LPD / DP / PC / All-In), **Transferts**, **Assurances**, **Location voiture**, **Visas**.
- Calcul automatique **Prix Achat Fournisseur / Prix Vente Client / Frais de service / Marge Nette** en `TND`, `EUR`, `USD`, `SAR`.
- **PDF professionnels A4 instantanés** (FR / AR RTL / EN, QR Code SVG, **zéro fuite de prix d'achat ou marge interne**) : **Devis Multi-Options (Éco / Confort / VIP)** avec conversion 1-clic en dossier confirmé, **Voucher Hôtel / Transfert** et **Confirmation de réservation**.

### 5. Module Spécial Omra & Hajj
- Campagnes & groupes (Ramadan, Mawlid, Vacances, Hajj) avec **quotas de places**, vols dédiés, hôtels Makkah/Médine et accompagnateurs.
- **Rooming List intelligente (La Mecque & Médine)** : chambres Double (2), Triple (3), Quadruple (4), Quintuple (5) avec **regroupement familial** et **séparation stricte Hommes / Femmes**.
- **Auto-Rooming 1-clic** sur les deux villes simultanément avec garde-fous anti-surbooking et anti-mixité.
- Suivi administratif complet par pèlerin : Passeport reçu, Photo, Vaccin, Visa (`PENDING` / `SUBMITTED` / `APPROVED` / `REFUSED`), Billet émis, solde.
- **5 Exports 1-clic** : Liste de groupe **PDF**, Liste de groupe **Excel `.xlsx` natif**, **Badges pèlerins PDF** avec QR, **Étiquettes bagages PDF** et **Convocation de départ PDF**.

### 6. Voyages Organisés & Packages (Circuits / Excursions)
- Catalogue de circuits (Turquie, Dubaï, Égypte, Europe, Sud Tunisien, hôtels locaux).
- Départs groupés avec **places restantes en direct**, affectation bus/guides, garde-fou anti-surbooking, calcul de **rentabilité nette exacte** par départ et **Manifeste PDF**.

### 7. Fournisseurs, Centrales Hôtelières & BSP / IATA
- Annuaire complet : compagnies aériennes, centrales BSP/IATA, hôtels, réceptifs étrangers, transporteurs, assurances.
- Suivi multi-devises (`DT`, `EUR`, `USD`, `SAR`) : factures d'achat, acomptes versés, soldes dus, statuts (`UNPAID` / `PARTIAL` / `PAID`) et échéances BSP prioritaires.

### 8. Caisse Multi-Devises, Paiement par Tranches & Fiscalité Tunisie
- Encaissements rapides (`< 30 ms`) : **Espèces, Chèque, Traite, Virement, Carte, D17** avec conversion automatique multi-devises et reçu PDF numéroté (`REC-`).
- **Échéancier de paiement par tranches** (indispensable pour Omra & séjours) avec report exact du reste au millime près sur la dernière tranche et suivi automatique des impayés.
- **Facturation légale inviolable (`FA-YYYY-XXXX` / `AV-YYYY-XXXX`)** avec empreinte **SHA-256** : **TVA sur marge agence (19 %)**, **TVA directe 7 % / 19 %**, exonéré, **Timbre fiscal**, **RAS** et export **XML El Fatoora TEIF 1.8.8 (TTN)**.
- **Clôture Z quotidienne** chaînée **SHA-256**, journal des dépenses agence et **Export comptable `CSV + ZIP`** (4 CSV UTF-8 BOM + `teif_xml/*.xml`).

### 9. CRM & WhatsApp (0 DT)
- Envoi en 1 clic sans abonnement API payant (`https://wa.me/`) : **Devis**, **Vouchers**, **Rappels de tranches en retard**, **Convocations de départ (J-3)** et **Campagnes promotionnelles**.
- Historique complet des relances et ciblage automatique des retards & départs proches.

### 10. Extensions Terrain, Sécurité & Architecture
- **Écran TV Vitrine (`/tv`)** : diaporama fluide animé multi-thèmes (`Océan` / `Coucher de soleil` / `Émeraude`), logo agence, horloge live, plein écran, support AR RTL, bandeau défilant, **QR Code WhatsApp** et rafraîchissement live toutes les 30 s.
- **Companion Tablette / Mobile PWA (`/pwa`)** : appairage LAN par QR Code + PIN 6 chiffres révocable, **scan passeports au comptoir** (chiffré direct AES-256-GCM dans la fiche client) et **consultation des listes de groupe** par les accompagnateurs (Omra & Circuits avec appel/WhatsApp 1-clic).
- **RBAC 4 rôles** (`Gérant`, `Agent de comptoir`, `Responsable Omra`, `Comptable`), identité agence (Licence ONTT, Code IATA, MF, Logo & `ThemeEngine` Clair/Sombre), journal d'audit, licences Ed25519 (`NOVA1`), récupération hors-ligne (Code Maître + `NOVARST1`), sauvegardes **`.voybackup` AES-256-GCM** et mises à jour différentielles (`.blockmap`).

---

## Installation & Note Windows SmartScreen

1. Téléchargez **`VoyageNova-Pro-Setup-1.0.0.exe`** depuis la page [Releases](https://github.com/ISK1DER/VoyageNova-Pro/releases/latest).
2. Vérifiez optionnellement l'intégrité du fichier via `checksums-sha256.txt` (manifeste signé `update-manifest.json` inclus).
3. Lancez l'installeur Windows 10/11 (64 bits) — profitez de **30 jours d'essai gratuit intégral (0 DT)** et du **Mode Démo 1-clic**.

> **Information importante — Écran bleu Windows SmartScreen :**  
> Le fichier `.exe` de téléchargement direct n'est pas encore signé par un certificat payant (Code Signing), en attendant la finalisation de la certification **Microsoft Store**. Windows Defender SmartScreen peut donc afficher un écran bleu *« Windows a protégé votre ordinateur »*.  
> Pour installer le logiciel en toute sécurité : cliquez sur **« Informations complémentaires »**, puis sur **« Exécuter quand même »**. *(L'intégrité du binaire est vérifiable via `checksums-sha256.txt` et le manifeste signé `update-manifest.json`.)*

---

## Tarification officielle (Tunisie — DT)

| Formule | Solo (1 PC) | Duo ★ (2 PC) | Équipe (3 PC) | Multi-Bureaux (4–6 PC) | Poste + |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Essai 30 j** | 0 DT | 0 DT | 0 DT | 0 DT | Inclus |
| **Mensuel** | 50 DT | 65 DT | 75 DT | 120 DT | +15 DT |
| **Trimestriel** | 135 DT | 165 DT | 195 DT | 315 DT | +45 DT |
| **Semestriel** | 240 DT | 295 DT | 350 DT | 570 DT | +80 DT |
| **Annuel ★ PHARE** | **390 DT** | **490 DT** | **590 DT** | **950 DT** | **+140 DT** |
| **À vie (Perpétuelle)** | **1 150 DT** | **1 450 DT** | **1 690 DT** | **2 690 DT** | **+350 DT** |

- **Installation & configuration réseau LAN offertes à distance** pour toute formule Annuelle ou À vie.
- **Aucune coupure dès l'An 2** sur les licences À vie & **Mode Lecture Seule à vie** garanti sur vos données.
- **Règlement en DT :** virement bancaire ou postal, **D17 / Flouci** ou chèque (reçu officiel systématique).

---

## Support & Contact

- **Site officiel :** [https://novasuite-apps.com](https://novasuite-apps.com)
- **E-mail :** contact@novasuite-apps.com
- **Téléphone / WhatsApp :** +216 23 646 943

*© 2026 NovaSuite Software. Tous droits réservés.*