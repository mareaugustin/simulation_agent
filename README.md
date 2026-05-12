# Simulation Proies / Prédateurs / Chasseurs - NetLogo

Une simulation à base d'agents modélisant un écosystème équilibré
avec trois espèces : des proies (Leuks), des prédateurs (Boukis)
et des chasseurs.

---

## Table des Matières

- [Prérequis](#prérequis)
- [Installation de NetLogo](#installation-de-netlogo)
- [Télécharger le projet](#télécharger-le-projet)
- [Lancer la simulation](#lancer-la-simulation)
- [Description des paramètres](#description-des-paramètres)
- [Description des espèces](#description-des-espèces)
- [Mécanismes d'équilibre](#mécanismes-déquilibre)

---

## Prérequis

La seule chose dont tu as besoin est **NetLogo 7.0.4**.
C'est tout !

---

## Installation de NetLogo

### Sur Linux Ubuntu

#### 1. Vérifier Java (requis pour NetLogo)

Ouvre un terminal (Ctrl+Alt+T) et tape :

```bash
java -version
```

Si Java n'est pas installé :

```bash
sudo apt update
sudo apt install default-jdk -y
```

#### 2. Télécharger NetLogo

```bash
cd ~/Downloads
wget https://ccl.northwestern.edu/netlogo/7.0.4/NetLogo-7.0.4-64.tgz
```

#### 3. Extraire et installer

```bash
tar -xzf NetLogo-7.0.4-64.tgz
mv NetLogo\ 7.0.4 ~/NetLogo
```

#### 4. Lancer NetLogo

```bash
cd ~/NetLogo
./NetLogo
```

---

### Sur Windows

```
1. Va sur https://ccl.northwestern.edu/netlogo/7.0.4/
2. Télécharge "NetLogo 7.0.4 Windows"
3. Double-clique sur le fichier .exe téléchargé
4. Suis les instructions d'installation
5. Ouvre NetLogo depuis le bureau
```

### Sur Mac

```
1. Va sur https://ccl.northwestern.edu/netlogo/7.0.4/
2. Télécharge "NetLogo 6.3.0 Mac"
3. Double-clique sur le fichier .dmg téléchargé
4. Glisse NetLogo dans ton dossier Applications
5. Ouvre NetLogo depuis les Applications
```

---

## Télécharger le projet

### Option 1 : Avec Git

```bash
git clone https://github.com/mareaugustin/simulation_agent.git
```

### Option 2 : Sans Git

```
1. Va sur la page GitHub du projet
2. Clique sur le bouton vert "Code"
3. Clique sur "Download ZIP"
4. Extrais le ZIP sur ton ordinateur
```

---

## Lancer la simulation

> C'est LA partie la plus importante.
> C'est vraiment simple, suis juste ces étapes :

### Étape 1 : Ouvrir le fichier

```
Double-clique sur le fichier :
→ proies_predateurs_chasseurs.nlogo

OU

Ouvre NetLogo → File → Open
→ navigue vers le fichier
→ clique Open
```

### Étape 2 : La simulation est prête !

```
Tout est déjà là, tu n'as rien à configurer :
Le code est chargé
Les boutons sont là
Les sliders sont là
Le graphique est là
Les moniteurs sont là
```

### Étape 3 : Lancer

```
1. Clique sur "Initialiser"
   → Les agents apparaissent dans la zone graphique
   → Tu vois des moutons rouges, loups noirs, personnes bleues

2. Clique sur "Lancer"
   → La simulation démarre
   → Le graphique se trace en temps réel

3. Clique sur "Lancer" à nouveau pour arrêter
```

### Ce que tu dois voir

```
Dans la zone de simulation :
Moutons rouges  → ce sont les Leuks (proies)
Loups noirs     → ce sont les Boukis (prédateurs)
Personnes bleues → ce sont les Chasseurs
Vert / Blanc    → l'herbe (présente / consommée)

Dans le graphique :
Courbe rouge  → population des Leuks
Courbe noire  → population des Boukis
Courbe bleue  → population des Chasseurs

Dans les moniteurs :
[ Leuks: XX ]  [ Boukis: XX ]  [ Chasseurs: XX ]
```

---

## Description des Paramètres

Tu peux modifier ces sliders pour expérimenter :

| Paramètre | Rôle | Valeur conseillée |
|---|---|---|
| `initial-leuks` | Nombre de leuks au démarrage | 100 |
| `initial-boukis` | Nombre de boukis au démarrage | 30 |
| `initial-chasseurs` | Nombre de chasseurs au démarrage | 10 |
| `taux-naiss-leuks` | Probabilité de reproduction des leuks | 4 |
| `taux-naiss-boukis` | Probabilité de reproduction des boukis | 4 |
| `taux-naiss-chasseurs` | Probabilité de reproduction des chasseurs | 5 |
| `energy-conso-herb` | Énergie gagnée en mangeant l'herbe | 4 |
| `energy-conso-leuks` | Énergie gagnée en mangeant un leuk | 20 |
| `energy-conso-boukis` | Énergie gagnée en tuant un bouki | 30 |
| `herbe-temps-repouss` | Temps avant que l'herbe repousse | 30 |
| `seuil-boukis` | Seuil déclenchant la reproduction des chasseurs | 20 |
| `seuil-leuks` | Seuil de protection des leuks | 30 |
| `seuil-protection-boukis` | Seuil de protection des boukis | 5 |

> **Conseil** : Change un seul slider à la fois
> et observe l'effet sur le graphique !

---

## Description des Espèces

```
HERBE (cases vertes/blanches)
   → Pousse sur le sol
   → Mangée par les Leuks → devient blanche
   → Repousse automatiquement après un certain temps

LEUKS (rouge) - les proies
   → Se déplacent aléatoirement
   → Mangent l'herbe pour survivre
   → Se reproduisent selon taux-naiss-leuks
   → Meurent si énergie = 0 ou mangés par un bouki
   → Protégés si leur nombre < seuil-leuks

BOUKIS (noir) - les prédateurs
   → Se déplacent aléatoirement
   → Chassent les leuks pour survivre
   → Se reproduisent selon taux-naiss-boukis
   → Meurent si énergie = 0 ou chassés par un chasseur
   → Protégés si leur nombre < seuil-protection-boukis

CHASSEURS (bleu) - les régulateurs
   → Se dirigent vers le bouki le plus proche
   → Chassent les boukis pour survivre
   → Mangent l'herbe si les boukis sont trop rares
   → Se reproduisent UNIQUEMENT si boukis > seuil-boukis
   → Ne chassent pas si boukis < seuil-protection-boukis
```

---

## Mécanismes d'Équilibre

Le système est **toujours équilibré** grâce à 5 mécanismes :

```
MÉCANISME 1 : Protection des Leuks
→ Si leuks trop peu → ils reçoivent de l'énergie bonus
→ Ils ne peuvent pas disparaître

MÉCANISME 2 : Protection des Boukis
→ Si boukis trop peu → ils reçoivent de l'énergie bonus
→ Ils ne peuvent pas disparaître

MÉCANISME 3 : Boukis respectent les Leuks
→ Si leuks trop peu → boukis arrêtent de chasser
→ Les leuks ont le temps de se reproduire

MÉCANISME 4 : Chasseurs respectent les Boukis
→ Si boukis trop peu → chasseurs arrêtent de chasser
→ Les boukis ont le temps de se reproduire

MÉCANISME 5 : Survie des Chasseurs
→ Si pas de boukis → chasseurs mangent l'herbe
→ Les chasseurs ne meurent pas de faim
```

### Résultat

```
Aucune espèce ne disparaît jamais complètement.
Le système oscille mais reste toujours en vie.
```

---

## Développé avec

- [NetLogo 7.0.4](https://ccl.northwestern.edu/netlogo/)
- Ubuntu Linux

---

## Auteurs

**[MiLLOGOG Maré Augustin & OUEDRAOGO Abdoul Koudous]**
Projet de Modélisation à Base d'Agents