Niðanfyri verður gjøgnumgingið eitt einfalt dømi av einum Java-veitara til Heldina.

Ætlanin er at menna eina einfalda web-tænastu `addNumbers(a,b)` sum svarar við úrslitinum `a+b`.

Gjøgnumgongdin byggur á tilfarið frá Java-workshoppini um Heldina, men útgreinar nærri hvørji stig eru neyðugt fyri at fáa ment ein veitara.

# Karmar

Áðrenn tað er møguligt at kalla ein veitari umvegis Heldina, so er fylgjandi neyðugt at fingið skrásett og góðkent íbinding av veitara í einum trygdarambætara.

Vegleiðingar viðvíkandi hesum eru at finna á síðuni http://www.talgildu.fo/heldin/heldin/

Í samband við hetta dømi er ein veitari við navninum `kli-util-v1` skrásettur í test-trygdarambætaranum hjá Klintra. Tá skrásetingin er góðkend sæst hetta í umsitingarskipanini hjá trygdarambætaranum. 

Loggað á umsitingina av trygdarambætaranum og í valmyndini velur tú "Databases/Registries". Nú sæst eitt yvirlit yvir skrásettar vevtænastuveitarar. Um veitarin ikki var góðkendur, so hevði veitara-navnið verið litað reytt.
 
![](https://cloud.githubusercontent.com/assets/22275131/25604326/e39d1040-2f02-11e7-883d-755dfe8d4145.png)

# Umhvørvi

Til menningina er brúkt fylgjandi:

* Java 1.8.101
* Eclipse Luna
* Apache CXF 3.1.11
* Apache Tomcat 7.0.75

Stýriskipanini er Windows 10

# Stovnað prosjekt

Tendra Eclipse og stovna eitt nýtt prosjekt. Í valmyndini velur tú "File->New->Dynamic Web Project"

![](https://cloud.githubusercontent.com/assets/22275131/25605885/4e7d9b18-2f0e-11e7-8848-f8d54c1962f9.png)

* Gev prosjektinum navn "HeldinVeitari".
* Vel eina "Project Location" 
* Peika á Apache Tomcat 7 sum "Target runtime"
* Trýst á ”Finish” soleiðis at prosjektið verður stovnað

# Stovna WSDL-fílu

Dokumentatiónin av X-Road viðmælur at vevtænastan fyrst verður definera í WSDL-skjalinum. Hetta verður eisini nevnt [Contract-First](http://docs.spring.io/spring-ws/sites/1.5/reference/html/why-contract-first.html). 

Men afturat vanligu WSDL 1.1 spesifikatiónini, so krevur Heldin at nøkur serlig _name space_ og feltir er ásett í WSDL-skjalinum (sí [http://x-road.ee/docs/eng/x-road_service_protocol.pdf](http://x-road.ee/docs/eng/x-road_service_protocol.pdf).



# Stovna web.xml fílu

Høgra-klikk á prosjektið í Eclipse og vel "Java EE Tools -> Generate Deployment Descriptor"

![](https://cloud.githubusercontent.com/assets/22275131/25625919/21d0010a-2f5e-11e7-90c0-304456f0b844.png)
