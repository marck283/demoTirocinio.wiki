# Introduzione
Siamo felici di presentarvi un progetto nato dalla necessità di automatizzare la creazione di video da immagini e semplificare l'utilizzo di programmi difficili da utilizzare come FFmpeg. Ciò che lo differenzia da altri progetti di questo tipo è principalmente il linguaggio in cui è scritto: Java. Questo lo rende compatibile con tutti i sistemi Linux (e, in futuro, anche Windows) su cui è possibile installare la versione di Java con cui il progetto è stato compilato (Java 19) o successive.

<table cellspacing="0" cellpadding="0">
    <tr>
        <td>
            <figure>
                <img width="6192" height="1094" src="https://github.com/marck283/demoTirocinio/assets/86911602/61bbe7b6-d2cb-406f-82bc-1e617da51358" alt="Esecuzione programma tirocinio" />
                <figcaption>Figura 1</figcaption>
            </figure>
        </td>
        <td>
            <div>
                <p>Per semplificare la manutenzione del codice, è stata pubblicata una libreria esterna (visibile <a href="https://github.com/marck283/ffmpeg-java" target="_blank" rel="noopener noreferrer">qui</a>) che esegue il lavoro principale del programma: la creazione di file audio, delle immagini e dei video necessari secondo lo schema in Figura 1. La creazione dei file audio, delle immagini e dei video intermedi, però, non sarebbe possibile senza un input strutturato, ragion per cui l'input deve essere fornito sotto forma di file in formato JSON organizzato secondo alcune specifiche:</p>
               <ul>
                   <li>l'oggetto radice deve contenere il MIME-type dell'immagine da produrre, un array JSON chiamato <em>array</em> e la codifica dei pixel da utilizzare (si veda la guida di FFmpeg in merito);</li>
                   <li>ogni elemento di tale array deve essere un oggetto JSON contenente tutte le informazioni sulle immagini e sui file audio da produrre. Queste variano a seconda della modalità di esecuzione, anche se vi sono alcuni campi da fornire indipendentemente dalla modalità di esecuzione. Il programma, infatti, può essere eseguito in _modalità standard_ o con l'utilizzo di una rete neurale. Nel primo caso, si richiede all'utente di fornire un campo contenente l'immagine codificata in Base64, anche se la codifica deve riflettere il MIME-type di cui sopra. Nel secondo, invece, si richiede all'utente di fornire un campo contenente il testo da dare in input alla rete neurale. Al momento è consentito solo l'inserimento di testo in lingua inglese, altrimenti la rete neurale potrebbe non funzionare correttamente;</li>
                   <li>in ogni caso, l'utente deve fornire i contenuti da scrivere all'interno di ogni immagine come array di oggetti JSON contenenti il testo da scrivere, due campi <em>print-x</em> e <em>print-y</em> ad indicare la posizione del testo nell'immagine e la dimensione del font da utilizzare, indicata come valore numerico (ad esempio, 100f). Al momento non è possibile cambiare il colore del font (impostato a nero).</li>
               </ul>
               <p>La creazione dei file audio è effettuata tramite un'API di Google che, dovendo contattare servizi esterni, ha bisogno di una connessione ad Internet. Pertanto, prima di eseguire questo programma, l'utente si deve assicurare che la connessione ad Internet sia presente e funzionante. Si noti che la sintesi vocale qui utilizzata utilizza a sua volta una rete neurale del tipo <em>Text-to-Speech</em>. Per maggiori informazioni sull'argomento, si veda <a href="https://huggingface.co/docs/transformers/tasks/text-to-speech" target="_blank" rel="noopener noreferrer">qui</a>.

Una volta creati i file audio e le immagini, il programma procede alla creazione dei video intermedi tramite l'utilizzo della libreria esterna citata all'inizio di questa pagina. La loro creazione avviene impostando la codifica dei pixel, l'immagine da utilizzare, l'altezza e la larghezza del video prodotto, combinando ciò con il file audio corrispondente. Questi video sono poi utilizzati in sequenza per produrre il video finale.</p>
            </div>
        </td>
    </tr>
</table>