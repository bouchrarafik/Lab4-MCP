TP4 — Model Context Protocol (MCP)  
Université : ENSET Mohammedia  
Module : Systèmes Multi-Agents et Intelligence Artificielle Distribuée  
Encadré par : Sara Retal  
Réalisé par : Bouchra Rafik  

---

## 1. Introduction

Dans ce TP, nous avons étudié le Model Context Protocol (MCP), un protocole permettant de connecter un modèle de langage (LLM) à des outils, ressources et services externes.

L'objectif principal est de comprendre comment un agent intelligent peut utiliser automatiquement des fonctions externes afin d'améliorer la qualité de ses réponses.

---

## 2. Objectifs du TP

- Comprendre le fonctionnement du protocole MCP  
- Créer un serveur MCP local  
- Utiliser un agent LangChain connecté à MCP  
- Tester un serveur MCP Time  
- Mettre en place un serveur MCP HTTP  
- Connecter un agent à un serveur distant  

---

## 3. Structure du projet

| Fichier | Description |
|---|---|
| mcp_local_server.py | Serveur MCP local (stdio) |
| agentMCP.py | Agent MCP local |
| agentMCPTime.py | Agent Time Server |
| mcp_http_server.py | Serveur MCP HTTP |
| agentMCPDistant.py | Agent MCP distant |

---

## 4. Agent MCP Local

Dans cette partie, l’agent se connecte à un serveur MCP local.

Le serveur expose des tools et ressources que l’agent peut utiliser automatiquement.

L’agent utilise notamment le tool `explain_mcp` pour expliquer le protocole MCP.

Résultat obtenu :

![Figure 1](images/1.png)

---

## 5. MCP Time Server

Cette partie utilise un serveur MCP spécialisé dans la gestion du temps.

L’agent peut interroger le serveur pour obtenir l’heure dans différents pays.

Dans notre test, il affiche correctement l’heure au Japon.

Résultat obtenu :

![Figure 2](images/2.png)

---

## 6. Serveur MCP HTTP

Dans cette étape, nous lançons un serveur MCP en mode HTTP streaming.

Ce serveur permet à des agents distants d’accéder aux tools via réseau.

Le serveur démarre sur :

http://127.0.0.1:8000

Résultat obtenu :

![Figure 3](images/3.png)

---

## 7. Agent MCP Distant

Dans cette dernière partie, l’agent se connecte au serveur HTTP distant.

Le serveur expose deux tools :

- search_flights  
- get_flight_price  

L’agent interroge le serveur pour trouver des vols entre Rabat et Agadir.

Résultat obtenu :

![Figure 4](images/4.png)

---

## 8. Difficultés rencontrées

- Problèmes d’environnement virtuel Python  
- Port 8000 déjà utilisé  
- Erreurs Windows (WinError 2)  
- Configuration MCP HTTP  
- Installation des dépendances LangChain / MCP  

Après correction, toutes les parties du TP ont fonctionné correctement.

---

## 9. Conclusion

Ce TP nous a permis de comprendre le Model Context Protocol (MCP) et son intégration avec LangChain et Ollama.

Nous avons appris à :
- créer un serveur MCP local  
- utiliser un agent MCP  
- connecter un serveur HTTP  
- exploiter des tools automatiquement  

Le MCP permet d’enrichir les modèles de langage en leur donnant accès à des outils externes.