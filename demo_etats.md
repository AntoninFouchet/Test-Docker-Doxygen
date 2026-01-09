États du Client de Test {#client_states}

Ce diagramme décrit le cycle de vie de la session dans le fichier test_client.py.

@startuml
' Style Pro (Noir et Blanc propre)
skinparam backgroundColor white
skinparam state {
BackgroundColor White
BorderColor Black
ArrowColor Black
}

title Cycle de Vie du Client MCP

[*] --> Deconnecté : Démarrage script

state "Négociation Stdio" as Handshake
Deconnecté --> Handshake : stdio_client() lancé

state "Session Active" as Session {

state "Initialisation" as Init
Handshake --> Init : ClientSession() créée

state "Prêt (Idle)" as Idle
Init --> Idle : session.initialize() terminé

state "Appel Outil (RPC)" as Tool {
state "Envoi Requête" as Req
state "Attente Serveur" as Wait

 Idle --> Req : call_tool('lister_fichiers')
 Req --> Wait : JSON-RPC envoyé
 Wait --> Idle : Résultat reçu


}
}

Session --> Deconnecté : Sortie du bloc 'async with'
Deconnecté --> [*] : Fin du programme

@enduml