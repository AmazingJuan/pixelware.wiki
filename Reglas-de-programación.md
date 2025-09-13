Este documento define las reglas esenciales de programación que deben cumplirse en el desarrollo del proyecto.  
Si alguien realiza un *push* que no siga estas reglas, deberá ser remitido a esta documentación.

---

## 📌 Reglas para Controladores
- ❌ Nunca usar `echo` dentro de un controlador.  
- ✅ Todo retorno debe ser mediante `return response(...)` o `return view(...)`.  
- ✅ Mantener los controladores "limpios", sin validaciones o reglas de negocio en lo menos posible.
- ✅ Usar nombres significativos y en inglés (ejemplo: `UserController`, `OrderController`).
- ✅ SIEMPRE incluir tipado de retorno y de parámetros.
- ✅ A la hora de mandar datos a la vista, agruparlos con un viewData.
- ✅ Siempre usar `use` para las importaciones (en especial las de tipos de retorno y parámetros).

---

## 📌 Reglas para Modelos
- ✅ Cada tabla debe tener un modelo correspondiente.
- ✅ Definir siempre las relaciones (`hasOne`, `hasMany`, `belongsTo`, etc.).  
- ✅ Usar *fillable* para evitar asignación masiva insegura.  
- ✅ No incluir lógica de negocio en los modelos, solo reglas de datos, validaciones y relaciones.  
- ✅ Seguir la convención de nombres en singular (ejemplo: `User`, `Product`).
- ✅ Aquí incluir las validaciones de los datos con `validate()`.  

---

## 📌 Reglas para Vistas
- ✅ Todas las vistas deben estar en formato **Blade** (`.blade.php`).  
- ✅ Cada vista debe extender del layout `layouts.app`.  
- ❌ Nunca abrir y cerrar PHP (`<?php ?>`) dentro de las vistas, usar sintaxis Blade (`{{ }}`, `@foreach`, etc.).  
- ✅ Evitar lógica compleja en las vistas; esta debe estar en otro archivo.  
- ✅ Los archivos de vistas deben estar organizados en carpetas según su módulo (ejemplo: `user/index.blade.php`).  
- ❌ No tener textos quemados en las vistas, hacer uso de **lang**.  

---

## 📌 Reglas para Rutas
- ✅ Toda ruta debe estar asociada a un **controlador**, nunca definir lógica en `web.php` o `api.php`.  
- ✅ Usar el routeo por String para mantener consistencia, un ejemplo: `Route::get('/', 'App\Http\Controllers\HomeController@index')->name('home.index');`
- ✅ Usar nombres de rutas (`->name('users.index')`) para evitar *hardcodear* URLs en las vistas.  
- ✅ Mantener separadas las rutas de `web.php` y `api.php` de acuerdo al propósito.

---

## 📌 Reglas Generales
- ✅ Usar **migraciones** para cualquier cambio en la base de datos.
- ✅ Usar **Laravel Pint** para formatear el código antes de hacer *commit*.  
- ✅ Todo código debe ser revisado mediante *pull requests* antes de fusionarse con `main`.  
- ✅ Usar inglés en nombres de clases, métodos, variables y migraciones.

---

# 📝 Estándares de Nombramiento

A continuación se definen las convenciones de nombres que deben seguirse en el proyecto para mantener la coherencia y legibilidad del código.

| Elemento                | Convención                                   | Ejemplo correcto            | Ejemplo incorrecto      |
|--------------------------|-----------------------------------------------|-----------------------------|-------------------------|
| **Clases (Models, Controllers, etc.)** | `PascalCase` (Singular)                | `User`, `ProductController` | `users`, `productcontroller` |
| **Métodos**              | `camelCase`                                 | `getUserOrders()`, `storeProduct()` | `Getuserorders()`, `store_product()` |
| **Variables**            | `camelCase`                                 | `$userName`, `$orderList`   | `$User_name`, `$Orderlist` |
| **Migraciones**          | snake_case + acción + entidad (plural)      | `create_users_table`, `add_status_to_orders_table` | `UsersTable`, `AddStatusOrders` |
| **Rutas (names)**        | snake_case (plural y acción descriptiva)    | `users.index`, `orders.show` | `userIndex`, `OrderShow` |
| **Vistas (Blade)**       | snake_case y en carpetas por módulo         | `users/index.blade.php`     | `UsersIndex.blade.php`, `userIndex.blade.php` |
| **Carpetas**             | snake_case                                  | `users`, `orders`           | `Users`, `OrdersList` |
| **Relaciones Eloquent**  | nombre en singular y `camelCase`            | `user()`, `orderItems()`    | `User()`, `order_items()` |
| **Constantes**           | `UPPER_SNAKE_CASE`                          | `MAX_ATTEMPTS`, `API_KEY`   | `MaxAttempts`, `apiKey` |

---

# 📝 Estándar para Commits

Todos los commits en este proyecto deben ser claros, consistentes y seguir una convención uniforme.  
Esto facilita la lectura del historial, las revisiones de código y la generación de *changelogs*.  

---

## 📌 Convención de Mensajes de Commit

Se utilizará el formato:

<tipo>(<área>): <descripción corta>


- **tipo** → acción que representa el commit.  
- **área** → módulo, carpeta o componente afectado (opcional, pero recomendado).  
- **descripción corta** → en presente, concisa y en minúsculas.  

---

## 📌 Tipos Permitidos

| Tipo        | Uso                                                                 | Ejemplo                                                  |
|-------------|---------------------------------------------------------------------|----------------------------------------------------------|
| `feat`      | Nueva funcionalidad                                                 | `feat(auth): agregar login con Google`                   |
| `fix`       | Corrección de errores                                               | `fix(users): corregir error en validación de email`      |
| `docs`      | Cambios en documentación                                            | `docs(readme): actualizar instrucciones de instalación`  |
| `style`     | Cambios de formato (espacios, comas, Pint, etc.) sin afectar lógica | `style: aplicar pint a controladores`                    |
| `refactor`  | Refactorización de código sin cambiar funcionalidad                 | `refactor(models): optimizar consulta en User`           |
| `test`      | Agregar o modificar pruebas                                         | `test(orders): añadir pruebas unitarias para checkout`   |
| `chore`     | Cambios en tareas de build, dependencias, config, etc.              | `chore(deps): actualizar versión de Laravel`             |
| `perf`      | Mejoras de rendimiento                                              | `perf(api): reducir tiempo de respuesta en endpoint`     |

## 📌 Reglas Generales

- ✅ La descripción debe escribirse en **presente y minúsculas**.  
  - Correcto: `fix: corregir bug en login`  
  - Incorrecto: `fixed bug en login` o `Fix: Se corrigió bug en login`  

- ✅ Si el commit resuelve un *issue*, referenciarlo con `#<número>`.  
  - Ejemplo: `feat(orders): añadir exportación a PDF (#23)`  

- ✅ Mantener los mensajes **cortos (máx. 72 caracteres en el título)**.  
- ✅ Se puede agregar una descripción extendida debajo, separada por una línea en blanco.  
- ❌ No usar mensajes genéricos como `update`, `cambios`, `arreglos`.  

📢 **Ejemplo de commit bien escrito:**

feat(users): agregar endpoint para recuperar contraseña

* Se creó controlador y ruta para reset password
* Se agregaron validaciones en el modelo User
* Se actualizaron pruebas unitarias

📢 **Notas adicionales:**
- Siempre usar **inglés** para nombres de clases, métodos, variables y vistas.
- Los nombres deben ser **descriptivos y claros**, evitando abreviaturas innecesarias.  
- Seguir estas convenciones facilita la colaboración y la mantenibilidad del código.