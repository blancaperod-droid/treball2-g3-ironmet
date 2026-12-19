# Ferro cerebral temporal i memòria verbal (IRONMET, grup G3)

Treball 2 de GEB 3 · Alba Cugat, Bruna Dedes, Sira Font, Blanca Pérez i Clara Vila.

**Pregunta:** el ferro cerebral del lòbul temporal (R2*, en Hz) ajuda a predir l'alteració de la memòria verbal diferida (CVLT Long Delayed Free Recall)?

**Resultat:** no. Dins de train la regressió logística L2 arriba a AUC 0.75 (permutació p = 0.043), però no generalitza: AUC 0.62 a validació i 0.10 al test. Amb només 9 casos d'alteració no es pot detectar un efecte que no sigui molt gran.

## Contingut

| Fitxer | Què és |
| --- | --- |
| `Treball2_G3_complet.ipynb` | Tot el càlcul: anàlisi descriptiva (Part 1) i models predictius (Part 2), amb els resultats i les figures |
| `G3_IRONMET_AC_RM_CVLTLDFR_1.xls` | Dades: 181 pacients × 23 variables (sexe, edat, etiqueta CVLT LDFR i R2* de 20 regions temporals) |
| `docs/` | Document final (12 pàgines) i presentació |
| `requirements.txt` | Llibreries de Python necessàries |

## Com executar-lo

```bash
pip install -r requirements.txt
jupyter notebook Treball2_G3_complet.ipynb
```

També es pot obrir a Google Colab pujant-hi el notebook i el fitxer `.xls` a la mateixa carpeta. El notebook genera les taules (`.csv`), les figures (`.png`) i les particions `train.csv`, `validacio.csv` i `test.csv` a la carpeta on s'executa.

## Mètode en breu

1. **Dades i faltants:** 149 casos complets de 181; sense imputació.
2. **Outliers:** el pacient 35 (R2* alt a 16 de 20 regions, probable artefacte) es tracta a part → 148 pacients.
3. **Reducció de variables:** mitjana esquerra-dreta de 9 regions + edat + sexe = 11 predictors.
4. **Particions:** train / validació / test = 103 / 22 / 23, estratificades i rerandomitzades (llavor 718).
5. **Models:** regressió logística L2 amb pesos balancejats (model principal) i set alternatives, avaluades amb validació creuada 5 × 20, test de permutació (1000), validació i test.
