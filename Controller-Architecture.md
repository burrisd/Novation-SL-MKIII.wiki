# Surface Elements
Surface elements are used to construct the visual representation of the SL control surface. These primitives are supplied as part of the MIDI Remote API in Cubase 12 and provide the underlying functionality of the surface controls.
## Page
A page is a logical container for the surface elements of your driver where the visual components are created and mapped to functionality. More specifically it is a mapping page. All drivers will have at least one page to bind their controls to the Cubase functionality. Drivers may require multiple functional modes that provide a different control mapping. Examples of page are:
* Mixer Page - Controls for the Cubase mixer.
* Pages Page - Controls for instruments/VSTs.
## Subpages
A subpage is a logical container that provides similar functionality as a page but for multiple mapping of a subset of controls contained on the parent page. The subpage is not used by the Mapping Assistant at this time. Controls intended for subpages must be created and mapped in the JavaScript ES5 code. 
## Buttons
## Knobs
## Faders
## Labels
## Push Encoders
## Modulation and Pitch Wheels
## Trigger Pads
## XY Pads
## XY Joysticks
## Lamp
## Blind Panels
## Piano Keys
