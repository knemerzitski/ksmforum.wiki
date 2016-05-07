### Jõudlustestid

##### Apache JMeter
###### Summary Report  
![Pilt](https://raw.githubusercontent.com/kekku500/ksmforum/master/testing/j%C3%B5udlustestid/jmeter_summaryreport.png) 
###### Response Time  
![Pilt](https://raw.githubusercontent.com/kekku500/ksmforum/master/testing/j%C3%B5udlustestid/jmeter_responsetime.png)  

Samples 2000 = 20 x 100. 20 kasutajat 100 korda tegid päringuid.  
Average, Min, Max, Std. Dev on päringu reaktsiooniaeg millisekundites.  
Throughput on päringute arv sekundis.  

Vigu päringutes ei tekkinud (error 404 jne).

##### Online stress test - loadimpact.com
![Pilt2](https://raw.githubusercontent.com/kekku500/ksmforum/master/testing/j%C3%B5udlustestid/loadimpact1.png)
Eirik on pede
![Pilt3](https://raw.githubusercontent.com/kekku500/ksmforum/master/testing/j%C3%B5udlustestid/loadimpact2.png)

Virtuaalkasutajate arvu järjest tõsteti kuni 50-ni. Test kestis 5 minutit.

Teatud hetkel veebiserver enam andmebaasi ligi ei pääsenud ning foorumis ringi liikuda ei saanud. Kõik, mis andmebaasiga kokku ei puutunud, oli kogu testi vältel kättesaadav.