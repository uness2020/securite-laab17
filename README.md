# OWASP MSTG Crackme Level 3 - UnCrackable-Level3

## Objectif
Contourner les protections anti-root / anti-tampering et retrouver le code secret de l'application Android **UnCrackable-Level3.apk**.

---

## Résumé du laboratoire

Ce laboratoire démontre les techniques suivantes de reverse engineering Android :

| Étape | Technique | Outil |
|-------|-----------|-------|
| 1 | Analyse statique du bytecode Java | Jadx-GUI |
| 2 | Décompilation de l'APK | apktool |
| 3 | Patch du Smali (suppression anti-root/anti-tamper) | VS Code / Notepad++ |
| 4 | Patch de la librairie native (anti-debug) | Ghidra |
| 5 | Analyse de la logique native d'obfuscation | Ghidra |
| 6 | Extraction de la clé encodée + XOR | Python |

---

## Étapes détaillées

### Étape 1 — Analyse statique (Jadx-GUI)
- Identification de `MainActivity` : appelle `verifyLibs()` et `check_code()` via JNI
- Détection de `System.loadLibrary("foo")` → charge `libfoo.so`
- Les contrôles root et tampering se font par `RootDetection.checkRoot1/2/3()` et `IntegrityCheck.isDebuggable()`

### Étape 2 — Décompilation (apktool)
```bash
apktool d UnCrackable-Level3.apk -o uncrackable3
```
Obtention de `smali/` (code modifiable) et `lib/` (librairies natives).

### Étape 3 — Patch Smali
Fichier : `uncrackable3/smali/sg/vantagepoint/uncrackable3/MainActivity.smali`

Remplacement du bloc `showDialog("Rooting or tampering detected.")` par `return-void` pour empêcher l'affichage du popup et la fermeture de l'application.

### Étape 4 — Patch natif (Ghidra)
- Fonction `sub_73D0` dans `.init_array` : vérifie `/proc/self/maps` pour détecter Frida, ptrace anti-debug
- Patch : remplacement de la première instruction par `RET` → la fonction retourne immédiatement sans vérification

### Étape 5 — Analyse de `FUN_001012c0` (vérification native)
- Énorme bloc d'obfuscation : boucle LCG (`0x41c64e6d + 0x3039`), multiples `malloc(0x10)`, liste chaînée opaque
- La logique utile se trouve uniquement à la **fin** de la fonction : écriture de 24 octets dans `param_1`
- Les constantes extraites en little-endian :

```
1d 08 11 13 0f 17 49 15 0d 00 03 19 5a 1d 13 15 08 0e 5a 00 17 08 13 14
```

### Étape 6 — Extraction de la clé secrète (Python)

```python
encoded = bytes.fromhex("1d0811130f1749150d0003195a1d1315080e5a0017081314")
xor_key = b"pizzapizzapizzapizzapizzapizza"
secret = bytes(a ^ b for a, b in zip(encoded, xor_key))
print(secret.decode())
```

**Résultat :**
```
Clé secrète trouvée : making owasp great again
```

---

## Reconstruction, signature et installation

```bash
apktool b uncrackable3 -o UnCrackable-Level3-patched.apk
apksigner sign --ks "%USERPROFILE%\.android\debug.keystore" UnCrackable-Level3-patched.apk
adb uninstall owasp.mstg.uncrackable3
adb install -r UnCrackable-Level3-patched.apk
```

---

## Résultat final

- L'application s'ouvre **sans popup** de détection root/tampering
- La saisie de `making owasp great again` affiche **"Success!"**

---

## Questions de réflexion

### 1. Pourquoi l'obfuscateur ajoute-t-il autant d'instructions répétitives ?
Pour noyer la logique utile dans un flot volumineux de code mort, rendant l'analyse statique longue et complexe.

### 2. Pourquoi les écritures finales dans param_1 sont-elles plus importantes que les 90 malloc ?
Parce que ce sont les seules instructions qui modifient le buffer passé en paramètre — celui qui est ensuite utilisé pour comparer avec l'entrée utilisateur.

### 3. Quel avantage de sécurité apporte une vérification native par rapport à une vérification pure Java ?
Le bytecode Java se décompile en quasi-code source lisible, tandis que le natif nécessite un désassembleur et une compréhension de l'assembleur, ce qui élève la barrière technique.

### 4. Comment un développeur défensif pourrait-il rendre cette clé encore plus difficile à extraire ?
En dérivant la clé à l'exécution (calculée à partir d'une seed changeante ou d'une clé blanche), en ajoutant du chiffrement anti-lifting, ou en utilisant un serveur distant pour la validation (Play Integrity).

---

## Captures d'écran

| Capture | Description |
|---------|-------------|
| `Screenshot 2026-05-22 101436.png` | Analyse Jadx-GUI |
| `Screenshot 2026-05-22 101441.png` | Décompilation apktool |
| `Screenshot 2026-05-22 101448.png` | Patch Smali |
| `Screenshot 2026-05-22 101506.png` | Analyse Ghidra |
| `Screenshot 2026-05-22 101534.png` | Résultat Success! |

---

## Conclusion

Ce laboratoire illustre les techniques courantes de protection d'applications Android :
- **Vérification native** via JNI
- **Obfuscation Tigress/O-LLVM** (LCG + listes chaînées + code mort)
- **Anti-root / anti-tamper** en Java et natif
- **Anti-debug** via ptrace et détection Frida

Le contournement de ces protections combine analyse statique (Jadx + Ghidra), patching (Smali + assembleur) et reconstruction de l'APK, démontrant qu'aucune protection côté client n'est infaillible.
