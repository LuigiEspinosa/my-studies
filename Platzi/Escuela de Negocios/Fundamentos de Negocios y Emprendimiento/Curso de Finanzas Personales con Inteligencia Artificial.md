---
source: platzi
url: https://platzi.com/cursos/finanzas-ai/
slug: platzi/finanzas-ai
status: done
started: 2026-12-18
finished: 2026-12-18
tags: [personal-finance, budgeting, investing, ai]
code: []
kind: note
---

# Curso de Finanzas Personales con Inteligencia Artificial

## Cómo entender tus finanzas con AI en minutos

Hacer un diagnóstico financiero personal con IA es más simple de lo que parece: con los extractos del último mes y un archivo Markdown puedes obtener métricas claras sobre ingresos, gastos y endeudamiento. Este ejercicio te sirve si manejas finanzas de PYME o quieres entender tu salud financiera sin abrir Excel.

Los archivos que vas a subir al modelo son:

- Extracto bancario del mes.
- Extracto de tarjeta de crédito.
- Extractos de créditos activos, como crédito de vehículo o de vivienda.
- Desprendible de nómina, que muestra tu salario bruto y las deducciones.

El output no es texto suelto, son indicadores accionables sobre tu comportamiento financiero del mes:

- Ingreso neto mensual, el dinero real que recibes.
- Gasto por consumo, cuánto se fue en compras y servicios.
- Tasa de ahorro, el porcentaje que lograste guardar.
- Tasa de endeudamiento, marcada en rojo cuando es alta.
- Utilización de tarjeta de crédito frente al cupo disponible.

### Por qué importan los gastos hormiga?

Son compras pequeñas y recurrentes que pasan desapercibidas, como cafés o suscripciones. Individualmente no duelen, pero acumuladas a un año representan una fuga importante de dinero.

El modelo también te sugiere acciones puntuales, como no repetir compras discrecionales, y analiza patrones dentro de tus extractos bancarios que a ojo humano se escapan.

Con un solo mes ya tienes un diagnóstico útil. Pero cuando le cargas al modelo la información de 12 o 24 meses, aparecen patrones estacionales, tendencias de gasto y ciclos de ahorro que un mes aislado no muestra.

Ese es el siguiente nivel del ejercicio y lo verás en las próximas clases.

### Es seguro subir extractos bancarios a un LLM?

Los modelos son entornos seguros para procesar tu información financiera personal. Lo que sí debes evitar es compartir tus extractos con otras personas, porque esa información es privada y no vale la pena exponerla.

## Crea tu presupuesto para los próximos 12 meses

El punto de partida es continuar la misma conversación donde ya subiste tus extractos y generaste el diagnóstico inicial. Sobre esa base, le pides al modelo que arme un estado de pérdidas y ganancias (PYG) proyectado a 12 meses, con los meses en columnas y las hipótesis de ingresos y gastos como filas.

El prompt debe pedir tres cosas concretas:

- Inputs definidos de ingresos y gastos, con el cálculo del flujo de caja mes a mes.
- La cuota mensual del pago de créditos ya incorporada como gasto fijo.
- Indicadores clave debajo del PYG usando mejores prácticas financieras.

Un flujo de caja proyectado, ws una tabla que estima, mes a mes, cuánto dinero entra y cuánto sale de tu bolsillo durante un periodo futuro. Te muestra si vas a terminar con saldo positivo o negativo antes de que ocurra.

Estos son los que vale la pena tener siempre a la vista:

- Tasa de ahorro: qué porcentaje de tus ingresos logras guardar cada mes.
- Nivel de endeudamiento: cuánto de tu ingreso se va en pagar deudas.
- Relación gasto de vivienda vs. ingresos: cuánto pesa el techo en tu presupuesto.
- Utilización de la tarjeta de crédito: qué tanto del cupo estás usando.
- Estado de caja: si terminas el mes en positivo o negativo.

Cada indicador se compara contra buenas prácticas de referencia. Obviamente cada caso es distinto, pero tener el benchmark te da una brújula. Si tu gasto en crédito supera ciertos rangos o tu saldo final de caja aparece en rojo, ya sabes que toca ajustar.

El output que entrega el LLM viene con dos hojas: una de supuestos y otra de outputs. Esa estructura es clave, porque te permite cambiar variables en un solo lugar y ver el impacto en toda la proyección.

Por ejemplo, si el modelo proyecta desde junio de 2026 hasta mayo de 2027 y tú sabes que en septiembre entra un bono importante, tienes dos caminos: ingresarlo manualmente en la celda del mes o ajustarlo en la hoja de supuestos. Lo mismo aplica para gastos puntuales como el SOAT del vehículo, un seguro anual o una matrícula.

Una vez tienes la primera versión, puedes enriquecerla subiendo los extractos de los últimos 12 meses. Eso te permite reconstruir la historia hacia atrás y no solo proyectar hacia adelante. Con ese histórico, las hipótesis dejan de ser estimaciones genéricas y pasan a estar ancladas a tu comportamiento real de consumo.

La meta no es tener un modelo perfecto, sino uno que refleje tu realidad. Un flujo de caja que ignora que en diciembre gastas más o que en marzo pagas el impuesto del carro es un modelo que te va a sorprender en el peor momento.

## Entiende y construye tu patrimonio

El patrimonio neto es la fórmula más honesta de tus finanzas personales: activos menos pasivos. Es decir, todo lo que te pertenece menos todo lo que debes.

Es el resultado de restar tus pasivos (deudas) a tus activos (bienes y dinero). Si tu casa vale 100 millones y debes 70, tu patrimonio en esa casa es 30 millones.

Aquí va todo lo que te pertenece y tiene valor económico, no solo lo obvio.

- Apartamento o vivienda.
- Vehículos.
- Efectivo en cuentas bancarias (usa el saldo de tu extracto).
- Inversiones.
- Pensiones y cesantías acumuladas.
- Negocios o participaciones.
- Otros activos de valor como bicicletas, equipos o cualquier cosa que puedas vender.
- Dinero que otros te deben.

Un detalle importante: las pensiones y cesantías cuentan aunque no puedas disponer de ese dinero hoy. Es una bolsa que crece mes a mes y forma parte de tu riqueza a 20, 30 o 40 años.

En las deudas registras todo lo que debes pagar, sin importar a quién.

- Hipotecas.
- Créditos vehiculares.
- Tarjetas de crédito (usa el saldo del extracto).
- Préstamos personales.
- Dinero que te prestó un familiar o amigo.

Si le prestaste plata a un primo y sabes que probablemente no te va a pagar, aún así regístralo en activos. La honestidad del ejercicio depende de que incluyas todo.

El prompt es directo: le pides que calcule y analice tu patrimonio neto en el mismo archivo donde ya tienes tu PYG y tu flujo proyectado. Le entregas los datos concretos.

### Qué es el patrimonio neto líquido y por qué importa?

El balance es una foto que tomas en un momento específico: al 30 de junio, al 31 de julio. Y aquí aparece un matiz clave.

El patrimonio neto total puede ser positivo, pero el patrimonio neto líquido quita las deudas de largo plazo y los activos que no puedes convertir en dinero rápido, como las pensiones o el apartamento. En el ejemplo de la clase, ese patrimonio líquido resulta negativo.

Esto pasa porque tu apartamento no es dinero que puedas usar mañana, y tus cesantías tampoco. Son activos reales, pero no corrientes.

El análisis te devuelve métricas que te ayudan a leer tu situación con criterio.

- Deudas sobre activos: qué porcentaje representan tus deudas frente a lo que tienes. Existe un rango saludable de endeudamiento.
- Plusvalía neta: cómo está creciendo el valor de lo que posees.
- Evolución mensual del patrimonio: la comparación entre fotos consecutivas.

La recomendación es construir el balance de forma mensual, igual que el flujo de caja. Diseña un prompt que te lo genere cada mes y proyecta hacia adelante: qué pasa si empiezas a pagar un crédito, qué pasa si sumas una inversión.

Este es el efecto compuesto aplicado a tu vida financiera. Combinar tu PYG con tu balance te muestra cómo tus decisiones de hoy construyen la riqueza de mañana, y cómo algunos activos empiezan a generar rendimientos por sí solos, lo que abre la puerta al ingreso pasivo.

## Cómo convertir gastos en activos que generan riqueza

Todo tu plan personal se resume en dos metas que trabajan juntas. Una empuja tu patrimonio hacia arriba, la otra libera tu tiempo.

Generar riqueza es lograr que tus activos crezcan más rápido que tus pasivos. Y aquí viene lo interesante: no siempre necesitas comprar más cosas para lograrlo. Hay dos caminos válidos.

Crecer tus activos, comprando por ejemplo acciones, un CDT o un inmueble.
Reducir tus pasivos, bajando deuda para que tu patrimonio suba sin mover el activo.

La libertad financiera aparece cuando en tu proyección a 12 meses tu línea de ingresos deja de depender únicamente del salario o los bonos. Empiezas a sumar ingreso pasivo, ese dinero que se genera sin que tú tengas que poner tus manos o tu cerebro a trabajar.

Una de las trampas más comunes: pensar que un gasto y una deuda son cosas separadas. No lo son cuando pagas con tarjeta de crédito.

Cuando difieres una compra a 36 cuotas, ese gasto no dura un mes: te acompaña durante 36 meses y además suma una deuda a tu patrimonio. El resultado es doble daño. Por un lado deteriora tu PYG con la cuota mensual, y por otro deteriora tu patrimonio porque agrega pasivo sin agregar activo.

Por eso conviene preguntarte antes de cada compra grande: ¿esto me deja algo que valga en 12 meses, o solo me deja la cuota?

La relación sana funciona al revés del gasto con tarjeta. Estudias, mejoras tu trabajo, te suben el salario, y esa ganancia mayor en tu PYG la destinas a comprar activos.

Imagina que te sobraron 200 dólares al mes. En lugar de gastarlos en algo que no deja rastro, decides:

- Comprar acciones.
- Abrir un CDT.
- Ahorrar para la cuota inicial de un apartamento.

Ese activo te genera ingreso pasivo, el ingreso pasivo aumenta tu flujo de caja, y ese flujo de caja mayor te permite comprar más activos. Mes a mes tu patrimonio se incrementa sin que tengas que hacer un esfuerzo extraordinario. Ese es el ciclo que quieres construir.

### Cómo funciona una buena deuda con un ejemplo real?

Supón que compras un apartamento de 25000 dólares y te prestan el 100 %. En el papel tu activo sube 25000 y tu pasivo sube 25000, así que tu patrimonio arranca en cero. Pero si pones ese apartamento en arriendo, el arriendo genera ingreso pasivo, ese ingreso pasivo se vuelve flujo de caja positivo, y ese flujo lo destinas a bajar la deuda.

Al bajar la deuda, tu patrimonio empieza a crecer. La deuda hizo su trabajo: te permitió acceder a un activo que se paga solo.

Endeudarse para unas vacaciones sube tu pasivo y no agrega activo. No significa que nunca lo hagas, pero entiende que ese tipo de deuda no construye patrimonio.

Hay una excepción importante: endeudarte para estudiar. Ahí no compras un activo tangible, pero tus capacidades aumentan, tu salario mejora, y ese mayor flujo de caja termina pagando la deuda y generando riqueza a largo plazo.

Pregúntate si lo que compras con esa deuda va a generar ingresos futuros o va a subir tu capacidad de ingreso. Si la respuesta es sí, es buena deuda. Si solo genera cuota mensual, es mala.

### Qué estrategias vienen después del diagnóstico?

Con tu PYG, tu balance y tu patrimonio proyectado ya tienes el diagnóstico. El siguiente paso es decidir dónde colocar los excedentes de caja según tu apetito de riesgo, porque cada activo tiene un retorno y un riesgo asociado.

Y cuando la deuda ya existe, hay estrategias específicas para salir de ella. Una muy conocida es la bola de nieve, donde decides abonar a capital reduciendo el plazo o reduciendo el monto de la cuota, según lo que necesite tu flujo de caja.

## Interés compuesto y tu primer portafolio

El interés compuesto es la fuerza más poderosa que tienes para hacer crecer tu dinero cuando ya liberaste flujo de caja e identificaste cuánto puedes invertir. Esto es para ti si terminaste tu análisis financiero, tienes un plan a 12 meses y quieres que ese excedente trabaje por ti en lugar de perder valor bajo el colchón.

Imagina que inviertes $10,000 durante 20 años. Al 5% terminas con $26,000, apenas duplicas tu inversión. Pero al 10% anual llegas a $62,000, casi seis veces más. Esa brecha es el poder de invertir pensando en el largo plazo.

### Qué es la regla del 72?

Es una fórmula rápida para saber en cuántos años se duplica tu inversión. Divides 72 entre tu rendimiento anual: si tu portafolio rinde 10%, entonces 72 dividido entre 10 son 7.2 años para duplicar tu dinero.

Nadie te va a dar rendimientos exponenciales. Si alguien te promete un 3% mensual, detrás hay un riesgo altísimo y muy probablemente sea una estafa. Para ubicarte, estos son rangos realistas de rendimiento anual segun el riesgo:

- Cuenta de ahorros: entre 0% y 2%.
- CDT o CD: entre 5% y 8%.
- Portafolio balanceado de riesgo moderado: alrededor de 7%.
- Fondo indexado: cerca de 10%.
- Acciones individuales, cripto o activos más riesgosos: pueden dar más, pero con mayor volatilidad.

Un portafolio que rinde 12%, 13% o 15% anual ya es muy bueno. Si te ofrecen 30%, 50% o 100% anual, casi siempre hay un esquema piramidal o una apuesta que perderás. La pregunta clave es cuánto riesgo estás dispuesto a asumir frente a cuánto rendimiento quieres.

Para diversificar tu portafolio para reducir riesgos, entra el principio de Markowitz, ese famoso “no pongas todos los huevos en la misma canasta”, porque todos somos vulnerables a los choques económicos. Si estás muy expuesto a tecnológicas y estalla una burbuja tech, tu portafolio entero se desploma.

La recomendación es mezclar en tres dimensiones:

- Por clase de activo: acciones, bonos y bienes raíces.
- Por región geográfica: no concentres todo en Latinoamérica, que tiene mayor riesgo país. Combina Estados Unidos, Europa, Asia y Latinoamérica.
- Por tiempo: define cuándo quieres ver el retorno de cada activo.

Y no olvides el punto silencioso: la inflación. Si dejas $1,000 bajo el colchón o en un activo que rinde por debajo de la inflación, tu poder adquisitivo se erosiona. Invertir es, en el fondo, pelear contra la inflación y ganarle.

### Cómo conocer tu perfil de riesgo antes de invertir

Antes de mover un peso, necesitas conocerte. Estas son las preguntas que debes hacerte:

- Tu horizonte de tiempo: combina inversiones cortas de uno, tres o seis meses con otras de 10, 15 o 20 años.
- Tu fondo de emergencia: lo ideal es tener seis meses de gastos guardados, quizá en un CDT a tres meses de fácil acceso, por si pierdes tu ingreso.
- La estabilidad de tu ingreso: si es fijo, puedes invertir un monto mensual; si es variable, invierte tus comisiones o bonos.
- El peso de la inversión en tu patrimonio: no arriesgues todo tu patrimonio en un activo de alta probabilidad de fallar.
- Tu reacción ante una caída del 25%: ¿vendes todo o esperas porque es largo plazo?
- Tu experiencia previa: si es tu primera vez, evita activos complejos como un forward que no entiendes.
- Tu tranquilidad: no metas todo en algo tan volátil que no te deje dormir.

El objetivo principal es que tus activos generen mayor riqueza de dos formas: que se aprecien con el tiempo y que te den dividendos, ese ingreso pasivo que llega cada mes, trimestre o año. Un CDT, por ejemplo, siempre valdrá lo mismo ($1,000 seguirán siendo $1,000), pero te genera rendimientos periódicos.

Un fondo de emergencia, es un colchón de tres a seis meses de gastos que puedes usar si pierdes tu ingreso. Se guarda en instrumentos líquidos, como un CDT a corto plazo, para acceder rápido al dinero.

Con tu perfil definido y un excedente disponible, existen tres clases principales de activos

- Bienes raíces: se aprecian con el tiempo y generan ingreso pasivo, aunque no siempre alto. Hay ciudades que invierten en parques e infraestructura y hacen que ciertos lotes se valoricen.
- Renta fija: con plataformas como Trii, disponible en Colombia, Perú y Chile, puedes hacer tus primeras inversiones. La ventaja es que el rendimiento es fijo y garantizado, mensual, trimestral o anual, como un CDT o un CD en México.
- Renta variable: aquí entran los ETF, que son colecciones de acciones. El S&P 500, por ejemplo, agrupa las 500 empresas más grandes, así que con un solo ETF ya diversificas tu portafolio. También puedes comprar acciones individuales.
