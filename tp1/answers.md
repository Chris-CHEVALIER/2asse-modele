# TP1 – Réponses

## Étape 1 – Bonjour

**Q1.** Que se passe-t-il si l'on supprime les trois lignes de l'appel `exit` ? Pourquoi ?

**Q2.** Que se passe-t-il si l'on remplace `len1` par `5` ? Pourquoi ?

## Étape 2 – Calculer

**Q3.** Quel code de retour obtient-on si le programme renvoie 300 ? Pourquoi ?

## Étape 3 – Observer les registres

**Q4.** Valeur de `rax` (ou de `rbx`) en hexadécimal, sur 16 chiffres, après chaque action :

| Action | Registre | Valeur |
|---|---|---|
| 1. charger `0x1122334455667788` dans `rax` | `rax` | |
| 2. écrire `0x99` dans `al` | `rax` | |
| 3. écrire `0xBEEF` dans `ax` | `rax` | |
| 4. écrire `0xCAFE` dans `eax` | `rax` | |
| 5. remplacer `rax` par son opposé | `rax` | |
| 6. charger −1 dans `rbx` | `rbx` | |
| 7. écrire 0 dans `bl` | `rbx` | |

**Q5.** Pourquoi écrire dans `eax` change-t-il davantage de bits qu'écrire dans `ax` ?

**Q6.** Combien d'octets occupe votre première instruction (le chargement de `0x1122334455667788`) ? Comment l'avez-vous trouvé ?

## Étape 4 – Les indicateurs

**Q7.** Valeur de `al` et indicateurs à 1 (parmi ZF, SF, CF, OF) après chaque calcul :

| Calcul | `al` (décimal) | ZF | SF | CF | OF |
|---|---|---|---|---|---|
| 1. `200 + 100` | | | | | |
| 2. `100 + 50` | | | | | |
| 3. `7 - 7` | | | | | |
| 4. `3 - 5` | | | | | |

**Q8.** Expliquez l'indicateur OF du calcul 2.
