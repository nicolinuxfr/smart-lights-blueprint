# Blueprint lumières intelligentes

Ce blueprint intègre tout le nécessaire pour contrôler des éclairages gérés par Home Assistant. Il allume et éteint des lumières en fonction de capteurs et en option, peut adapter l'éclairage tout au long de la journée.

[Version anglaise](README.md)

## Installation

Cliquez sur ce bouton pour ouvrir votre instance Home Assistant et importer le blueprint dans la foulée :

[![Ouvrez votre instance Home Assistant et affichez la boîte de dialogue d'importation de blueprint.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Fnicolinuxfr%2Fsmart-lights-blueprint%2Fgh-pages%2Ffr%2Fsmart_lights.yaml)

Ou copiez cette URL pour la coller dans le champ d'import de blueprint de Home Assistant :

```text
https://raw.githubusercontent.com/nicolinuxfr/smart-lights-blueprint/gh-pages/fr/smart_lights.yaml
```

## Mode d'emploi

Voici comment configurer l'automatisation, pas-à-pas et avec des explications détaillées sur chaque option et son rôle.

### Sélection des éclairages

#### Lumières

Le seul paramètre indispensable au bon fonctionnement de l'automatisation est le choix des lumières. Vous pouvez choisir une seule lampe connectée, en configurer plusieurs, sélectionner un groupe d'éclairages voire une zone ou un tag. 

> [!NOTE]
> Vous pouvez choisir n'importe quel type d'éclairage, l'automatisation devrait s'adapter automatiquement à ses capacités. Si ce n'est pas le cas, n'hésitez pas à [ouvrir une *issue*](https://github.com/nicolinuxfr/smart-lights-blueprint/issues/new) en donnant les détails sur l'éclairage, pour que je corrige le bug.

### Configuration de l'allumage et de l'extinction automatiques

#### Capteurs d’allumage et extinction

Pour que l'automatisation allume et éteigne les lumières automatiquement, sélectionnez au moins un capteur binaire dans le champ « Capteurs d’allumage et extinction ». Vous pouvez sélectionner des capteurs de mouvements ou de présence, des capteurs d'ouverture ou tout autre type de capteur vrai ou faux.

> [!TIP]
> Pour donner un exemple, j'utilise un capteur binaire qui signale que mon ordinateur de bureau est actif ou que mon téléviseur est allumé, ce qui permet de maintenir les lumières associées, même si les autres capteurs ne sont plus activés.

Les lumières s'allumeront dès lors qu'au moins un des capteurs sélectionnés devient vrai. Elles s'éteindront dès que tous les capteurs sélectionnés sont faux. 

#### Maintenir la lumière avec les portes ouvertes

Cette option distingue les portes des autres capteurs dans la liste et maintient les lumières allumées tant qu'elles restent ouvertes. Par défaut, ces capteurs sont gérés différemment et ne servent qu'à allumer la lumière, pas à la maintenir allumée.

#### Délai avant extinction

Choisissez la durée avant d'éteindre les lumières, une fois que tous les capteurs deviennent inactifs (2 minutes par défaut). 

#### Allumage avec interrupteur

Cette option est pensée pour contrôler la lumière depuis un interrupteur physique connecté. Au lieu de gérer l'interrupteur directement dans l'automatisation, ce qui obligerait à gérer trop de cas de figure différents, vous pouvez choisir une entité de type entrée logique (`input_boolean`) qui sera contrôlée depuis une autre automatisation.

Les lumières seront immédiatement allumées et éteintes quand l'entité choisie change de statut. Ce fonctionnement est indépendant du reste et l'extinction aura lieu même si un capteur de mouvements est encore actif, par exemple.

> [!TIP]
> Pour plus de cohérence, son état est synchronisé avec les allumages et extinctions automatisés. Concrètement, si les lumières sont allumées parce qu'un capteur de mouvement déclenche l'automatisation, alors le capteur dédié à l'interrupteur sera lui aussi allumé, et vice-versa.

Laissez le champ vide si vous ne voulez pas utiliser cette option.

#### Entités de contrôle

Choisissez une ou plusieurs entités type entrée logique (`input_boolean`) qui bloqueront les allumages et extinctions automatiques **si elles sont vraies**. Cette option est utile pour s'assurer que des lumières restent allumées. 

Laissez le champ vide si vous ne souhaitez pas utiliser cette option.

### Éclairage adaptatif

L'éclairage adaptatif modifie les paramètres des éclairages tout au long de la journée en suivant la course du soleil. Le principe général est d'avoir une lumière plus chaude et moins lumineuse le matin et le soir, une lumière plus froide et forte autour de midi quand le soleil est à son zénith.

#### Activer l'éclairage adaptatif

La case doit être cochée pour que l'automatisation adapte les paramètres des éclairages sélectionnés. Sans cela, l'automatisation se contentera d'allumer et éteindre les lumières. 

#### Paramètres de luminosité et température

Les options suivantes sont assez explicites : définissez les valeurs minimales et maximales désirées et l'automatisation travaillera à l'intérieur de ce cadre. L'idée est de choisir la luminosité et la température des blancs pour le matin et le soir et celles pour le milieu de la journée, quand le soleil est au point le plus haut.

L'automatisation calcule automatiquement deux courbes, une pour la luminosité et une pour la température. Tant que des lumières contrôlées sont allumées, les nouvelles valeurs sont transmises toutes les 5 minutes, avec une transition pour les faire évoluer en douceur.

Quand l'éclairage adaptatif allume plusieurs lumières ou réapplique les réglages après un changement de mode adaptatif, l'automatisation répartit les commandes par lampe dans quatre branches parallèles bornées. Une lampe ou une intégration lente peut encore retarder les lampes affectées à la même branche, mais elle ne bloque plus tout le groupe.

#### Entité de contrôle

Même principe que pour l'allumage et l'extinction automatique, choisissez une entité de type entrée logique (`input_boolean`) qui désactivera l'éclairage adaptatif si elle est elle-même désactivée. Le cas échéant, le dernier réglage sera maintenu tant qu'elle restera inactive.

Les deux options suivantes sont liées à celle-ci : 

- **Réactivation automatique** : par défaut, l'automatisation ne gère pas l'entité de contrôle, mais si vous le souhaitez, elle peut être réactivée dès lors que les lumières contrôlées sont toutes éteintes ;
- **Désactiver avec de la couleur** : en cochant cette option, l’entité de contrôle est automatiquement désactivée si une lumière gérée passe en mode couleur. Les lampes pilotées en couleur la nuit ou dont le blanc adaptatif est simulé en couleur restent gérées.

Ces deux options peuvent être activées en même temps, auquel cas les lumières reviendront au blanc après leur extinction.

#### Ajuster avec la météo

Sélectionnez une entité de type météo pour activer un léger ajustement de la température de blanc et de la luminosité en fonction des conditions météorologiques. C'est subtil, mais les lumières seront un petit peu moins lumineuses et un petit peu plus chaudes que les valeurs maximales sélectionnées lorsqu'il fait mauvais temps.

### Mode nuit

Cette section définit quand les capteurs peuvent allumer les lumières et quels réglages d’éclairage appliquer la nuit.

#### Allumage automatique

Choisissez **Allumage la journée** (par défaut), **Allumage la nuit** ou **Allumage permanent**. Pour cet allumage, un seul des critères configurés suffit pour qu’il fasse nuit :

- **Position du soleil** : le soleil est sous l’horizon, si l’option est activée.
- **Capteurs de luminosité** : la mesure est inférieure au seuil (30 lux par défaut). Si plusieurs capteurs sont sélectionnés, leur moyenne est utilisée.
- **Entité de mode nuit** : l’entrée logique (`input_boolean`) ou le capteur binaire (`binary_sensor`) est actif.

L’allumage par interrupteur reste disponible à toute heure. Le seuil de luminosité sert uniquement à l’allumage automatique.

#### Réglages spécifiques la nuit

Activez l’éclairage adaptatif, puis cochez **Réglages spécifiques la nuit** et choisissez une luminosité et un type d’éclairage.

- **Blanc** (par défaut) : choisissez une température de blanc. Elle s’applique quand l’entité de mode nuit est active ou quand le soleil est sous l’horizon si l’option solaire est activée.
- **Couleur** : choisissez une couleur. Elle s’applique aux lampes compatibles uniquement quand l’entité de mode nuit est active. Pendant ce temps, les lampes qui acceptent un réglage des blancs utilisent la température choisie si elles ne peuvent pas afficher la couleur.

L’éclairage adaptatif reprend ses réglages habituels quand le réglage de nuit cesse de s’appliquer. Par exemple, avec **Allumage la nuit** et **Couleur**, une pièce sombre peut autoriser l’allumage automatique même si l’entité de mode nuit est inactive. Dans ce cas, les lumières s’allument avec le blanc adaptatif.

## Limites

Ce blueprint ne gère volontairement pas certaines fonctionnalités liées à l'éclairage adaptatif : 

- Pas de réglages différents des courbes, les paramètres retenus sont ceux qui conviennent à mes besoins ;
- Pas d’ajustements possibles sur les heures de début et fin, seules les heures de lever et coucher du soleil à la position de votre domicile sont utilisées.

Du côté des allumages et extinctions, j'ai couvert tous les besoins de mon domicile, mais il y a sûrement d'autres cas de figure que je n'ai pas envisagés.

Si vous avez des suggestions pour améliorer l'ensemble, je suis toujours preneur, même si l'automatisation générée par le blueprint est déjà bien complexe.

## Mise en garde

Je n’ai pas directement codé ce blueprint moi-même, j’ai utilisé des outils comme Codex et Claude Code pour le créer. Il est ainsi proposé sans garantie, si ce n’est qu’il fonctionne correctement chez moi. Je l’ai testé avec de multiples configurations et de nombreux éclairages et je n’ai noté aucun problème.

Tous les textes en français ont été écrits par mes soins. Ces outils se sont chargés de la traduction.
