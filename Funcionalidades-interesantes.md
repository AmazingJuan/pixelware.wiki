### En esta página describiremos algunas funcionalidades interesantes con las que cuenta nuestra aplicación

## Descripción generada por IA de los productos

En la página de detalle de cada uno de los productos, se encuentra un botón que permite generar, por medio de inteligencia artificial, una descripción más completa del producto en el que está interesado el usuario; permitiéndole conocer aún más sobre el mismo y tomar una mejor decisión de compra.

Esta funcionalidad se encuentra implementada en:

* El archivo: app\Services\OpenAIService.php
* El archivo: app\Http\Controllers\User\ProductController.php en la función moreInfo

## Descarga de PDF con el detalle de la orden

En la página de detalle de cada orden realizada por el usuario, se encuentra un botón que le permite al usuario descargar un archivo PDF con el resumen de la orden correspondiente.

Esta funcionalidad se encuentra implementada en:

* El archivo: app\Http\Controllers\User\OrderController.php en la función downloadPdf
* Utiliza el archivo resources\views\user\orders\pdf.blade.php para dar formato al PDF

## Top 3 productos por rating

La aplicación cuenta con una página donde el usuario podrá ver los tres productos con mayor puntuación promedio en toda la tienda.

Esta funcionalidad se encuentra implementada en:

* El archivo app\Repositories\ProductRepository.php en la función topThreeRating
* El archivo app\Http\Controllers\User\ProductController.php en la función rankingRating

## Top 3 productos por ventas

La aplicación permite al usuario ver los tres productos con la mayor cantidad de ventas en toda la tienda.

Esta funcionalidad se encuentra implementada en:

* El archivo app\Repositories\ProductRepository.php topThreeSales
* El archivo app\Http\Controllers\User\ProductController.php en la función rankingSales

