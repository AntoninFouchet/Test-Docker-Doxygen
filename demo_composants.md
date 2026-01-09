Architecture des Composants {#arch_system}

Vue globale des briques logicielles.

@startuml
skinparam componentStyle uml2
skinparam backgroundColor white

package "Front-End" {
[CLI User] as CLI
}

package "Core Python" {
[Agent Principal] as Main
[Gestionnaire de Tâches] as TaskMgr
}

package "Performance C++" {
[Moteur A*] as CPP
[Mémoire Vectorielle] as VectorDB
}

cloud "Services Externes" {
[Serveur MCP] as MCP
[Ollama (LLM)] as LLM
}

CLI --> Main : Commandes
Main --> TaskMgr : Délègue
TaskMgr --> MCP : Outils Fichiers
TaskMgr --> LLM : Inférence
Main ..> CPP : Appels natifs (ctypes)
CPP --> VectorDB : Stockage
@enduml