# 💳 Otkrivanje prijevare s kreditnom karticom

Projekt strojnog učenja za otkrivanje prijevara u transakcijama kreditnih kartica.

## 📖 Opis projekta

Cilj projekta je analizirati transakcije kreditnih kartica i primijeniti metode strojnog učenja kako bi se otkrile potencijalne prijevare.

Projekt uključuje:
- obradu i čišćenje podataka,
- analizu distribucije transakcija,
- vizualizaciju podataka,
- balansiranje neuravnoteženih klasa,
- treniranje modela strojnog učenja,
- evaluaciju modela za detekciju prijevara.

Problem detekcije prijevara vrlo je važan jer se u stvarnim podacima pojavljuje izrazito mali broj prijevarnih transakcija u odnosu na legitimne transakcije.

---

# 📊 Dataset

Korišten je dataset transakcija kreditnih kartica koji sadrži:
- legitimne transakcije,
- prijevarne transakcije,
- numeričke značajke dobivene PCA transformacijom,
- podatke o vremenu i iznosu transakcije.

Dataset je izrazito neuravnotežen jer broj prijevarnih transakcija čini vrlo mali postotak ukupnih podataka.

---

# 🎯 Cilj projekta

Glavni cilj projekta je:
- prepoznati prijevarne transakcije,
- usporediti performanse modela,
- analizirati neuravnotežene podatke,
- primijeniti metode klasifikacije,
- evaluirati uspješnost modela.

---

# 🛠️ Korištene tehnologije

Projekt je izrađen u Pythonu koristeći Jupyter Notebook.

## Biblioteke
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn

---

# 🧹 Obrada podataka

Prije treniranja modela provedena je priprema podataka:

## Koraci obrade
- učitavanje dataseta,
- analiza nedostajućih vrijednosti,
- analiza distribucije klasa,
- skaliranje podataka,
- balansiranje klasa,
- podjela podataka na trening i test skup.

---

# 📈 Analiza podataka

Projekt uključuje eksplorativnu analizu podataka (EDA).

## Analize
- distribucija legitimnih i prijevarnih transakcija,
- analiza iznosa transakcija,
- analiza vremenskih obrazaca,
- korelacijska analiza značajki,
- vizualizacija podataka grafovima i histogramima.

---

# 🤖 Modeli strojnog učenja

U projektu su korišteni modeli klasifikacije za detekciju prijevara:

- Logistic Regression
- Random Forest
- Neural Networks

---

# 📊 Evaluacija modela

Za evaluaciju modela korištene su metrike:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

Kod problema detekcije prijevara posebno je važan:
- Recall → sposobnost pronalaska prijevarnih transakcija,
- Precision → smanjenje lažno pozitivnih rezultata.

---

# 📂 Struktura projekta

```text
project/
│
├── UUI_Projekt_Tomislav_Juric_Otkrivanje prijevare s kreditnom karticom.ipynb
└── README.md
```

---

# ▶️ Pokretanje projekta

## 1. Kloniranje repozitorija

```bash
git clone https://github.com/tomisljuric/REPOSITORY_NAME.git
```

---

## 2. Instalacija potrebnih biblioteka

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

---

## 3. Pokretanje notebooka

Pokrenuti Jupyter Notebook:

```bash
jupyter notebook
```

Otvoriti datoteku:

```text
UUI_Projekt_Tomislav_Juric_Otkrivanje prijevare s kreditnom karticom.ipynb
```

---

# 📚 Područja obuhvaćena projektom

- Machine Learning
- Data Analysis
- Data Visualization
- Fraud Detection
- Classification
- Imbalanced Data
- Data Preprocessing

---

# ⚠️ Izazovi projekta

Najveći izazov projekta bio je rad s neuravnoteženim skupom podataka jer:
- legitimnih transakcija ima mnogo više,
- prijevarne transakcije čine vrlo mali udio podataka.

Takvi problemi zahtijevaju pažljiv odabir modela i evaluacijskih metrika.

---

# 👨‍💻 Autor

Projekt izradio:

**Tomislav Jurič**
