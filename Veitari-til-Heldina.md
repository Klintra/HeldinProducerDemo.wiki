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

Til hesa gjøgnumgongdina er ein skabelón at finna í fíluni. Skabelónin inniheldur grund-bygnaðin av einum WSDL-skjali sum krevst av einum veitaratænastu. 

Í Eclipse-prosjektinum far undir WebContent og stovna fíluna `WEB-INF/wsdl/heldinVeitari.wsdl`. Kopiera alt frá wsdl-skabelóni til ný-stovnaðu WSDL-fíluna. 

## Áset veitara-navn í WSDL-fílu

Fyrst skal navnið á veitara-tænastuni ásetast í WSDL-fíluna.

Hetta er á øllum teimum støðum har tað í skabelónini stendur `<!--PRODUCER-->`.

![](https://cloud.githubusercontent.com/assets/22275131/25626827/071f56be-2f61-11e7-9acd-a8d6e01729e1.png)

Brúka _Find/Replace_ í Eclipse og broyt `<!--PRODUCER-->` til `kli-util-v1`. Hetta skal viðføra 5 rættingar í WSDL-skjalinum. 

![](https://cloud.githubusercontent.com/assets/22275131/25626906/43d87ec8-2f61-11e7-9638-ac9bb168022b.png)

## Tillaga WSDL-fílu, schema

Fyrsta broytingin í WSDL-fíluni er at áseta schema-broytingar til _request_ og _response_ elementini.

XML-kodan niðanfyri vísur WSDL-elementini fyri _addNumbers_ og _addNumbersResponse_.

Legg merki til:

* `xrd:title` feltini, sum eru frá x-road namespace'inum.
* _Request_-parametrarnir verða endurtiknir í _addNumbersResponse_ definitiónini.

Kopiera WSDL-koduna niðanfyri inn í WSDL-fíluna har tað stendur _Insert implementation specific schema_:

![](https://cloud.githubusercontent.com/assets/22275131/25627533/279bf1ac-2f63-11e7-8c94-6b27f9bd1f4b.png)

WSDL-kodan at kopiera:

    <element name="addNumbers">
	<complexType>
	  <sequence>
		<element name="request">
		  <complexType>
			<sequence>
			  <element name="firstInteger" type="integer">
				<annotation>
				  <appinfo>
					<xrd:title xml:lang="en">First integer in addition</xrd:title>
				  </appinfo>
				</annotation>
			  </element>
			  <element name="secondInteger" type="integer">
				<annotation>
				  <appinfo>
					<xrd:title xml:lang="en">Second integer in addition</xrd:title>
				  </appinfo>
				</annotation>
			  </element>
			</sequence>
		  </complexType>
		</element>
	  </sequence>
	</complexType>
	</element>
	<element name="addNumbersResponse">
	<complexType>
	  <sequence>
		<element name="request">
		  <complexType>
			<sequence>
			  <element name="firstInteger" type="integer">
			  </element>
			  <element name="secondInteger" type="integer">
			  </element>
			</sequence>
		  </complexType>
		</element>
		<element name="response">
		  <complexType>
			<sequence>
			  <element minOccurs="0" name="faultCode" type="xrd:faultCode"/>
			  <element minOccurs="0" name="faultString" type="xrd:faultString"/>
			  <element name="result" type="integer">
				<annotation>
				  <appinfo>
					<xrd:title xml:lang="en">Result of addition</xrd:title>
				  </appinfo>
				</annotation>
			  </element>
			</sequence>
		  </complexType>
		</element>
	  </sequence>
	</complexType>
    </element>


## Tillaga WSDL-fílu, messages

Síðani skulu message-elementini kopierast inn í WSDL-fíluna har tað stendur _Insert implementation specific messages_:

![](https://cloud.githubusercontent.com/assets/22275131/25628038/0e7dd2f6-2f65-11e7-82c8-7257a795ed20.png)

WSDL-kodan at kopiera:

	<message name="addNumbers">
		<part name="body" element="tns:addNumbers"/>
	</message>
	<message name="addNumbersResponse">
		<part name="body" element="tns:addNumbersResponse"/>
	</message>

## Tillaga WSDL-fílu, portType/operation

Undir _portType_ í WSDL-skjalinum skal nú definerast operatiónin _addNumbers_.

Kopiera WSDL-koduna niðnafyri inn har sum tað stendur _insert implementation specific operations_

![](https://cloud.githubusercontent.com/assets/22275131/25628147/7c7fec12-2f65-11e7-9a38-345cadfee002.png)

WSDL-kodan at kopiera:

		<operation name="addNumbers">
			<documentation><xrd:title>addNumbers</xrd:title></documentation>
			<input message="tns:addNumbers"/>
			<output message="tns:addNumbersResponse"/>
		</operation>

## Tillaga WSDL-fílu, binding/operation

Til seinast skal operatiónin eisini skrásetast sum ein _SOAP_-tænasta í WSDL-skjalinum.

Kopiera koduna niðanfyri inn í WSDL-fíluna har tað stendur _Insert implementation specific binding_.

Legg merki til:

* Serliga `xrd:version` felti
* Definitiónina av _header_-feltinum í bæði _input_ og _output_ pørtunum.

![](https://cloud.githubusercontent.com/assets/22275131/25631154/d357fef8-2f6f-11e7-8b02-3dc800369bbc.png)

WSDL-kodan at kopiera:

		<operation name="addNumbers">
			<soap:operation soapAction="" style="document"/>
			<xrd:version>v1</xrd:version>
			<input>
				<soap:body parts="body" use="literal"/>
				<soap:header message="tns:standardheader" part="consumer" use="literal"/>
				<soap:header message="tns:standardheader" part="producer" use="literal"/>
				<soap:header message="tns:standardheader" part="userId" use="literal"/>
				<soap:header message="tns:standardheader" part="id" use="literal"/>
				<soap:header message="tns:standardheader" part="service" use="literal"/>
			</input>
			<output>
				<soap:body parts="body" use="literal"/>
				<soap:header message="tns:standardheader" part="consumer" use="literal"/>
				<soap:header message="tns:standardheader" part="producer" use="literal"/>
				<soap:header message="tns:standardheader" part="userId" use="literal"/>
				<soap:header message="tns:standardheader" part="id" use="literal"/>
				<soap:header message="tns:standardheader" part="service" use="literal"/>
			</output>
		</operation>

## Knýta Apache CXF til prosjekt

Áðrenn vit fara at framleiða Java-kodu frá WSDL-fíluni, er neyðugt at knýta CXF til Eclipse-prosjektið.

Høgra-klikk á prosjektið í Eclipse og vel _Properties_.

Leita eftir _Java Build Path_ sum myndin vísur niðanfyri.

![](https://cloud.githubusercontent.com/assets/22275131/25631437/bb06d832-2f70-11e7-9fda-8824a12e6c3f.png)

Vel _Add Library_ og _CXF Runtime_

![](https://cloud.githubusercontent.com/assets/22275131/25642036/8d5494a2-2f97-11e7-92cd-9104b6fa5494.png)

Á næsta skermi er helst neyðugt at stovna eina tilvísing til Apache CXF.

![](https://cloud.githubusercontent.com/assets/22275131/25642088/d6605d5c-2f97-11e7-89a1-c627e433dea4.png)

Trýst á "Configure installed libraries" og vel _Add..._

![](https://cloud.githubusercontent.com/assets/22275131/25642118/19afc93a-2f98-11e7-8c58-cab4c058f06f.png)

Vel faldaran har Apache CXF 3.1.11 er installera og trýst á _Finish_. Á næsta skerminum setur tú flugubein við nýggju tilvísingina til Apache CXF 3.1.11 og trýstur á **Ok**.

![](https://cloud.githubusercontent.com/assets/22275131/25642181/7c12f93a-2f98-11e7-9344-f88b613e3fb1.png)

Vel tilvísingina til _Apache CXF 3.1.11_ og trýst á **Finish**.

Nú skuldi yvirlitið yvir Libraries sæð soleiðis út:

![](https://cloud.githubusercontent.com/assets/22275131/25642266/082243ae-2f99-11e7-8518-6c87c7e4c772.png)

# Framleiða Java-fílur frá WSDL

Út frá kontraktini í WSDL-fíluni kunnu vit nú brúka _wsdl2java_ frá [Apache CXF](http://cxf.apache.org/) at framleiða java-koduna sum er grundarlagið undir SOAP veitaratænastuni.

>Í hesum døminum gangið eg út frá at Apache CXF er installera í faldaran `c:\tools\apache-cxf-3.1.11\`

Opna commando-promptin og far til rót-faldaran í Eclipse-prosjektinum og koyr fylgjandi kommandi:

    c:\tools\apache-cxf-3.1.11\bin\wsdl2java.bat -d src -p http://kli-util-v1.x-road.eu/producer=eu.x_road.kli_util_v1.producer -impl -validate -exsh true -dns true -dex true -autoNameResolution -verbose -defaultValues -fe jaxws21 -db jaxb -wv 1.1 WebContent\wsdl\heldinProducerDemo.wsdl

Niðanfyri sæst hvussu úrslitið er á skerminum aftaná at kommandoin er koyrd:

![](https://cloud.githubusercontent.com/assets/22275131/25680948/d41f2454-3052-11e7-82bb-73a03391ff3f.png)

Dagfør fílurnar í Eclipse-prosjektinum eftirkanna at kodan sum er framleidd av _wsdl2java_liggur ár røttum stað.

![](https://cloud.githubusercontent.com/assets/22275131/25681122/807d5c8e-3053-11e7-8e78-fc7be18cf303.png)

# Skriva java-koduna til veitaratænastuna

Vit eru nú komin hartil, at klárt er at skriva koduna til funktiónina _addNumbers_.

Men harumframt skulu vit eisini skriva funktiónina _listMethods_, sum Heldin krevur skal lista tær funktiónir sum veitara-tænastan bjóðar frá á Heldini.

## Funktiónin addNumbers

Opna fíluna `eu.x_road.kli_util_v1.producer.HeldinProducerPortImpl` og innset koduna niðanfyri í  staðin fyri koduna sum wsdl2java hevur framleitt fyri funktiónina `addNumbers`:

    public void addNumbers(eu.x_road.kli_util_v1.producer.AddNumbers.Request request, java.lang.String consumer, 
		java.lang.String producer, java.lang.String userId, java.lang.String id, java.lang.String service, 
		javax.xml.ws.Holder<eu.x_road.kli_util_v1.producer.AddNumbersResponse.Request> request1, 
		javax.xml.ws.Holder<eu.x_road.kli_util_v1.producer.AddNumbersResponse.Response> response, 
		javax.xml.ws.Holder<java.lang.String> consumer1, javax.xml.ws.Holder<java.lang.String> producer1, 
		javax.xml.ws.Holder<java.lang.String> userId1, javax.xml.ws.Holder<java.lang.String> id1, 
		javax.xml.ws.Holder<java.lang.String> service1) { 
        LOG.info("Executing operation addNumbers");
        try {
        	int firstInteger = request.getFirstInteger().intValue();
        	int secondInteger = request.getSecondInteger().intValue();
        	int result = firstInteger + secondInteger;
        	
        	eu.x_road.kli_util_v1.producer.AddNumbersResponse.Request request1Value = new eu.x_road.kli_util_v1.producer.AddNumbersResponse.Request();
            request1Value.setFirstInteger(new java.math.BigInteger(Integer.toString(firstInteger)));
            request1Value.setSecondInteger(new java.math.BigInteger(Integer.toString(secondInteger)));
            request1.value = request1Value;

            eu.x_road.kli_util_v1.producer.AddNumbersResponse.Response responseValue = new eu.x_road.kli_util_v1.producer.AddNumbersResponse.Response();
            responseValue.setResult(new java.math.BigInteger(Integer.toString(result)));
            response.value = responseValue;

            consumer1.value = consumer;
            producer1.value = producer;
            userId1.value = userId;
            id1.value = id;
            service1.value = service;
        } catch (java.lang.Exception ex) {
            ex.printStackTrace();
            throw new RuntimeException(ex);
        }
    }

Ger síðani tað saman fyri funktiónina `listMethods`.

    public eu.x_road.xsd.x_road.ListMethodsResponse listMethods(java.lang.Object body) { 
        LOG.info("Executing operation listMethods");
        System.out.println(body);
        try {
            eu.x_road.xsd.x_road.ListMethodsResponse _return = new eu.x_road.xsd.x_road.ListMethodsResponse();
            eu.x_road.xsd.x_road.ListMethodsResponse.Response _returnResponse = new eu.x_road.xsd.x_road.ListMethodsResponse.Response();
            java.util.List<java.lang.String> _returnResponseItem = new java.util.ArrayList<java.lang.String>();
            java.lang.String _returnResponseItemVal1 = "kli-util-v1.addNumbers.v1";
            _returnResponseItem.add(_returnResponseItemVal1);
            _returnResponse.getItem().addAll(_returnResponseItem);
            _return.setResponse(_returnResponse);
            return _return;
        } catch (java.lang.Exception ex) {
            ex.printStackTrace();
            throw new RuntimeException(ex);
        }
    }

Legg merki til navna-mynstri sum verður til navnið hjá funktiónini í Heldini `kli-util-v1.addNumbers.v1`. 

* Fyrsti partur av navninum er navnið á veitaratænastuni, soleiðis sum vit hava kalla hana í Heldini. 
* Síðani kemur navni á sjálvari funktiónini
* Til seinast kemur útgávu-nummari, sum eisini er at finna aftur í WSDL-fíluni.

# Klárgering áðrenn tænastan kann koyra í Tomcat

Áðrenn vit kunnu royndarkoyra tænastuna í Tomcat, skulu vit klárgera prosjektið.

