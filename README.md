# Projet_IA_Mixte

Ce projet est un exemple d'environnement de développement mixte combinant du Python, du C et du C++, avec une intégration de serveurs MCP (Model Context Protocol), d'agents d'IA locaux et de génération de documentation automatique via Doxygen.

## 🚀 Fonctionnalités

- **Agent IA Local** : Un agent Python (`agent_simple.py`) qui utilise Ollama pour analyser du code source et détecter des bugs.
- **Serveur MCP** : Un serveur FastMCP (`mon_serveur_mcp.py`) permettant aux agents d'explorer le système de fichiers (lister et lire des fichiers).
- **Code Multi-langage** : Présence de fichiers C (`C_simule.c`) et C++ (`CPP_simule.hpp`) pour démontrer la gestion de projets polyglottes.
- **Documentation Automatique** : Configuration Doxygen prête à l'emploi pour générer une documentation technique complète.
- **Conteneurisation** : Dockerfile inclus pour un déploiement simplifié.

## 📁 Structure du Projet

- `agent_simple.py` : Agent utilisant Ollama (modèle `qwen2.5-coder:1.5b`).
- `mon_serveur_mcp.py` : Serveur MCP exposant des outils de lecture de fichiers.
- `test_client.py` : Client de test pour valider le bon fonctionnement du serveur MCP.
- `C_simule.c` & `CPP_simule.hpp` : Exemples de code source documentés.
- `Dockerfile` : Configuration Docker pour le projet.
- `Doxyfile` : Configuration de la documentation Doxygen.
- `docs/` : Répertoire contenant la documentation générée (HTML).

## 🛠 Installation et Utilisation

### Prérequis

- Python 3.11+
- [Ollama](https://ollama.com/) (pour l'agent IA)
- Docker (optionnel)
- Doxygen (pour la génération de doc)

### Installation des dépendances

```bash
pip install mcp ollama
```

### Exécution du serveur MCP

```bash
python mon_serveur_mcp.py
```

### Lancement des tests client

```bash
python test_client.py
```

### Utilisation avec Docker

Pour construire et lancer le conteneur :

```bash
docker build -t projet-ia-mixte .
docker run projet-ia-mixte
```

## 📚 Documentation

La documentation est générée par Doxygen. Pour la mettre à jour, lancez :

```bash
doxygen Doxyfile
```

Le point d'entrée de la documentation HTML se trouve dans `docs/html/index.html`.

## 📝 Auteur

- Antonin (2026)
