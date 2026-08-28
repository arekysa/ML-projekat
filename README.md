![UBMATF](https://img.shields.io/badge/UBMATF-Astrostatistics_2026-blue)

# Detekcija pulsara u radio-astronomskim merenjima

## Opis projekta



## Struktura repozitorijuma
```
├── Notebook.ipynb            # Glavni Jupyter notebook — pokreće se od početka do kraja
├── requirements.txt          # Spisak potrebnih Python paketa za pokretanje koda
├── .gitignore                # Fajl koji definiše šta Git ignoriše 
├── README.md                 # Opis i dokumentacija projekta (ovaj fajl)
└── HTRU_2.csv                # Dataset
```
## Uputstvo za pokretanje

Notebook je u potpunosti automatizovan. Prilikom pokretanja nisu potrebne nikakve ručne intervencije, unošenje putanja niti preuzimanje dodatnih paketa unutar samih ćelija.

### Korak 1: Kloniranje repozitorijuma
-Otvorite Vaš terminal i klonirajte projekat sledećom komandom:  
git clone https://github.com/arekysa/ML-projekat
cd ML-projekat

### Korak 2: Instalacija potrebnih paketa
-Instalirajte sve zavisnosti navedene u konfiguracionom fajlu unutar Vašeg radnog okruženja komandom:  
pip install -r requirements.txt

### Korak 3: Pokretanje Jupyter Notebook-a
-Notebook otvorite komandom:  
jupyter notebook Notebook.ipynb  
-Unutar notebooka izvršite komandu:  
Kernel → Restart & Run All  

## Podaci

Podaci korišćeni u ovom projektu potiču iz javno dostupnog skupa podataka [HTRU2 - UCI Machine ](https://archive.ics.uci.edu/dataset/372/htru2), 


### Format podataka:



| Kolona  | Opis atributa                                       | Jedinica |
| --------| --------------------------------------------------- | -------- |
|    1    | Mean of the integrated profile                      | —        |
|    2    | Standard deviation of the integrated profile        | dan      |
|    3    | Excess kurtosis of the integrated profile           | μJy      |
|    4    | Skewness of the integrated profile                  | μJy      |
|    5    | Mean of the DM-SNR curve                            | —        |
|    6    | Standard deviation of the DM-SNR curve              | μJy      |
|    7    | Excess kurtosis of the DM-SNR curve.                | μJy      |
|    8    | Skewness of the DM-SNR curve                        | —        |
|    9    | Ciljna klasa: 1 za pulsar ili 0 za šum              | —        |



## Zavisnosti i automatsko testiranje

Projekat se oslanja na standardne naučne biblioteke za analizu podataka (numpy, pandas, scikit-learn) i vizuelizaciju (matplotlib). 

U skladu sa praksama kursa, provera izvršavanja i validacija stila koda na repozitorijumu vrši se pokretanjem sledećih komandi:

# Provera izvršavanja kompletnog notebook-a od prve do poslednje ćelije
pytest --nbmake --nbmake-timeout=60 Notebook.ipynb  
ili alternativno:  
python3 -m pytest --nbmake --nbmake-timeout=60 Notebook.ipynb

# Statička analiza i provera stila koda unutar ćelija notebook-a
nbqa pylint Notebook.ipynb
