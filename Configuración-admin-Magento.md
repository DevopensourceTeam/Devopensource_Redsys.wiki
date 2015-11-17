### Ir a Payment Methods (Métodos de pago)

En el menú del admin de Magento accederemos a System > Configuration, una vez dentro buscamos en el sidebar izquierdo el menú Sales(Ventas) y dentro de este menú accederemos a Payment Methods (Métodos de pago).

### Pestañas a configurar

#### 1. Merchant Location

Elegimos el pais que necesitemos para el TPV

#### 2. Redsys | Pago con tarjeta

Rellenamos los campos que describimos seguidamente:

* **Habilitado:** Seleccionaremos "Yes" para que nuestro módulo aparezca en el checkout.
* **Título:** Título que queremos que tenga en nuestra pantalla de checkout.
* **Entorno Real:** Aquí definiremos si estamos utilizando el módulo en producción "Yes" o en un entorno de prueba "No".
* **Nombre del comercio:** Indica el nombre de tu comercio.
* **Número del comercio(FUC):** Número facilitado por la entidad bancaria
* **Clave secreta de encriptación(SHA-256):** Se introduce la clave SHA-256 que tenemos.
* **Número de terminal:** Este número lo proporciona la entidad bancaria.
* **Moneda:** Elige la moneda que necesites para el TPV.
* **Usar SSL en validación:** Se debe marcar esta opción como "No"
* **Crear factura automáticamente:** Marcar en "Yes" si quieres que genere una factura automáticamente solo si el pago es realizado con éxito.
* **Nuevo estado del pedido:** Selecciona el estado del pedido antes de entrar al TPV.
* **Estado para pedido al entrar en TPV:** Selecciona el estado del pedido al entrar al TPV.
* **Estado para pedido cancelado por Redsys:** Selecciona el estado del pedido cuando es cancelado por Redsys.
* **Estado para pedido validado por Redsys:** Selecciona el estado del pedido cuando es validado por Redsys.
* ****