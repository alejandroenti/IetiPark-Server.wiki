# Navision KPIs

En aquest document es farà una anàlisi de les mètriques que voldríem enregistrar a Navision, el seu tipus i les taules necessàries per a poder-ho realitzar.

## Indicadors seleccionats

A continuació s'indicaran els indicadors que hem seleccionat per a monitorar i poder treure mètriques del nostre joc.
- **Temps mitjà que es triga a superar un nivell**
  - En aquest indicador volem saber quan triguen els jugadors en superar un nivell.
  - La unitat de mesura serà un enter que marcarà els segons (*s*).
  - La periocitat en què recalcularà aquest indicador serà després de cada nivell (ja sigui superat o abandonat per als jugadors).
  - Aquest indicador és necessari per a conèixer quins són els nivells que generen més o menys problemes als jugadors (massa fàcil o massa difícil).
  -  Permet identificar els nivells que no compleixen amb les expectatives de resolució i corregir-los.
  - ***Exemple*** Tenim un nivell que des de l'equip de desenvolupament creiem que s'ha de superar en 30 segons (+/- 5 segons), però l'indicador ens mostra 20 segons. -> Potser que el nivell sigui massa fàcil per als jugadors i s'hagi de modificar per a presentar un repte com el que en realitat volem.

- **Quantitat de vegades que un jugador ha superat un nivell**
  - En aquest indicador volem saber quantes vegades un jugador ha estat capaç de superar un nivell.
  - La unitat de mesura seran un enter que indicarà la quantitat de vegades superats un nivell.
  - La periocitat en què recalcularà aquest indicador serà després de que un jugador superi un nivell.
  - Aquest indicador és necessari per a poder catalogar els diferents jugadors a cada nivell segons la quantitat de vegades que ha estat capaç de superar-ho.
  -  Permet identificar els jugadors més experts a cada nivell.
  - ***Exemple*** Tenim un jugador que ha jugat el Nivell 3 25 vegades.


- **Quantitat de jugadors que han superat un nivell**
  - En aquest indicador volem saber quants jugadors superen cadascun dels nivells en mitjà.
  - La unitat de mesura seran un enter que indicarà la quantitat de jugadors que han superat un nivell.
  - La periocitat en què recalcularà aquest indicador serà després de que un nivell hagi estat superat.
  - Aquest indicador és necessari per a conèixer com seria un grup mitjà del nostre grup i dissenyar nous nivells basats en aquesta mètrica.
  - Permet identificar millorar nivells i crear-ne de nous tenint en compte la quantitat de jugadors que acostumen a jugar-los..
  - ***Exemple*** El nivell 3 sol ser superat per 6 jugadors.

## Taules a generar

- **players** - es guarden les dades necessàries pels jugadors:
  - ```id```
  - ```nom```
  - ```quantitat_de_partides```

- **games** - Es guarden les dades necessàries per a les partides:
  - ```id```
  - ```hora_de_comencament_de_la_partida```
  - ```hora_de_finalitzacio_de_la_partida``` (es superen tots els nivells o ens quedem sense jugadors [menys de dos]).

- **levels** - Es guarden les dades necessàries per a les estadístiques dels nivells:
  - ```id```
  - ```estimacio_del_temps_per_a_completar_lo```

- **players_levels** - Es guarden les dades que convergen totes les taules anteriors:
  - ```id```
  - ```temps_en_superar_el_nivell```
  - ```hora_a_que_ha_comencat_el_nivell```
  - ```hora_a_que_s_ha_superat_el_nivell```
  - ```id_partida```
  - ```id_jugador```
  - ```id_nivell```

- **player_categories** - Es guarden les categories que tenen els jugadors a cadascun dels nivells:
  - ```id```
  - ```categoria```
  - ```id_jugador```
  - ```id_nivell```

### Diagrama de la base de dades per a les KPIs
<img width="790" height="457" alt="Captura de pantalla de 2026-04-22 16-17-04" src="https://github.com/user-attachments/assets/720b1cb9-feb4-4d37-b3f8-1c99cc384a38" />

## Càlcul de les KPIs
- **Temps mitjà que es triga a superar un nivell** 
  - Recorrem cadascun dels nivells a la taula *levels*.
  - Busquem totes les entrades amb l'ID a la taula *players_levels*.
  - Calculem la mitjana de temps en superar el nivell.

- **Quantitat de vegades que un jugador ha superat un nivell**
  - Agafem tots els IDs dels nivells
  - Recorrem cadascun dels jugadors a la taula *players*.
  - Busquem totes les entrades a la taula *players_levels* d'aquest jugador i el nivell.
  - Comptem les vegades que s'ha jugat i actualitzem la taula *players_categories*.

- **Quantitat de jugadors que han superat un nivell**
  - Agafem tots els IDs dels nivells.
  - Busquem totes les entrades amb l'ID del nivell a la taula *players_levels*.
  - Agrupem els resultats per l'ID de la partida i obtenir la quantitat de jugadors que han jugat cada nivell.
  - Calculem la mitjana.