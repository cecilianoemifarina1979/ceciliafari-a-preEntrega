# Proyecto de Automatización - Saucedemo

Este es un proyecto donde automatice algunas pruebas de la página *Saucedemo* usando *Python, **Selenium* y *Pytest*.

En el archivo test_saucedemo.py vas a encontrar tres pruebas básicas:
* Que el inicio de sesión funcione bien.
* Que los productos carguen correctamente en la pantalla.
* Que un producto se sume al carrito y se mantenga ahí al ir a ver la compra.

## Archivos principales
* tests/: Acá adentro están guardados los test.
* utils/helpers.py: Tiene la función para abrir el navegador y loguearse automáticamente sin repetir código.
* conftest.py: Se encarga de abrir Chrome antes de cada test y cerrarlo al terminar.

## Cómo correrlo en una computadora
1. Primero, instalá las librerías necesarias ejecutando esto en la terminal:
   pip install -r requirements.txt
   