# StayFinder

**Laravel · Eloquent · Blade · Livewire · Filament**

StayFinder accompagne le voyageur de la recherche d’un logement à l’annulation d’une réservation. Un espace Filament permet de tenir le catalogue à jour.

[Routes web](routes/web.php) · [Gestion des réservations](app/Http/Controllers/BookingController.php) · [Panneau Filament](app/Providers/Filament/AdminPanelProvider.php)

## Parcours de réservation

```mermaid
flowchart TD
    A["Catalogue public"] --> B["Fiche du logement"]
    B --> C{"Session active ?"}
    C -->|Non| D["Connexion"]
    D --> E["Choix des dates"]
    C -->|Oui| E
    E --> F["Validation et enregistrement"]
    F --> G["Mes réservations"]
```

## Accès aux réservations

1. Le visiteur consulte un logement et son tarif à la nuit.
2. Le groupe de routes `auth` encadre la création, la consultation et l’annulation des réservations.
3. Chaque réservation relie un utilisateur, un logement et deux dates. La relation `bookings()` permet de retrouver les séjours d’un utilisateur.

## Identité et session

[LoginRequest](app/Http/Requests/Auth/LoginRequest.php) contrôle la fréquence des tentatives et transmet l’adresse e-mail, le mot de passe et le choix de mémorisation à `Auth::attempt`. Le [modèle User](app/Models/User.php) applique le cast `hashed` au mot de passe.

Après connexion, le [contrôleur de session](app/Http/Controllers/Auth/AuthenticatedSessionController.php) régénère l’identifiant de session. Les requêtes suivantes utilisent le cookie de session. À la déconnexion, le contrôleur invalide la session et renouvelle le jeton CSRF.

Le [fournisseur de services](app/Providers/AppServiceProvider.php) définit la règle `viewFilament` à partir de `is_admin`. Le panneau configure son propre middleware d’authentification.

## Retrouver une fonctionnalité

| Action | Point d’entrée |
| --- | --- |
| Afficher le tarif et la photo | [Carte du logement](resources/views/components/property-card.blade.php) |
| Vérifier les dates du séjour | [BookingManager](app/Http/Livewire/BookingManager.php) |
| Consulter les séjours | [Liste des réservations](resources/views/bookings/index.blade.php) |

Le composant Livewire accepte une arrivée à partir du jour courant. Il exige un départ strictement postérieur à l’arrivée.

## Auteur

Amine Barradouane
