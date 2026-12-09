# hermes-sec-srv

Serveur Debian 12 durci hébergeant un agent IA (hermes-agent) avec base documentaire locale (RAG) via MCP.
Projet réalisé dans le cadre du module Administration Linux, Otéria Cyber School (B3).

## Objectif
API compatible OpenAI (8642/tcp, réseau d'administration), agent ancré sur OWASP Top 10, ASVS et ANSSI,
dans un environnement confiné contre les risques propres aux agents autonomes
(exécution de code, fuite de jetons, élévation de privilèges).

## Architecture
[schéma] — Hôte Fedora (QEMU/KVM, virbr0 192.168.122.0/24) → VM Debian 12 → hermes-agent → MCP (stdio) → knowledge.db

## Défense en profondeur
| Couche | Mesure | Fichier |
|---|---|---|
| Boot | UEFI Secure Boot, GRUB PBKDF2 | — |
| Noyau | sysctl (ASLR, kptr_restrict, ptrace_scope, rp_filter…) | configs/sysctl.d/ |
| Accès | SSH Ed25519, AllowGroups, sudo journalisé | configs/ssh/, configs/sudoers.d/ |
| Réseau | UFW deny-in, Fail2ban, bind API sur IP privée | configs/ufw/, configs/fail2ban/ |
| Service | compte système, systemd sandbox | configs/systemd/ |
| MAC | AppArmor enforce | configs/apparmor.d/ |

## Résultats
- Lynis 3.0.8 : 79/100 (247 tests)
- AppArmor : 14 profils en enforce
- 16 services actifs, aucun démon superflu

## Reproduire
1. Déploiement VM (cloud-init) 2. Durcissement 3. Service hermes 4. Ingestion RAG 5. Test API (sans jeton réel)

## Limites connues et roadmap
- Repli LLM en cas d'indisponibilité du fournisseur
- Garde-fous anti-prompt-injection (SOUL.md, restriction des outils)
- Arbitrage des événements AppArmor DENIED
- Étude IDS/NIDS (Suricata)
- Désactivation de LLMNR (5355 exposé sur 0.0.0.0)

## Projets liés
Prototype RAG Symfony : github.com/ElkaSec/dev-guidelines-rag
