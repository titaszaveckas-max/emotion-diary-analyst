# Emocinės savijautos dienoraščio analitikas (10 tema)

Individualus semestro projektas (autorius: **Titas Zaveckas**, **SI-5**, Statybos inžinerija, 2 kursas).
Sprendimas analizuoja trumpus savijautos / dienoraščio tekstus, klasifikuoja emocijas (`sadness`, `joy`, `love`, `anger`, `fear`, `surprise`), pateikia paaiškinimus (XAI) ir savaitės temų bei nuotaikos kaitos analizę.

## Duomenys ir metodai
- **Duomenų rinkinys:** atviras `dair-ai/emotion` rinkinys (20 000 įrašų: 16 000 mokymo, 2 000 validavimo, 2 000 testavimo), be privačių asmens duomenų.
- **Bazinis modelis:** `TF-IDF` (unigramai ir bigramai) + `LogisticRegression` (`Accuracy = 0.8385`, `F1 = 0.8302` testavimo aibėje).
- **Patobulintas modelis:** `DistilBERT` (`distilbert-base-uncased`, `Accuracy = 0.9220`, `F1 = 0.9217` testavimo aibėje; validavimo aibėje po 2 epochų `Accuracy = 0.9315`, `F1 = 0.9314`).
- **Atsitiktinumo sėkla:** `SEED = 42`.

## Repozicijos struktūra
- `README.md` – projekto apžvalga ir naudojimo instrukcija
- `requirements.txt` – reikalingos *Python* bibliotekos
- `notebook_colab.ipynb` – *Google Colab* eksperimentų ir vizualizacijų užrašinė
- `figures/` – sugeneruoti grafikai (`Figure 1`–`Figure 5`)

## Kaip paleisti
1. Atidarykite `notebook_colab.ipynb` **Google Colab** aplinkoje (rekomenduojama įjungti *T4 GPU*).
2. Įsitikinkite, kad įdiegtos bibliotekos iš `requirements.txt` (dauguma *Colab* jau yra).
3. Paleiskite langelius iš eilės – bus įkelti duomenys, apmokyti modeliai, atliktas vertinimas, XAI ir 7 dienų dienoraščio analizė.

## Pasidalijimo lentelė
| Narys | Atsakomybė | Apimtis |
| :--- | :--- | :--- |
| Titas Zaveckas (SI-5) | Problemos analizė, duomenų paruošimas, modeliai, eksperimentai, XAI ir grafikai, kodas, `README.md` ir ataskaita | 100 % |
