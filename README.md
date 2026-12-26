# Simulador de Flexión, Torsión y Verificación de Vigas Isostáticas

Simulador interactivo en Google Sheets y Google Apps Script para el alumnado de Tecnología e Ingeniería II (2.º de Bachillerato).

Analiza una viga biapoyada (apoyo fijo A en x = 0 y apoyo móvil B en x = L) de sección rectangular maciza (b × h), sometida a una carga puntual P a una distancia a de A, a una carga uniformemente distribuida q en toda la luz, o a ambas simultáneamente por superposición. Admite una excentricidad e que genera torsión cuando e > 0, bajo la hipótesis de que el apoyo A impide el giro sobre su eje y el B lo permite.

## Archivos
- `SimuladorVigas.gs`: script completo que genera las hojas `Dashboard` y `Datos`, el esquema, las fórmulas de cálculo, la autoevaluación y los gráficos.

## Estructura del simulador
1. Definición de datos (`P8:P17`) con ayuda visual de la sección transversal (b, h, e) y comprobación de validez (`P18`).
2. Esquema lateral dinámico de la viga con apoyos y cargas.
3. Tabla de resultados (reacciones, esfuerzos, tensiones y flecha).
4. Autoevaluación de resistencia y rigidez con retroalimentación automática.
5. Diagramas de V(x), M(x), T(x) y deformada sobre el mismo eje x (100 puntos más 2 puntos adicionales para los saltos en x = a).

## Funciones públicas
- `configurarSimulador()`: crea o reconstruye las hojas `Dashboard` y `Datos`.
- `calcularYGraficar()`: valida los datos y redibuja los gráficos.
- `cargarEjemplo()`: restablece los datos de ejemplo y recalcula.

## Uso directo (alumnado)
Accede a la hoja pública y crea tu copia personal desde este enlace: `[Pegar enlace público terminado en /copy]`. El uso diario funciona mediante fórmulas automáticas, sin ejecutar ni autorizar scripts.

## Instalación desde cero (docentes)
1. Crea una hoja en blanco en `sheets.new`.
2. Ve a **Extensiones → Apps Script**.
3. Borra el contenido de `Código.gs`, pega `SimuladorVigas.gs` y guarda.
4. Selecciona `configurarSimulador` y pulsa **Ejecutar**.
5. Acepta los permisos la primera vez (**Revisar permisos → Configuración avanzada → Ir a [proyecto] → Permitir**).
6. Recarga la hoja (`F5`) para activar el menú **Simulador de vigas**.
7. Para compartirla, da acceso de lector por enlace y cambia el final `/edit...` por `/copy`.

## Declaración de uso de IA
En el desarrollo de este recurso se han utilizado herramientas de inteligencia artificial como apoyo para [generación de borrador del código, depuración de errores y revisión de la documentación]. Todo el código, las fórmulas y los resultados numéricos han sido revisados, depurados y validados manualmente.

## Licencia

Esta obra, *Simulador de Flexión, Torsión y Verificación de Vigas Isostáticas*, de Sergio Fuentes del Toro, está bajo una licencia [Creative Commons Reconocimiento-NoComercial-CompartirIgual 4.0 Internacional (CC BY-NC-SA 4.0)](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.es).

- **Atribución (BY):** menciona la autoría, enlaza a este repositorio/licencia e indica si has hecho cambios.
- **NoComercial (NC):** solo para usos no comerciales.
- **CompartirIgual (SA):** si modificas o amplías el recurso, compártelo con la misma licencia.

Texto legal completo: [legalcode.es](https://creativecommons.org/licenses/by-nc-sa/4.0/legalcode.es) · Ver archivo [`LICENSE`](LICENSE).
