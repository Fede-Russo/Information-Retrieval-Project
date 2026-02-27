# Information Retrieval Project

Questo progetto implementa un sistema di Information Retrieval basato sulla collezione **MSMARCO Passages**. L'obiettivo è quello di fornire un sistema per il recupero efficiente ed efficace di documenti rilevanti in risposta alle query degli utenti (ranking).

**Team:** Federico Russo, Aways Sarkhot, Samayandys S. Ruiz Muenala

---

## Fasi del Progetto e Funzionalità Implementate

Il processo del sistema di Information Retrieval è stato progettato e implementato mediante le seguenti 6 fasi principali:

### 1. Pre-elaborazione della Collezione
I testi dei documenti sono puliti e standardizzati in modo ottimale per la successiva fase di recupero. Le trasformazioni, eseguite in ordine, sono:
- Conversione in minuscolo.
- Rimozione della punteggiatura e dei caratteri speciali.
- Rimozione di spazi superflui e a capo.
- Tokenizzazione.
- Rimozione delle *Stop Words*.
- Stemming (Porter Stemmer).

### 2. Indicizzazione
Costruzione delle strutture dati necessarie per immagazzinare il contenuto della collezione:
- **Lexicon**: vocabolo che correla la *termid* all'offset su disco, alla Document Frequency e Collection Frequency.
- **Document Index**: file contenente per ogni documento il *docid* univoco e la sua lunghezza (*doc_len*).
- **Inverted Index (Posting Lists)**: liste che comprendono per ciascun termine, la lista intera dei documenti in cui appare, e la frequenza corrispondente in quel documento.
L'indice viene costruito processando documenti in lotti (batch process) salvando file parziali su disco per far fronte ai severi limiti di RAM. Successivamente le partizioni subiscono l'operazione di *merging* iterativo e sequenziale in modalità *heap-based* basata sulla strategia Document-At-A-Time.

### 3. Compressione
Le Posting Lists sono processate in algoritmi di codifica per ridurre le tempistiche e occupazione dello storage.
- Algoritmo **Delta Encoding** e **Variable-Byte Encoding** allocato sui *DocID* (i cui valori sono monotoni crescenti ordinati).
- Algoritmo **Elias Gamma Encoding** allocato sulle *Frequenze* dei documenti (le quali risultano in prevalenza formate dal termine costante unitario 1).

### 4. Elaborazione delle Query (Retrieval Scorer)
Vengono usati e comparati due principali paradigmi di ranking:
- **TAAT (Term-At-A-Time)**.
- **DAAT (Document-At-A-Time)**, implementato usando efficientemente logiche basate su Coda di Priorità e un Heap contenente iteratori per trovare celermente il minimo *DocID*.
Modelli statistici impiegati:
- **TF-IDF** (Calcolato classicamente).
- **BM25** (Apporto del parametro k=1.5 e saturazioni con lunghezza media di documento b=0.75).
Si supportano due configurazioni di caricamento memoria per la valutazione in-time: `in_memory` (da RAM) e `from_disk` (da file locale).

### 5. Valutazione (Evaluation)
Validazione offline della reale accuratezza del ranking impiegando il Cranfield paradigm e il dataset **TREC DL 2020**. Valutazione effettuata usando il pacchetto open-source `ir-measures`.
Vengono computate le seguenti metriche di posizionamento:
- **Precision@k**
- **Recall@k**
- **Average Precision (AP) / MAP**
- **Normalized Discounted Cumulative Gain (nDCG@k)**

### 6. Confronto con PyTerrier
Comparazione delle statistiche del nostro modello implementato da zero rispetto alle implementazioni industriali premesse in **PyTerrier**.
Modifica applicata: Adattamento della formulazione empirica del modello logaritmico TF-IDF custom per corrispondere alla formattazione implementativa di PyTerrier apportando migliorie finali al rateo di valutazione, rendendo il TF-IDF performante quanto l'algoritmo BM25.

---

## Requisiti

Il progetto è racchiuso interamente in un notebook con ambiente pre-configurato. Per operare o rieseguire da test locale, occorre installare le librerie fornite:

- Python 3+
- `ir_datasets` (per il reperimento della collezione MSMARCO Passages)
- `nltk` (toolkit per preprocessing)
- `pympler` (profiling uso memoria asizeof)
- `bitarray` (manipolazione array booleani alla base delle operazioni in compressione C)
- `ir-measures` (modulo per valutazione TREC)
- `gdown` (libreria per download storage di archivi drive se limitati dalla piattaforma Colab)
- `python-terrier` (`pyterrier` - per le funzionalità di comparazione)

Pacchetti standard raccomandati: `heapq`, `pickle`, `re`, `os`, `tqdm`.
