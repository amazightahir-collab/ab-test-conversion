# A/B test : la variante B améliore-t-elle la conversion ?

> **En une phrase :** sur 1 000 utilisateurs, la variante B ne fait pas mieux que la variante A (12,3 % contre 12,5 % de conversion, p ≈ 0,55). Il n'y a donc aucune raison de la déployer.

> 📓 **[Voir le notebook complet](https://nbviewer.org/github/amazightahir-collab/ab-test-conversion/blob/main/ab_test_conversion.ipynb)** (si l'aperçu GitHub ne s'affiche pas)

## 1. Contexte et question métier
Une équipe produit teste une nouvelle version (B) face à la version actuelle (A). Avant de la déployer à tous les utilisateurs, il faut vérifier si B augmente réellement le taux de conversion, ou si l'écart observé n'est que du bruit statistique.

## 2. Données
- `ab_test_dataset.csv` : jeu de données pédagogique fourni dans le cadre d'un cours de statistiques décisionnelles (non inclus dans ce dépôt).
- **1 000 utilisateurs** : 503 dans le groupe A, 497 dans le groupe B.
- Variables : groupe, device (desktop / mobile), source de trafic (SEO, SEA, email, social), âge, pays, conversion (0/1).

## 3. Méthode
1. **Analyse descriptive** : taux de conversion global et par groupe, tableaux croisés par device, source de trafic et pays.
2. **Datavisualisation** : conversion par groupe, distribution des âges, conversion par device et par source de trafic.
3. **Test de proportion (z-test)** : H1 : pB > pA.
4. **Intervalles de confiance à 95 %** pour pA, pB et la différence pB − pA.
5. **Régression logistique** : effet du groupe B ajusté sur le device, la source de trafic, l'âge et le pays.

Outils : Python (Pandas, NumPy, SciPy, statsmodels, Seaborn, Matplotlib).

## 4. Résultats clés
| Indicateur | Résultat |
|---|---|
| Conversion globale | 12,4 % |
| Conversion A / B | 12,5 % / 12,3 % |
| z-test (H1 : pB > pA) | z = −0,12, p ≈ 0,55 |
| IC 95 % de pB − pA | [−4,3 pts ; +3,8 pts] : contient 0 |
| Régression logistique, groupe B | odds ratio ≈ 0,98, non significatif |

![Conversion par groupe](images/fig1.png)
![Conversion par source de trafic et device](images/fig4.png)

Pistes observées, mais non significatives à cette taille d'échantillon : le SEA (14,1 %) et le desktop (13,2 %) convertissent un peu mieux que le social (9,8 %) et le mobile (11,4 %).

## 5. Recommandations
- **Ne pas déployer B** : aucun gain mesurable, même après ajustement sur les autres variables.
- **Taille d'échantillon** : avec 500 utilisateurs par groupe, la marge d'incertitude sur l'écart est d'environ ±4 points. Pour mesurer un gain plus fin, il faudrait plusieurs milliers d'utilisateurs par groupe, à calculer en amont du test.
- **Prochaine itération** : tester une variante plus différenciante, et analyser séparément le mobile et le social, qui convertissent le moins.

## 6. Structure du dépôt
```
├── ab_test_conversion.ipynb   # analyse complète
├── images/                    # graphiques utilisés dans ce README
└── README.md
```

---
Amazigh TAHIR · [Portfolio](https://amazightahir-collab.github.io) · [LinkedIn](https://www.linkedin.com/in/amazigh-tahir)
