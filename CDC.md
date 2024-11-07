# Cahier des charges

### 1. Présentation du client

Dr Entomologia est une entomologiste passionnée par le comportement des colonies de fourmis.

### 2. Présentation du projet

Dr Entomologia souhaiterait disposer d’un programme pour analyser et mieux comprendre les dynamiques sociales et comportementales des colonies de fourmis, notamment la recherche de nourriture, la communication par phéromones et la réaction aux menaces. Le programme permet donc d'analyser le comportement de fourmis a long terme et évite d'élever des colonies. Ce qui est un gain de temps considérable pour le client Le programme serait codé en Python avec une interface graphique simple.

### 3. Intervenants

- **Client** : Dr Entomologia
- **Prestataires** : Nicolas Hoedenaeken, Pierre-Alexandre Hausman, et Edward Gay (développeurs au sein du cours de développement informatique 2)

### 4. Cible / Utilisateurs

Le produit est destiné au Dr Entomologia, ses collègues chercheurs et ses étudiants en entomologie.

### 5. Exigences fonctionnelles

- **Gestion des Classes de Fourmis** : Différents types de fourmis (reine, ouvrières, soldats, larves) avec des rôles distincts. Changement de rôle selon les besoins.
- **Modélisation des Phéromones** : Émission et détection de phéromones pour la nourriture, les dangers et le nid. Dissipation progressive des phéromones.
- **Recherche de Nourriture** : Exploration aléatoire des ouvrières, formation de pistes de phéromones, transport de la nourriture vers le nid.
- **Gestion du Nid** : Capacité de stockage de nourriture et expansion en fonction des ressources.
- **Réaction aux Menaces** : Modélisation de prédateurs et d'événements naturels. Défense collective des soldats. Les menaces seront données par le client sous forme d'un fichier JSON.
- **Gestion des Ressources de Nourriture** : Quantité variable, renouvellement et compétition pour les ressources avec d'autres colonies.

### 6. Interface utilisateur

Il sera représenté comme une carte visuelle simple montrant le nid, les pistes de phéromones et les sources de nourriture. Le déplacement des fourmis sera vu en temps réel. Une série de statistiques sera également disponible montrant le nombre de fourmis, la quantité de nourriture, etc. Disponibles en fin de simulation.

### 7. Exigences non-fonctionnelles

Au niveau de la performance, plusieurs centaines de fourmis devront être gérées sans ralentissement. Le code devra être structuré afin de permettre des améliorations futures. Les cas limites, comme l’absence de nourriture ou la surpopulation, devront également être gérés.

### 8. Contraintes techniques

Le code devra être écrit en Python 3.x avec une interface graphique. Aucune animation avancée ne sera nécessaire et le programme pourra fonctionner sur Windows ou Linux sans devoir dépendre d’internet.

### 9. Enveloppe budgétaire

Le client et les prestataires se sont mit d'accord sur un budget correspondant à 200 heures de développement à 100 euros/heures

### 10. Critères de succès

Toutes les fonctionnalités doivent fonctionner correctement. Le programme doit être stable et doit gérer les cas particuliers. L’interface doit être claire et intuitive pour l’observation.

### 11. Planification

Le projet est prévu sur une période de 3 mois, par itérations. Les itérations montreront l’état d’avancement du projet.

### 12. MVP

La première itération consistera en une interface graphique simple montrant les attaques de prédateurs et les données de la colonnie(nombre de fourmi, nbr de fourmi de chaque type, quantité de nourriture, niveau de la colonnie).

### 13. Chatbot

https://chatgpt.com/share/671278d6-1c10-8011-9ced-d7d4023d883f