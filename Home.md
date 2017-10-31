Modellazione di un calice:
1. inserire l’immagine di riferimento: 	
- creazione di un piano sul quale apporre l’immagine, il quale deve essere dimensionato con le misure della foto di riferimento.
- premere il tasto “M” della tastiera che consentirà l’apertura del menù dal quale si potranno gestire i materiali e attribuire alla “mappa Bitmap” l’immagine dell’oggetto fotografato.
![](https://github.com/alessandrorossi16/labmod17_ex1/blob/master/img/tutorial/849585-1.jpg?raw=true)
- collegare il simbolo dell’output della “Bitmap” al simbolo dell’input del “DiffuseColor” del materiale di default #1.
- collegare il simbolo dell’output del materiale #1, trascinando con il mouse il cursore, al piano, visualizzato nella viewport, sul quale verrà visualizzata l’immagine.
 ![](https://github.com/alessandrorossi16/labmod17_ex1/blob/master/img/tutorial/849585-2.jpg)
2. modellazione oggetto:
- con lo strumento “linea” creare una spine che segua la silhouette di metà oggetto.
![](https://github.com/alessandrorossi16/labmod17_ex1/blob/master/img/tutorial/849585-3.jpg)
- selezionare tutti i vertici della linea appena creata, tranne i due della base del bicchiere, e trasformarli in “smoot”.
- eventualmente correggere le imperfezioni spostando i vertici o utilizzando il comando “bezier” che consentirà la gestione della curva.
![](https://github.com/alessandrorossi16/labmod17_ex1/blob/master/img/tutorial/849585-4.jpg)
- selezionare la spine e dare spessore alla curva con il comando “outline” dando lo spessore di 0,8 circa.
![](https://github.com/alessandrorossi16/labmod17_ex1/blob/master/img/tutorial/849585-5.jpg)
- selezionare segment e cancellare le parti dove l’oggetto dovrà essere pieno.
![](https://github.com/alessandrorossi16/labmod17_ex1/blob/master/img/tutorial/849585-6.jpg)
- correggere la silhouette dell’interno del calice spostando i vertici o ancora utilizzando il comando “bezier”.
![](https://github.com/alessandrorossi16/labmod17_ex1/blob/master/img/tutorial/849585-7.jpg)
- smussare le estremità del piede e del calice selezionando i due vertici e applicando il comando “fillet”.
- assicurarsi che i vertici estremi della curva siano allineati rispetto all’asse Z.
- selezionare i vertici estremi della curva e applicare il modificatore “Lathe” attraverso il quale il calice verrà reso tridimensionale.
![](https://github.com/alessandrorossi16/labmod17_ex1/blob/master/img/tutorial/849585-8.jpg)