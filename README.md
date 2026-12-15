# FIDELY V1 — Prototype

## Lancer la démo
- Décompressez le ZIP.
- Ouvrez `index.html` dans un navigateur récent.
- Ajoutez quelques clients et testez leurs cartes.

## Fonctionnalités de démonstration
- Création de fiches clients.
- Identifiant unique et QR code personnel.
- Carte de fidélité sur 10 visites.
- Validation manuelle d'une visite.
- Déblocage et utilisation d'une récompense.
- Tableau de bord local.
- Tentative de scan caméra via `BarcodeDetector` (selon le navigateur).

## Limites importantes
Cette version est un prototype local, pas encore un service prêt à être commercialisé :
- Les données sont stockées dans le navigateur avec `localStorage`.
- Elles ne sont pas partagées entre appareils ou salons.
- Il n'y a pas encore de vrais comptes, mots de passe, base de données distante ou contrôle d'accès.
- Le QR code est généré par un service externe (connexion internet nécessaire).
- Le scan caméra nécessite un contexte sécurisé HTTPS et un navigateur compatible.
- Aucun SMS ou e-mail automatique n'est envoyé.

## Prochaine étape technique
Créer un backend avec authentification, base de données multi-salons, association sécurisée client/salon, journal des visites anti-doublons, gestion des récompenses, consentements RGPD et tâches de relance.
