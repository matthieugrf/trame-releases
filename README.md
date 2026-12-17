# Trame — Logiciel de gestion, facturation Factur-X 2026 & BTP (local ou hébergé)

[![Démo en ligne](https://img.shields.io/badge/D%C3%A9mo%20en%20ligne-1%20clic%20sans%20compte-6452d8?style=for-the-badge)](https://demo.trame-suite.fr)
[![Site officiel](https://img.shields.io/badge/Site%20officiel-trame--suite.fr-202238?style=for-the-badge)](https://trame-suite.fr)
[![Dernière version](https://img.shields.io/github/v/release/matthieugrf/trame-releases?style=for-the-badge&color=18755b)](https://github.com/matthieugrf/trame-releases/releases/latest)

**Trame** est un logiciel de gestion commerciale, devis, facturation électronique **Factur-X 2026 (EN 16931)**, suivi de chantiers BTP, stock et export comptable **FEC** conçu pour les artisans, TPE et micro-entreprises en France.

Livré sous forme d’un **binaire unique natif** (Rust + SQLite, sans PHP, MySQL ni Docker) qui fonctionne 100 % en local et hors-ligne — ou disponible en version hébergée clé en main.

![Aperçu du tableau de bord Trame](https://trame-suite.fr/assets/shot-dashboard.png)

---

## Tester immédiatement (sans installation, sans inscription)

👉 **[Ouvrir la démo interactive (demo.trame-suite.fr)](https://demo.trame-suite.fr)** — chaque visiteur dispose de son propre dossier isolé (*Atelier Rivage*) pré-rempli, modifiable et réinitialisable en 1 clic.

---

## Téléchargements directs (essai gratuit sans compte)

| Plateforme | Lien direct (dernière version) |
|---|---|
| **Windows 64 bits** | [trame-windows-x64.zip](https://github.com/matthieugrf/trame-releases/releases/latest/download/trame-windows-x64.zip) |
| **macOS Apple Silicon (M1–M4)** | [trame-macos-arm64.tar.gz](https://github.com/matthieugrf/trame-releases/releases/latest/download/trame-macos-arm64.tar.gz) |
| **Linux x86_64** | [trame-linux-x64.tar.gz](https://github.com/matthieugrf/trame-releases/releases/latest/download/trame-linux-x64.tar.gz) |
| **Empreintes SHA-256** | [SHA256SUMS.txt](https://github.com/matthieugrf/trame-releases/releases/latest/download/SHA256SUMS.txt) |

L’essai local est **gratuit, sans compte ni carte bancaire**, sans limite de durée (jusqu’à 5 factures finales).

- **Licence locale complète** : **49 € paiement unique** *(tarif lancement, puis 79 €)* — zéro abonnement, vos données restent chez vous.
- **Version hébergée clé en main** : **19 €/mois** *(ou 190 €/an)* — sauvegardes et accès multi-postes inclus.

👉 [Voir les tarifs et activer une licence](https://trame-suite.fr/#tarif)

---

## Fonctionnalités principales

- **Devis & facturation 2026** : devis par lots/sections, ouvrages & kits, modèles réutilisables, aperçu PDF A4 en direct, factures **Factur-X (EN 16931)**, avoirs, facturation récurrente, relances graduées, envoi SMTP ou `.eml`.
- **Spécial Artisans & BTP** : acomptes, situations de travaux cumulatives, retenue de garantie 5 %, attestation TVA réduite (5,5 % / 10 %), suivi de rentabilité par chantier, **Trame Terrain hors-ligne** sur mobile (fiche d’intervention, PV de réception, photos avant/après et signature client au doigt).
- **Micro-entreprise** : franchise TVA art. 293 B, livre des recettes CSV/PDF, jauge URSSAF et double seuil TVA 2026 intégrés.
- **Achats, stock & comptabilité** : commandes fournisseurs, réceptions partielles, étiquettes code-barres + scan smartphone (`#scan`), import relevés bancaires CSV/OFX, trésorerie à 90 jours, journal d’audit chaîné SHA-256, **FEC 18 colonnes** et Pack Expert-Comptable `.zip`.
- **Interface personnalisable & sécurité** : tableau de bord modulaire en drag & drop, menu réorganisable, modules activables/masquables, rôles (admin/éditeur/lecture), **2FA TOTP** et sauvegarde automatique quotidienne (14 copies rotatives).

---

---

## Pérennité, réversibilité & schéma SQLite ouvert

- **Zéro verrou serveur** : le binaire local Trame fonctionne **100 % hors-ligne**, sans appel réseau obligatoire ni serveur de licence distant. Votre logiciel continue de fonctionner indéfiniment sur votre poste.
- **Format de données standard** : tout votre dossier est stocké dans un unique fichier **SQLite 3** (`.sqlite3`, tables `STRICT`, journalisation WAL), ouvrable directement avec `sqlite3`, DB Browser, Python ou Excel.
- **Exports complets à tout moment** : sauvegarde `.sqlite3` 1 clic (+ 14 copies auto dans `backups/`), **FEC 18 colonnes**, livre des recettes CSV/PDF, **PDF Factur-X (EN 16931)**, journaux CSV et **Pack Expert-Comptable `.zip`**.

### Tables principales du schéma SQLite (v16)

| Table | Contenu |
|---|---|
| `settings` | Identité société (SIRET, TVA, IBAN), profil métier, modules actifs |
| `partners` | Clients & fournisseurs (SIREN, adresses facturation/livraison, notes) |
| `products`, `kits`, `kit_components` | Catalogue articles, ouvrages/kits BTP, unités, seuils de stock |
| `documents`, `document_lines` | Devis, commandes achats, factures, situations BTP, avoirs, mentions 2026 |
| `payments`, `reminders`, `expenses` | Règlements, relances N1–N3, dépenses & justificatifs archivés |
| `movements`, `purchase_receipts` | Mouvements d’entrée/sortie stock et réceptions fournisseurs partielles |
| `projects`, `time_entries`, `interventions` | Chantiers/projets, temps passé, fiches Trame Terrain & PV de réception |
| `bank_rules`, `bank_transactions` | Règles d’imputation bancaire et suivi des relevés CSV/OFX importés |
| `audit_log` | Journal d’audit chaîné SHA-256 (clôtures, émissions, traçabilité fiscale) |

## 4 outils gratuits (100 % dans le navigateur, sans compte)

- [Générateur gratuit de devis & factures PDF 2026](https://trame-suite.fr/generateur-devis-facture-gratuit)
- [Vérificateur Factur-X (EN 16931) & FEC comptable](https://trame-suite.fr/verificateur-facturx-fec)
- [Simulateur seuils micro-entreprise & TVA 2026](https://trame-suite.fr/simulateur-micro-tva-2026)
- [Générateur de mentions obligatoires 2026](https://trame-suite.fr/generateur-mentions-facture-2026)

## Guides & comparatifs

- [Logiciel devis & facture artisan BTP sans abonnement](https://trame-suite.fr/logiciel-devis-facture-artisan-btp)
- [Alternative à Obat & Tolteck sans abonnement](https://trame-suite.fr/alternative-obat-tolteck-btp)
- [Alternative locale à Dolibarr (sans PHP ni MySQL)](https://trame-suite.fr/alternative-dolibarr-locale)
- [Facturation électronique 2026 sans abonnement](https://trame-suite.fr/facturation-electronique-2026-sans-abonnement)

Contact : [contact@trame-suite.fr](mailto:contact@trame-suite.fr)
