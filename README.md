# H4H_Documentations
La documentazione dei Team Members (TM) di H4H verrà stabilita sulla base del framework avanzato *Documentation as Code* (DaC) per dei job automatizzati attraverso GitHub Actions di **Software Configuration Management**

## Come Funziona?
Quando la Master Repository (GitHub), branch **main**, vede che avete effettuato un push della documentazione, ricompilerà attraverso job paralleli tutti i vostri progetti in LaTeX, compresi capitoli extra (se modularizzate la documentazione), cartelle e immagini senza alcuna perdita di dati.

### Precondizione dei Jobs
I Job funzionano solo dopo un push nel main, ricompilando tutti i documenti automaticamente

### Output
Restituirà:
- Per ogni progetto LaTeX (e.g. SDD, RAD,...), in assenza di errori, un file zip contenente l'ultima versione
- Un file zip contenente tutti i file pdf riguardanti le ultime versioni (se privi di errori i relativi progetti) della vostra documentazione

## AVVERTENZE
- **Non aggiungere, modificare o rimuovere cartelle**: Contatta un PM di riferimento per l'aggiunta, modifica o rimozione dell'eventuale ulteriore documentazione e del job richiesto.
- **Ogni progetto deve avere un file specifico .tex**:
    - La compilazione di un progetto LaTeX deriva da un file main, proprio come i classici linguaggi di programmazione.
    - I main files devono avere questo nome:
        - RAD: main_rad.tex
        - ODD: main_odd.tex
        - SDD: main_sdd.tex
        - TP: main_tp.tex
        - TCS: main_tcs.tex
        - TIR: main_tir.tex
        - TSR: main_tsr.tex
        - TeamContract: main_teamcontract.tex
        - Minuta: main_minuta.tex
        - SCMD: main_scmd.tex
- **Ogni progetto deve avere i seguenti attributi, ALTRIMENTI NON FUNZIONA**
    ```LaTeX
    \newcommand{\projectname}{H4H} % -- Banale ma Necessario
    \newcommand{\docname}{Minute} % -- Nome della Cartella
    \newcommand{\docversion}{19102026} % -- Versione del documento o, se minuta, data ggmmaaaa (senza /)
    ```

## Tip per Documentare
Create un branch condiviso da tutti dove potete modificare. Quando siete pronti, effettuate un merge (nel main) tra il main e il vostro branch (senza eliminare quest'ultimo).

Ci saranno quindi:
- **branch main**: classico, sarebbe il branch release, aggiornato per ogni modifica pubblica
- **branch draft**: vostro, per modificare i documenti senza creare pdf o tracciare eventuali bozze quando non necessario.
