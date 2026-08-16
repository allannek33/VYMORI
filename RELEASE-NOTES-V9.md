# VYMORI Release V9

Fixed the non-responsive bottom navigation.

The cause was a JavaScript initialization error in V8, not the navigation markup.
The navigation now has reliable event binding for:
- Accueil
- Explorer
- +
- Activité
- Profil

The same fix prevents optional UI elements from crashing the rest of the application.
