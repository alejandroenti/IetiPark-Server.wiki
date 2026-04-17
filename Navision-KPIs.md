# Navision KPIs

En aquest document es farà un anàlisi de les mètriques que voldríem enregistrar a Navision, el seu tipus i les taules necessàries per a poder-ho realitzar.

## Indicadors seleccionats

A continuació s'indicaran els indicadors que hem seleccionat per a monitorejar i poder treure mètriques del nostre joc.
- **Temps promig que es triga en superar un nivell**
  - En aquest indicador volem saber quan triguen els jugadors en superar un nivell.
  - La unitat de mesura serà un enter que marcarà els segons (*s*).
  - La peridiocitat en que recalcularà aquest indicador serà després de cada nivell (ja sigui superat o abandonat pels jugadors).
  - Aquest indicador és necessari per a conèixer quins són els nivells que generen més o menys problemes als jugadors (massa fàcil o massa difícil).
  -  Permet identificar els nivells que no compleixen amb les expectatives de resolució i corregir-los.
  - ***Exemple*** Tenim un nivell que des de l'equip de desenvolupament creiem que s'ha de superar en 30 segons (+/- 5 segons), però l'indicador ens mostra 20 segons. -> Potser que el nivell sigui massa fàcil pels jugadors i s'hagi de modificar per a presentar un repte como el que en realitat volem.

- **Quantitat de vegades que un jugador ha superat un nivell**
  - En aquest indicador volem saber quantes vegades un jugador ha sigut capaç de superar un nivell.
  - La unitat de mesura seran un enter que indicarà la quantitat de vegades superats un nivell.
  - La peridiocitat en que recalcularà aquest indicador serà després de que un jugador superi un nivell.
  - Aquest indicador és necessari per a poder catalogar els diferents jugadors a cada nivell segons la quantitat de vegades que ha sigut capaç de superar-ho.
  -  Permet identificar els jugadors més experts a cada nivell.
  - ***Exemple*** Tenim un jugador que ha jugador el Nivell 3 25 vegades.


- **Quantitat de jugadors que han superat un nivell**
  - En aquest indicador volem saber quants jugadors superen cadascun dels nivells a cada partida.
  - La unitat de mesura seran un enter que indicarà la quantitat de jugadors que han superat un nivell.
  - La peridiocitat en que recalcularà aquest indicador serà després de que un nivell hagi sigut superat.
  - Aquest indicador és necessari per a conèixer com seria un grup promig del nostre grup i dissenyar nous nivells basats en aquesta mètrica.
  -  Permet identificar millorar nivells i crear-ne de nous tenint en compte la quantitat de jugadors que acostumen a jugar-los..
  - ***Exemple*** A la partida amb ID 34 han superat el nivell 3 6 jugadors.
