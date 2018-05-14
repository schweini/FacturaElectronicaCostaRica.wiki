# Introduccion

La idea es documentar publicamente como se desarolla e implementa la factura electronica de Costa Rica.

# paso-a-paso
* crear XML de factura - inv2xml
* firmar XML - xmlsec
* obtener OAUTH token (cada vez?) - curl
* crear JSON (incluye el XML) - xml2json
* enviar JSON a Hacienda - curl
* comprobar si factura ha sido aceptada - curl/cron


``

    506 country
    121017 date
    000205860860 id
    	001 sucursal
    	00001 caja
    	01 tipo de comprobante 01 fact, 02 debito, 03 credito, 04 tiquete, 05, aceptacion, 06 confirmacion parcial, 07 confirmacion rechazo
    	0000000187 serial
    1 status 01 normal, 02 contingencia/reemplazo, 03 sin internet
    00000644 security code


# Referencias
* Requisitos de los comprobantes electrónicos http://www.hacienda.go.cr/docs/592da5480729b_Requisitos%20de%20la%20factura%20electronica.pdf
* https://www.colegiocienciaseconomicas.cr/documentos/desarrollo-profesional/junio/charla-Factura-Electronica.pdf
* Implementacion de CRLibre: https://github.com/CRLibre/API_Hacienda
* [Crear archivos XML desde los XSD para pruebas (quitar la parte signature antes)](http://xsd2xml.com/)
* [archivos .xsd (definiciones de estructure de los archivos XML)](https://tribunet.hacienda.go.cr/FormatosYEstructurasXML.jsp#)
* [como obtener datos de acceso y llaves criptograficas](http://www.hacienda.go.cr/docs/59dbd913c8200_Folleto%20de%20Llave%20Criptograficav2.pdf)
* firma criptografica: [aqui en el wiki](https://github.com/schweini/FacturaElectronicaCostaRica/wiki/Firma-criptografica-de-los-archivos-XML)