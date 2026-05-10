# OverTheWire - Bandit Wargame Writeup 🏴

## Introduction

**Bandit** est un wargame proposé par [OverTheWire](https://overthewire.org/wargames/bandit/) conçu pour les débutants en sécurité informatique. Il permet d'apprendre les bases de Linux et de la sécurité à travers 33 niveaux progressifs.

**Environnement utilisé :**
- OS : Ubuntu 24.04 (VirtualBox)
- Connexion : SSH via terminal
- Outils : ssh, cat, find, grep, nc, openssl, git, base64, strings...

---

## Niveau 0 — Connexion SSH

**Objectif :** Se connecter au serveur via SSH.

**Commande :**
```bash
ssh -p 2220 bandit0@bandit.labs.overthewire.org
```

**Concept appris :** Connexion SSH avec port personnalisé (`-p`).

---

## Niveau 0 → 1

**Objectif :** Lire le fichier `readme` dans le répertoire home.

**Commandes :**
```bash
ls
cat readme
```

**Mot de passe trouvé :** `ZjLjTmM6FvvyRnrb2rfNWOZOTa6ip5If`

**Concept appris :** Navigation Linux de base, lecture de fichiers avec `cat`.

---

## Niveau 1 → 2

**Objectif :** Lire un fichier nommé `-`.

**Commande :**
```bash
cat ./-
```

**Mot de passe trouvé :** `263JGJPfgU6LtdEvgfWU1XP5yac29mFx`

**Concept appris :** Le `-` est interprété comme "entrée standard" par bash. Il faut utiliser `./` pour indiquer que c'est un fichier local.

---

## Niveau 2 → 3

**Objectif :** Lire un fichier dont le nom contient des espaces.

**Commande :**
```bash
cat ./"--spaces in this filename--"
```

**Mot de passe trouvé :** `MNk8KNH3Usiio41PRUEoDFPqfxLPlSmx`

**Concept appris :** Utiliser les guillemets pour gérer les espaces dans les noms de fichiers. La touche `Tab` permet l'autocomplétion automatique.

---

## Niveau 3 → 4

**Objectif :** Trouver un fichier caché dans le dossier `inhere`.

**Commandes :**
```bash
cd inhere
ls -la
cat ...Hiding-From-You
```

**Mot de passe trouvé :** *(récupéré via cat)*

**Concept appris :** `ls -la` affiche les fichiers cachés (commençant par `.`). Les fichiers cachés sous Linux commencent par un point.

---

## Niveau 4 → 5

**Objectif :** Trouver le seul fichier lisible parmi plusieurs fichiers.

**Commandes :**
```bash
cd inhere
file ./-file0*
cat ./-file07
```

**Concept appris :** La commande `file` identifie le type de chaque fichier. Seul `-file07` était de type **ASCII text**.

---

## Niveau 5 → 6

**Objectif :** Trouver un fichier avec des propriétés spécifiques (lisible, 1033 bytes, non exécutable).

**Commande :**
```bash
find . -readable -size 1033c ! -executable
cat ./maybehere07/.file2
```

**Mot de passe trouvé :** `HWasnPhtq9AVKe0dmk45nxy20cvUa6EG`

**Concept appris :** La commande `find` permet de rechercher des fichiers selon leurs propriétés (taille, permissions, type).

---

## Niveau 6 → 7

**Objectif :** Trouver un fichier appartenant à bandit7, groupe bandit6, taille 33 bytes, sur tout le serveur.

**Commande :**
```bash
find / -user bandit7 -group bandit6 -size 33c 2>/dev/null
cat /var/lib/dpkg/info/bandit7.password
```

**Mot de passe trouvé :** `giMU4VWeTyJk8ROof1qqmcBPaLh7lDCPvS`

**Concept appris :** `2>/dev/null` redirige les erreurs "Permission denied" vers null pour n'afficher que les résultats utiles.

---

## Niveau 7 → 8

**Objectif :** Trouver le mot de passe dans un fichier contenant des milliers de lignes, à côté du mot "millionth".

**Commande :**
```bash
grep "millionth" data.txt
```

**Mot de passe trouvé :** `dfwvzFQi4mU0wfNbFOe9RoWskMLg7eEc`

**Concept appris :** `grep` recherche un mot ou une expression dans un fichier et affiche les lignes correspondantes.

---

## Niveau 8 → 9

**Objectif :** Trouver la seule ligne qui n'apparaît qu'une seule fois dans un fichier.

**Commande :**
```bash
sort data.txt | uniq -u
```

**Mot de passe trouvé :** `FGUW5ilLVJrxX9kMYMmlN4MgbpfMiqey`

**Concept appris :** `sort` trie les lignes, `uniq -u` filtre uniquement les lignes uniques (non répétées).

---

## Niveau 9 → 10

**Objectif :** Trouver des chaînes lisibles dans un fichier binaire.

**Commande :**
```bash
strings data.txt | grep "=="
```

**Mot de passe trouvé :** `dtR173fZKb0RRsDFSGsg2RWnpNVj3qRr`

**Concept appris :** `strings` extrait toutes les chaînes de texte lisibles d'un fichier binaire.

---

## Niveau 10 → 11

**Objectif :** Décoder un fichier encodé en Base64.

**Commande :**
```bash
base64 -d data.txt
```

**Mot de passe trouvé :** `8xCjnmgoKbGLhHFAZlGE5Tmu4M2tKJQo`

**Concept appris :** Base64 est un encodage (pas un chiffrement). N'importe qui peut décoder. **Encoder ≠ Sécuriser !**

---

## Niveau 11 → 12

**Objectif :** Décoder un fichier chiffré avec ROT13.

**Commande :**
```bash
cat data.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m'
```

**Mot de passe trouvé :** `dtR173fZKb0RRsDFSGsg2RWnpNVj3qRr`

**Concept appris :** ROT13 décale chaque lettre de 13 positions. C'est un chiffrement très faible, symétrique (appliquer deux fois = texte original).

---

## Niveau 12 → 13

**Objectif :** Décompresser un fichier compressé plusieurs fois (hexdump → gzip → bzip2 → gzip → tar → tar → bzip2 → tar → gzip).

**Commandes :**
```bash
mkdir /tmp/montp && cp data.txt /tmp/montp/ && cd /tmp/montp
xxd -r data.txt > data.bin
# Décompresser en boucle selon le type détecté par "file"
mv data.bin data.gz && gunzip data.gz
mv data data.bz2 && bunzip2 data.bz2
mv data data.gz && gunzip data.gz
mv data data.tar && tar xf data.tar
mv data5.bin data5.tar && tar xf data5.tar
mv data6.bin data6.bz2 && bunzip2 data6.bz2
mv data6 data6.tar && tar xf data6.tar
mv data8.bin data8.gz && gunzip data8.gz
cat data8
```

**Mot de passe trouvé :** `FO5dwFsc0cbaIiH0h8J2eUks2vdTDwAn`

**Concept appris :** `xxd -r` convertit un hexdump en binaire. `file` identifie le type de compression. Il faut répéter jusqu'à obtenir un fichier ASCII.

---

## Niveau 13 → 14

**Objectif :** Se connecter avec une clé SSH privée.

**Commandes :**
```bash
# Depuis le terminal Ubuntu local :
scp -P 2220 bandit13@bandit.labs.overthewire.org:sshkey.private ~/sshkey.private
chmod 600 ~/sshkey.private
ssh -i ~/sshkey.private -p 2220 bandit14@bandit.labs.overthewire.org
cat /etc/bandit_pass/bandit14
```

**Mot de passe trouvé :** `giMU4VWeTyJk8ROof1qqmcBPaLh7lDCPvS`

**Concept appris :** L'authentification par clé SSH est plus sécurisée qu'un mot de passe. `chmod 600` protège la clé privée.

---

## Niveau 14 → 15

**Objectif :** Envoyer le mot de passe au port 30000 via Netcat.

**Commande :**
```bash
echo "MOT_DE_PASSE" | nc localhost 30000
```

**Mot de passe trouvé :** `8xCjnmgoKbGLhHFAZlGE5Tmu4M2tKJQo`

**Concept appris :** Netcat (`nc`) est un outil réseau polyvalent pour envoyer/recevoir des données via TCP/UDP.

---

## Niveau 15 → 16

**Objectif :** Envoyer le mot de passe via une connexion SSL.

**Commande :**
```bash
echo "MOT_DE_PASSE" | openssl s_client -connect localhost:30001 -quiet
```

**Mot de passe trouvé :** `kSkvUpMQ7lBYyCM4GBPvCvT1BfWRy0Dx`

**Concept appris :** SSL/TLS chiffre les communications. `openssl s_client` permet de se connecter à un serveur SSL.

---

## Niveau 16 → 17

**Objectif :** Scanner les ports 31000-32000 et trouver le bon port SSL.

**Commandes :**
```bash
nmap -sV localhost -p 31000-32000
echo "MOT_DE_PASSE" | openssl s_client -connect localhost:31790 -quiet
# Sauvegarder la clé RSA reçue et se connecter à bandit17
```

**Concept appris :** `nmap` est un scanner de ports réseau. Il permet d'identifier les services actifs sur une machine.

---

## Niveau 17 → 18

**Objectif :** Trouver la différence entre deux fichiers.

**Commande :**
```bash
diff passwords.old passwords.new
```

**Mot de passe trouvé :** `x2gLTTjFwMOhQ8oWNbMN362QKxfRqGlO`

**Concept appris :** `diff` compare deux fichiers ligne par ligne. `<` = ancienne version, `>` = nouvelle version.

---

## Niveau 18 → 19

**Objectif :** Se connecter malgré un `.bashrc` modifié qui déconnecte immédiatement.

**Commande :**
```bash
ssh -p 2220 bandit18@bandit.labs.overthewire.org cat readme
```

**Mot de passe trouvé :** `cGWpMaKXVwDUNgPAVJbWYuGHVn9zl3j8`

**Concept appris :** SSH permet d'exécuter une commande directement sans ouvrir de shell interactif.

---

## Niveau 19 → 20

**Objectif :** Utiliser un binaire avec le bit setuid.

**Commandes :**
```bash
ls -la
./bandit20-do cat /etc/bandit_pass/bandit20
```

**Mot de passe trouvé :** `0qXahG8ZjOVMN9Ghs7iOWsCfZyXOUbYO`

**Concept appris :** Le bit **setuid** (`s` dans les permissions) permet à un programme de s'exécuter avec les droits de son propriétaire. Vulnérabilité courante en escalade de privilèges.

---

## Niveau 20 → 21

**Objectif :** Utiliser un binaire setuid qui se connecte à un port local.

**Commandes :**
```bash
ncat -lp 5555 <<< "MOT_DE_PASSE" &
sleep 1
./suconnect 5555
```

**Mot de passe trouvé :** `EeoULMCra2q0dSkYj561DX7s1CpBuOBt`

**Concept appris :** `&` lance un processus en arrière-plan. `<<<` envoie une chaîne comme entrée standard.

---

## Niveau 21 → 22

**Objectif :** Analyser une tâche cron pour trouver où est stocké le mot de passe.

**Commandes :**
```bash
cat /etc/cron.d/cronjob_bandit22
cat /usr/bin/cronjob_bandit22.sh
cat /tmp/t7O6lds9S0RqQh9aMcz6ShpAoZKF7fgv
```

**Mot de passe trouvé :** `tRae0UfB9v0UzbCdn9cY0gQnds9GF58Q`

**Concept appris :** Les **cron jobs** sont des tâches planifiées sous Linux. Ils peuvent exposer des informations sensibles si mal configurés.

---

## Niveau 22 → 23

**Objectif :** Analyser un script cron qui génère un nom de fichier via MD5.

**Commandes :**
```bash
cat /usr/bin/cronjob_bandit23.sh
echo I am user bandit23 | md5sum | cut -d ' ' -f 1
cat /tmp/8ca319486bfbbc3663ea0fbe81326349
```

**Mot de passe trouvé :** `0Zf11ioIjMVN551jX3CmStKLYqjk54Ga`

**Concept appris :** MD5 est une fonction de hachage. Elle transforme une chaîne en une empreinte unique de 32 caractères hexadécimaux.

---

## Niveau 23 → 24

**Objectif :** Écrire un script bash qui sera exécuté par le cron de bandit24.

**Commandes :**
```bash
mkdir /tmp/monwork && chmod 777 /tmp/monwork
cat > /tmp/monwork/pass.sh << 'EOF'
#!/bin/bash
cat /etc/bandit_pass/bandit24 > /tmp/monwork/password.txt
EOF
chmod +x /tmp/monwork/pass.sh
cp /tmp/monwork/pass.sh /var/spool/bandit24/foo/
sleep 60
cat /tmp/monwork/password.txt
```

**Mot de passe trouvé :** `gb8KRRCsshuZXI0tUuR6ypOFjiZbf3G8`

**Concept appris :** Exploitation d'un cron job en déposant un script dans un dossier surveillé.

---

## Niveau 24 → 25

**Objectif :** Brute-forcer un PIN à 4 chiffres (0000-9999).

**Commandes :**
```bash
mkdir /tmp/brute && cd /tmp/brute
cat > brute.sh << 'EOF'
#!/bin/bash
for i in $(seq 0 9999); do
    echo "MOT_DE_PASSE $(printf '%04d' $i)"
done | nc localhost 30002 | grep -v "Wrong"
EOF
chmod +x brute.sh && ./brute.sh
```

**Mot de passe trouvé :** `iCi86ttT4KSNe1armKiwbQNmB3YJP3q4`

**Concept appris :** Le **brute force** consiste à tester toutes les combinaisons possibles. Un PIN à 4 chiffres = 10 000 combinaisons maximum.

---

## Niveau 25 → 26

**Objectif :** Contourner un shell restreint utilisant `more`.

**Technique :**
1. Réduire la taille de la fenêtre terminal (3-4 lignes)
2. Se connecter avec la clé SSH → `more` se met en pause
3. Appuyer sur `v` pour ouvrir vim
4. Dans vim : `:set shell=/bin/bash` puis `:shell`

**Mot de passe trouvé :** `s0773xxkk0MXfdqOfPRVr9L3jJBUOgCZ`

**Concept appris :** Les shells restreints peuvent être contournés via des éditeurs comme `vim` qui permettent d'exécuter des commandes shell.

---

## Niveau 26 → 27

**Objectif :** Utiliser un binaire setuid depuis le shell bandit26.

**Commande :**
```bash
./bandit27-do cat /etc/bandit_pass/bandit27
```

**Mot de passe trouvé :** `upsNCc7vzaRDx6oZC6GiR6ERwe1MowGB`

---

## Niveau 27 → 28

**Objectif :** Cloner un repo git et lire le README.

**Commandes :**
```bash
git clone ssh://bandit27-git@bandit.labs.overthewire.org:2220/home/bandit27-git/repo
cd repo && cat README
```

**Mot de passe trouvé :** `Yz9IpL0sBcCeuG7m9uQFt8ZNpS4HZRcN`

**Concept appris :** Git permet de cloner des dépôts distants via SSH.

---

## Niveau 28 → 29

**Objectif :** Trouver un mot de passe supprimé dans l'historique git.

**Commandes :**
```bash
git log
git show a3437bddd447f2d496731658e86b98cbea9d3c98
```

**Mot de passe trouvé :** `4pT1t5DENaYuqnqvadYs1oE4QLCdjmJ7`

**Concept appris :** `git log` affiche l'historique des commits. Les données supprimées restent accessibles dans l'historique git — **ne jamais committer des mots de passe !**

---

## Niveau 29 → 30

**Objectif :** Trouver le mot de passe dans une branche git différente.

**Commandes :**
```bash
git branch -a
git checkout dev
cat README.md
```

**Mot de passe trouvé :** `qp30ex3VLz5MDG1n91YowTv4Q8l7CDZL`

**Concept appris :** Les branches git peuvent contenir des informations sensibles non présentes dans la branche principale.

---

## Niveau 30 → 31

**Objectif :** Trouver le mot de passe dans un tag git.

**Commandes :**
```bash
git tag
git show secret
```

**Mot de passe trouvé :** `fb5S2xb7bRyFmAvQYQGEqsbhVyJqhnDy`

**Concept appris :** Les tags git peuvent stocker des informations cachées accessibles avec `git show`.

---

## Niveau 31 → 32

**Objectif :** Créer un fichier et le pousser sur le repo git distant.

**Commandes :**
```bash
echo "May I come in?" > key.txt
git add -f key.txt
git commit -m "add key"
git push
```

**Mot de passe trouvé :** `3O9RfhqyAlVBEZpVb6LYStshZoqoSx5K`

**Concept appris :** `git add -f` force l'ajout d'un fichier ignoré par `.gitignore`.

---

## Niveau 32 → 33

**Objectif :** Contourner un shell qui convertit tout en majuscules.

**Technique :**
```bash
$0   # Lance un shell bash standard
cat /etc/bandit_pass/bandit33
```

**Mot de passe trouvé :** `tQdtbs5D5i2vJwkO8mEyYEyTL8izoeJ0`

**Concept appris :** `$0` est une variable spéciale qui contient le nom du shell actuel. Elle n'est pas affectée par la conversion en majuscules.

---

## Niveau 33 — FIN 🏆

```
Congratulations on solving the last level of this game!
```

---

## Résumé des techniques utilisées

| Niveau | Technique | Commande clé |
|--------|-----------|--------------|
| 0→1 | Lecture fichier | `cat readme` |
| 1→2 | Fichier nommé `-` | `cat ./-` |
| 2→3 | Espaces dans nom | `cat "nom fichier"` |
| 3→4 | Fichier caché | `ls -la` |
| 4→5 | Type de fichier | `file ./-file0*` |
| 5→6 | Recherche par propriétés | `find . -size 1033c` |
| 6→7 | Recherche sur serveur | `find / -user -group` |
| 7→8 | Recherche dans fichier | `grep "millionth"` |
| 8→9 | Ligne unique | `sort \| uniq -u` |
| 9→10 | Fichier binaire | `strings \| grep "=="` |
| 10→11 | Décodage Base64 | `base64 -d` |
| 11→12 | ROT13 | `tr 'A-Za-z' 'N-ZA-Mn-za-m'` |
| 12→13 | Compression multiple | `xxd -r`, `gunzip`, `tar` |
| 13→14 | Clé SSH privée | `ssh -i sshkey.private` |
| 14→15 | Netcat | `nc localhost 30000` |
| 15→16 | SSL/TLS | `openssl s_client` |
| 16→17 | Scan de ports | `nmap -sV` |
| 17→18 | Comparaison fichiers | `diff` |
| 18→19 | SSH direct | `ssh ... cat readme` |
| 19→20 | Setuid binaire | `./bandit20-do` |
| 20→21 | Netcat local | `ncat -lp` |
| 21→22 | Cron job | `cat /etc/cron.d/` |
| 22→23 | Hash MD5 | `echo \| md5sum` |
| 23→24 | Script cron | Bash script |
| 24→25 | Brute force | Boucle bash + nc |
| 25→26 | Shell restreint + vim | `:set shell=/bin/bash` |
| 26→27 | Setuid | `./bandit27-do` |
| 27→28 | Git clone | `git clone` |
| 28→29 | Git history | `git log`, `git show` |
| 29→30 | Git branches | `git checkout dev` |
| 30→31 | Git tags | `git show secret` |
| 31→32 | Git push | `git push` |
| 32→33 | Uppercase shell | `$0` |

---

## Leçons de sécurité

- Ne jamais stocker des mots de passe en clair dans des fichiers
- L'encodage (Base64, ROT13) n'est pas du chiffrement
- L'historique git conserve toutes les données même supprimées
- Les bits setuid peuvent être exploités pour l'escalade de privilèges
- Les cron jobs mal configurés exposent des données sensibles
- Un PIN à 4 chiffres peut être brute-forcé en quelques secondes

---

*Réalisé dans le cadre d'un TP de cybersécurité — OverTheWire Bandit Wargame*
