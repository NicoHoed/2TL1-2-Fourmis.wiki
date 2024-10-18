# Cahier des charges

### 1. Présentation du client

Dr Entomologia est une entomologiste passionnée par le comportement des colonies de fourmis.

### 2. Présentation du projet

Dr Entomologia souhaiterait disposer d’un programme pour analyser et mieux comprendre les dynamiques sociales et comportementales des colonies de fourmis, notamment la recherche de nourriture, la communication par phéromones et la réaction aux menaces. Le programme serait codé en Python avec une interface graphique simple.

### 3. Intervenants

- **Client** : Dr Entomologia
- **Prestataires** : Nicolas Hoedenaeken, Pierre-Alexandre Hausman, et Edward Gay (développeurs au sein du cours de développement informatique 2)

### 4. Exigences fonctionnelles

- **Gestion des Classes de Fourmis** : Différents types de fourmis (reine, ouvrières, soldats, larves) avec des rôles distincts. Changement de rôle selon les besoins.
- **Modélisation des Phéromones** : Émission et détection de phéromones pour la nourriture, les dangers et le nid. Dissipation progressive des phéromones.
- **Recherche de Nourriture** : Exploration aléatoire des ouvrières, formation de pistes de phéromones, transport de la nourriture vers le nid.
- **Gestion du Nid** : Capacité de stockage de nourriture et expansion en fonction des ressources.
- **Réaction aux Menaces** : Modélisation de prédateurs et d'événements naturels. Défense collective des soldats.
- **Gestion des Ressources de Nourriture** : Quantité variable, renouvellement et compétition pour les ressources avec d'autres colonies.

### 5. Interface utilisateur

Il sera représenté comme une carte visuelle simple montrant le nid, les pistes de phéromones et les sources de nourriture. Le déplacement des fourmis sera vu en temps réel. Une série de statistiques sera également disponible montrant le nombre de fourmis, la quantité de nourriture, etc. Disponibles en fin de simulation.

### 6. Exigences non-fonctionnelles

Au niveau de la performance, plusieurs centaines de fourmis devront être gérées sans ralentissement. Le code devra être structuré afin de permettre des améliorations futures. Les cas limites, comme l’absence de nourriture ou la surpopulation, devront également être gérés.

### 7. Contraintes techniques

Le code devra être écrit en Python 3.x avec une interface graphique. Aucune animation avancée ne sera nécessaire et le programme pourra fonctionner sur Windows ou Linux sans devoir dépendre d’internet.

### 8. Budget et échéances

Le budget sera limité car nous utilisons des solutions open-source. La durée estimée sera de 3 à 4 mois avec validation intermédiaire des étapes clés.

### 9. Critères de succès

Toutes les fonctionnalités doivent fonctionner correctement. Le programme doit être stable et doit gérer les cas particuliers. L’interface doit être claire et intuitive pour l’observation.

### 10. Chatbot

https://chatgpt.com/share/671278d6-1c10-8011-9ced-d7d4023d883f