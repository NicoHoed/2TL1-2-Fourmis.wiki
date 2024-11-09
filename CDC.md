# Cahier des charges

### 1. Présentation du client

Dr. Entomologia est une entomologiste passionnée par le comportement des colonies de fourmis.

### 2. Présentation du projet

Dr. Entomologia souhaiterait disposer d’un programme pour analyser et mieux comprendre les dynamiques sociales et comportementales des colonies de fourmis, notamment la recherche de nourriture, la communication par phéromones et la réaction aux menaces. Ce programme permettrait d'analyser le comportement des fourmis à long terme sans avoir à élever des colonies, ce qui représente un gain de temps considérable pour le client. Le programme serait codé en Python avec une interface graphique simple.

### 3. Intervenants

- **Client** : Dr. Entomologia
- **Prestataires** : Nicolas Hoedenaeken, Pierre-Alexandre Hausman et Edward Gay (développeurs dans le cadre du cours de développement informatique 2)

### 4. Cible / Utilisateurs

Le produit est destiné au Dr. Entomologia, ainsi qu’à ses collègues chercheurs et étudiants en entomologie.

### 5. Exigences fonctionnelles

- **Gestion des classes de fourmis** : Différents types de fourmis (reine, ouvrières, soldats, larves) avec des rôles distincts et changement de rôle selon les besoins.
- **Conditions initiales de la colonie** : Un fichier de configuration permet de modifier les paramètres concernant la nourriture, les naissances de fourmis, l'efficacité des soldats et le taux d'expansion du nid.
- **Modélisation des phéromones** : Il existe deux types d’émission et de détection de phéromones : pour la nourriture et pour les dangers, ainsi que le nid. Les phéromones sont utilisées par les fourmis pour trouver la nourriture et prévenir des potentiels dangers. Les phéromones se dissipent progressivement.
- **Recherche de nourriture** : Exploration aléatoire des ouvrières, formation de pistes de phéromones et transport de la nourriture vers le nid. Le taux de nourriture est défini dans le fichier de configuration.
- **Gestion du nid** : Capacité de stockage de nourriture et expansion en fonction des ressources disponibles.
- **Réaction aux menaces** : Modélisation de prédateurs et d'événements naturels. Les prédateurs et leur fréquence d'apparition sont définis par l'utilisateur dans un fichier JSON. En cas d'apparition d’une menace, les soldats de la colonie la combattent. La colonie risque l'extinction si les soldats ne parviennent pas à la défendre.
- **Gestion des ressources de nourriture** : Quantité variable, renouvellement et compétition pour les ressources avec d'autres colonies.

### 6. Interface utilisateur

L'interface sera représentée par une carte visuelle simple montrant le nid, les pistes de phéromones et les sources de nourriture. Le déplacement des fourmis sera visible en temps réel. Une série de statistiques sera également disponible, montrant le nombre de fourmis, la quantité de nourriture, etc., à la fin de la simulation.

### 7. Exigences non fonctionnelles

Le programme devra gérer plusieurs centaines de fourmis sans ralentissement notable. Le code devra être structuré afin de permettre des améliorations futures. Les cas limites, tels que l’absence de nourriture ou la surpopulation, devront également être gérés.

### 8. Contraintes techniques

Le code devra être écrit en Python 3.x avec une interface graphique. Aucune animation avancée ne sera nécessaire, et le programme devra fonctionner sur Windows ou Linux sans dépendre d’internet.

### 9. Enveloppe budgétaire

Le client et les prestataires se sont mis d'accord sur un budget correspondant à 200 heures de développement, au tarif de 100 euros de l'heure.

### 10. Critères de succès

Toutes les fonctionnalités doivent fonctionner correctement. Le programme doit être stable et capable de gérer les cas particuliers. L’interface doit être claire et intuitive pour faciliter l’observation.

### 11. Planification

Le projet est prévu sur une période de trois mois, avec des itérations. Chaque itération montrera l’état d’avancement du projet. Chaque semaine, le client pourra donner son avis sur le projet et suggérer des modifications ou des améliorations.

### 12. MVP

La première itération consistera en une interface graphique simple montrant les attaques de prédateurs et les données de la colonie (nombre total de fourmis, répartition par type, quantité de nourriture, niveau de développement de la colonie).

Des illustrations simples indiqueront également la taille du nid de la colonie.
### 13. Chatbot

https://chatgpt.com/share/671278d6-1c10-8011-9ced-d7d4023d883f