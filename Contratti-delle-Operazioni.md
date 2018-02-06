# **UC1 - AVVIA_INTERVENTO**

## _C01: searchCustomers_

**Operazione** searchCustomers(filters)

**Riferimenti** casi d'uso: AvviaIntervento

**Precondizioni** l'utente deve essere loggato nel sistema

**Postcondizioni:**  
 
              * è stato restiuito in output il codice del cliente se presente oppure una lista di clienti             
                qualora i filtri di ricerca siano meno restrittivi


## _C02: getOwnerVehicle(customerid)_

**Operazione** getOwnerVehicle(customerid)

**Riferimenti** casi d'uso: AvviaIntervento

**Precondizioni** l'utente deve essere loggato nel sistema

**Postcondizioni:**  
 
              * viene restituita la lista dei veicoli appartenenti al cliente avente codice pari a "customerid"

## _C03: newJob_

**Operazione** newJob(vehicleId)

**Riferimenti** casi d'uso: AvviaIntervento

**Precondizioni** l'utente Addetto Vendite deve essere loggato nel sistema

**Postcondizioni:**
           
              * L'istanza i di intervento è stata creata (creazione di istanza)
              * L'istanza i viene associata al veicolo (associazione formata)
              * Gli attributi di i sono stati inizializzati (modifica di attributi)
   
             
## _C04:addCustomer_

**Operazione** addCustomer(Customer Data)

**Riferimenti** casi d'uso: AvviaIntervento

**Precondizioni** il cliente non esiste nel sistema

**Postcondizioni:**  

              * L'Istanza  c di Cliente è stata creata (creazione di istanza)

                     
## _C05:addVehicle_

**Operazione** addVehichle(Vehicle Data)

**Riferimenti** casi d'uso: AvviaIntervento

**Precondizioni** il veicolo non esiste nel sistema

**Postcondizioni:**  

              * L'Istanza  v di Veicolo è stata creata (creazione di istanza)
    

# **UC2 - ELABORA_INTERVENTO**


## _C06: searchJobs_

**Operazione** searchJobs(filters)

**Riferimenti** casi d'uso: ElaboraIntervento

**Precondizioni** l'utente deve essere loggato nel sistema

**Postcondizioni:**  
 
              * è stato restiuito in output il codice dell'intervento, se presente, oppure una lista di interventi             
                qualora i filtri di ricerca siano meno restrittivi


## _C07: searchSpareParts_

**Operazione** searchSpareParts(filters)

**Riferimenti** casi d'uso: ElaboraIntervento

**Precondizioni** l'utente deve essere loggato nel sistema

**Postcondizioni:**  
 
              * è stato restituito in output il codice del pezzo di ricambio, se presente, oppure una lista di pezzi             
                di ricambio qualora i filtri di ricerca siano meno restrittivi


## _C08: selectSpareParts_

**Operazione** selectSpareParts(sparePartId, quantity)

**Riferimenti** casi d'uso: ElaboraIntervento

**Precondizioni** l'utente deve essere loggato nel sistema

**Postcondizioni:**  
 
              * è stato aggiunto il pezzo di ricambio selezionato all'intervento in lavorazione.               
              * è stata aggiornata la disponibilità del relativo pezzo di ricambio in magazzino   
                


## _C09: searchService_

**Operazione** searchService(filters)

**Riferimenti** casi d'uso: ElaboraIntervento

**Precondizioni** l'utente deve essere loggato nel sistema

**Postcondizioni:**  
 
              * è stato restituito in output il codice del servizio, se presente, oppure una lista di servizi             
                qualora i filtri di ricerca siano meno restrittivi


## _C10: selectService_

**Operazione** selectService(serviceId, quantity)

**Riferimenti** casi d'uso: ElaboraIntervento

**Precondizioni** l'utente deve essere loggato nel sistema

**Postcondizioni:**  
 
              * è stato aggiunto il servizio selezionato all'intervento in lavorazione     
                

## _C11: closeJob_

**Operazione** closeJob(jobId)

**Riferimenti** casi d'uso: Elabora Intervento

**Precondizioni** 

               * è stata creata un istanza i di intervento
               * è stata creata almeno un istanza ri di rigaIntervento associata ad i

**Postcondizioni:**  

                * l'attributo i.completed è diventato TRUE

