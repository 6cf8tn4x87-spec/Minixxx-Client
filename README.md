# Minixx Client

Mod client pour **Minecraft 1.21.11** (Fabric), pensé pour le **solo en survie**. Il regroupe **44 modules** activables un par un depuis un menu au style « liquid glass » : panneaux translucides arrondis, sans fond, le jeu reste visible derrière.

Créé par **Minixx**.

> Le mod est client uniquement : il ne s'installe pas sur un serveur.

---

## Installation

1. Installe **Fabric Loader** pour Minecraft 1.21.11.
2. Mets **Fabric API** dans ton dossier `mods`.
3. Mets `minixx-client-0.1.0.jar` dans le même dossier `mods`.
4. Lance le jeu et appuie sur **Shift droit** pour ouvrir le menu.

Le fichier `-sources.jar` ne sert qu'aux développeurs.

---

## Le menu

| Action | Effet |
| --- | --- |
| **Shift droit** | Ouvre ou ferme le menu |
| **Clic gauche** sur un module | Active ou désactive le module |
| **Glisser** l'en-tête d'un panneau | Déplace le panneau |
| **Clic droit** sur l'en-tête, ou chevron | Replie ou déplie le panneau |
| **Molette / glisser le doigt** | Fait défiler un panneau long |

Module activé : ligne plus claire et point bleu. Module désactivé : point gris. Si un module plante, il se désactive tout seul au lieu de faire planter le jeu.

---

## Modules

### Combat

| Module | Ce qu'il fait |
| --- | --- |
| **Auto Totem** | Remet un totem d'immortalité en main secondaire dès qu'elle est vide. |
| **Auto Armor** | Équipe la meilleure armure de ton inventaire. |
| **Auto Weapon** | Prend la meilleure épée ou hache de la barre rapide quand tu vises une créature. |
| **Criticals** | Force les coups critiques quand tu frappes une entité au sol. |
| **Velocity** | Réduit fortement le recul subi. |
| **Hitbox** | Agrandit la hitbox des créatures pour les toucher plus facilement. |
| **Reach** | Allonge ta portée d'attaque et de minage (solo uniquement). |
| **Trigger Bot** | Frappe automatiquement les monstres que tu vises. |
| **Auto Clicker** | Maintiens clic gauche : frappe en boucle l'entité visée. |

### Movement

| Module | Ce qu'il fait |
| --- | --- |
| **Flight** | Vol en survie. |
| **Speed** | Marche plus vite au sol. |
| **Boat Fly** | Bateau volant : avant, saut pour monter, sprint pour descendre. |
| **AutoSprint** | Court automatiquement quand tu avances. |
| **No Fall** | Supprime les dégâts de chute. |
| **Step** | Monte les blocs entiers sans sauter. |
| **High Jump** | Saute beaucoup plus haut. |
| **Jesus** | Reste à la surface de l'eau. |
| **Spider** | Escalade les murs en avançant contre eux. |
| **Glide** | Chute lente. |
| **Safe Walk** | T'empêche de tomber du bord d'un bloc. |
| **Inv Walk** | Bouge pendant que l'inventaire ou un coffre est ouvert. |
| **Auto Walk** | Avance tout seul. |
| **Auto Swim** | Nage automatiquement dans l'eau. |
| **Fast Ladder** | Monte les échelles plus vite. |
| **Air Jump** | Saute en l'air à chaque appui sur saut. |
| **Parkour** | Saute tout seul au bord d'un trou. |

### Render

| Module | Ce qu'il fait |
| --- | --- |
| **Mob ESP** | Contour lumineux sur les mobs et joueurs, visible à travers les murs. |
| **Item ESP** | Contour lumineux sur les objets au sol. |
| **True Sight** | Rend visibles les entités invisibles. |
| **Fullbright** | Voit parfaitement dans le noir, sans icône d'effet. |
| **Zoom** | Réduit le champ de vision pour zoomer. |
| **No Weather** | Supprime la pluie et l'orage à l'écran. |
| **Anti Blind** | Retire cécité, nausée et obscurité. |

### World

| Module | Ce qu'il fait |
| --- | --- |
| **Scaffold** | Pose des blocs sous tes pieds pour avancer dans le vide. |
| **Nuker** | Casse les blocs autour de toi, un par un. |
| **Auto Tool** | Prend le meilleur outil pour le bloc visé. |
| **Auto Mine** | Mine en continu le bloc visé. |
| **Chest Stealer** | Ouvre un coffre et tout passe dans ton inventaire. |

### Misc

| Module | Ce qu'il fait |
| --- | --- |
| **Auto Eat** | Mange tout seul quand tu as faim. |
| **Auto Fish** | Pêche toute seule avec la canne en main. |
| **Inventory Cleaner** | Jette chair putréfiée, œil d'araignée, patate toxique et os. |
| **Anti AFK** | Petit saut et coup de bras régulier contre l'inactivité. |
| **Auto Respawn** | Réapparais directement à ta mort. |
| **Panic** | Désactive tous les autres modules d'un coup. |

---

## Prévu

- Chest ESP, Storage ESP, X-Ray, Tracers, Nametags, Chams, Trajectories, Freecam
- Panneau de réglages par module (curseurs, cases à cocher)
- Barre de recherche, keybinds, profils de configuration
- Fast Place, Fast Break, No Slow, Timer

---

## Compiler soi-même

Le dépôt contient un workflow GitHub Actions : à chaque push, il compile le mod et publie le `.jar` dans l'onglet **Actions**, section **Artifacts**.

En local : Java 21 et Gradle 9.2, puis `gradle build`. Le `.jar` est dans `build/libs/`.

---

## Avertissement

Ce mod est fait pour jouer **en solo**. Sur un serveur multijoueur, la plupart des modules sont interdits par le règlement et détectés par les anti-triche, ce qui peut mener à un bannissement. Tu es responsable de l'endroit où tu l'utilises.

Minixx Client n'est affilié ni à Mojang ni à Microsoft.
