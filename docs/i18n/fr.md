# Gilbert Obfuscator

<div align="center">

<img src="../banner.svg" alt="Gilbert Obfuscator" width="100%" />

**Brouiller une image jusqu'à l'illisible — puis la restaurer localement en un clic.**
Courbe de remplissage de Gilbert · fichier HTML unique · 1–100 passes · décodage auto · décodage capture · zéro requête réseau

[![License](https://img.shields.io/badge/license-MIT-FFC53D)](../../LICENSE)
[![Offline](https://img.shields.io/badge/offline-0%20requests-0E7C74)](../ALGORITHM.md)

**Langues:**
[简体中文](../../README.md) · [English](../../README.en.md) · [日本語](../../README.ja.md) · [한국어](../../README.ko.md) ·
[Deutsch](de.md) · [Français](fr.md) · [Español](es.md) · [Português](pt.md) · [Русский](ru.md) · [العربية](ar.md)

[Ouvrir l'application](https://songyuanhong-nnn.github.io/Gilbert-Obfuscator/app.html) · [Site du projet](https://songyuanhong-nnn.github.io/Gilbert-Obfuscator/) · [Manuel (EN)](../USAGE.en.md) · [Algorithme](../ALGORITHM.md)

</div>

---

## De quoi s'agit-il

Un outil **en un seul fichier HTML, 100 % local**, pour brouiller et restaurer des images.

- Aplatit les pixels 2D en une séquence 1D avec une **courbe de remplissage de Gilbert**, puis applique un décalage fixe — l'image paraît ravagée, mais elle est **réversible au pixel près**, sans mot de passe ni réseau
- Brouillage et restauration sont strictement inverses et s'empilent **1 à 100 fois** : brouiller k fois → restaurer k fois → original identique à l'octet près
- Même algorithme que [xiaofanqiehunxiao.com](https://xiaofanqiehunxiao.com/) : à taille identique et sans recompression, les résultats sont **identiques à l'octet et mutuellement décodables**
- **Décodage auto** : classe 201 candidats (original + brouillage 1–100 + restauration 1–100) par netteté et renvoie le plus net
- **Décodage capture** : repère le bloc brouillé dans une capture d'écran (bandes noires, texte, boutons ignorés), le recadre aux pixels d'origine (sans redimensionnement) et le décode
- **Zéro dépendance, zéro requête réseau** : tout l'outil tient dans un fichier HTML à double-cliquer

## Fonctionnalités

| Module | Capacité |
|---|---|
| Mode auto | Chaîne 1 → 100 (brouillage) et 1 → 100 (restauration), 200 vignettes ; la 100e étape inverse restaure 100 % |
| Décodage auto | 201 candidats triés par netteté (MAD) |
| Décodage capture | Détection du bloc → recadrage aux pixels d'origine (sans redimensionnement) → 1–100 passes → ajustement ±1/±2 px des bords |
| Mode simple | Brouiller N fois / restaurer N fois manuellement (N = 1–100) |
| Entrée | Glisser-déposer, sélecteur de fichier, Ctrl+V ; PNG / JPG / WebP |
| Sortie | PNG sans perte : image seule, meilleur résultat, bloc recadré, planche 4 colonnes |
| Vie privée | Fichier unique, zéro dépendance, CSP bloque toute connexion ; l'image ne quitte jamais la machine |

## Démarrage rapide

1. Ouvrir <https://songyuanhong-nnn.github.io/Gilbert-Obfuscator/app.html>, ou cloner le dépôt et double-cliquer `index.html` (sans serveur, sans build, sans Internet).
2. Déposer une image (ou coller une capture avec Ctrl+V).
3. Choisir : **Mode auto** / **Décodage auto** / **Décodage capture** / **Mode simple**.

> Par défaut « Original (sans redimensionnement) » ; seule la sélection manuelle de 512 / 768 / 1024 réduit l'image.

## Algorithme (identique à xiaofanqiehunxiao.com)

```
u    = ordre de visite de la courbe de Gilbert (courbe de Hilbert généralisée, longueur N = W × H)
L    = round((√5 − 1) / 2 × N)          # pas du nombre d'or ≈ 0,618 × N
brouiller:  dst[u[(s + L) mod N]] ← src[u[s]]        , s = 0 … N−1
restaurer:  dst[u[s]] ← src[u[(s + L) mod N]]        # décalage inverse
```

- Sans mot de passe ni paramètre ; chaque passe = un décalage de L sur la séquence de la courbe
- Inverse exact au pixel près : k brouillages → k restaurations → identique à l'octet (vérifié pour k = 1…100)
- Remarque : un bloc brouillé par Gilbert est une *image décalée*, pas du bruit — les voisinages subsistent ; la netteté utilise donc MAD et la détection passe par la vérification du décodage

## Indice de netteté (MAD)

- MAD = différence absolue moyenne RGB entre pixels adjacents (horizontal + vertical), 0–255
- Score de netteté = 100 × (1 − MAD / 255)
- Blocs > 250 000 pixels : échantillonnage par pas de 2 (même pas des deux côtés)
- Le décodage auto trie les 201 candidats par score décroissant ; un écart ≤ 0,01 est signalé « à égalité »

## Décodage de capture

1. Couleur de fond = médiane par canal des échantillons des quatre bords
2. Masque de premier plan = |Δr| + |Δg| + |Δb| > 36
3. Projection en lignes segmentée à 0,35 × pic → projection en colonnes dans chaque bande → rectangles candidats (6 premiers par aire + image entière en secours)
4. Chaque candidat est **recadré aux pixels d'origine (sans redimensionnement)** puis testé avec 1–100 passes ; le MAD le plus bas gagne
5. Succès : k ≥ 1, MAD ≤ 70 et ≤ 80 % du MAD d'avant décodage
6. Sinon, ajustement ±1/±2 px des bords du meilleur candidat

## Compatibilité et limites

| Cas | Résultat |
|---|---|
| Image brouillée en taille d'origine (PNG sans perte) | ✅ restauration 100 % |
| Sortie de xiaofanqiehunxiao.com à taille identique | ✅ décodage mutuel (site en JPEG 0,95 : légères dérives de couleur possibles) |
| Compressée par WeChat / plateforme, ou redimensionnée (captures d'un aperçu réduit incluses) | ❌ correspondance des pixels détruite, irréversible |
| Capture avec bandes / texte / boutons, bloc à 1:1 pixel | ✅ recadrage et décodage automatiques |
| Texte collé à l'image, fond chargé | ⚠️ localisation possiblement en échec (l'interface explique) |
| Images très grandes (pas de redimensionnement par défaut) | ⚠️ fonctionne mais lent ; choisir une limite 1024 au besoin |

## Vie privée et hors-ligne

- **Un fichier, zéro dépendance** : pas de CDN, pas de police externe, pas d'analyse
- CSP : `default-src 'none'; script-src 'unsafe-inline'; style-src 'unsafe-inline'; img-src data: blob:; connect-src 'none'`
- Audit : 0 référence http(s) externe ; aucun fetch / XHR / WebSocket / sendBeacon

## Auteur et licence

**Made by Banana (宋沅鸿)** · GitHub : <https://github.com/Songyuanhong-nnn> · Site : <https://songyuanhong-nnn.github.io/Gilbert-Obfuscator/>

Licence MIT, voir [LICENSE](../../LICENSE).
