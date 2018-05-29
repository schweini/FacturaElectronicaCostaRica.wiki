
> Firma XAdES-EPES v.1.3.2. o superior.

> Este nodo, por medio del estándar de XAdES permite
> realizar varias firmas al documento XML, con el fin que el
> emisor pueda cumplir con lo estipulado en la normativa
> vigente, con relación a que todo comprobante debe de ser
> firmado por el emisor electrónico, y adicionalmente en
> aquellos casos donde el “Emisor-receptor-electrónico”
> requiera que dicho comprobante cuente con la firma del
> receptor con el objetivo de cumplir con lo establecido en la
> Ley 8454 denominada “Ley de certificados, firmas digitales
> y documentos electrónicos”, para que dicho comprobante
> se convierta en un título ejecutivo tal como lo establece los
> artículos 460 y 460 bis del código de comercio, lo pueda
> hacer sin ningún problema.

> Por otra parte todo archivo XML generado por un emisorreceptor
> electrónico y receptor electrónico-no emisor, que
> se encuentre obligado hacer uso de comprobantes
> electrónicos debe de ser enviado a la Dirección General de
> Tributacion para su respectiva validación una vez generado
> y firmado por el emisor, esto conforme lo indicado en el
> artículo 9, de la resolución DGT-R-48-2016 del 7 de
> octubre de 2016 denominada “Comprobantes
> electrónicos”, no obstante el archivo XML del comprobante
> electrónico el cual además de contar con la firma del
> emisor se le incorpora la firma del receptor no se requiere
> que sea enviado a la Dirección General de Tributacion al
> ser este comprobante únicamente para uso comercial, ya
> que para fines tributarios será válido el primer archivo
> enviado por el emisor conforme lo indicado en el artículo 9
> en mención, así como sus respectivos mensajes de
> confirmación.”


Fuente: [“ESPECIFICACIONES TÉCNICAS Y FORMATO DE LOS DOCUMENTOS ELECTRÓNICOS”](https://tribunet.hacienda.go.cr/docs/esquemas/2016/v4.1/ANEXOS_Y_ESTRUCTURAS_version_4.1.pdf)

# parece funcionar con xmlsec1 !!!:
# (mentira, todavia no)
 # agregar este texto antes del final del XML (justo antes del </FacturaElectronica>
```
  <ds:Signature xmlns:ds="http://www.w3.org/2000/09/xmldsig#">
    <ds:SignedInfo>
      <ds:CanonicalizationMethod Algorithm="http://www.w3.org/TR/2001/REC-xml-c14n-20010315"/>
      <ds:SignatureMethod Algorithm="http://www.w3.org/2001/04/xmldsig-more#rsa-sha256"/>
      <ds:Reference>
        <ds:Transforms>
          <ds:Transform Algorithm="http://www.w3.org/2000/09/xmldsig#enveloped-signature"/>
        </ds:Transforms>
        <ds:DigestMethod Algorithm="http://www.w3.org/2001/04/xmlenc#sha256"/>
        <ds:DigestValue />
      </ds:Reference>
      <ds:Reference Type="http://uri.etsi.org/01903#SignedProperties">
        <ds:DigestMethod Algorithm="http://www.w3.org/2001/04/xmlenc#sha256"/>
        <ds:DigestValue />
      </ds:Reference>
    </ds:SignedInfo>
    <ds:SignatureValue />
    <ds:KeyInfo>
      <ds:X509Data />
    </ds:KeyInfo>
  </ds:Signature>
```
Correr el siguiente comando:
`xmlsec1 sign --pkcs12 01234567890.p12 --pwd 1234  factura.notSigned.xml > factura.signed.xml`

# mandar a hacienda:
* obtener tokens y eso: https://www.flecharoja.com/blog/2017-12/mh-guia-idp/
`curl`

# Referencias
* todo el proceso: https://flecharoja.com/blog/2017-11/integracion-factura-digital/
* API de CRLibre, incluye cosas de X509: https://github.com/CRLibre/API_Hacienda/blob/master/api/contrib/signXML/Firmadohaciendacr.php
* https://github.com/johann04/xades-signer-cr
* https://github.com/luisgoncalves/xades4j/issues/134
* https://social.msdn.microsoft.com/Forums/es-ES/18166d00-8f90-48fb-8154-0563fe6f8229/firmar-xml-con-xadesepes?forum=dotnetes
* XMLSIGs (microsoft) https://msdn.microsoft.com/en-us/library/ms996502.aspx
* https://github.com/PeculiarVentures/xadesjs/issues/54
* xmlsec examples (has a X509 example) : https://users.dcc.uchile.cl/~pcamacho/tutorial/web/xmlsec/xmlsec.html
