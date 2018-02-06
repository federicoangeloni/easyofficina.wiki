# CASO D'USO AVVIA_INTERVENTO


## C01: searchCustomers

**Operazione** searchCustomers(filters)

**Riferimenti** casi d'uso: AvviaIntervento

**Precondizioni** l'utente deve essere loggato nel sistema

**Postcondizioni:**  
 
              * è stato restiuito in output il codice del cliente se presente oppure una lista di clienti             
                qualora i filtri di ricerca siano meno restrittivi


## C02: getOwnerVehicle(customerid)

**Operazione** getOwnerVehicle(customerid)

**Riferimenti** casi d'uso: AvviaIntervento

**Precondizioni** l'utente deve essere loggato nel sistema

**Postcondizioni:**  
 
              * viene restituita la lista dei veicoli appartenenti al cliente avente codice pari a "customerid"

## C03: newJob

**Operazione** newJob(vehicleId)

**Riferimenti** casi d'uso: AvviaIntervento

**Precondizioni** l'utente Addetto Vendite deve essere loggato nel sistema

**Postcondizioni:**
           
              * L'istanza i di intervento è stata creata (creazione di istanza)
              * L'istanza i viene associata al veicolo (associazione formata)
              * Gli attributi di i sono stati inizializzati (modifica di attributi)
   
             
## C04:addCustomer

**Operazione** addCustomer(Customer Data)

**Riferimenti** casi d'uso: AvviaIntervento

**Precondizioni** il cliente non esiste nel sistema

**Postcondizioni:**  

              * L'Istanza  c di Cliente è stata creata (creazione di istanza)

                     
## C05:addVehicle

**Operazione** addVehichle(Vehicle Data)

**Riferimenti** casi d'uso: AvviaIntervento

**Precondizioni** il veicolo non esiste nel sistema

**Postcondizioni:**  

              * L'Istanza  v di Veicolo è stata creata (creazione di istanza)
    
#**DA VEDERE DOPO**

        
## C06: findItem

**Operazione** findItem(filters)

**Riferimenti** casi d'uso: Elabora Intervento

**Precondizioni** nessuna

**Postcondizioni:**  è stato restiuito in output il codice dell'item se presente
              
## C07: addItem

**Operazione** addItem(itemId,quantity)

**Riferimenti** casi d'uso: Elabora Intervento

**Precondizioni** 

              * E' stato inizializzato un nuovo intervento 
              * Si è in possesso di un codiceItem ottenuto tramite ricerca 

**Postcondizioni:**
           
              * Un istanza ri di rigaIntervento è stata creata (creazione di istanza)
              * L'istanza ri è stata associata all'Intervento corrente (associazione formata)
              * ri.quantita è diventata quantita (attributo modificato)
              * viene aggiornato l'attributo i.ammontare 
              * viene aggiornata la quantità  in magazzino di item relativi a codiceItem (attributo modificato)

## C08: findJobs

**Operazione** findJobs(filters)

**Riferimenti** casi d'uso: Elabora Intervento

**Precondizioni** nessuna 

**Postcondizioni:**  è stato restiuito in output il codice dell'intervento se presente

## C09: closeJob

**Operazione** closeJob(jobId)

**Riferimenti** casi d'uso: Elabora Intervento

**Precondizioni** 

               * è stata creata un istanza i di intervento
               * è stata creata almeno un istanza ri di rigaIntervento associata ad i

**Postcondizioni:**  

                * l'attributo i.completato è diventato true


## C10: makePayment

**Operazione** makePayment(jobId)

**Riferimenti** casi d'uso: Gestione Pagamento

**Precondizioni** 
           
               * Si è in possesso di un codiceIntervento ottenuto tramite ricerca 
               * l'istanza i di intervento avente codiceIntervento=i.codiceIntervento risulta completata
               
**Postcondizioni:**  

               * E' stata creata un istanza p di pagamento (creazione di istanza)
               * L'istanza p è stata associata all'intervento corrente (associazione formata)
               * Gli attributi di p sono stati inizializzati (modifica di attributi)
               * l'attributo i.codicePagamento viene sostituito da p.codicePagamento (modifica attributi) 

# CASO D'USO ELABORA_INTERVENTO


## C01: searchCustomers

**Operazione** searchCustomers(filters)

**Riferimenti** casi d'uso: AvviaIntervento

**Precondizioni** l'utente deve essere loggato nel sistema

**Postcondizioni:**  
 
              * è stato restiuito in output il codice del cliente se presente oppure una lista di clienti             
                qualora i filtri di ricerca siano meno restrittivi