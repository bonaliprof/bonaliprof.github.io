# Site de M. Bonali — mode d'emploi

Deux espaces : **Bac Pro CIEL** (`bacpro/`, `2mtne/`, `premiere/`, `terminale/`, `projet/`, `tablette/`, `stages/`, `administratif/`)
et **École d'ingénieurs** (`ingenieur/`, rubriques : `cours`, `td`, `tp`, `projets`, `examens`, `logiciels`).

## Ajouter un document dans une page de classe

Dans `2mtne/index.html`, `premiere/index.html`, `terminale/index.html` ou `ingenieur/index.html`, repère la rubrique
(`id="cours"`, `id="tp"`, `id="exercices"`, `id="methodes"`, `id="revision"`, `id="evaluations"`, `id="logiciels"`)
et colle un bloc dans son `<div class="docs">`.

Les rubriques vides sont masquées automatiquement, et le menu de saut + le compteur
se mettent à jour tout seuls. La recherche de la page trouve aussi les nouveaux documents.
Chaque rubrique prend toute la largeur et ses cartes se rangent en 3 colonnes (1 sur téléphone).

**Règle de lisibilité :** un travail qui a plusieurs fichiers (sujet + corrigé, sujets A/B,
document réponse, livret + corrigé de TP…) = **une seule carte groupée** (modèle plus bas),
pas une carte par fichier. Dans « Évaluations et corrections », mets la plus récente en premier.

### Carte groupée (plusieurs fichiers d'un même travail)

```html
<div class="doc-group">
  <div class="group-head"><strong>Titre du travail</strong><span>Une phrase : durée, contenu…</span></div>
  <div class="group-files">
    <a class="file" href="documents/evaluations/Evaluation_xxx.pdf" target="_blank" rel="noopener"><span class="doc-type pdf">PDF</span>Sujet</a>
    <a class="file corrige" href="documents/evaluations/Corrige_xxx.pdf" target="_blank" rel="noopener"><span class="doc-type pdf">PDF</span>Corrigé</a>
    <a class="file" href="documents/evaluations/xxx.docx" target="_blank" rel="noopener"><span class="doc-type word">WORD</span>Document réponse sur ordinateur</a>
  </div>
</div>
```

Ajoute la classe `corrige` aux liens vers un corrigé : ils s'affichent en vert avec une coche.
Garde les libellés courts (« Sujet A », « Corrigé A », « Livret élève »…) : le titre de la carte dit déjà de quoi il s'agit.

### PDF (s'ouvre dans un nouvel onglet)

```html
<a class="doc" href="documents/tp/mon-tp.pdf" target="_blank" rel="noopener">
  <span class="doc-type pdf">PDF</span>
  <span class="doc-text"><strong>Titre du document</strong><span>Une phrase pour dire ce que c'est.</span></span>
  <span class="doc-action">Ouvrir</span>
</a>
```

### ZIP (téléchargement direct)

```html
<a class="doc" href="documents/logiciels/mon-archive.zip" download>
  <span class="doc-type zip">ZIP</span>
  <span class="doc-text"><strong>Fichiers de l'exercice</strong><span>Archive à télécharger.</span></span>
  <span class="doc-action">Télécharger</span>
</a>
```

### Site externe

```html
<a class="doc" href="https://exemple.fr" target="_blank" rel="noopener">
  <span class="doc-type web">WEB</span>
  <span class="doc-text"><strong>Nom du site</strong><span>Site externe.</span></span>
  <span class="doc-action">Ouvrir le site</span>
</a>
```

Types d'icône disponibles : `pdf` (rouge), `zip` (violet), `web` (bleu), `word` (bleu, fichiers Word), `app` (vert, logiciels).
La ligne de description (`<span>…</span>` après le titre) est facultative.

## Page Projet (1CIEL / TCIEL)

`projet/index.html` contient une case par classe : `id="premiere"` (1CIEL) et `id="terminale"` (TCIEL).
Range les fichiers dans `projet/documents/1ciel/` ou `projet/documents/tciel/`, puis colle un bloc
`<a class="doc">` (modèles plus haut) dans le `<div class="docs">` de la bonne case.
Quand une case reçoit son premier document, supprime son paragraphe `<p class="project-empty">`.

## Page Tablette (applications Android)

`tablette/index.html` liste les applis à installer sur les tablettes. Pour en ajouter une, colle ce bloc
dans le `<div class="apps">` de la bonne catégorie (`Électronique`, `Réseau`…) ; le lien et l'adresse de l'icône viennent de la page Play Store de l'appli :

```html
<a class="app" href="https://play.google.com/store/apps/details?id=nom.du.paquet" target="_blank" rel="noopener">
  <span class="app-icon" aria-hidden="true">N<img src="ADRESSE_DE_L_ICONE" alt="" loading="lazy" referrerpolicy="no-referrer" onerror="this.remove()" /></span>
  <span class="app-text">
    <strong>Nom de l'appli</strong>
    <small>Éditeur</small>
    <span class="app-desc">Une ou deux phrases pour dire à quoi elle sert.</span>
    <span class="app-tags"><span>Simulation</span><span>Sans pub</span></span>
    <span class="app-note">La version gratuite suffit : pas besoin d'acheter la version Pro.</span>
  </span>
  <span class="app-action">Installer</span>
</a>
```

La lettre avant `<img` (ici `N`) s'affiche si l'icône ne charge pas. Les étiquettes (`app-tags`) et la remarque en vert (`app-note`) sont facultatives.
Pour une nouvelle catégorie, copie un titre `<h2 class="block-title">` suivi d'un `<div class="apps">`.

## Code couleur des classes

Comme le code des résistances : 2MTNE = rouge (2), Première = marron (1), Terminale = orange (3).
Classes CSS : `lvl-2`, `lvl-1`, `lvl-3`, plus `lvl-stage` (vert), `lvl-admin` (violet) et `lvl-ing` (bleu canard, école d'ingénieurs).

## Liens utiles (Pronote, ENT…)

Un bloc prêt à l'emploi est en commentaire en bas de `administratif/index.html` :
décommente-le et remplace l'adresse.
