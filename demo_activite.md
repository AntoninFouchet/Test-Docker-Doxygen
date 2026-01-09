Flux Logique de l'Agent {#agent_flow}

Ce diagramme détaille l'algorithme d'exécution dans agent_simple.py.

@startuml
' Style Pro
skinparam backgroundColor white
skinparam activity {
BackgroundColor White
BorderColor Black
ArrowColor Black
}

start
:Définir le modèle (qwen2.5-coder:1.5b);
:Charger le code à vérifier (String Python);

partition "Bloc Try / Except" {
:Préparer le Prompt Système;
note right
"Tu es un expert Senior..."
end note

:Préparer le Prompt Utilisateur;
note right
Contient le code_a_verifier
end note

:Appeler ollama.chat();
note right
Appel synchrone (bloquant)
vers le serveur local
end note

if (Serveur Ollama répond ?) then (Oui)
:Récupérer l'objet JSON;
:Extraire ['message']['content'];
:Afficher "Analyse de l'IA";
:Afficher le résultat;
else (Non - Exception Levée)
:Capturer l'Exception (e);
:Afficher "Erreur : Assure-toi que Ollama tourne";
:Afficher le détail de l'erreur;
endif
}

stop
@enduml