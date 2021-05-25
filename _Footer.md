# Smistatore rifiuti con Raspberry + PLC

## Obiettivo: 
Con un Raspberry dotato di telecamera, attraverso un modello di machine Learning individuare un rifiuto e determinarne il             materiale e il corretto cestino di destinazione.

## Materiale: RaspberryPI4, PiCamera, PLC+Nastro_trasportatore.

## Procedimento:
Come primo punto abbiamo configurato il Raspberry per poter eseguire correttamente Tensorflow, cosi da poter eseguire e testare il modello.
Ci siamo procurati dei dataset di immagini per ogni materiale, così da poter istruire ed allenare il modello.
Per creare ed allenare il modello abbiamo utilizzato Teachable Machines.

<img src="https://github.com/Bagnis-Gabriele/smistatore_rifiuti/blob/main/img/Screenshot%202021-05-24%20at%2008.25.23.png?raw=true" alt="Project Steps" width=100%/>

## Che cos'è?

Teachable Machine è una web app che ci permette con un interfaccia grafica di creare un modello, allenarlo ed infine esportarlo per implementarlo nella propria realtà.

<img src="https://github.com/Bagnis-Gabriele/smistatore_rifiuti/blob/main/img/Screenshot%202021-05-24%20at%2008.25.35.png?raw=true?raw=true" alt="Project Steps" width=100%/>

## Come funziona?

### Step1: 
Definire delle classi per gli oggetti (plastica, vetro,carta ecc...) che il modello dovrà identificare.

<img src="https://github.com/Bagnis-Gabriele/smistatore_rifiuti/blob/main/img/Screenshot%202021-05-24%20at%2008.41.53.png?raw=true?raw=true" alt="Project Steps" width=100%/>

Per ogni classe fornire un dataset di immagini cosicché il modello possa essere istruito ed allenato.

### Step2:
Impostare i parametri della fase di training (epoche, batch size, learning rate). 

<img src="https://github.com/Bagnis-Gabriele/smistatore_rifiuti/blob/main/img/Screenshot%202021-05-24%20at%2008.42.20.png?raw=true?raw=true?raw=true" alt="Project Steps" height=400/>

### Step3: 
Infine esportare il modello scritto in python con Tensorflow.

<img src="https://github.com/Bagnis-Gabriele/smistatore_rifiuti/blob/main/img/Screenshot%202021-05-24%20at%2008.42.31.png?raw=true?raw=true?raw=true" alt="Project Steps" width=50%/>
 
<img src="https://github.com/Bagnis-Gabriele/smistatore_rifiuti/blob/main/img/Screenshot%202021-05-24%20at%2009.13.26.png?raw=trueraw=true?raw=true?raw=true" alt="Project Steps" width=100%/>

<img src="https://github.com/Bagnis-Gabriele/smistatore_rifiuti/blob/main/img/Screenshot%202021-05-24%20at%2009.11.31.png?raw=true?raw=trueraw=true?raw=true?raw=true" alt="Project Steps" width=100%/>

## Programma smistatore RPi-servomotor 

Attraverso la costruzione di 2 piccoli scivoli in legno contenenti un alloggiamento per i servomotori siamo riusciti a creare 2 canali diversi per estremità del nastro, ottenedo un totale di 4 vie diverse per lo smistamento dei rifiuti.
<img src="https://github.com/Bagnis-Gabriele/smistatore_rifiuti/blob/main/img/WhatsApp%20Image%202021-05-25%20at%2008.42.50.jpeg?raw=true?raw=true?raw=trueraw=true?raw=true?raw=true" alt="Project Steps" width=100%/>
I servomotori sono gestiti tramite Raspberry Pi con un programma apposito, che ottiene l'input dal programma di AI.
<img src="https://github.com/Bagnis-Gabriele/smistatore_rifiuti/blob/main/img/Screenshot%202021-05-25%20at%2009.00.15.png?raw=true?raw=true?raw=true?raw=trueraw=true?raw=true?raw=true" alt="Project Steps" width=100%/>

