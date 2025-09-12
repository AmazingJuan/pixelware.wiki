# Guía de Estilo de Programación con Laravel Pint

Laravel Pint es una herramienta oficial de Laravel para formatear y estandarizar el código automáticamente siguiendo las buenas prácticas de la comunidad PHP.  
Con Pint, aseguramos que todo el equipo escriba código con el mismo estilo, evitando inconsistencias y mejorando la legibilidad.

---

## 🔧 Instalación (en caso de ser necesaria)

Ejecuta en el proyecto Laravel:

```bash
composer require laravel/pint --dev
```

Esto instalará Pint como dependencia de desarrollo.

## ▶️ Uso Básico

Para analizar y corregir el estilo del código:

```bash
./vendor/bin/pint
```

Pint recorrerá el proyecto y ajustará el código al estilo definido.

Si deseas ver qué cambios haría sin aplicarlos, ejecuta:

```bash
./vendor/bin/pint --test
```

## 🚦 Buenas Prácticas que usaremos

1. Ejecutar Pint antes de cada commit para asegurar un estilo uniforme.

```bash
./vendor/bin/pint
```
2. Usar --test para validar que el código subido cumpla con el estilo:

```bash
./vendor/bin/pint --test
```

## ✅ Ejemplo de correcciones automáticas

Antes:

```php
<?php
class User{
public function getName() {
return "Juan";
}
}
```

Después:

```php
<?php

class User
{
    public function getName()
    {
        return 'Juan';
    }
}
```