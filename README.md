# Portfolio de Lucas Hanin

Site de présentation : création de sites internet, contenus et maintenance, à distance.

Au défilement, un rouleau de papier avance sur une table 3D. À chaque chapitre, une maquette se démonte et la suivante se monte.

## Fichiers

- `index.html` : le site complet (textes, styles et scène 3D)
- `langue.js` : les traductions en anglais (le texte français de la page doit être identique à celui de ce fichier)
- `demos/vin.html`, `demos/architecte.html`, `demos/label.html` : trois sites fictifs, ouverts depuis le portfolio

## Voir le site sur son ordinateur

Il n'y a rien à installer ni à compiler. Depuis ce dossier :

```sh
python3 -m http.server 8000
```

Puis ouvrir http://localhost:8000 dans le navigateur. Une connexion internet est nécessaire pour charger la 3D et les polices.

## Modifier

- Pour envoyer directement la version anglaise, ajouter `?lang=en` à la fin de l'adresse.
- L'adresse e-mail est écrite à deux endroits dans `index.html` : la partie `id="contact"` et la ligne `const EMAIL`.
- Le numéro WhatsApp est dans la ligne `const TEL` et dans les liens `wa.me`.
- Les textes sont dans les balises `<section>` de `index.html`.

- Pour afficher de vrais avis clients, remplir la liste `const AVIS` : ils apparaissent tout seuls.
- Les formules sont dans la partie `id="offres"`, les questions dans `id="faq"`.

## Crédits

- 3D : [three.js](https://threejs.org), licence MIT
- Contours du globe : Natural Earth, domaine public
- Polices : Anybody, Instrument Sans, Marcellus, Figtree, Red Hat Display, Unbounded et Karla, via Google Fonts
