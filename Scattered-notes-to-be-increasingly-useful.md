## 2025-03-27: Notes from Eskil+Magnus-session 
admin - kan allt, ge hjälp, admin bokningar, disabla bokningar/teleskop, få användarstatistik
user - observera, spara ner data, se egen data i arkiv, få hjälp

- observera
Välja teleskop
Välja mål (Galactic/Solen/GNSS/Horizontal)
- Galactic: Long, Lat (grader, 0.1 deg upplösning)
- Solen: Relativa offsets (az/el i grader)
- GNSS: Välja satellit + az/el offsets
- Horizontal: Az/Alt + offset
- Park/Stow
- Optional: Månen, Cas A + annnat, Andromeda, Equatorial 
—> calculated horizontal

Track -> skicka calculated som mål till styrenhet. Current uppdateras…

Observabler: 
- Status: Idle, Slewing, Tracking
- Current horizontal (alt/az)
- Optional: Tid UTC, Skyline


——
Välja mode: continuum / switchat (frekvens)
Välja centrumfrekvens (HI: 1420.4 MHz), Välja bandbredd (2.5 MHz, 5, 10, 25), Välja kanaler: (256…4096), Välja referenscentrumfrekvens (centrumfrekvens + >= bandbredd)
Integrationstid / start-stop
…
->Integrate/ Measure spectrum (givet att status = tracking)

—> Spectrum på skärmen var Xte sekund. Där X bestäms av swithcing cycle time. X = 1 sekund ish.
—> Välja visa vs Frekvens/Hastighet VLSR

Stop / timeout —> spektrum visas på skärm och lagras i lista över observationer i denna session. Finns kvar tills bokningstid tar slut / för evigt ?

—> valda (alla?) spektrum sparas i databas.

—> bokningstiden slut (eller inte slut men ändå) —> kan ladda hem data från arkiv och analysera offline / analysera live i gränssnitt kopplat till arkiv