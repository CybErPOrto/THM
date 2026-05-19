# TryHackMe - Crack The Hash - Write-up

## Informations générales

- Plateforme : TryHackMe
- Room : [Crack The Hash](https://tryhackme.com/room/crackthehash)
- Difficulté : Easy
- Thème : identification de types de hash et cracking (John / Hashcat / outils en ligne)
- Objectif : se familiariser avec l’identification et le craquage de hash simples et un peu plus avancés

---

## Méthodologie générale

### Identification du type de hash

Outils possibles :

- `hashid`
- `hash-identifier`
- Sites en ligne (hashes.com, etc.)

Exemple :

```bash
hashid -m 48bb6e862e54f2a795ffc4e541caed4d
```

### Cracking

Outils clés :

- `john --wordlist=/usr/share/wordlists/rockyou.txt hash.txt --format=<format>`
- `hashcat -m <mode> hash.txt /usr/share/wordlists/rockyou.txt`

Toujours :

```bash
echo -n 'HASH_ICI' > hash.txt
```

---

## Task 1 – Level 1

### 1.1

Hash :

```text
48bb6e862e54f2a795ffc4e541caed4d
```

Type : MD5  
Exemple John :

```bash
echo -n '48bb6e862e54f2a795ffc4e541caed4d' > hash1.txt
john --wordlist=/usr/share/wordlists/rockyou.txt --format=raw-md5 hash1.txt
```

Réponse : `easy`

---

### 1.2

Hash :

```text
CBFDAC6008F9CAB4083784CBD1874F76618D2A97
```

Type : SHA1  
Exemple John :

```bash
echo -n 'CBFDAC6008F9CAB4083784CBD1874F76618D2A97' > hash2.txt
john --wordlist=/usr/share/wordlists/rockyou.txt --format=raw-sha1 hash2.txt
```

Réponse : `password123`

---

### 1.3

Hash :

```text
1C8BFE8F801D79745C4631D09FFF36C82AA37FC4CCE4FC946683D7B336B63032
```

Type : SHA256  
Exemple Hashcat :

```bash
echo -n '1C8BFE8F801D79745C4631D09FFF36C82AA37FC4CCE4FC946683D7B336B63032' > hash3.txt
hashcat -m 1400 hash3.txt /usr/share/wordlists/rockyou.txt
```

Réponse : `letmein`

---

### 1.4

Hash :

```text
$2y$12$Dwt1BZj6pcyc3Dy1FWZ5ieeUznr71EeNkJkUlypTsgbX1H68wsRom
```

Type : bcrypt / Blowfish (`$2y$12$`)  
Stratégie : filtrer `rockyou.txt` pour les mots de 4 caractères ou utiliser un masque.

Exemple :

```bash
grep -o -w '\w\{4\}' /usr/share/wordlists/rockyou.txt | sort -u > rockyou_4.txt
echo '$2y$12$Dwt1BZj6pcyc3Dy1FWZ5ieeUznr71EeNkJkUlypTsgbX1H68wsRom' > hash4.txt
hashcat -m 3200 hash4.txt rockyou_4.txt
```

Réponse : `bleh`

---

### 1.5

Hash :

```text
279412f945939ba78ce0758d3fd83daa
```

Type : MD4  
Exemple Hashcat :

```bash
echo -n '279412f945939ba78ce0758d3fd83daa' > hash5.txt
hashcat -m 900 hash5.txt /usr/share/wordlists/rockyou.txt
```

Réponse : `Eternity22`

---

## Task 2 – Level 2

### 2.1

Hash :

```text
F09EDCB1FCEFC6DFB23DC3505A882655FF77375ED8AA2D1C13F640FCCC2D0C85
```

Type : SHA256  
Exemple Hashcat :

```bash
echo -n 'F09EDCB1FCEFC6DFB23DC3505A882655FF77375ED8AA2D1C13F640FCCC2D0C85' > hash6.txt
hashcat -m 1400 hash6.txt /usr/share/wordlists/rockyou.txt
```

Réponse : `paule`

---

### 2.2

Hash :

```text
1DFECA0C002AE40B8619ECF94819CC1B
```

Type : NTLM  
Mode Hashcat : 1000  
Exemple :

```bash
echo -n '1DFECA0C002AE40B8619ECF94819CC1B' > hash7.txt
hashcat -m 1000 hash7.txt /usr/share/wordlists/rockyou.txt
```

Réponse : `n63umy8lkf4i`

---

### 2.3

Hash :

```text
$6$aReallyHardSalt$6WKUTqzq.UQQmrm0p/T7MPpMbGNnzXPMAXi4bJMl9be.cfi3/qxIf.hsGpS41BqMhSrHVXgMpdjS6xeKZAs02
```

Type : SHA512crypt (`$6$`), salt `aReallyHardSalt`  
Mode Hashcat : 1800  
Exemple :

```bash
echo '$6$aReallyHardSalt$6WKUTqzq.UQQmrm0p/T7MPpMbGNnzXPMAXi4bJMl9be.cfi3/qxIf.hsGpS41BqMhSrHVXgMpdjS6xeKZAs02' > hash8.txt
hashcat -m 1800 hash8.txt /usr/share/wordlists/rockyou.txt
```

Réponse : `waka99`

---

### 2.4

Hash :

```text
e5d8870e5bdd26602cab8dbe07a942c8669e56d6
```

Salt associé : `tryhackme`  
Type : HMAC-SHA1 (salt)  
Mode Hashcat : 160 (selon format)

Réponse : `481616481616`

---

## Récapitulatif des réponses

| Task | Hash (abrégé) | Type | Réponse |
|------|---------------|------|---------|
| 1.1 | 48bb6e862e... | MD5 | `easy` |
| 1.2 | CBFDAC6008... | SHA1 | `password123` |
| 1.3 | 1C8BFE8F80... | SHA256 | `letmein` |
| 1.4 | $2y$12$Dwt1... | bcrypt | `bleh` |
| 1.5 | 279412f945... | MD4 | `Eternity22` |
| 2.1 | F09EDCB1FC... | SHA256 | `paule` |
| 2.2 | 1DFECA0C00... | NTLM | `n63umy8lkf4i` |
| 2.3 | $6$aReallyHardSalt$... | SHA512crypt | `waka99` |
| 2.4 | e5d8870e5b... | HMAC-SHA1 (salt tryhackme) | `481616481616` |

---

## Notes Obsidian

- Tags : `#TryHackMe` `#Hashing` `#Cracking` `#John` `#Hashcat` `#Crypto` `#Pentest`
- Idée : réutiliser ce fichier comme mémo de modes Hashcat / formats John.
