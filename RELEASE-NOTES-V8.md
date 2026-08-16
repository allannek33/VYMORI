# VYMORI Release V8

## Interaction integrity
Every visible clickable control in the current UI has a response:
- navigation buttons switch screens;
- tabs switch state;
- forms return a clear status;
- future features show an in-app "Bientôt disponible" message;
- search returns a clear status when the real backend is not connected;
- rating controls react immediately;
- settings rows return a status;
- story/create controls return a status.

No visible action is intentionally left silent.

## Production rule
A feature is only marked fully available after its real backend/service exists. Until then, the UI explains its status without fabricating data.
