# 🐚 Minishell - As beautiful as a shell

> *"Créer son propre shell, c'est comprendre comment le système d'exploitation donne vie aux programmes."*

**Minishell** est un projet emblématique du cursus de l'**École 42**. L'objectif est de recréer un interpréteur de commandes (shell) fonctionnel en langage C, inspiré du comportement de **Bash**. Ce projet constitue une immersion profonde dans la programmation système sous UNIX, avec un focus particulier sur la gestion des **processus**, la **communication inter-processus (IPC)** via les **pipes**, et la manipulation des **descripteurs de fichiers**.

---

## 🎯 Objectifs pédagogiques & Focus technique

Au-delà du parsing des commandes et de la gestion des signaux, le cœur technique de ce projet repose sur la compréhension fine de l'exécution au niveau du noyau :

### 1. Gestion du cycle de vie des processus (`fork`, `execve`, `waitpid`)
Chaque commande externe exécutée dans un shell implique la création d'un environnement isolé :
* **Duplication (`fork`) :** Création d'un processus enfant qui hérite de l'environnement et des descripteurs de fichiers du processus parent (le shell).
* **Recouvrement (`execve`) :** Remplacement de l'image mémoire du processus enfant par le binaire de la commande recherchée dans la variable `$PATH`.
* **Synchronisation (`waitpid`) :** Gestion de l'attente du processus parent pour éviter les processus zombies, récupération précise des statuts de sortie (`$?`) et gestion des interruptions par signaux (`SIGINT`, `SIGQUIT`).

### 2. Communication inter-processus et redirections (`pipe`, `dup2`)
La gestion des pipelines (ex: `cmd1 | cmd2 | cmd3`) et des redirections (`<`, `>`, `<<`, `>>`) repose sur la manipulation directe de la table des descripteurs de fichiers du processus :
* **Création de canaux (`pipe`) :** Allocation d'un tampon noyau unidirectionnel reliant l'entrée et la sortie de deux processus distincts.
* **Redirection des flux (`dup2`) :** Redirection de la sortie standard (`STDOUT_FILENO`) d'un processus vers l'extrémité d'écriture du pipe, et de l'entrée standard (`STDIN_FILENO`) du processus suivant vers l'extrémité de lecture.
* **Gestion rigoureuse des fuites de FD :** Fermeture systématique des extrémités inutilisées des pipes dans le parent et les enfants afin d'éviter tout blocage (*deadlock*) lors de l'attente de l'EOF (*End Of File*).

---

## ✨ Fonctionnalités implémentées

* **Invite de commande interactive :** Affichage d'un prompt dynamique et gestion de l'historique via la bibliothèque `readline`.
* **Parsing & Lexing :** Gestion des quotes simples (`'`) et doubles (`"`), tokenization, et expansion des variables d'environnement (`$VAR`, `$?`).
* **Redirections :**
  * `<` : Redirection de l'entrée standard.
  * `>` : Redirection de la sortie standard (création/écrasement).
  * `>>` : Redirection de la sortie standard en mode ajout (*append*).
  * `<<` : Gestion du *Here-document* avec délimiteur.
* **Pipes (`|`) :** Enchaînement illimité de commandes avec exécution concurrente des processus.
* **Commandes internes (Built-ins) :**
  * `echo` (avec l'option `-n`)
  * `cd` (chemins relatifs, absolus, `-`, `~`)
  * `pwd`
  * `export`
  * `unset`
  * `env`
  * `exit` (avec gestion des codes de retour)
* **Signaux :** Comportement fidèle à Bash en mode interactif et lors de l'exécution de processus enfants (`Ctrl-C`, `Ctrl-D`, `Ctrl-\`).

---

## 🏗️ Architecture du projet

```text
minishell/
├── includes/       # Fichiers d'en-tête (.h) et structures de données (AST / listes chaînées)
├── libft/          # Bibliothèque C personnelle
├── srcs/
│   ├── lexer/      # Découpage de l'entrée utilisateur en tokens
│   ├── parser/     # Analyse syntaxique et construction des commandes
│   ├── expander/   # Gestion des variables d'environnement et des quotes
│   ├── builtins/   # Implémentation des commandes internes
│   ├── exec/       # Gestion des forks, pipes, redirections et execve
│   └── signals/    # Configuration des gestionnaires de signaux (sigaction)
└── Makefile        # Compilation du projet
