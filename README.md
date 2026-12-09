# ReponeLentes

Simulador de reposición de inventario de lentes por sede. Todos los datos son ficticios.

## Problema

El planificador de abastecimiento de un laboratorio óptico decide a diario qué lentes reponer en cada sede. Hoy lo hace a ojo en hojas de cálculo, lo que genera quiebres de stock y sobrecompras. La aplicación calcula, por SKU, el punto de reorden, la cantidad a pedir y el estado (OK, Pedir, Crítico).

## Cómo ejecutar

No requiere instalación ni dependencias.

1. Descarga o clona el repositorio.
2. Abre `index.html` en cualquier navegador.
3. Pulsa **Cargar datos de ejemplo** (o carga `datos_ejemplo.csv`) y luego **Calcular reposición**.

Para publicar: importa el repositorio en Vercel (proyecto estático, sin configuración) o activa GitHub Pages sobre la rama principal.

## Tabla de resultados

- Los SKU se muestran en este orden: **Crítico**, **Pedir**, **OK**. Las filas inválidas aparecen al final.
- **Días hasta quiebre** muestra el stock actual dividido entre la venta diaria, redondeado hacia abajo. Por ejemplo, 25 unidades con una venta diaria de 8 equivalen a 3 días completos.

## Formato del CSV

```
sku,sede,stock,venta_diaria,lead_time
CR39 Blanco 1.56,Lima Centro,120,15,5
```

## Lógica de cálculo

- Punto de reorden = venta diaria × (lead time + días de seguridad)
- Stock objetivo = venta diaria × (lead time + días de seguridad + cobertura objetivo)
- Cantidad a pedir = stock objetivo − stock actual, solo si stock ≤ punto de reorden
- Estado: **Crítico** si el stock no cubre el lead time; **Pedir** si stock ≤ punto de reorden; **OK** en otro caso

## Archivos

- `index.html`: aplicación completa (HTML, CSS y JavaScript)
- `datos_ejemplo.csv`: datos ficticios de ejemplo
