🧾 Inventory Manager

Un semplice gestionale di inventario realizzato in HTML, CSS e JavaScript puro, che consente di:

Effettuare il login come amministratore

Aggiungere, modificare o eliminare prodotti

Salvare i dati nel LocalStorage del browser

Visualizzare dinamicamente l’elenco dei prodotti con interfaccia moderna e modale

🚀 Funzionalità principali

🔐 Login sicuro (locale)
Solo l’amministratore (admin / password) può accedere alla gestione prodotti.
Le credenziali sono controllate lato client e lo stato di login è salvato nel localStorage.

📦 Gestione prodotti

Aggiunta di nuovi prodotti con nome, descrizione, prezzo e disponibilità

Modifica e aggiornamento dei prodotti esistenti

Eliminazione di prodotti singoli

Validazione dei campi (controllo numeri e campi vuoti)

Conteggio automatico del numero di prodotti salvati

💾 Persistenza locale
Tutti i dati sono salvati in localStorage, quindi anche dopo il refresh della pagina, le informazioni restano disponibili.

💡 Interfaccia utente intuitiva

Utilizzo di modali per aggiungere/modificare prodotti

Feedback visivi per errori di validazione

Effetto overlay durante l’apertura delle finestre modali

🛠️ Tecnologie utilizzate

HTML5

CSS3 (Flexbox, box-shadow, modali, overlay)

JavaScript (ES6+)

LocalStorage API