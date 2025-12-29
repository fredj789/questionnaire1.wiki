Ce projet est un quiz interactif en ligne de commande écrit en Python. Il permet de poser des questions à choix multiples à l'utilisateur, de vérifier les réponses et de calculer un score final.

### Fonctionnalités

Pose des questions à choix multiples.

Vérifie si la réponse saisie par l'utilisateur est correcte.

Gestion des erreurs : s'assure que l'utilisateur entre un nombre valide correspondant à une option.

Affiche le score final à la fin du questionnaire.

Permet de facilement ajouter de nouvelles questions.

Structure du code

demander_reponse_numerique_utlisateur(min, max) : Demande à l'utilisateur un nombre entre min et max et gère les erreurs de saisie.

poser_question(question) : Affiche la question et ses choix, demande la réponse de l'utilisateur, indique si elle est correcte.

lancer_questionnaire(questionnaire) : Parcourt toutes les questions du questionnaire et affiche le score final.