## Extensie installeren in Microsoft Visual Studio Code  

Om een externe verbinding op te zetten naar de rapberry pi moet er een extensie worden geinstalleerd in visual studio code.  
Open Visual Studio Code en voer onderstaande stappen uit.  

1: Klik links op het extensions icoon  
2: Type boven in de zoekbalk: ssh  
3: Selecteer in de zoekresultaten op 'Remote - SSH'   
4: Klik op 'install'  

[[/images/ssh_extension.png|installeren ssh extensie]]

## Externe verbindingen toevoegen:  

klik op de F1 functie-toets (voor een aantal gebruikers geld Fn+F1)  
In de popup die boven in het scherm verschijnt type je: Remote SSH: Open Configuration File ...  
Visual Studio Code werkt met autocompletion, je kan na een aantal letters de juiste optie aanklikken  

[[/images/open_remote_ssh_config.png|open remote ssh config]]  


Vervolgens selecteer je welk bestand je wilt openen.  
Kies: C:\Users\Jouw_Username\.ssh\config  

[[/images/selecteer_config_file.png|selecteer config file]]  


Plak onderstaande configuratie in het bestand en sla het bestand op.  

Host Raspberry3#01  
    HostName 10.42.0.176  
    user "KadasterUserName"   
    port 22  

Host Raspberry3#02  
    HostName 10.42.0.252  
    user "KadasterUserName"  
    port 22  

Host Raspberry3#03  
    HostName 10.42.0.119  
    user "KadasterUserName"  
    port 22  

P.S.Het kan voorkomen dat een verbinding niet langer werkt omdat een Pi een ander IP-adres heeft gekregen. 
Je moet dan even het het ipadres wijzigen in C:\Users\Jouw_Username\.ssh\config.  

## Externe verbinding opzetten

Start de 'Remote Explorer' door links op het 'Remote Explorer' icoon te klikken.  
Selecteer de gewenste Raspberry Pi en start de verbindings-opbouw door op het icoontje achter de door jou gekozen verbinding te klikken.  

[[/images/selecteer_verbinding.png|selecteer verbinding]]  

De eerste keer dat je een verbinding opzet er toestemming gevraagd om een authorisatie-sleutel op je systeem op te slaan.wordt er om een, selecteer 'Continue' om verder te gaan.  

[[/images/ssh_key.png|bevestig ssh key]]  

Nadat de ssh key is weggeschreven naar je laptop wordt er gevraagd je wachtwoord in te voeren. Dit is voor iedere gebruiker "kadaster". Nadat je het wachtwoord hebt ingetypt bevestig je door op Enter te klikken.  

[[/images/wachtwoord.png|wachtwoord invoeren]]  

