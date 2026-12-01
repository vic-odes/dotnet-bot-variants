# Contribution à dotnet-foundation/swag

Le dépôt **dotnet/brand** n'accepte pas de contributions d'illustrations : son `CONTRIBUTING.md` renvoie vers
**[dotnet-foundation/swag](https://github.com/dotnet-foundation/swag)**. C'est là qu'il faut proposer les variantes.

Le dossier [`dotnet-bot-variants/`](dotnet-bot-variants/README.md) est prêt à être copié tel quel à la racine de ce dépôt
(comme `dotnet-bot/` ou `dotnet-bot-summer/` qui y existent déjà).

## Contenu retenu : 103 visuels (SVG + PNG)

Uniquement les variantes **sans texte et sans logo tiers**, renommées en anglais :
reactions (15), status (13), dev (30), community (16), seasons (12), team-scenes (17).

Écartées pour l'instant :

| Catégorie | Raison |
|---|---|
| visuels avec texte français (« Merci ! », « À bientôt ! », 404, formats 06, scènes 128/132/135/143/144/146–151) | le dépôt swag est international : à régénérer en anglais avec `generate.mjs` |
| 10-ecosysteme (39 cartes) | texte français **et** logos d'autres projets (Blazor, MAUI, Aspire, Orleans, Polly, xUnit, NUnit…) |
| animations (07, 09, 11) | à proposer dans une seconde PR, une fois la première acceptée |
| originaux, spot-illustrations, wallpapers, mascottes | pas ta création (déjà publiés ailleurs ou marques tierces) |

## À savoir avant d'envoyer

- **Licence CC0** : en contribuant, tu renonces à tes droits sur ces visuels et tu autorises leur vente sur la boutique swag sans redevance.
- Les petits pictogrammes viennent de **Fluent UI System Icons** (MIT, Microsoft) : la notice est fournie dans `NOTICE.md`.
- Le dépôt swag **n'utilise pas Git LFS** : les PNG doivent y être commités comme fichiers normaux (≈ 8 Mo au total).

## Étapes

1. Sur GitHub, **forker** `dotnet-foundation/swag` dans ton compte.
2. Cloner le fork, puis copier le dossier :

```bash
git clone https://github.com/<ton-compte>/swag && cd swag
git checkout -b dotnet-bot-variants
cp -r ../dotnet-bot-variants/contribution-swag/dotnet-bot-variants .
```

3. Ajouter une ligne au tableau « Assets » du `README.md` de swag :

```markdown
| [dotnet-bot variants](/dotnet-bot-variants)<br/><a href="/dotnet-bot-variants/reactions/_preview.png"><img src="/dotnet-bot-variants/reactions/dotnet-bot-hello.png" width="250px"/></a> | 103 dotnet-bot stickers, UI states and team scenes (SVG + PNG, no text). |
```

4. Commiter, pousser et ouvrir la pull request vers `dotnet-foundation/swag` (branche `main`).

## Texte proposé pour la pull request

> **Add dotnet-bot variants (103 SVG + PNG illustrations)**
>
> This adds a `dotnet-bot-variants/` folder with 103 dotnet-bot illustrations drawn after the 2024 .NET brand bot,
> using only the .NET brand palette: reactions/stickers, UI states (loading, empty, error…), .NET dev topics,
> community life, seasonal greetings and multi-bot team scenes.
>
> - SVG sources + PNG renders with transparent backgrounds, preview sheet per folder
> - No text and no third-party logos, so they can be used in any language
> - Contributed under the repo's CC0 license; small pictograms adapted from Fluent UI System Icons (MIT), notice included
