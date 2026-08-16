# VYMORI V9 — Navigation fix

Root cause found in V8:
The feedback modal was inserted after the main script. JavaScript tried to attach
an event listener to an element that did not exist yet, which threw an exception
and prevented the rest of the script from running. The bottom navigation therefore
looked correct but did not respond.

Fix:
- feedback modal is now present before the script;
- optional DOM elements are guarded before event listeners are attached;
- navigation listeners are attached reliably;
- future feature messages still work;
- a global UI error listener is included for debugging.
