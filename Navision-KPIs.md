# Navision KPIs

En aquest document es farà un anàlisi de les mètriques que voldríem enregistrar a Navision, el seu tipus i les taules necessàries per a poder-ho realitzar.

## Indicadors seleccionats

A continuació s'indicaran els indicadors que hem seleccionat per a monitorejar i poder treure mètriques del nostre joc.
- **Temps promig que es triga en superar un nivell**
  - En aquest indicador volem saber quan triguen els jugadors en superar un nivell.
  - La unitat de mesura seran segons (*s*).
  - La peridiocitat en que recalcularà aquest indicador serà després de cada nivell (ja sigui superat o abandonat pels jugadors).
  - Aquest indicador és necessari per a conèixer quins són els nivells que generen més o menys problemes als jugadors (massa fàcil o massa difícil).
  -  Permet identificar els nivells que no compleixen amb les expectatives de resolució i corregir-los.
  - ***Exemple*** Tenim un nivell que des de l'equip de desenvolupament creiem que s'ha de superar en 30 segons (+/- 5 segons), però l'indicador ens mostra 20 segons. -> Potser que el nivell sigui massa fàcil pels jugadors i s'hagi de modificar per a presentar un repte como el que en realitat volem.
