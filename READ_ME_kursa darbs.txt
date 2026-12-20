# Mērījumu kļūdu aprēķins (īsā instrukcija)

Programma `merijumu_kludas.py` apstrādā laboratorijas darba mērījumus: katrai sākotnējai vērtībai
aprēķina mērītā lieluma vidējo vērtību un kļūdas,
uzzīmē grafiku un pēc izvēles aprēķina netiešo kļūdu pēc formulas.

## Instalēšana

Vajag Python 3.9 vai jaunāku un trīs bibliotēkas:

```
pip install matplotlib scipy sympy
```

Jupyter Notebook šūnā: `%pip install matplotlib scipy sympy`, pēc tam kodola restarts.

## Kā lietot

1. **Sagatavo datus iepriekš** (piemēram, Notepad vai burtnīcā), jo ievadi nevar labot.
2. Atbildi uz jautājumiem pēc kārtas:

   | Jautājums | Piemērs |
   |---|---|
   | Sākotnējā lieluma nosaukums un mērvienība | `d`, `cm` |
   | Mērāmā lieluma nosaukums un mērvienība | `t`, `s` |
   | Cik ir sākotnējo vērtību | `5` |
   | Cik mērījumu pie katras vērtības (vismaz 2) | `5` |
   | Ticamības līmenis α (0,5 līdz mazāk par 1) | `0.95` |
   | Sistemātiskā kļūda (mēraparāta precizitāte) | `0.01` |
   | Katrai vērtībai: pati vērtība, tad visi tās mērījumi | `20`, tad `0.64`, `0.65`, ... |

   Decimālatdalītājs var būt punkts vai komats. Ievadi tikai skaitļus, bez mērvienībām.
3. Programma katrai vērtībai izdrukā soļus: vidējais, vidējā kvadrātiskā kļūda, gadījuma kļūda
   (ar Stjudenta koeficientu), sistemātiskā kļūda, absolūtā kļūda un relatīvā kļūda. Beigās ir
   kopsavilkuma tabula un grafiks (saglabājas kā `merijumu_grafiks.png` mapē, no kuras palaista
   programma).
4. Pēc grafika programma jautā par **netiešo kļūdu**: ja atbilde `j`, ievadi formulu. Programma 
   prasīs trūkstošo mainīgo vērtības un kļūdas, izdrukās parciālos atvasinājumus, parciālās kļūdas, 
   absolūto un relatīvo kļūdu katrai sākotnējai vērtībai.

   Mainīgo nosaukumiem formulā jāsakrīt ar ievadītajiem nosaukumiem (lielie un mazie burti ir
   atšķirīgi). Neizmanto nosaukumus `E`, `I`, `N`, `O`, `Q`, `S`, jo tos nolasa kā konstantes.

## Trūkumi

- Programma nepārveido mērvienības netiešās kļūdas aprēķinā. Formulu aprēķina ar tiem
  skaitļiem, kas ievadīti. Ja d ievadīts centimetros, bet formula paredzēta metriem, rezultāts
  būs nepareizs (par 100 reizēm). Visam jābūt vienās mērvienībās, vai arī pārrēķins jāieraksta
  pašā formulā, piemēram `g = 4*pi^2*(d/100)/t^2`. Rezultāta mērvienību programma neizdrukā, tā
  jāpiešķir pašam. Arī kļūdām Delta x jābūt tajās pašās mērvienībās kā pašam lielumam.
- Ievadi nevar labot. Ja kāds mērījums ievadīts nepareizi, jāsāk visa programma no jauna un
  jāievada visi dati vēlreiz. Tāpēc dati jāsagatavo iepriekš un jāpārbauda pirms ievades.
- Kalkulātors nevar aprēķināt kādas papildus vērtības atsevišķi, kā, piemēram šajā laboratorijas darbā vidējā
  laika perioda vērtību katram diega garuma mērījumam. Lai to iegūtu katram savu, kopējā formulā ir jāiekļauj formula kas šo vērtību(periodu) aprēķina.
