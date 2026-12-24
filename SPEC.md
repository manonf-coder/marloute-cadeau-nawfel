# Marloute la loutre — specs de l’appli cadeau

## But

Créer une petite appli web de Noël, à ouvrir par lien sur téléphone. Nawfel résout trois épreuves avant une révélation finale qui le troll gentiment.

## Direction visuelle et ton

- Interface pensée d’abord pour téléphone en orientation portrait.
- Palette mêlant bleu clair et bleu foncé.
- Marloute la loutre est l’unique mascotte, avec un foulard bleu et des yeux bleus. Elle reste visible comme petite illustration et parle dans une bulle aux moments clés.
- Ton des répliques : à la fois mignon, encourageant et taquin.
- Pas de chronomètre.

## Parcours

1. Écran d’accueil épuré : **« Joyeux Noël !! »**, le texte de Marloute, un champ **« mot de passe du cadeau »** et le bouton **« Continuer »**. Aucun aperçu des épreuves.
2. Sudoku 9×9.
3. Mots croisés sur des références au couple.
4. Dix QCM de neurosciences, affichés un par un.
5. Écran de révélation avec une photo de Manon, **« C’est moué le cadeau »**, puis un mot doux et taquin de Noël.

Une seule épreuve est visible à la fois. Il n’y a pas d’indicateur de progression général.

## Règles d’erreur et de reprise

- Toute erreur efface uniquement les réponses de l’épreuve affichée. Nawfel reste sur cette même page et peut retenter.
- Au sudoku, la grille revient aux indices de départ ; aux mots croisés, les lettres saisies sont effacées ; au QCM, le choix de la question actuelle est effacé.
- Les bonnes réponses et la progression des épreuves déjà réussies sont conservées.
- Le sudoku est vérifié lorsqu’il valide la grille, pas à chaque chiffre saisi. La grille proposée doit avoir une solution unique.
- Marloute est représentée uniquement par l’emoji 🦦.
- Les mots croisés sont vérifiés en une fois avec un bouton **Vérifier**.
- Dans les QCM, Nawfel choisit une réponse puis appuie sur **Valider**. Une réponse fausse efface seulement son choix courant ; une bonne réponse passe à la question suivante.

## Sudoku

- Grille classique 9×9, difficulté élevée mais résoluble.
- Toucher une case, puis choisir un chiffre de 1 à 9 sur un pavé affiché à l’écran.
- Après un chiffre, la sélection passe automatiquement à la prochaine case vide. En mode notes, elle ne bouge pas.
- Fonctions **Effacer**, **Annuler** et notes au crayon facultatives.
- Bouton de validation de la grille.

## Mots croisés

- Nawfel remplit directement les cases de la grille.
- Les dix réponses se croisent réellement, avec des lettres communes entre les mots horizontaux et verticaux.
- Toucher une case ouvre le clavier du téléphone ; la sélection avance à la case suivante après chaque lettre.
- La définition de la case sélectionnée apparaît sous la grille. Une commande permet aussi de consulter toutes les définitions.
- Vérification complète avec **Vérifier**.
- Réponses : **LEGO**, **ROYAL MANSOUR**, **FJORD**, **FLÉCHETTE**, **MANON**, **NAWFEL**, **PROTÉINE**, **RESTAURANT**, et deux mots de remplissage.
- Indices personnels provisoires :
  - LEGO — « À l’origine, une injonction ludique. »
  - ROYAL MANSOUR — « Lieu où c’est devenu officiel. »
  - FJORD — « Elle ne sait pas le prononcer mais elle a hâte d’en découvrir avec toi. »
  - FLÉCHETTE — « La pointe vaut peu au mètre, beaucoup au score »
  - MANON — « Prénom de l’être choisi. »
  - NAWFEL — « Prénom du pauvre être qui subit les caprices de l’être choisi. »
  - PROTÉINE — « On calcule le quota tous les jours dans nos assiettes. »
  - RESTAURANT — « Ce que t’as pas trouvé pour le nouvel an. »
- Ajouter des mots courants de mots fléchés comme entrées de remplissage ; leurs définitions restent à choisir lors de la construction de la grille.

## QCM neurosciences

Les questions ci-dessous sont une première version du contenu. Une seule option est correcte pour chacune. La clé de correction sert à l’implémentation et ne doit pas être montrée à Nawfel.

### Questions affichées

**1. Dans une synapse glutamatergique, qu’est-ce qui permet au récepteur NMDA de détecter une coïncidence pré- et postsynaptique ?**

A. Le glutamate seul ouvre le canal, quelle que soit la tension de membrane.  
B. Le glutamate se lie au récepteur et la dépolarisation postsynaptique lève le blocage par Mg²⁺.  
C. Le GABA se fixe au récepteur pendant que la cellule présynaptique se dépolarise.

**2. Dans un modèle classique de LTP à la synapse CA3–CA1, quelle chaîne d’événements est la plus cohérente ?**

A. Entrée de Ca²⁺ par les NMDA → activation de kinases dont CaMKII → renforcement de la réponse AMPA.  
B. Entrée de Cl⁻ par les AMPA → activation de phosphatases → augmentation de l’inhibition.  
C. Activation des NMDA → retrait des récepteurs AMPA → renforcement durable de la synapse.

**3. Dans une forme classique de LTD dépendante des NMDA à CA1, quelle réponse est attendue ?**

A. Une forte activation de CaMKII entraîne l’ajout d’AMPA à la synapse.  
B. Une entrée de Ca²⁺ active uniquement des kinases et stabilise tous les récepteurs AMPA.  
C. Une signalisation calcique plus modérée favorise l’action de phosphatases et le retrait d’AMPA.

**4. Selon le modèle classique d’erreur de prédiction de récompense, que peut-on observer si une récompense attendue n’arrive pas ?**

A. Une hausse phasique au moment où la récompense était prévue.  
B. Une baisse transitoire de l’activité dopaminergique au moment attendu.  
C. Aucune réponse possible, puisque le signal concerne seulement les récompenses reçues.

**5. Dans un modèle computationnel classique de l’hippocampe, quelle association est la plus juste ?**

A. Le gyrus denté contribue à séparer des représentations semblables ; CA3 peut compléter une représentation à partir d’indices partiels.  
B. CA3 sépare toujours les représentations ; le gyrus denté complète toujours les souvenirs incomplets.  
C. CA1 réalise seul ces deux opérations, sans contribution des autres sous-régions.

**6. Quelle distinction décrit le mieux deux types de cellules impliquées dans la représentation spatiale ?**

A. Les cellules de grille sont principalement hippocampiques ; les cellules de lieu sont principalement dans le cortex entorhinal.  
B. Les cellules de lieu répondent à des positions spécifiques ; les cellules de grille du cortex entorhinal ont des champs d’activité périodiques.  
C. Les deux types répondent uniquement à la direction de la tête, sans dépendre de la position.

**7. Dans le modèle classique des ganglions de la base, que fait la voie directe striatale portant des récepteurs D1 ?**

A. Elle augmente la sortie inhibitrice du GPi/SNr vers le thalamus.  
B. Elle inhibe le GPi/SNr, ce qui réduit son frein sur le thalamus.  
C. Elle inhibe directement le thalamus sans passer par les noyaux de sortie des ganglions de la base.

**8. Quel changement électrique contribue à l’effet de la myéline sur la propagation du signal ?**

A. La résistance membranaire effective augmente et la capacitance diminue.  
B. La résistance membranaire diminue et la capacitance augmente.  
C. La myéline supprime les nœuds de Ranvier et rend l’axone uniformément excitable.

**9. Que mesure principalement le contraste BOLD en IRMf ?**

A. Le nombre exact de potentiels d’action produits par chaque neurone.  
B. La libération de dopamine dans la région observée.  
C. Une réponse hémodynamique liée à l’activité cérébrale, qui reste une mesure indirecte de l’activité neuronale.

**10. Une équipe active optogénétiquement une population de neurones et observe un comportement. Quelle conclusion est la plus prudente ?**

A. Cette population est nécessaire au comportement dans toutes les situations.  
B. Son activation peut suffire à provoquer le comportement dans les conditions testées ; sa nécessité demanderait un test distinct.  
C. L’expérience prouve que le comportement naturel utilise exactement le même motif d’activité.

### Clé de correction (ne pas afficher)

1. B — liaison du glutamate et dépolarisation lèvent ensemble le blocage par Mg²⁺.  
2. A — l’entrée de Ca²⁺ active des voies qui renforcent la transmission via les AMPA.  
3. C — dans une forme classique de LTD, les phosphatases favorisent le retrait d’AMPA.  
4. B — l’omission d’une récompense attendue peut produire une erreur de prédiction négative.  
5. A — association proposée par les modèles computationnels classiques.  
6. B — profils spatiaux distincts des cellules de lieu et de grille.  
7. B — l’inhibition des noyaux de sortie désinhibe le thalamus dans le modèle classique.  
8. A — la myéline augmente la résistance et diminue la capacitance effective.  
9. C — BOLD reflète une réponse vasculaire associée à l’activité ; ce n’est pas un compteur direct de potentiels d’action.  
10. B — l’activation teste une forme de suffisance ; la nécessité demande une inhibition ou une perturbation.

## Éléments à fournir ou finaliser avant la version jouable

- La photo finale de Manon, stockée dans `IMG_8184.jpg` à la racine du site.
- Le GIF moqueur de Marloute, ou une décision de créer une petite animation équivalente.
- Le sudoku 9×9 définitif et sa solution unique.
- La grille de mots croisés finale et ses mots de remplissage.
- Le texte exact de l’introduction d’accueil et les bulles de Marloute.
