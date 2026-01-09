Ce diagramme montre comment le client interagit avec l'architecture hybride.

@startuml
skinparam handwritten false
skinparam backgroundColor #EEEBDC
skinparam shadowing true
skinparam roundcorner 10


actor "Développeur" as Dev
participant "Client Python" as Client
participant "Agent Principal" as Agent
database "Mémoire (C++)" as Memoire
participant "Ollama (LLM)" as AI

Dev -> Client : run(analyse_code)
activate Client

Client -> Agent : Envoyer Code
activate Agent

Note right of Agent : L'agent décide\nde la stratégie

Agent -> Memoire : get_context(code_hash)
activate Memoire
Memoire --> Agent : Contexte Historique
deactivate Memoire

Agent -> AI : Prompt(Code + Contexte)
activate AI
AI --> Agent : "Faille XSS détectée"
deactivate AI

Agent -> Client : Rapport JSON
deactivate Agent

Client -> Dev : Afficher le résultat
deactivate Client
@enduml