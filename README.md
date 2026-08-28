![UBMATF](https://img.shields.io/badge/UBMATF-Astrostatistics_2026-blue)

# Detekcija pulsara u radio-astronomskim merenjima

## Struktura repozitorijuma
```
├── README.md                 # Opis i dokumentacija projekta (ovaj fajl)
├── requirements.txt          # Spisak potrebnih Python paketa za pokretanje koda
├── .gitignore                # Fajl koji definiše šta Git ignoriše
├── Notebook.ipynb            # Glavni Jupyter notebook — pokreće se od početka do kraja
└── HTRU_2.csv                # Dataset
```

## Opis projekta

HTRU2 je skup podataka koji sadrži kandidate za pulsare prikupljene tokom istraživanja [High Time Resolution Universe Survey (South)](https://ui.adsabs.harvard.edu/abs/2010MNRAS.409..619K/abstract).  

Pulsari[1] su vrsta neutronskih zvezda koje veoma brzo rotiraju i emituju radio-zračenje. Tokom rotacije, snop zračenja pulsara prelazi preko neba. Kada je snop usmeren ka Zemlji, radio-teleskop može da registruje signal. Pošto se pulsar stalno okreće, ovaj signal se periodično ponavlja, pa se pulsari pronalaze traženjem periodičnih radio-signala.  
Potencijalno detektovan signal naziva se kandidat za pulsar. Međutim, većina detektovanih signala zapravo ne potiče od pulsara, već od radiofrekventnih smetnji (RFI) i različitih vrsta šuma. Zbog toga je pronalaženje pravih pulsara među velikim brojem kandidata težak zadatak.

## Podaci

Podaci korišćeni u ovom projektu potiču iz javno dostupnog skupa podataka [HTRU2 - UCI Machine ](https://archive.ics.uci.edu/dataset/372/htru2).  
Svaki kandidat opisan je pomoću 8 bezdimenzionih promenljivih. Prve četiri predstavljaju jednostavne statističke karakteristike dobijene iz integrisanog profila pulsa. Ovaj profil predstavlja niz kontinualnih vrednosti koje opisuju signal u zavisnosti od longitude/faze pulsa, pri čemu je signal usrednjen i po vremenu i po frekvenciji.  
Preostale četiri promenljive dobijene su na sličan način iz DM-SNR krive[2]. 

| Kolona  | Opis atributa                                   |
| --------| ------------------------------------------------| 
|    1    | Srednja vrednost integrisanog profila           | 
|    2    | Standardna devijacija integrisanog profila      | 
|    3    | Eksces kurtozisa integrisanog profila           | 
|    4    | Asimetrija (skewness) integrisanog profila      |   
|    5    | Srednja vrednost DM-SNR krive.                  | 
|    6    | Standardna devijacija DM-SNR krive              | 
|    7    | Eksces kurtozisa DM-SNR krive                   | 
|    8    | Asimetrija (skewness) DM-SNR krive              | 
|    9    | Ciljna klasaČ 1 za pulsare ili 0 za šum         | 


Ukupan broj detekcija: 17.898  
Pozitivne detekcije (pulsari): 1.639  
Negativne detekcije (šum): 16.259

## Reference

[1] https://science.nasa.gov/mission/hubble/science/science-behind-the-discoveries/hubble-pulsars/  
[2] https://ui.adsabs.harvard.edu/abs/2026AAS...24830503C/abstract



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



## Zavisnosti i automatsko testiranje

Projekat se oslanja na standardne naučne biblioteke za analizu podataka (numpy, pandas, scikit-learn) i vizuelizaciju (matplotlib). 

U skladu sa praksama kursa, provera izvršavanja i validacija stila koda na repozitorijumu vrši se pokretanjem sledećih komandi:

# Provera izvršavanja notebook-a 
pytest --nbmake --nbmake-timeout=60 Notebook.ipynb  
ili alternativno:  
python3 -m pytest --nbmake --nbmake-timeout=60 Notebook.ipynb

# Statička analiza i provera stila koda notebook-a
nbqa pylint Notebook.ipynb
