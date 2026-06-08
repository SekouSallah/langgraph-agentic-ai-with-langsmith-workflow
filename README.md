# langgraph-agentic-ai

Petit projet d'exemple autour de **LangGraph**, **LangChain** et **Ollama**.

Le dépôt contient un agent simple configuré pour fonctionner avec `langgraph-cli` et une variable d'environnement LangSmith pour le suivi des exécutions.

## Aperçu

![LangSmith dev](images/langgsmith-1.png)

## Objectif du projet

Ce projet illustre une architecture minimale d'agent outillé :

- un modèle local via `ChatOllama`
- un outil LangChain (`rag_search_opt`)
- une configuration LangGraph déclarée dans `langgraph.json`
- un fichier `.env` chargé automatiquement par le runtime

L'agent actuel est orienté vers l'analyse de texte. L'outil `rag_search_opt` renvoie pour l'instant une réponse statique, ce qui en fait une base de travail pour brancher ensuite une vraie recherche RAG.

## Structure

- `agent_simple.py` : définition de l'agent LangChain/LangGraph
- `langgraph.json` : configuration du graphe et du chargement des variables d'environnement
- `main.py` : point d'entrée Python minimal
- `.env` : configuration locale, notamment `LANGSMITH_API_KEY`
- `images/` : capture d'écran associée au projet

## Prérequis

- Python `>=3.14`
- `uv`
- Ollama installé et en cours d'exécution
- Un compte LangSmith si vous voulez tracer les runs

Le modèle configuré dans le code est `llama3.2:latest`. Il doit donc être disponible localement dans Ollama.

## Installation

1. Installer les dépendances :

   ```bash
   uv sync
   ```

2. Vérifier que le modèle Ollama existe localement :

   ```bash
   ollama pull llama3.2
   ```

## Configuration

Le projet charge un fichier `.env` à la racine du dépôt.

Variable attendue :

- `LANGSMITH_API_KEY`

Ce fichier sert à activer le suivi LangSmith. La clé ne doit pas être committée dans le dépôt.

## Lancement

Le graphe exposé au runtime est défini dans `langgraph.json` :

```json
{
  "graphs": {
    "agent_simple": "./agent_simple.py:agent"
  }
}
```

Pour démarrer l'agent en mode développement :

```bash
uv run langgraph dev
```

Le serveur LangGraph chargera alors `agent_simple.py` et exposera le graphe `agent_simple`.

## Fonctionnement de l'agent

L'agent est construit avec :

- `ChatOllama(model="llama3.2:latest", temperature=0)`
- un outil `rag_search_opt(query: str) -> str`
- un `system_prompt` en français qui demande de s'appuyer sur l'outil pour répondre

Aujourd'hui, `rag_search_opt` renvoie un contenu statique :

- le personnage principal est Jack
- il découvre un ancien artefact magique

Autrement dit, l'agent est prêt pour être relié à une vraie source documentaire, mais le pipeline RAG n'est pas encore implémenté.

## Évolutions possibles

- remplacer la réponse statique par une vraie recherche documentaire
- brancher une base de connaissances locale ou distante
- ajouter un script d'exécution ou un notebook de démonstration
- enrichir le prompt système et les outils disponibles
