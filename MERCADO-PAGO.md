**Descripción**

Esta aplicación integra Mercado Pago Checkout Pro para procesar pagos de manera segura, utilizando Angular 17 en el frontend y Django en el backend. El flujo asegura la creación, actualización y visualización de órdenes de compra, con manejo automático de estados mediante webhooks

**Frontend**

1. El usuario elige un producto y hace clic en “Pagar”.
1. Angular llama a tu backend Django para generar una preferencia de pago.
1. Esto evita exponer tu access token de Mercado Pago al frontend.
1. Django devuelve al frontend un init_point o preference_id.
1. Angular redirige al usuario a Mercado Pago Checkout (web o SDK) usando ese init_point.
1. Ademas se redirecciona al componente ProcesandoPago, donde se muestra el mensaje "Procesando el pago" . Tambien se inicializa un pooling que solicita cada 5segundos a MercadoPagoService el estado del pago mercadoPagoService.Consultarestadopago cuando estadopago==”aprobado”
1. El usuario completa el pago en Mercado Pago.
1. Mercado Pago redirige o notifica a tu backend sobre el resultado, se detiene el pooling y se ejecuta getCarrito(), y si el estado es aprobado 9.	Cierra el carrito, actualiza el stock, pedidos pasa de pendiente a aprobado.

**Backend**
1. Instalar y configurar mercadopago
1. Crear un endpoint para generar la preferencia
1. en views.py se configura la vista para recibir notificaciones de Mercado Pago (webhook)


