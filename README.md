# ⚖️ Gouvernance SSI & Mise en Conformité HDS — Projet TeleCare
> **Secteur Santé & Télémédecine | Préparation à la certification HDS (Hébergeur de Données de Santé)**

Ce projet simule une mission de Responsable de la Sécurité des Systèmes d'Information (RSSI) pour une startup de télémédecine traitant les données de 20 000 patients. L'objectif était de structurer un socle documentaire complet pour combler les lacunes de gouvernance et préparer l'audit de certification HDS sous 12 mois.

---

## 📋 Contexte de l'Organisation
*   **Activité** : Consultations vidéo et échange de documents médicaux sécurisés.
*   **Utilisateurs** : 300 médecins, 50 établissements de santé partenaires.
*   **Infrastructure** : Cloud public avec de nombreuses API exposées et interconnexions hospitalières.

### Lacunes initiales identifiées (Gaps) :
*   Absence de **PSSI** et de politiques dédiées aux données de santé.
*   Sécurité des **API** non formalisée.
*   Gestion des accès administrateurs et des habilitations métiers peu encadrée.
*   Processus de gestion des incidents non documenté.

## 🛠️ Missions & Livrables de Gouvernance réalisés
J'ai produit un écosystème documentaire normatif répondant aux exigences du référentiel HDS et de l'ISO 27001 :

### 1. Politique de Sécurité des SI (PSSI)
Définition du cadre stratégique global pour assurer la Confidentialité, l'Intégrité, la Disponibilité et la Traçabilité (DICT) des flux de santé au sein du cloud public.

### 2. Politique de Protection des Données de Santé
*   Mise en œuvre des exigences du **RGPD**.
*   Définition des mesures de chiffrement des données au repos et en transit.
*   Gestion du cycle de vie des données médicales.

### 3. Politique de Sécurité des API
Cadrage technique pour sécuriser les échanges inter-applicatifs et les intégrations avec les systèmes hospitaliers tiers.

### 4. Gestion des Accès & Habilitations
*   Encadrement des accès privilégiés pour les 8 ingénieurs DevOps.
*   Processus de revue des droits pour les professionnels de santé.
*   Implémentation systématique du **MFA**.

### 5. Procédure de Gestion des Incidents
Formalisation de la détection, de l'escalade et de la remédiation en cas d'alerte de sécurité sur l'infrastructure cloud.

## ✅ Résultats & Apports
*   **Alignement Normatif** : Création d'une trajectoire claire vers l'obtention de la certification HDS.
*   **Hardening Organisationnel** : Sécurisation des flux de données entre médecins, patients et hôpitaux.
*   **Traçabilité** : Mise en place d'un cadre d'audit pour les accès administrateurs et les logs techniques.

---
[📄 Consulter le dossier de conformité complet (PDF)](./Document_GRC/)
