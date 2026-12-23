**Journal de la séance 1 : HTML, CSS et Bootstrap**  
  
|                          |                                                     |     |
| ------------------------ | --------------------------------------------------- | --- |
|                          |                                                     |     |
| **Numéro ETU**           | ETU003144                                           |     |
| **Nom et prénom**        | RAKOTOARILOLONA Hasiniaina                          |     |
| **Date**                 | 22/12/2026                                          |     |
| **Durée réelle**         |                                                     |     |
| **Dépôt public**         | https://github.com/Rakotoarilolona/m1-pret-materiel |     |
| **Chemin de ce journal** | `journal/seance-01/journal-seance-01.md`            |     |
| **Dernier commit**       |                                                     |     |
  
   
  
---  
**1. Avant de commencer (3 min)**  
Auto-évaluation de départ : cochez le niveau perçu, de 1 (jamais fait) à 4 (je pourrais l'enseigner).  
  
|                                   |       |       |       |       |     |
| --------------------------------- | ----- | ----- | ----- | ----- | --- |
| **Compétence**                    | **1** | **2** | **3** | **4** |     |
| Structure d'une page HTML         | ☐     | ☐     | ☐     | x     |     |
| Formulaire HTML                   | ☐     | ☐     | x     | ☐     |     |
| CSS (sélecteurs, boîte, priorité) | ☐     | x     | ☐     | ☐     |     |
| Grille Bootstrap                  | ☐     | x     | ☐     | ☐     |     |
| Tests responsive                  | ☐     | x     | ☐     | ☐     |     |
  
   
  
---  
**2. Journal des étapes**  
Une ligne par étape, remplie pendant le travail.  
  
|           |            |                                                                                       |                                                                       |                                                                                       |     |
| --------- | ---------- | ------------------------------------------------------------------------------------- | --------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | --- |
| **Heure** | **Partie** | **Actions réalisées**                                                                 | **Difficulté rencontrée**                                             | **Solution trouvée**                                                                  |     |
| 10:10     | 1          | remplissage sections vide de liste.html                                               | utilisation de balise div pour séparer les grandes parties de la page | remplacer div par des balises specifiques: header, nav, section,footer,main           |     |
| 11:00     | 2          | remplissage sections vide de formulaire.html<br> test: format email+validation native |                                                                       |                                                                                       |     |
| 14:10     | 3          | mise en place bootstrap selon le cahier de charge                                     | mise en place de nav navbar                                           | utilisation des classes:<br>navbar navbar-expand-lg, navbar-brand, nav-item, nav-link |     |
| 15:00     | 4          |  test responsivité                                                                    |                                                                       |                                                                                       |     |
|           | 5          |                                                                                       |                                                                       |                                                                                       |     |
|           | 6          |                                                                                       |                                                                       |                                                                                       |     |
  
   
**Questions posées par le TP**  
**Partie 1 : à quoi sert `meta viewport` ? Pourquoi séparer `thead` et `tbody` ?**  
*Réponse :* meta viewport indique au navigateur mobile d'utiliser la largeur réelle de l'écran. Sans cette balise, le téléphone affiche la page comme sur un ordinateur, puis la réduit : tout devient minuscule.
On sépare thead et tbody pour bien distinguer la partie entête du tableau et la partie corps du tableau (données).
**Partie 2 : quelle différence entre `id` et `name` ? Laquelle servira à PHP ?**  
*Réponse :*  id sert d'identifiant unique de l'element dans la page, name sert a obtenir la valeur "value" sous forme nom=>valeur.
Name est utilisé par PHP.
**Partie 4 : à quelle largeur la navigation se replie-t-elle ? Quelle classe commande ce seuil ?**  
*Réponse :*  
  
---  
**3. Journal IA**  
Un bloc par échange. Si aucune IA n'est utilisée, écrivez « aucun usage » et passez à la section suivante.  
**Échange n° 1**  
- **Partie / niveau** :  Partie 1, niveau 
- **Essai seul avant le prompt** (durée, résultat) :  20min, tout est ok mais utilisation de div sur les sections principales de la page liste.html
- **Prompt envoyé** :  doit on utiliser les div pour les elements principales de la page html, est ce la meilleure pratique?
- **Réponse retenue** (résumé) :  non, on utilise header, footer, nav, section ou encore main
- **Réponse rejetée ou modifiée**, avec la raison :  
- **Vérification effectuée** (documentation, test dans le navigateur, validateur) :  
- **Apprentissage** (une phrase, avec vos mots) :  on n'utilise pas div partout où l'on ne sait pas quoi mettre
**Échange n° 2**  
- **Partie / niveau** :  Partie 3,niveau
- **Essai seul avant le prompt** :  30min, navbar difficile à mettre en place
- **Prompt envoyé** :  explique la hierarchie des classes bootstrap navbar et nav
- **Réponse retenue** :  utilisation de navbar, nav-item, nav-link, navbar-brand
- **Réponse rejetée ou modifiée** :  code proposé (trop complexe et presente des classes inutiles pour le moment)
- **Vérification effectuée** :  
- **Apprentissage** :  les classes bootstrap respectent une hierarchie precise, une classe peut comporter plusieurs caracteristiques en séparant ces derniers par " "
**Échange n° 2**  
- **Partie / niveau** :  Partie 3,niveau
- **Essai seul avant le prompt** :  30min, 
- **Prompt envoyé** :  
- **Réponse retenue** :  
- **Réponse rejetée ou modifiée** :  
- **Vérification effectuée** :  
- **Apprentissage** :  
*(Dupliquez le bloc autant de fois que nécessaire.)*  
  
---  
**4. Erreurs et corrections**  
  
|  |  |  |  |  
| - | - | - | - |  
| **Symptôme ou message** |  **Cause trouvée** |  **Correction** |  **Comment l'éviter** |  
|   |    |    |    |  
  
   
  
---  
**5. Défi de niveau 3 (si réalisé)**  
- **Défi choisi** (A, B, C ou D) :  
- **Démarche suivie** :  
- **Résultat** (captures dans `journal/seance-01/captures/`) :  
- **Limites constatées** :  
Pour le défi C (Tailwind), complétez la comparaison :  
  
|  |  |  |  
| - | - | - |  
| **Critère** |  **Bootstrap** |  **Tailwind** |  
| Nombre de classes sur la page liste |    |    |  
| Lisibilité du HTML |    |    |  
| Rapidité pour obtenir un premier résultat |    |    |  
| Liberté de personnalisation |    |    |  
  
   
  
---  
**6. Auto-évaluation finale (sans IA, de mémoire)**  
**1. Quatre balises sémantiques de structure et leur rôle**  
head: tete de page
footer: pied de page
tbody: distinguer le corps d'une table
thead: distinguer l'entete d'une table

**2. Pourquoi associer `label` et champ avec `for` et `id` ?**  

**3. Effet de `col-md-6` à 500 px, puis à 900 px**  

**4. Différence entre `container` et `container-fluid`**  
container-fluid prend toute la largeur disponible

**5. Priorité entre `style.css` et Bootstrap pour une même propriété**  
position de la ligne d'integration du css ou bootstrap dans head

**6. Intérêt et coût d'un framework CSS**  
interet: eviter la mise en place de lignes de code css trop longues
cout: performance et dependance à une connexion internet si framework obtenu en ligne
  
---  
**7. Bilan**  
- **Une notion maintenant claire** :  hierarchie et gestion des balises html, mise en place bootstrap
- **Une notion encore floue** :  certaines classes bootstrap
- **Une ligne de code que je ne saurais pas expliquer** (fichier, ligne) :  formulaire.html, ligne 19
- **Part du travail assistée par l'IA** (estimation en %) :  10%
- **Question à poser en début de séance 2** :  
**Niveau perçu après la séance**  
  
|                                   |       |       |       |       |     |
| --------------------------------- | ----- | ----- | ----- | ----- | --- |
| **Compétence**                    | **1** | **2** | **3** | **4** |     |
| Structure d'une page HTML         | ☐     | ☐     | ☐     | x     |     |
| Formulaire HTML                   | ☐     | ☐     | ☐     | x     |     |
| CSS (sélecteurs, boîte, priorité) | ☐     | x     | ☐     | ☐     |     |
| Grille Bootstrap                  | ☐     | ☐     | x     | ☐     |     |
| Tests responsive                  | ☐     | ☐     | x     | ☐     |     |
  
   
  
---  
**8. Liste de contrôle avant rendu**  
- Pages validées sans erreur  
- Numéro ETU renseigné en tête de journal  
- Journal placé dans `journal/seance-01/` du dépôt public  
- Captures à 360, 768 et 1280 px dans `journal/seance-01/captures/`  
- Sources placées dans `seance-01/`, commits poussés  
- Tag `seance-01` créé et poussé  
