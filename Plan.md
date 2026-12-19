# Plan del sistema de costos, listas de precios y pedidos de salas

18 dic 2026 · @Memo

## Resumen y objetivo

Se construirá una aplicación local, para una sola Mac, que reemplaza las 23 pestañas de Excel con un catálogo central de materiales, productos con receta, listas de precios con ganancias en cadena y notas de pedido con resumen de compra de telas y hules.

El problema de hoy: cada hoja de sala es independiente, así que cambiar el precio de una tela o del hule obliga a corregirlas una por una, y los productos se pierden entre pestañas. En la aplicación cada material vive en un solo lugar y todos los productos que lo usan se recalculan.

Quienes la usarán: el patrón en su Mac (uso diario) y el vendedor, que supervisa los cambios con el historial y las copias de respaldo.

## Situación actual en Excel

El libro tiene 23 pestañas: 2 catálogos (*Costos Materiales* y *Costos Hules*), 4 listas de precios (Zacatecas, Ricardo, Giovany y comisiones) y 17 hojas de producto. Solo 10 de esas 17 hojas tienen costos; Salam (dos hojas), Dakota, Milán (dos), Rouse y Sofá cama están vacías, y varias salas con precio (Karis, Gala, Siena, Rosalina, Yale) no tienen hoja de costos.

El archivo vigente es SALAS.xlsx: 32 pestañas, solo hojas de producto y sin enlaces entre ellas. El libro anterior y sus listas de precios (Zacatecas, Ricardo, Giovany, Colima) se descartan; las listas se crean nuevas en la aplicación.

| Hallazgo | Detalle |
| --- | --- |
| Precios desincronizados | Algunas hojas enlazan al catálogo y otras tienen el precio escrito a mano. En Julieta 3-2-1 el hule de 1 cm está en $89 y el catálogo da $90.99; el asiento de 1.80×72 está en $342.71 y *Costos Hules* dice $333.57. |
| La tela cambia el costo | Hay bloques “TELA DE < 80” y “< 110”, y precios como “13,100 con tela de 100 / 13,950 con tela de 126.50”. |
| Unidad de compra distinta de la de uso | El resorte se compra en rollo de 10 kg y se usa por kilo; las patas vienen en caja de 100 piezas. Los precios con IVA se capturan como fórmulas (`=235.34*1.16`). |
| Ganancias manuales | Margen de 50% en casi todo y 30% en el taburete; comisión fija de $500 ($400 en sofá cama); precios finales decididos a mano (8,000; 7,700). |
| Datos a limpiar | La hoja de materiales tiene unas 977 filas con una columna de fórmulas sobrante; algunos materiales y hules no tienen precio. |

## Alcance

La primera versión cubre lo que el patrón y el vendedor usan a diario; todo lo demás se decide después de que el patrón vea la primera versión.

| Entra en la primera versión | Versión siguiente | Queda fuera |
| --- | --- | --- |
| Materiales, telas con proveedor y rangos de tela, hules | Productos por pieza (sillón, love, sofá, esquina) con porcentaje extra | Conteo de existencias en taller |
| Productos (Ver, Registrar, Editar) | Cotizaciones armadas con varios productos | Clientes dados de alta |
| Tablas de precios con ganancias en cadena y redondeo | Comparación entre listas | Contabilidad |
| Pedidos con cargos, abonos, saldo y resúmenes de tela y hule | Uso desde dos computadoras a la vez | Acceso por internet y usuarios con permisos |
| Respaldo automático, historial y papelera |  | Duplicar productos (cada variante es un producto propio) |
| Contraseña única para editar y borrar |  |  |
| Importación del Excel actual |  |  |

## Menú y pantallas

El menú principal tiene siete botones.

| Botón | Para qué sirve | Contraseña |
| --- | --- | --- |
| Ver | Consultar productos con foto, buscador, filtros, orden y detalle con costos | No |
| Registrar | Dar de alta un producto nuevo | No |
| Editar | Modificar productos y materiales | Sí |
| Tablas de precios | Crear, ver, exportar e imprimir listas de precios | No para crear; sí para editar o borrar |
| Pedidos | Crear, actualizar y editar notas de pedido | No para crear, actualizar o editar; sí para borrar |
| Materiales | Lista de materiales, telas con proveedor y rangos, y hules con sus precios | Sí para editar precios |
| Historial y papelera | Consultar cambios y recuperar lo eliminado | Sí para recuperar |

## Materiales y telas

El botón Materiales es el corazón del sistema: cada precio se captura una sola vez y todos los productos lo toman de ahí.

**Materiales.** Cada material tiene nombre, forma de medirse (rollo, kilo, pata, unidad, metro, centímetro…), presentación de compra, precio y proveedor. El precio por unidad de uso se calcula solo. Ejemplo: un resorte de 200 kg a $1,000 da $5 por kilo; si sube a $1,500, se edita ahí y todas las salas que llevan resorte se recalculan. Antes de guardar un cambio de precio, la aplicación muestra a cuántos productos afecta. El precio se captura sin IVA más 16%, sin fórmulas a mano.

**Hules.** Catálogo de asientos con su medida y precio, comprados a un solo proveedor y con precio por temporada. Incluye un ajuste masivo por porcentaje para actualizarlos todos de una vez.

**Telas y proveedores.** Catálogo de telas identificadas por proveedor y nombre, con el precio de corte por metro sin IVA y una marca de si el proveedor ya lo incluía. Como un mismo nombre existe en varios proveedores, el nombre lleva entre paréntesis las iniciales del proveedor: (MAI) Austin es de Maison y (SIL) Austin es de Silvana. Las demás iniciales son SUL (Sultana), DIC (Dicatex) y HER (Materiales Hernández). Solo se guarda el precio de corte, nunca el de rollo. Silvana ya incluye IVA; Maison, Dicatex, Sultana y Hernández suman 16%. Lo que no es tela de tapicería (cortinas, mantel, mimbrera, pasto…) no se importa. Faltan los precios de lino y Osslo de Hernández.

**Rangos de tela.** El vendedor define los rangos y cada rango tiene un precio fijo por metro. Una tela cae automáticamente en el rango más bajo que cubre su precio real.

| Rango | Precio fijo por metro | Telas que caen aquí |
| --- | --- | --- |
| 30 para abajo | $30 | Gama económica |
| 70 para abajo | $70 | Oslo gris ($60) |
| 80 para abajo | $80 | Telas de $71 a $80 |
| 120 para abajo | $120 | Tucson negro ($85) |

Los rangos se eligen por cliente. Un mismo pedido puede mezclar rangos, porque cada línea toma el rango de su tela. Si una tela cuesta más que el rango más alto, la aplicación avisa para fijar el precio a mano.

## Productos: Ver, Registrar y Editar

Cada producto es una receta que referencia materiales del catálogo con una cantidad. Cada variante (Julieta ESQ, 3-2-1, Mini) es un producto independiente, sin duplicado.

**Registrar** (sin contraseña) pide:

- Nombre, tipo (sala, comedor, base…) y foto o logotipo de reemplazo.
- Líneas de material con cantidad, tomadas del catálogo.
- Mano de obra por nombre y monto (bastidor, laca, casco, tapicero, costura, molduras).
- Líneas “varios” con monto libre.
- Metros de tela por producto.
- Asientos de hule con su medida y cantidad, como datos estructurados para el resumen de compra de los pedidos.

**Ver** muestra tarjetas con foto, buscador por nombre, filtro por tipo, y orden por nombre o costo. El detalle se ve en forma de tabla con el costo total; la ganancia no se muestra aquí, se calcula en las listas de precios. Un selector de tela permite cotizar con un rango (por ejemplo, menor a 80 o menor a 110) y el costo se recalcula.

**Editar** (con contraseña) modifica cualquier dato del producto. Cada cambio queda en el historial.

## Tablas de precios

Una lista de precios toma todos los productos registrados y calcula el precio de venta de cada uno con una cadena de ganancias. Crearla no pide contraseña.

**Crear una lista.**

1. Poner el nombre (por ejemplo, “Precios Zacatecas”).
2. Elegir la tela base en un menú desplegable, con los rangos definidos en Materiales.
3. Armar la cadena de ganancias: patrón, vendedor y los pasos extra que se necesiten (viáticos, flete, etc.). Cada paso lleva nombre, tipo (porcentaje o pesos) y valor.
4. Aceptar y revisar la vista previa.

**La cadena se aplica en orden, cada paso sobre el resultado del anterior.** El orden se puede cambiar con flechas, y un paso puede aplicarse a todos los productos o solo a ciertos tipos (necesario para el porcentaje extra de las piezas sueltas en la versión siguiente).

Ejemplo con un producto de $1,000:

| Paso | Tipo | Valor | Resultado |
| --- | --- | --- | --- |
| Costo |  |  | $1,000 |
| Patrón | % | 10 | $1,100 |
| Vendedor | % | 10 | $1,210 |
| Redondeo | Múltiplo de 50 hacia arriba |  | $1,250 |

Si el vendedor usara $500 en lugar de 10%, el resultado sería $1,600. Un paso extra de 100% sobre $1,210 daría $2,420.

**Vista previa.** Muestra para cada producto el costo, lo que aportó cada paso, el precio y una casilla para redondear. El redondeo sube al múltiplo de 50 (3,889 pasa a 3,900; 2,442 pasa a 2,450) y el múltiplo es configurable. Hay una casilla para marcar todos. El precio de cualquier producto se puede sobrescribir a mano; esa línea queda marcada como precio manual.

**Guardar y usar.** La lista queda guardada con su fecha. Si después cambia un material, la lista muestra un aviso de “desactualizada” y se recalcula solo cuando se pide.

**Exportar.** Imagen, PDF o impresión con el título “Lista de precios \<nombre>” y solo producto y precio final. Los costos, porcentajes y ganancias nunca salen en lo impreso.

## Pedidos

Un pedido es una nota para un cliente que se guarda en la aplicación. El cliente es solo un nombre escrito a mano, sin alta de clientes. La lista de pedidos muestra fecha, título, nombre del cliente y total; al abrir uno se ve la nota completa.

**Crear un pedido.** Se pone el título y el nombre del cliente, y se elige la lista de precios (Zacatecas, Colima u otra). Con “Nuevo producto” se busca por nombre o en una lista y se captura:

| Campo | Detalle |
| --- | --- |
| Color de madera | Texto libre; puede quedar vacío (hay salas sin madera) |
| Tela | Se elige del catálogo de telas; define el proveedor y el rango de precio de esa línea |
| Orientación | Vacío por defecto, o izquierda o derecha |
| Cantidad | Número de piezas del mismo producto |

La línea toma su precio de la lista elegida según el rango de su tela. Si la tela está fuera del rango de la lista, la aplicación avisa. Las secciones (salas, sofás) se arman solas según el tipo de producto.

**Opción especial.** Para un producto cotizado por fuera se capturan a mano nombre, tela, materiales y precio. Se queda solo en ese pedido; si después se quiere como producto de línea, se da de alta desde Registrar.

**Cargos y abonos.** Al pie de la nota se agregan cargos (por ejemplo, flete de $6,000) y abonos con fecha (por ejemplo, un anticipo de $5,000). Con un total de $30,000 y un anticipo de $5,000, el saldo por pagar es $25,000. Puede haber varios abonos.

**Actualizar.** Agrega un bloque nuevo al final con su fecha (Pedido 2, Pedido 3…) sin tocar los anteriores. Al actualizar aparece un aviso: “¿Actualizar los precios de la nota o conservar los precios anteriores?”

**Editar.** Modifica el pedido existente: producto, orientación, color, tela, cantidad, precio, cargos y abonos. También muestra el aviso de actualizar o conservar precios. Un precio cambiado a mano (por ejemplo, de $10,000 a $5,000 porque ya se acordó así con el cliente) afecta solo ese pedido y no el catálogo ni las listas. En pantalla se ve el precio de lista original junto al acordado; en lo impreso solo aparece el precio final. Una línea con precio manual no cambia cuando se eligen “actualizar precios”.

**Precios congelados.** Cada línea guarda el precio del momento en que se pidió.

**Imprimir.** La nota impresa muestra productos, precios, cargos, abonos y saldo.

**Botón Materiales del pedido.** Dos resúmenes de compra:

- **Telas**, agrupadas por proveedor y escritas con la cantidad primero. Ejemplo: Maison: 15 metros Oslo gris; 20 metros Tucson negro. Hernández: 20 metros Curry. Cinco salas Julieta en Oslo gris suman cinco veces los metros de una; si van en colores distintos, sale desglosado.
- **Asientos de hule**, con la cantidad de piezas de cada medida que hay que pedir.

Las opciones especiales solo entran a estos resúmenes si se capturan sus metros o asientos.

## Respaldo, historial y contraseña

La aplicación corre en una sola computadora: la Mac del patrón. El vendedor supervisa desde su propia Mac con las copias y el historial, sin editar los mismos archivos a la vez.

**Dos archivos.**

1. **Archivo principal:** el estado actual, lo que se ve en la aplicación.
2. **Archivo de historial:** solo se le agregan datos, nunca se borra. Cada alta, edición o eliminación guarda cómo estaba antes, con fecha. Si hay 10 salas y se modifican 2, el historial tiene 12 registros.

**Eliminar es archivar.** Lo eliminado desaparece de Ver pero se recupera desde la papelera.

**Copias automáticas.** Una copia con fecha por día, conservando las últimas 30, en una carpeta sincronizada con la Mac del vendedor. Se sincronizan las copias, no el archivo en uso, para evitar daños. Desde ahí el vendedor revisa el historial y los cambios, aunque esté fuera. El historial dice qué cambió y cuándo, no quién.

**Historial de precios de materiales,** para saber qué costaba cada cosa cuando se hizo una lista.

**Contraseña.** Una sola, en poder del vendedor, para autorizar los cambios del patrón.

| Acción | ¿Pide contraseña? |
| --- | --- |
| Ver, registrar productos, crear listas | No |
| Crear, actualizar y editar pedidos | No |
| Editar productos, materiales y listas | Sí |
| Borrar productos, materiales, listas y pedidos | Sí |

La contraseña evita cambios por accidente; no pretende proteger contra quien abra los archivos directamente, y la Mac ya tiene sus propias credenciales de seguridad.

## Fases y pendientes

La primera versión se construye en tres fases, para enseñársela completa al patrón.

1. **Base:** materiales, telas con proveedor y rangos, hules, productos (Ver, Registrar, Editar), contraseña, respaldo, historial y papelera, e importación del Excel actual con una pantalla de revisión y un reporte de precios que no coinciden con el catálogo.
2. **Tablas de precios:** cadena de ganancias ordenable, redondeo, precios manuales y exportación a imagen, PDF e impresión.
3. **Pedidos:** notas con bloques de actualización, edición, cargos y abonos, impresión y resúmenes de telas y hules.

Después de la reacción del patrón: productos por pieza (con su porcentaje extra aplicado primero en la cadena), cotizaciones, comparación de listas y uso desde dos computadoras.

**Antes de empezar, el equipo debe:**

- [ ] Completar los precios pendientes de Materiales Hernández (lino y Osslo).
- [ ] Definir los rangos de tela (por ejemplo, 30, 70, 80 y 120 para abajo).
- [ ] Revisar en la importación qué precio oficial queda para cada material, porque en SALAS.xlsx el mismo material aparece con precios distintos.
- [ ] Confirmar el múltiplo de redondeo (50 por ahora).
