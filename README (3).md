# 🕛 Opération Minuit — Cyber Escape Room

> Il est 23:30. Le rançongiciel **NOCTURNE** va chiffrer tout le SI d'Orbis Logistique à minuit.
> Tu es l'analyste SOC d'astreinte. Tu as **30 minutes**.

Escape room cybersécurité jouable dans le navigateur : 6 salles d'enquête qui s'enchaînent, chacune basée sur une vraie compétence d'analyste (offensif et défensif). Chaque salle résolue livre un fragment de la clé de déchiffrement finale.

**▶ Jouer :** https://vbenji23.github.io/operation-minuit/

---

## Les salles

| # | Salle | Compétence travaillée |
|---|-------|----------------------|
| 1 | Le poste de Marc | Inspection du code source, secret oublié en commentaire, Base64 |
| 2 | Les journaux | Analyse de `auth.log`, détection d'une attaque par brute force SSH |
| 3 | Le message chiffré | Cryptographie classique : chiffrement de Vigenère |
| 4 | L'image suspecte | Stéganographie LSB, analyse des plans de bits d'une image |
| 5 | Le trafic DNS | Détection d'exfiltration de données via tunnel DNS (hex) |
| 6 | Le terminal | Réponse à incident : `ps`, `netstat`, `kill`, déchiffrement |

## Fonctionnalités

- ⏱️ **Chrono de 30 minutes**, avec pénalités : −2 min par indice, −3 min si on tue un processus légitime
- 🧰 **CyberKit** intégré : Base64, hexadécimal, César/ROT-N, Vigenère, inversion, URL decode
- 🖼️ **Analyseur de plans de bits** (canal R/V/B, bits 0 à 7) généré en Canvas
- 💻 **Terminal simulé** avec commandes Linux (`ls`, `cat`, `ps`, `netstat`, `kill`, `decrypt`…)
- 💾 Progression sauvegardée (`localStorage`) : un rechargement de page ne fait pas perdre la partie
- 🏅 Classement final selon le temps restant et les indices utilisés
- 📱 Responsive (ordinateur et mobile)

## Sécurité du jeu (anti-triche)

Lire le code source ne donne pas les réponses :

- les réponses sont stockées uniquement sous forme d'**empreintes SHA-256** (API `crypto.subtle`) ;
- chaque fragment de clé est **chiffré en XOR** avec une clé dérivée de la bonne réponse (`SHA-256(réponse + sel)`) : il n'est déchiffrable qu'en trouvant la solution ;
- le message caché dans l'image est généré à l'exécution, pas écrit en clair.

## Stack technique

- HTML / CSS / JavaScript natif, **un seul fichier**, aucune dépendance
- Web Crypto API (SHA-256), Canvas 2D (stéganographie LSB)
- Hébergement : GitHub Pages

## Lancer en local

```bash
git clone https://github.com/vbenji23/operation-minuit.git
cd operation-minuit
python3 -m http.server 8000
# puis ouvrir http://localhost:8000
```

> ⚠️ Ouvrir le fichier directement en `file://` peut bloquer l'API Web Crypto selon le navigateur : passe par un petit serveur local.

## Corrigé

La solution complète est dans [`docs/SOLUTION.md`](docs/SOLUTION.md). **Spoilers !** Joue d'abord 😉

## Avertissement

Scénario entièrement fictif à but pédagogique. Les adresses IP utilisées appartiennent aux plages réservées à la documentation (RFC 5737). Toute ressemblance avec une entreprise existante serait fortuite.

---

Projet réalisé par **Benjamin Vincenti** — étudiant en cybersécurité à Guardia Cyber School.
[LinkedIn](https://linkedin.com/in/benjamin-vincenti-835630387) · [TryHackMe](https://tryhackme.com/p/bvincenti)
