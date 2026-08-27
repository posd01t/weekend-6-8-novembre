# Week-end du 6-8 novembre 2026

Page de vote pour les copains : quatre maisons disponibles du vendredi 6 au dimanche 8 novembre 2026.

Chacun vote Oui / Bof / Non, classe ses Oui et ses Bof, répond à la question finale,
puis clique sur **Envoyer mon vote** : le Google Form s'ouvre déjà pré-rempli, il ne
reste qu'à valider. Un second bouton copie le bulletin en texte, pour le coller dans
le groupe.

## Le vote

- Formulaire : https://docs.google.com/forms/d/e/1FAIpQLSdXwtUlFaYrPAJAdVdoz1yugrSnIuz8lb8CrBcvYHKlPq8Zsw/viewform
- Réponses : https://docs.google.com/spreadsheets/d/1SgsSfPum4yPkE0Z8NQRWhr6UdxTeRQwb_-fYhsNOcBA/edit
- Champs : Prénom (`entry.635610391`), Votes (`entry.899860143`), Résumé (`entry.870867956`)

Même structure que le formulaire du réveillon, dans une feuille séparée pour que les
deux week-ends ne se mélangent pas. Si tu recrées le formulaire, il faut remplacer
`FORM` et `ENTRY` en bas de `index.html`.

## Publier sur GitHub Pages

Depuis ce dossier :

```bash
git init
git add .
git commit -m "Page de vote — week-end du 6-8 novembre"
gh repo create weekend-6-8-novembre --public --source=. --push
gh api -X POST repos/:owner/weekend-6-8-novembre/pages -f "source[branch]=main" -f "source[path]=/"
```

Sans `gh`, en passant par l'interface : crée le dépôt sur github.com, pousse le dossier,
puis va dans **Settings → Pages → Source : Deploy from a branch → main / (root)**.

L'adresse sera `https://<ton-compte>.github.io/weekend-6-8-novembre/`.
Compte deux ou trois minutes avant la première mise en ligne.

## Mettre à jour

Modifie `index.html`, puis :

```bash
git add index.html && git commit -m "maj" && git push
```

## Contenu

- `index.html` — page unique, autonome. Aucune dépendance sauf les polices Google
  (Bodoni Moda, Karla, Space Mono). Fonctionne hors ligne avec les polices système
  en repli.

## Ce qui est vérifié dans la page

- Prix relevés le 27 août 2026 pour le vendredi 6 → dimanche 8 novembre, maison entière.
- Le tarif est identique de 6 à 10 personnes sur les trois maisons vérifiables
  (Closerie de l'Andelle, Villiers-sous-Grez, Bergerie du Vexin).
- Broquiers : tarif de base constaté à 464 €/nuit, mais le calendrier n'est pas
  consultable en ligne — disponibilité et prix ferme à confirmer auprès du propriétaire.
