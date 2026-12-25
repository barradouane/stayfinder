# StayFinder

**Laravel · Eloquent · Blade · Livewire · Filament**

StayFinder accompagne le voyageur de la recherche d’un logement à l’annulation d’une réservation. Un espace Filament permet de tenir le catalogue à jour.

[Routes web](routes/web.php) · [Gestion des réservations](app/Http/Controllers/BookingController.php) · [Panneau Filament](app/Providers/Filament/AdminPanelProvider.php)

## Du catalogue à la réservation

1. Le visiteur consulte un logement et son tarif à la nuit.
2. Le groupe de routes `auth` encadre la création, la consultation et l’annulation des réservations.
3. Chaque réservation relie un utilisateur, un logement et deux dates. La relation `bookings()` permet de retrouver les séjours d’un utilisateur.

## Identité et session

[LoginRequest](app/Http/Requests/Auth/LoginRequest.php) contrôle la fréquence des tentatives et transmet l’adresse e-mail, le mot de passe et le choix de mémorisation à `Auth::attempt`. Le [modèle User](app/Models/User.php) applique le cast `hashed` au mot de passe.

Après connexion, le [contrôleur de session](app/Http/Controllers/Auth/AuthenticatedSessionController.php) régénère l’identifiant de session. Les requêtes suivantes utilisent le cookie de session. À la déconnexion, le contrôleur invalide la session et renouvelle le jeton CSRF.

Le [fournisseur de services](app/Providers/AppServiceProvider.php) définit la règle `viewFilament` à partir de `is_admin`. Le panneau configure son propre middleware d’authentification.

## Interface

- **Layout principal**  
  Header fixe, navigation adaptative (visiteur/utilisateur/admin), contenu central, footer épuré.  

- **Composant `<x-button>`**  
  Générique, prend en charge `<a>` ou `<button>`, props `href`, `color`, `type`.  

- **Composant `<x-property-card>`**  
  Carte de bien : image, titre, description tronquée, prix, bouton “Réserver”.  

- **Pages de réservation**  
  - `bookings/create.blade.php` : injection du composant Livewire `<livewire:booking-manager>`.  
  - `bookings/index.blade.php` : affichage des réservations de l’utilisateur.

## Auteur

Amine Barradouane
