# Salut, je suis Saïd Mounpain 👋

**Ingénieur en Génie Logiciel (Bac +5) en transition vers le DevOps / DevSecOps**  
Enseignant en informatique · Cameroun 🇨🇲

Je conçois, sécurise et automatise des infrastructures modernes en documentant publiquement mon parcours : **Linux, Docker, CI/CD (GitHub Actions), Cloud (AWS/Azure) et DevSecOps**.

---

## 🎯 Objectif professionnel
Rejoindre une équipe **DevOps / Cloud / SRE** en tant qu'ingénieur.  
🛡️ **Certification en préparation :** Microsoft Certified: Azure Security Engineer Associate (**AZ-500**).

---

## 📍 En ce moment (Nov. 2026 – Mars 2027)
* 🚀 **Formation intensive « Devenir Ingénieur DevOps » :** Architecture conteneurisée, reverse proxy, pipelines CI/CD, administration Linux et Cloud (AWS / Azure).
* 🔐 **Parcours TryHackMe :** *Cyber Security 101* & durcissement (hardening) de serveurs Linux et de conteneurs.
* ✍️ **Partage de connaissances :** Publication hebdomadaire de retours d'expérience techniques et d'architectures sur [LinkedIn](https://www.linkedin.com/in/mounpainsaid/).
* 🎥 **Chaîne YouTube :** *[À compléter avec votre lien]*

---

## 🧰 Stack Technique & Compétences

| Domaine | Maîtrisé / Pratiqué en labo | En cours d'approfondissement | Prochaines étapes |
| :--- | :--- | :--- | :--- |
| **OS & Scripting** | Linux (Administration, SSH, Hardening), Bash | Automatisation avancée | Python pour le DevOps |
| **Conteneurs & Réseau** | Docker, Docker Compose (multi-stage, isolation réseau), Traefik, Nginx | Proxy de socket Docker, sécurité runtime | Kubernetes (K8s) |
| **CI/CD & Supply Chain** | Git, GitHub Actions (CI/CD, Composite Actions, auto-tagging SemVer, `ghcr.io`, Dependabot) | Tests de sécurité automatisés | GitOps (ArgoCD) |
| **Bases de données** | PostgreSQL (administration, `pg_dump`, scripts de restauration), Redis | Haute disponibilité & monitoring | Bases managées Cloud |
| **Cloud & IaC** | — | AWS, Azure | Terraform, Ansible |
| **Sécurité (DevSecOps)** | Gestion des secrets, moindre privilège (`non-root`), scan anti-fuites CI | Scan de vulnérabilités d'images, AZ-500 | Intégration SAST / DAST |

---

## 📂 Projets Phares

### 🛒 [Mboa Market — Infrastructure E-Commerce Conteneurisée & CI/CD](https://github.com/said-mounpain/mboa-market)
Architecture complète de **6 conteneurs** orchestrée avec Docker Compose et automatisée de bout en bout :
* **Architecture & Réseau :** Reverse proxy **Traefik v3.7**, frontend **Nginx**, API **Python**, **PostgreSQL 18** et cache **Redis 8** isolés sur un réseau interne (`back`).
* **DevSecOps :** Exécution sans privilèges (`uid 10001`), exposition restreinte à `127.0.0.1`, tunnel SSH, contrôle anti-fuites de secrets en CI et actions GitHub épinglées par commit SHA.
* **Résilience :** Conteneur de sauvegarde automatisée (`pg_dump` + vérification `gzip -t` + `healthcheck`) et script de restauration.
* **CI/CD :** Pipeline GitHub Actions complet avec tests de santé, incrémentation automatique des tags SemVer, publication sur `ghcr.io` et création de Releases.

*(D'autres projets d'infrastructure Cloud et d'automatisation sont ajoutés chaque semaine).*

---

## 🧑‍🎓 Parcours Antérieur
* **Master II en Génie Logiciel** — Université de Yaoundé I
* **Expérience :** 8 ans dans l'enseignement de l'informatique, développement logiciel, méthodologie Scrum et conseil autour de **PostgreSQL**.

---

## 📫 Me contacter
* 💼 **LinkedIn :** [linkedin.com/in/mounpainsaid](https://www.linkedin.com/in/mounpainsaid/)
* 📧 **Email :** mounpainsaid26@gmail.com
