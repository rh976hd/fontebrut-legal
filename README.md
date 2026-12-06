# fontebrut-legal

Les pages publiques de l'application **FONTEBRUT** : assistance, politique de
confidentialité, conditions d'utilisation.

## Pourquoi ce dépôt est séparé de `fontebrut-app`

GitHub Pages n'est disponible sur un compte gratuit que pour un dépôt **public**.
Activer Pages sur `fontebrut-app` rendrait donc tout le code source de l'application
public — pour héberger trois fichiers HTML. Ce dépôt-ci ne contient que des pages qui
sont destinées à être lues par n'importe qui : le rendre public ne coûte rien.

## Ce que chaque page satisfait

| Page | Exigence Apple |
|---|---|
| `index.html` | Support URL — règle 1.5 : « an easy way to contact you » |
| `confidentialite.html` | règle 5.1.1(i) — lien obligatoire dans la fiche **et** dans l'appli |
| `conditions.html` | conditions d'utilisation, obligatoires pour un abonnement auto-renouvelable |

Les trois adresses doivent aussi être collées dans `src/config.js` de l'application
(`URL_CONFIDENTIALITE`, `URL_CONDITIONS`). Le script
`tests/verify-cles-production.js` refuse de laisser passer un build de production tant
qu'elles valent `REMPLACE_MOI`.

## Mise en ligne

Dépôt public → Settings → Pages → Source : `Deploy from a branch`, branche `main`,
dossier `/ (root)`. Les adresses deviennent :

```
https://<utilisateur>.github.io/fontebrut-legal/
https://<utilisateur>.github.io/fontebrut-legal/confidentialite.html
https://<utilisateur>.github.io/fontebrut-legal/conditions.html
```

## Règle à ne pas oublier

Ces pages doivent rester en ligne **aussi longtemps que l'application est en vente**.
Une page légale qui tombe en 404 six mois après la publication est un motif de retrait
de la boutique. Ne pas renommer ce dépôt, ne pas le repasser en privé.

Toute modification de fond (changement de prix, de modèle d'abonnement, d'éditrice)
doit être reportée ici **et** la date de « Dernière mise à jour » corrigée en haut de la
page concernée.
