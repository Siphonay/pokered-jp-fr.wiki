# Préambule
Cette page a pour but de lister de manière exhaustive les modifications que les versions JP-FR apportent à Pokémon Version Rouge et Pokémon Version Bleue. Tous les changements listés sur cette page prennent comme point de référence les versions françaises officielles.

Pour comprendre les changements, il faut comprendre la timeline des sorties des jeux de cette génération de Pokémon.

- **27 février 1996** : sortie de Pokémon Version Rouge et Pokémon Version Verte au Japon
  - Les tous premiers jeux de la série Pokémon.
- **Décembre 1996** : sortie de Pokémon Version Bleue au Japon
  - Cette version est une "mise à jour" contenant des changements mineurs, la plupart sont des modifications faites en vue de la localisation des jeux pour un public international, certains autres sont pour distinguer le contenu de la version Bleue des versions Rouge/Verte et la rendre complémentaire à ces dernières.
- **28 septembre 1998** : sortie de Pokémon Red Version et Pokémon Blue Version aux États-Unis
  - Ces versions reprennent les changements de la version Bleue japonaise, ainsi que les contenus mutuellement exclusifs des versions Rouge/Verte japonaises, avec les exclusivités de la version Verte transposées sur la version Bleue. Le texte du jeu est traduit depuis celui de la version Bleue japonaise.
- **5 octobre 1999** : sortie de Pokémon Version Rouge et Pokémon Version Bleue en Europe, y compris en France.
  - À part la langue, le contenu du jeu est identique à la localisation en anglais.

La philosophie du projet Pokémon Version Rouge/Verte/Bleue JP-FR est de restaurer tout le contenu des trois jeux avant sa modification pour la localisation, comme s’ils provenaient d’un univers parallèle où ils étaient sortis simultanément en japonais et en français. J’ai essayé d’être le plus exhaustif possible, important des changements parfois obscurs et qui ont parfois pour seule trace de leur existence les différences dans le code des désassemblages de l’équipe [pret](https://pret.github.io/) et dérivés de ces derniers.

Si vous trouvez un changement que j’ai manqué, n’hésitez pas à ouvrir une issue, pensez bien à lire la section "Hors scope" auparant.

L’inspiration pour ce projet me vient de ma fascination pour ces versions japonaises originales, nourries dans mon enfance par les [informations](https://web.archive.org/web/20080915013600/http://www.p-pokemon.com/index/?page=menuvert) vagues, incomplètes, imprécises voire [erronées](https://web.archive.org/web/20080619033517/http://www.p-pokemon.com/index/?page=rumeurvert) que l’on pouvait lire à l’époque sur l’internet francophone.

# Changements

## Changements communs aux trois versions
### Intro 
- Texte "PRESENTS" en dessous du logo de Game Freak, traduit en "PRESENTE"
- Mention JP-FR ajoutée à l’écran titre pour distinguer des ROMs non-modifiées

## Rouge/Verte JP-FR
### Bleue ➡️ Verte
- **En général, toutes les ressources propres à Pokémon Version Bleue et ses mentions sont remplacées par Pokémon Version Verte.** Si une différence par rapport à Rouge n’est pas mentionnée ici, c’est qu’elle a été conservée dans la version Bleue internationale.
- Le header de la ROM de la version Verte JP-FR est POKEMON GREEN, au lieu de POKEMON BLUE. Ce header est utilisé sur GBC/GBA pour déterminer la palette de couleur à utiliser, le résultat est que cette dernière est donc la même que la version Verte japonaise.
### Intro
- Bruit d’étoile filante différent.
- Nidorino se bat contre Ectoplasma dans les deux versions, au lieu d’être remplacé par Rondoudou dans Bleue.
- Le logo Pokémon défile latéralement depuis la droite au lieu de défiler horizontalement depuis le haut et de vibrer sur place un petit moment.
- Le nom de la version apparaît subitement au lieu de défiler latéralement depuis la droite.
- Le dresseur est à gauche et le Pokémon à droite, au lieu de l’inverse.
- Le sprite de dresseur a une pose différente, il ne tient pas de Pokéball qu’il fait rebondir dans sa main.
- Le pool de Pokémon défilants est différent dans la version Verte par rapport à celui de des versions japonaise et Internationale de Bleue.
### Noms prédéfinis
- Le nom prédéfini "BLUE" (premier pour le rival dans Rouge, premier pour le joueur dans Bleue/Verte) est remplacé par "GREEN".
### Graphismes des versions Rouge et Verte japonaises originales
- Sprites des Pokémon
- Graphismes Super Game Boy
  - Bordure de Pokémon Version Verte
  - Palette de Pokémon Version Verte : les versions internationales de Bleue utilisent une palette identique à celle de Rouge. La version Verte originale a une teinte différente.
- Bordure des fenêtres de menus et boîtes de texte
- Tuiles de l’overworld
  - Les fleurs ont deux frames d’animations au lieu de trois.
  - Inscriptions "POKÉ", "SHOP", "ARN." conservées comme dans les jeux français.
- Machine à sous de Pokémon Version Verte
### Pokédex
- Les descriptions de Pokédex ont été modifiées en japonais lors du passage de Rouge/Verte à Bleue. Ce sont celles de cette dernière version qui ont été traduites dans les versions internationales de Bleue. Les descriptions de Rouge/Verte ont finalement été traduites pour la première fois de Rouge Feu. Les descriptions de Pokédex dans Rouge/Verte JP-FR sont basées sur celle de la version française de Rouge Feu, réécrites pour respecter le style et la limite de caractères de la première génération.
- Dans les versions Rouge/Verte japonaises, Porygon est connu comme le Pokémon シージー *Shījī* (*CG* pour Computer Graphics), il a été changée dans la version Bleue japonaise en Pokémon バーチャル *Bācharu* (*Virtual*, Virtuel en VF). Cette catégorie a été conservée pour le reste de la série. C’est à ma connaissance le seul Pokémon qui ait jamais changé de catégorie de cette façon. Pour refléter ce changement, dans Rouge/Verte JP-FR, Porygon est de catégorie CAO (conception assistée par ordinateur).
### Objets
- Le centre commercial de Céladopole ne vend pas de PV Plus.
- L’emplacement des objets cachés des versions Rouge/Verte japonaises sont restaurés.
### Échanges
- Le dresseur à l’entrée du souterrain de la Route 6 propose un Nidoran♂ contre un Nidoran♀, l’inverse des versions Rouge/Bleue internationales. Le surnom a été modifié en conséquence.
- Seuls deux dresseurs proposent un Pokémon identique dans la version Bleue japonaise, M. Mime et Canarticho. Leurs surnoms ont changé entre les versions Rouge/Verte japonaises et la version Bleue. J’ai donc changé leur surnoms dans Rouge/Verte JP-FR pour refléter ce changement. Je vous laisse les découvrir par vous même ou aller les trouver dans le code du jeu.
- Les dresseurs qui proposent un Canarticho et un Excelangue utilisent le même dialogue que ceux qui proposent un Lippoutou et un Electrode.
- Ce dialogue dit de manière erronée dans les versions Rouge/Bleue française que le Pokémon échangé à évolué, car ils sont traduits depuis la version Bleue japonaise ou c’est effectivement le cas. Dans Rouge/Verte JP-FR, ce dialogue a été re-traduit depuis le japonais original et ne mentionne plus d’évolution.
### Grotte Inconnue
- La grotte inconnue a son layout des versions Rouge/Verte japonaises.

## Bleue JP-FR
### Noms prédéfinis
- Joueur
  - Le second nom japonais est ツネカズ *Tsunekaz*, en référence à Tsunekazu Ishihara, producteur des jeux. Comme les noms サトシ *Satoshi* (Satoshi Tajiri) qui a été traduit en SACHA et シゲル *Shigeru* (Shigeru Miyamoto) qui a été traduit en REGIS, j’ai choisi le prénom KASSIM en suivant la pratique d’essayer d’évoquer vaguement le nom original graphiquement et phonétiquement.
  - Le troisième nom est un prénom masculin générique. J’ai choisi JULIEN en hommage à l’un des deux traducteurs des jeux, Julien Bardakoff.
- Rival
  - Le premier nom est RED, le second est GREEN.
  - Le troisième nom en japonais est ヒロシ *Hiroshi*, personnage rival de Sacha dans l’anime qui se prénomme Richie en VF. Le nom dans Bleue JP-FR est donc RICHIE.
### Emplacement des Pokémon sauvages
- Les Pokémon exclusifs sont un mélange de ceux dans Rouge/Verte, ou les versions Rouge/Bleue internationales. Magmar et Elektek sont tous les deux indisponibles, mais Excelangue et Lippoutou sont trouvables à l’état sauvage.
- Pour une liste exhaustive des tables de rencontre, consultez [ce site](https://altissimo1.github.io/Main-Series/Kanto-Locations/index.html?rby).
### Échanges
- Quasiment tous les échanges ont été modifiés. Suite à ces modifications, le dialogue disant que le Pokémon échangé a évolué n’est maintenant plus une erreur.
- Les Pokémon donnés par les dresseurs ayant ce dialogue donnent aussi des Pokémon qui évoluent à l’issue de l’échange. Le code pour les faire évoluer a été ré-implémenté.
- M. Mime et Canarticho conservent leurs surnoms des versions Rouge/Bleue françaises. Tous les autres échanges modifiés ont des nouveaux surnoms. Je vous laisse les découvrir par vous même ou aller les trouver dans le code du jeu.
- Consultez [cette page](https://bulbapedia.bulbagarden.net/wiki/In-game_trade#Pok%C3%A9mon_Blue_\(Japan\)) pour une liste exhaustive des échanges disponibles.
### Prix du Casino Rocket
- Les Pokémon proposés et leurs prix sont différents. Consultez la liste exhaustive sur [cette page](https://altissimo1.github.io/Main-Series/Kanto-Locations/celadon-city.html?rgby).

## Fonctionnalités hors scope
### Intro
- L’année du copyright sur l’écran titre n’a pas été modifié depuis les versions françaises. Je ne savais pas quoi mettre à la place et j’ai décidé que les dates 1995-1999 représentent bien la période entre la sortie originale de la version japonaise et celle de la version française.
### Modifications graphiques
- Ont été préservés les changements de disposition de menus qui ont été fait pour accommoder l’espace pris par le texte écrit avec l’alphabet latin. Notamment, ces tutoriels n’ont pas été suivis :
  - [Restaurer la Carte japonaise](https://github.com/pret/pokered/wiki/Restore-Japanese-Town-Map)
  - [Restaurer la disposition japonaise du Pokédex](https://github.com/pret/pokered/wiki/Restoring-to-the-Japanese-Pokedex-Screen)
### Animations d’attaques
- J’ai choisi volontairement d’omettre d’importer les animations d’attaques qui ont été jugées trop intenses lors de la localisation internationale de Rouge/Bleue par souci d’accessibilité.
### Glitches
- Aucun effort particulier n’a été apporté pour porter les glitches des versions japonaises originales car leurs effets n’auraient surement pas été les mêmes. Reproduire les effets intentionnellement serait une tâche très complexe. Je n’ai pas non plus testé que le comportement des glitches de la version française est resté identique, et je ne peux pas le garantir. Aucun glitch n’a été corrigé.
### Contenu original
- Toute autre modifications visuelles, techniques ou autre, qui ne feraient partie d’aucune des versions officielles du jeu, ou ne seraient pas basés dessus.

## Autre
### Mode Debug
- Assembler les ROMs depuis le dépôt produit également des ROMs avec des fonctionnalités de debug. Consultez [cette page](https://github.com/pret/pokered/wiki/How-to-use-pokeblue_debug.gbc-debugging-features) pour plus d’informations.
### Version VC 3DS
- Il est possible d’assembler des ROMs et des patches utilisés dans la version Console Virtuelle 3DS avec les options `_RED_VC`, `_GREEN_VC` et `_BLUE_VC`, réduisant l’intensité de certaines animations d’attaques et permettant d’utiliser la fonction d’échanges sans fil. Cependant, ces fonctions n’ont pas été testées.
### Connectivité
- Compatibilité testée :
  - Versions Rouge/Verte JP-FR entre elles
  - Rouge/Verte JP-FR ↔️ Bleue JP-FR
  - Rouge/Verte/Bleue JP-FR ↔️ Rouge/Bleue FR
  - Rouge/Verte/Bleue JP-FR ↔️ Or/Argent/Cristal FR
- Comme les versions officielles, les versions Rouge/Verte/Bleue JP-FR devraient pouvoir communiquer avec les versions de toutes les autres langues sauf japonaises.
- La compatibilité avec Pokémon Stadium, des versions Console Virtuelle, et avec le Poké Transfert n’a pas été testée.