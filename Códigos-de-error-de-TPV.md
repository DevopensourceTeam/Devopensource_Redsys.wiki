Para ver el código de error generado en la pasarela de TPV clickamos con el botón derecho del raton sobre el mensaje de error **"No se puede realizar la operación"** y vamos a inspeccionar elemento: 

[[images/inspeccionar-elemento.png]]

Esto nos abrirá una nueva ventana en la pantalla donde estamos y podremos ver el código de error clickando en la flecha que hay a la izquierda en la etiqueta **p**: 

[[images/ver-codigo_error.png]]

_NOTA: Para facilitar la búsqueda del error, estos están ordenados por número de menor a mayor._

* **SIS0298:** El comercio no permite realizar operaciones de Tarjeta en Archivo.
* **SIS0319:** El comercio no pertenece al grupo especificado en Ds_Merchant_Group.
* **SIS0321:** La referencia indicada en Ds_Merchant_Identifier no está asociada al
comercio.
* **SIS0322:** Error de formato en Ds_Merchant_Group.
* **SIS0325:** Se ha pedido no mostrar pantallas pero no se ha enviado ninguna
referencia de tarjeta.
* **SIS0334:** La transacción excede el limite impuesto por el banco.
* **SIS0429:** Error en la versión enviada por el comercio en el parámetro Ds_SignatureVersion. 
* **SIS0430:** Error al decodificar el parámetro Ds_MerchantParameters. 
* **SIS0431:** Error del objeto JSON que se envía codificado en el parámetro Ds_MerchantParameters 
* **SIS0432:** FUC del comercio erróneo.
* **SIS0433:** Terminal del comercio erróneo. 
* **SIS0434:** Ausencia de número de pedido en la operación enviada por el comercio. 
* **SIS0435:** Error en el cálculo de la firma.