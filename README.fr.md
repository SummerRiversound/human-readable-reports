# human-readable-reports

[English](README.md) | [한국어](README.ko.md) | [日本語](README.ja.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [Español](README.es.md) | [Português](README.pt-BR.md) | [Deutsch](README.de.md) | **Français**

**Votre agent de code écrit des rapports techniquement justes et illisibles.** Des murs de jargon, des listes de `file:line`, des puces en style télégraphique, des termes inventés. L'équipe arrête de lire. Ce skill corrige ça : un contenu profond, une lecture facile.

---

## Le problème (vous ne l'imaginez pas)

La « verbosité de l'IA » et l'« AI slop » sont devenues des plaintes courantes : les LLM sont entraînés à écrire des réponses longues, exhaustives et pleines de précautions, donc leurs rapports prennent par défaut une forme que seul l'autre agent de l'auteur pourrait apprécier. Quand le document est illisible, **c'est l'humain qui devient le goulot d'étranglement.**

## La correction, en un coup d'œil

> **Avant** — ce qu'un agent écrit par défaut :
> ```
> parseInput() est en O(n²) à cause d'un parcours imbriqué (utils.js:88) ;
> la latence croît de façon quadratique avec la taille de la liste → saccades de l'UI à grande échelle.
> ```
>
> **Après** — le même constat, avec ce skill :
> > **Le traitement de la saisie ralentit à mesure que la liste s'allonge.**
> > Il relit toute la liste pour chaque élément, donc une longue liste
> > fait saccader l'écran.
> > *(emplacement dans le code dans les notes ci-dessous)*

Les mêmes faits. Votre équipe ne lira vraiment que l'un des deux.

Pour un rapport entier présenté des deux façons, avec la règle derrière chaque changement, voir
[`examples/`](./examples/) : le compte rendu d'un test CI instable, avant et après (en anglais).

## Les 14 règles

1. **Le lecteur d'abord** — nommez le lecteur avant d'écrire ; par défaut, un développeur junior qui n'était pas là.
2. **L'essentiel d'abord** — chaque section s'ouvre sur la conclusion en une phrase simple.
3. **Le concret avant l'abstrait** — une image simple pour un nouveau concept ; la vraie suite des événements pour une cause ou un changement.
4. **Des phrases complètes**, pas des fragments — des puces pour les éléments parallèles, des phrases pour les causes et les effets.
5. **Expliquez le jargon ou supprimez-le** — pas de formule non expliquée, pas de terme inventé.
6. **Les preuves à la fin** — pas de `file:line` dans le texte ; elles vont dans des notes de fin.
7. **Les cellules de tableau se lisent comme des expressions**, pas comme du code.
8. **Coupez le remplissage** — pas de préambule, pas de précautions inutiles, pas de délayage.
9. **Divulgation progressive** — cachez la profondeur derrière des sections dépliables.
10. **Ton : un collègue, pas un cours magistral.**
11. **Les chiffres collent aux preuves** — rien de non mesuré, aucune affirmation plus forte que les données.
12. **Hygiène des documents partagés** — ni décoration ni emoji ; suivez le format de la version précédente.
13. **Articles et conférences** peuvent s'ouvrir sur une scène, mais n'inventent jamais l'expérience de l'auteur.
14. **Les documents de référence ne décrivent que la conception finale** — pas de numéros de ticket, de renvois ni d'historique des changements ; cela va dans le message de commit.

Les règles complètes, la checklist et la limite « quand NE PAS l'utiliser » sont dans [`SKILL.md`](./SKILL.md) (en anglais).

> Ce README suit ses propres règles. C'est la démo.

## Quand NE PAS l'utiliser

Vous écrivez une **spécification ou un plan qu'un agent exécute pas à pas** ? Alors la précision
l'emporte sur la simplicité : gardez dans le texte les `file:line` exacts, les signatures et le code.
Ce skill est fait pour le rapport *qu'un humain lit*.

## Contribuer

Issues et PR bienvenues, en particulier de meilleurs exemples avant/après et des règles qui attrapent
des modes d'échec non couverts ici.

## Soutien

Si ce skill vous fait gagner du temps, vous pouvez [m'offrir un café](https://ko-fi.com/riversound) : cela aide le projet à avancer. Merci !

## Licence

MIT — voir [`LICENSE`](./LICENSE).
