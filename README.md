# 🐑🐺👤 Simulation Proies / Prédateurs / Chasseurs - NetLogo

Une simulation à base d'agents modélisant un écosystème équilibré
avec trois espèces : des proies (Leuks), des prédateurs (Boukis)
et des chasseurs.

---

## Table des Matières

- [Prérequis](#prérequis)
- [Installation de NetLogo](#installation-de-netlogo)
- [Cloner le projet](#cloner-le-projet)
- [Ouvrir le projet dans NetLogo](#ouvrir-le-projet-dans-netlogo)
- [Créer l'interface](#créer-linterface)
- [Lancer la simulation](#lancer-la-simulation)
- [Description des paramètres](#description-des-paramètres)
- [Description des espèces](#description-des-espèces)

---

## Prérequis

- Système : **Linux Ubuntu** (ou Windows/Mac)
- **Java** installé
- **NetLogo 7.0.4**
- **Git** installé

---

## Installation de NetLogo

### 1. Vérifier Java

Ouvre un terminal et tape :

```bash
java -version
```

Si Java n'est pas installé :

```bash
sudo apt update
sudo apt install default-jdk -y
```

### 2. Télécharger NetLogo

```bash
cd ~/Downloads
wget https://ccl.northwestern.edu/netlogo/7.0.4/NetLogo-7.0.4-64.tgz
```

### 3. Extraire et installer

```bash
tar -xzf NetLogo-7.0.4-64.tgz
mv NetLogo\ 7.0.4 ~/NetLogo
```

### 4. Lancer NetLogo

```bash
cd ~/NetLogo
./netlogo-gui.sh
```

---

## 📥 Cloner le projet

### 1. Vérifier que Git est installé

```bash
git --version
```

Si Git n'est pas installé :

```bash
sudo apt install git -y
```

### 2. Cloner le dépôt

```bash
cd ~
git clone https://github.com/mareaugustin/simulation_agent.git
```

---

## Ouvrir le projet dans NetLogo

1. Lance NetLogo :
```bash
cd ~/NetLogo
./NetLogo
```

2. Dans NetLogo :
```
File → Open → navigue vers ton dossier cloné
→ sélectionne : proies_predateurs_chasseurs.nlogo
→ clique Open
```

---

## Créer l'Interface

> **IMPORTANT** : L'interface doit être créée manuellement.
> Suis ces étapes dans l'ordre.

---

### Étape 1 — Créer les Sliders

Dans l'onglet **Interface** :
**Clic-droit** dans la zone blanche → **Slider**

Crée ces **11 sliders** dans l'ordre :

| Variable globale | Min | Max | Valeur par défaut |
|---|---|---|---|
| `initial-leuks` | 0 | 250 | 100 |
| `initial-boukis` | 0 | 100 | 30 |
| `initial-chasseurs` | 0 | 50 | 10 |
| `taux-naiss-leuks` | 0 | 20 | 4 |
| `taux-naiss-boukis` | 0 | 20 | 4 |
| `taux-naiss-chasseurs` | 0 | 20 | 5 |
| `energy-conso-herb` | 0 | 50 | 4 |
| `energy-conso-leuks` | 0 | 100 | 20 |
| `energy-conso-boukis` | 0 | 50 | 30 |
| `herbe-temps-repouss` | 0 | 100 | 30 |
| `seuil-boukis` | 0 | 100 | 20 |

Pour chaque slider :
```
1. Clic-droit → Slider
2. Remplis "Global variable" avec le nom exact du tableau
3. Remplis Min, Max, Value
4. Clique OK
```

---

### Étape 2 — Créer les Boutons

**Bouton Initialiser :**
```
Clic-droit → Button
Display name  : Initialiser
Commands      : setup
Forever       : NON (décoché)
→ OK
```

**Bouton Lancer :**
```
Clic-droit → Button
Display name  : Lancer
Commands      : go
Forever       : OUI (coché)
→ OK
```

---

### Étape 3 — Créer les Moniteurs

**Clic-droit → Monitor** pour chacun :

| Display name | Reporter |
|---|---|
| `Leuks` | `count leuks` |
| `Boukis` | `count boukis` |
| `Chasseurs` | `count chasseurs` |

---

### Étape 4 — Créer le Graphique

```
Clic-droit → Plot
Name          : Populations
X axis label  : Temps
Y axis label  : Nombre
```

Dans la section **Pens**, ajoute 3 stylos :

| Pen name | Couleur | Update commands |
|---|---|---|
| `leuks` | Rouge 🔴 | `plot count leuks` |
| `boukis` | Noir ⚫ | `plot count boukis` |
| `chasseurs` | Bleu 🔵 | `plot count chasseurs` |

Pour chaque stylo :
```
1. Clique sur + pour ajouter
2. Tape le nom
3. Clique sur le carré de couleur pour choisir
4. Tape la commande dans "Update commands"
```

Clique **OK**

---

### Étape 5 — Vérifier le code

```
1. Clique sur l'onglet "Code"
2. Clique sur le bouton "Check" (en bas à droite)
3. Tu dois voir : "No errors found"
```

---

### Étape 6 — Sauvegarder

```
Ctrl + S
```

---

## Lancer la Simulation

```
1. Clique sur "Initialiser"
   → Tu vois apparaître les agents dans la zone graphique

2. Clique sur "Lancer"
   → La simulation démarre

3. Observe le graphique "Populations"
   → Courbe rouge  : les Leuks (proies)
   → Courbe noire  : les Boukis (prédateurs)
   → Courbe bleue  : les Chasseurs

4. Clique sur "Lancer" à nouveau pour arrêter
```

---

## Description des Paramètres

| Paramètre | Rôle |
|---|---|
| `initial-leuks` | Nombre de leuks au démarrage |
| `initial-boukis` | Nombre de boukis au démarrage |
| `initial-chasseurs` | Nombre de chasseurs au démarrage |
| `taux-naiss-leuks` | Probabilité (%) de reproduction des leuks |
| `taux-naiss-boukis` | Probabilité (%) de reproduction des boukis |
| `taux-naiss-chasseurs` | Probabilité (%) de reproduction des chasseurs |
| `energy-conso-herb` | Énergie gagnée par un leuk en mangeant l'herbe |
| `energy-conso-leuks` | Énergie gagnée par un bouki en mangeant un leuk |
| `energy-conso-boukis` | Énergie gagnée par un chasseur en tuant un bouki |
| `herbe-temps-repouss` | Nombre de ticks avant que l'herbe repousse |
| `seuil-boukis` | Seuil de boukis déclenchant la reproduction des chasseurs |

---

## Description des Espèces

```
HERBE (patches)
   → Pousse sur le sol (vert)
   → Est mangée par les leuks (devient blanc)
   → Repousse après un certain nombre de ticks

LEUKS (rouge) - les proies
   → Se déplacent aléatoirement
   → Mangent l'herbe pour gagner de l'énergie
   → Se reproduisent selon taux-naiss-leuks
   → Meurent si énergie = 0 ou mangés par un bouki

BOUKIS (noir) - les prédateurs
   → Se déplacent aléatoirement
   → Mangent les leuks pour gagner de l'énergie
   → Se reproduisent selon taux-naiss-boukis
   → Meurent si énergie = 0 ou chassés par un chasseur

CHASSEURS (bleu) - les régulateurs
   → Se dirigent vers le bouki le plus proche
   → Tuent les boukis pour gagner de l'énergie
   → Se reproduisent UNIQUEMENT si boukis > seuil-boukis
   → Meurent si énergie = 0
```

---

## ⚖️ Mécanisme d'Équilibre

```
Boukis trop nombreux (> seuil)
        │
        ▼
Chasseurs se reproduisent plus
        │
        ▼
Boukis diminuent
        │
        ▼
Leuks remontent
        │
        ▼
Équilibre rétabli
```

---

## 🛠️ Développé avec

- [NetLogo 7.0.4](https://ccl.northwestern.edu/netlogo/)
- Ubuntu Linux

---

## 👤 Auteur

**[MiLLOGOG Maré Augustin & OUEDRAOGO Abdoul Koudous]**
Projet de Modélisation à Base d'Agents