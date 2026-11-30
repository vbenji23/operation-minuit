# Corrigé — Opération Minuit

⚠️ **Spoilers.** Ne lis pas ce fichier avant d'avoir joué.

## Salle 1 — Le poste de Marc

1. Cliquer sur « Afficher le code source ».
2. Un commentaire HTML contient `mdp console = T3JiaXMjMjAyNg==`.
3. Le `==` final trahit du **Base64** → CyberKit « Base64 → texte ».

**Réponse :** `Orbis#2026` → fragment **`N0C`**

## Salle 2 — Les journaux

1. Filtrer avec `Accepted` : quatre connexions réussies.
2. Celles de `marc` et `julie` viennent du réseau interne (`10.0.0.x`).
3. `svc_backup` se connecte depuis `203.0.113.66` juste après six échecs : **brute force réussi**.

**Réponse :** compte `svc_backup`, IP `203.0.113.66` → fragment **`TUR`**

## Salle 3 — Le message chiffré

1. La note indique : Vigenère, clé = nom du service piraté sans « svc_ » → `BACKUP`.
2. CyberKit « Vigenère (déchiffrer) », clé `BACKUP` :
   `LE PROCESSUS MALVEILLANT SE NOMME SYSUPDATED. IL PARLE A SON SERVEUR DE CONTROLE.`

**Réponse :** `sysupdated` → fragment **`NE-`**

## Salle 4 — L'image suspecte

1. Le fichier est bien trop lourd pour un simple logo : des données y sont cachées.
2. Analyseur : canal **Rouge**, **bit 0** (bit de poids faible, LSB).
3. Le texte apparaît : `C2 : 6173` et `192.0.2.77`.

**Réponse :** `6173` → fragment **`20`**

## Salle 5 — Le trafic DNS

1. Le poste `10.0.0.37` envoie des requêtes **TXT** vers `k7x-cdn.net`.
2. Les sous-domaines sont numérotés et contiennent de l'hexadécimal :
   - `00.636c6965` → `clie`
   - `01.6e74735f` → `nts_`
   - `02.32303236` → `2026`
   - `03.2e7a6970` → `.zip`
   - `99.454e44` → `END` (fin de transmission)
3. Les remettre dans l'ordre, les coller bout à bout, puis CyberKit « Hex → texte ».

**Réponse :** `clients_2026.zip` → fragment **`26`**

## Salle 6 — Le terminal

```text
ps          # deux processus « sysupdated » : 2718 et 3141
netstat     # 3141 est connecté à 192.0.2.77:6173 (le C2 trouvé en salle 4)
kill 3141   # le PID 2718 est l'agent légitime : le tuer coûte 3 minutes
decrypt N0CTURNE-2026
```

**Clé finale :** `N0C` + `TUR` + `NE-` + `20` + `26` = **`N0CTURNE-2026`**

## Ce que le joueur apprend

| Notion | Où |
|--------|----|
| Secrets laissés dans le code (CWE-615) | Salle 1 |
| Encodage ≠ chiffrement (Base64, hex) | Salles 1 et 5 |
| Lecture de logs, brute force SSH (MITRE T1110) | Salle 2 |
| Cryptographie classique (Vigenère) | Salle 3 |
| Stéganographie LSB (MITRE T1027.003) | Salle 4 |
| Exfiltration par DNS (MITRE T1048) | Salle 5 |
| Réponse à incident : identifier puis neutraliser | Salle 6 |
