Calculadora de Amortización Anticipada de Hipoteca
Aplicación web interactiva, autocontenida en un único archivo HTML (calculadora_hipoteca.html) y optimizada para ejecutarse directamente desde el móvil o escritorio. Permite simular y comparar el ahorro en intereses al realizar una amortización anticipada eligiendo entre Reducir Cuota o Reducir Plazo.
Características principales
 * 100 % autocontenida (un solo archivo): no requiere instalación, servidor ni dependencias externas. Se abre directamente en cualquier navegador móvil o de escritorio.
 * Diseño mobile-first: controles táctiles amplios, inputs numéricos sincronizados con deslizadores (sliders) y maquetación adaptable a pantallas pequeñas.
 * Cálculo en tiempo real: actualiza al instante los resultados al modificar los parámetros de la hipoteca o el importe de amortización.
 * Comparativa visual directa: enfrenta Reducir Cuota y Reducir Plazo mostrando:
   * Nueva cuota mensual y nuevo plazo restante en cada escenario.
   * Ahorro en intereses de cada opción frente al escenario sin amortizar.
   * Diferencia de ahorro extra que aporta reducir plazo.
   * Barras comparativas de intereses totales.
 * Explicación financiera y fórmula integrada: incluye la explicación de por qué reducir plazo genera mayor ahorro en intereses, la fórmula de cuota constante (sistema francés) y el impacto de cada variable.
Cómo usarla en el móvil o en el ordenador
 * Descarga o guarda el archivo calculadora_hipoteca.html en tu teléfono o computadora.
 * Ábrelo pulsando sobre él (se cargará en tu navegador predeterminado, como Safari, Chrome o Firefox).
 * Introduce los datos de tu hipoteca actual:
   * Capital pendiente (€)
   * Interés anual (TIN %)
   * Plazo restante (años)
   * Amortización anticipada (€) (limitada automáticamente al capital pendiente).
 * Consulta la comparativa y desliza hacia abajo para leer la explicación matemática y el análisis de variables.
Lógica financiera y variables
La calculadora modela la cuota mensual bajo el sistema de amortización de cuota constante (sistema francés):
Donde:
 * C: cuota mensual constante.
 * P: capital pendiente (o nuevo capital pendiente P_{\text{nuevo}} = P - A tras amortizar un importe A).
 * i: tipo de interés efectivo mensual, calculado como \text{TIN}_{\text{anual}} / 12.
 * n: número total de cuotas mensuales restantes (\text{años} \times 12).
Qué ocurre al amortizar anticipadamente
 * Reducir cuota: se mantiene el mismo número de meses restantes (n) y se recalcula C con el nuevo capital (P - A). Al pagarse cada mes durante el mismo tiempo, el ahorro en intereses es menor que al acortar el préstamo.
 * Reducir plazo: se mantiene una cuota similar a la original y se reduce el número de meses restantes (n). Al desaparecer antes el capital pendiente sobre el que se devengan intereses mensuales, se ahorra más en intereses.
Limitaciones y aviso
 * Simulación orientativa: los cálculos son una estimación matemática basada en TIN y amortización de capital. No contemplan comisiones de amortización anticipada, gastos notariales/registrales, revisiones de tipo variable (como Euríbor) ni efectos fiscales.
 * Revisa siempre las condiciones de tu escritura hipotecaria y las simulaciones oficiales de tu entidad bancaria antes de operar.
