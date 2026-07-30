

# Worker WinterCG (JavaScript) + Wasmer

Este ejemplo muestra cómo ejecutar un **worker compatible con WinterCG**, impulsado por **WinterJS**, en **Wasmer Edge**.

> Tutorial completo: https://docs.wasmer.io/edge/quickstart/js-wintercg

## Demostración

https://wasmer-js-worker-starter.wasmer.app/

## Cómo funciona

`src/index.js` exporta un único controlador de eventos fetch:

* `handler(request)` serializa el entorno del worker (`process.env`) en formato JSON.
* `addEventListener("fetch", ...)` registra el controlador para que cada solicitud devuelva el payload JSON.

Dado que WinterJS implementa las API de WinterCG, el mismo worker puede ejecutarse en Wasmer Edge u otros hosts compatibles.

## Ejecución local

```bash
wasmer run .
```

La CLI de Wasmer empaqueta y sirve el worker en `http://127.0.0.1:8080/`. Modifica `src/index.js`, vuelve a ejecutar el comando y actualiza para probar los cambios.

## Despliegue en Wasmer (Resumen)

1. Asegúrate de que tu proyecto exporta un controlador fetch desde `src/index.js` (o otro punto de entrada definido en `wasmer.toml`).
2. Realiza el despliegue con `wasmer deploy` o a través del panel de Wasmer.
3. Accede a `https://<your-subdomain>.wasmer.app/` para inspeccionar la respuesta.
