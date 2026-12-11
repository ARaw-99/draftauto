# DraftAuto: planos 2D automáticos para CATIA V5

Motor en Python que **genera el plano 2D de una pieza 3D de CATIA V5 con un solo comando**: vistas, cotas, cajetín, PDF e informe.

> Repositorio de presentación: imágenes y descripción. El código es privado.

<p align="center">
  <img src="docs/plano-NC01.png" width="520" alt="Plano generado automáticamente para la pieza NC01" />
  <br><sub>Plano generado por DraftAuto para una pieza de prueba: 15 de 15 cotas verificadas, en 52 s.</sub>
</p>

## Qué hace

- **Vistas:** elige el alzado que menos proyecciones necesita, crea solo las vistas necesarias, añade una isométrica y ajusta hoja (A4 a A0) y escala.
- **Cotas:** horizontales, verticales, diámetros, radios, ángulos, chaflanes y roscas. Cada cota se **lee de vuelta de CATIA y se verifica** antes de darla por buena.
- **Taladros:** acotados desde un origen común.
- **Cajetín** normalizado con pieza, escala y fecha.
- **Salida:** `.CATDrawing`, PDF e informe JSON con las cotas y lo pendiente.
- **Modo carpeta:** procesa todas las piezas de una carpeta y resume el estado de cada una.

## Cómo está pensado

- **Reglas en dos capas:** comunes para todos los planos y perfiles que las ajustan.
- **Control de calidad real:** detecta textos que se pisan, se salen del marco o invaden el cajetín.
- **Solo lectura sobre el 3D:** mide y consulta la pieza, nunca la modifica.
- **Pruebas de la lógica sin abrir CATIA.**

## Estado actual

| Pieza de prueba | Resultado |
|---|---|
| NC01 | OK, 15/15 cotas, 52 s |
| YKG13 | Revisar: 16/17 cotas, una vista no se crea |
| Placa con taladros | Revisar: algún texto de cota se pisa o se acerca al cajetín |

Lote de 3 piezas en 182 s. **El motor no sustituye al delineante:** deja el plano casi terminado y avisa de lo que hay que mirar. Todavía no hace tolerancias, rayado, tablas de taladros, conjuntos ni vistas de detalle.

## Requisitos

Windows y CATIA V5 R28 abierto. Python con `pywin32`.

## Cómo se ha hecho

Lo he diseñado y probado yo contra CATIA, y lo he programado con ayuda de IA (Claude Code). Soy diseñador industrial y conozco el flujo de trabajo con CATIA, y de ahí salen los criterios de acotación.
