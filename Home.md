Welcome to the MHW_Site_Practise wiki!


API : https://docs.mhw-db.com/#introduction

Wireframes :
* Index_mobile : https://wireframe.cc/PtHhMi 
* Index_largeScreen : https://wireframe.cc/IAJtM8
* Gallery_mobile : https://wireframe.cc/lpLOem
* Gallery_largeScreen : https://wireframe.cc/8WLLtS
* Games_mobile : https://wireframe.cc/nPu21R
* Games_largeScreen : https://wireframe.cc/RyufPI

Conseils :


<h2>📚 Objectif Général</h2>
<p>Tu dois construire <strong>des éléments dynamiques</strong> sur une page Web :</p>
<ul>
<li>
<p>en manipulant le <strong>DOM</strong> (Document Object Model),</p>
</li>
<li>
<p>en utilisant <strong>JavaScript</strong> pour créer, insérer, modifier, ou supprimer des éléments,</p>
</li>
<li>
<p>en récupérant des données via <strong>Ajax (fetch)</strong>,</p>
</li>
<li>
<p>en réagissant aux <strong>événements utilisateurs</strong> (clics, soumissions de formulaires, etc.).</p>
</li>
</ul>
<h2><strong>Itération 1 : Réalisation du Feed / Mur de Posts</strong> (1 jour)</h2>
<p><strong>Concepts à comprendre :</strong></p>
<ul>
<li>
<p><strong>Appels Ajax</strong> : comprendre comment utiliser <code inline="">fetch</code> pour récupérer des données d'une API.</p>
</li>
<li>
<p><strong>Manipulation du DOM</strong> : apprendre à créer des éléments HTML via JS (<code inline="">createElement</code>, <code inline="">appendChild</code>).</p>
</li>
<li>
<p><strong>Séparation des responsabilités</strong> : organiser ton code en <strong>fonctions claires et réutilisables</strong> (ex : une fonction pour créer un post, une pour afficher le mur, une pour rafraîchir).</p>
</li>
<li>
<p><strong>Événements</strong> : écouter les événements comme le clic sur un bouton d’actualisation.</p>
</li>
</ul>
<p><strong>Démarche théorique :</strong></p>
<ol>
<li>
<p>Au <strong>chargement de la page</strong>, utiliser <code inline="">fetch</code> pour récupérer des données d'une API.</p>
</li>
<li>
<p><strong>Transformer</strong> ces données en <strong>éléments HTML dynamiques</strong> (titre, contenu, etc.).</p>
</li>
<li>
<p>Afficher tout ça dans un <strong>conteneur HTML</strong> (div principale du mur).</p>
</li>
<li>
<p>Ajouter un <strong>bouton</strong> qui, au clic, <strong>refait un fetch</strong> pour actualiser les données.</p>
</li>
</ol>
<hr>
<h2><strong>Itération 2 : Menu Dropdown</strong> (0,5 jour)</h2>
<p><strong>Concepts à comprendre :</strong></p>
<ul>
<li>
<p><strong>Sélection d'éléments</strong> : utiliser <code inline="">querySelector</code> ou <code inline="">getElementById</code>.</p>
</li>
<li>
<p><strong>Modifier le DOM</strong> : ajouter, supprimer, ou changer des classes CSS, ou directement modifier le style.</p>
</li>
</ul>
<p><strong>Démarche théorique :</strong></p>
<ol>
<li>
<p>Avoir un <strong>menu caché</strong> par défaut.</p>
</li>
<li>
<p>En cliquant sur un <strong>bouton/menu principal</strong>, tu <strong>modifies une propriété CSS</strong> (ex : <code inline="">display</code> ou <code inline="">visibility</code>) pour <strong>afficher</strong> ou <strong>masquer</strong> le menu.</p>
</li>
</ol>
<hr>
<h2><strong>Itération 3 : Formulaire Dynamique pour Ajouter un Post</strong> (0,5 jour)</h2>
<p><strong>Concepts à comprendre :</strong></p>
<ul>
<li>
<p><strong>Formulaire HTML</strong> + <strong>Événements sur le formulaire</strong> (<code inline="">submit</code>).</p>
</li>
<li>
<p><strong>Empêcher</strong> le comportement par défaut du formulaire (rechargement de la page).</p>
</li>
<li>
<p><strong>Récupérer les données</strong> entrées par l’utilisateur.</p>
</li>
<li>
<p><strong>Créer dynamiquement</strong> un nouveau post à partir des données.</p>
</li>
</ul>
<p><strong>Démarche théorique :</strong></p>
<ol>
<li>
<p>À la <strong>soumission</strong> du formulaire, <strong>intercepter</strong> l'événement (<code inline="">preventDefault</code>).</p>
</li>
<li>
<p><strong>Lire les valeurs</strong> saisies par l'utilisateur (titre, texte).</p>
</li>
<li>
<p><strong>Appeler une fonction</strong> qui crée et ajoute un nouveau post au feed.</p>
</li>
</ol>
<hr>
<h2><strong>Itération 4 : Galerie (Mosaïque / Colonne)</strong> (1 jour)</h2>
<p><strong>Concepts à comprendre :</strong></p>
<ul>
<li>
<p><strong>Boucles</strong> : pour parcourir un tableau d'images.</p>
</li>
<li>
<p><strong>Objets/Tableaux</strong> : stocker les informations des images.</p>
</li>
<li>
<p><strong>DOM dynamique</strong> : création et organisation des images.</p>
</li>
<li>
<p><strong>Gestion de classes CSS</strong> : basculer entre différents affichages (mosaïque ou colonne).</p>
</li>
</ul>
<p><strong>Démarche théorique :</strong></p>
<ol>
<li>
<p><strong>Gérer un tableau</strong> contenant les infos des images.</p>
</li>
<li>
<p><strong>Afficher les images</strong> dynamiquement dans la page en parcourant ce tableau.</p>
</li>
<li>
<p><strong>Permettre à l'utilisateur</strong> de choisir un <strong>mode d'affichage</strong> (changer la disposition des images).</p>
</li>
</ol>
<hr>
<h2><strong>Itération 5 : Ajout d’Image à la Galerie</strong> (0,5 jour)</h2>
<p><strong>Concepts à comprendre :</strong></p>
<ul>
<li>
<p><strong>Formulaire d'upload</strong> ou <strong>input texte</strong> pour ajouter une URL d’image.</p>
</li>
<li>
<p><strong>Événements utilisateurs</strong>.</p>
</li>
<li>
<p><strong>Modification du DOM</strong> pour ajouter directement une nouvelle image.</p>
</li>
</ul>
<p><strong>Démarche théorique :</strong></p>
<ol>
<li>
<p>Sur <strong>soumission d’un formulaire</strong>, lire l’URL de l’image.</p>
</li>
<li>
<p>Ajouter cette nouvelle image au <strong>tableau des images</strong> (si utilisé).</p>
</li>
<li>
<p><strong>Créer et insérer</strong> dynamiquement un nouvel élément dans la galerie.</p>
</li>
</ol>
<hr>
<h2><strong>Itération 6 : Effacer un Post ou une Image</strong> (0,5 jour)</h2>
<p><strong>Concepts à comprendre :</strong></p>
<ul>
<li>
<p><strong>Événements utilisateurs</strong> : écouter un clic sur un bouton "Supprimer".</p>
</li>
<li>
<p><strong>Conditions</strong> : ne permettre la suppression <strong>que pour</strong> les posts ou images <strong>créés manuellement</strong>.</p>
</li>
<li>
<p><strong>Modifier/Supprimer un élément</strong> du DOM (<code inline="">removeChild</code> ou <code inline="">remove</code>).</p>
</li>
</ul>
<p><strong>Démarche théorique :</strong></p>
<ol>
<li>
<p><strong>Associer un identifiant</strong> ou une <strong>classe spéciale</strong> aux éléments ajoutés par l’utilisateur.</p>
</li>
<li>
<p>Lors du clic sur le bouton "supprimer", vérifier que l’élément peut être supprimé.</p>
</li>
<li>
<p><strong>Retirer</strong> l’élément du DOM.</p>
</li>
</ol>
<hr>
<h2><strong>Itération 7 : Créer une Publicité Défilante</strong> (0,5 jour)</h2>
<p><strong>Concepts à comprendre :</strong></p>
<ul>
<li>
<p><strong>Gestion du temps</strong> avec <code inline="">setInterval</code>.</p>
</li>
<li>
<p><strong>Changer dynamiquement</strong> la source d'une image toutes les quelques secondes.</p>
</li>
</ul>
<p><strong>Démarche théorique :</strong></p>
<ol>
<li>
<p>Avoir une <strong>liste d’images publicitaires</strong>.</p>
</li>
<li>
<p>Utiliser un <strong>intervalle de temps</strong> (ex : toutes les 3 secondes) pour <strong>changer l’image affichée</strong> dans une balise <code inline="">&lt;img&gt;</code>.</p>
</li>
</ol>

