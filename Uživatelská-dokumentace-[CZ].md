Program "simulace tepelných strojů" vypočítává výkon tepelných strojů (zatím jen dieselového 4-taktu) za pomoci diskrétních výpočtů PV diagramu stroje.

# Závislosti
* JRE >= 1.8.0
* JavaFX >= 8.0 (obsaženo v oracle JRE >= 1.8.0)

# Podpora
* Cross-platform (vždyť je to Java)

# Využití
## Jako program
Vyplňte všechna pole a stiskněte „Start“. Program vypočítá všechny mezní body termodynamického cyklu, zobrazí, jak se mění termodynamické proměnné v průběhu času a zobrazí animaci pístu dieselového 4-taktu a jeho diagram synchronizovaně. Můžete stisknout „Pause“ nebo „Stop“ (pro pozastavení a ukončení animace). Program přepočítá celou simulaci pouze při stisknutí „Stop“ a poté „Start“ („Pause“ pouze pozastaví simulaci).

## Jako knihovnu
Program je zatím pouze jednoúčelový. Je ale v plánu jej předělat, aby poskytoval API pro výpočet isotermických, isobarických, isochorických a adiabatických křivek (jako pole bodů), spojovýní těchto křivek pro vytvoření cyklu a výpočet práce a výkonu.Program "simulace tepelných strojů" 