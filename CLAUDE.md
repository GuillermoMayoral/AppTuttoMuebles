# Sistema de costos, listas de precios y pedidos de salas

Aplicación de escritorio local (una sola Mac, la del patrón) que reemplaza el Excel de costos de salas.
El plan completo y vigente está en `Plan.md` (raíz del repositorio). Si algo de este archivo contradice a `Plan.md`, avisa y pregunta antes de decidir.

## Personas y forma de trabajo

- El usuario es el vendedor y desarrollador (junior; sabe HTML, CSS, JS, React, TypeScript, algo de Node y MySQL). El patrón es el usuario diario de la app.
- Responder en español.
- Trabajar por módulos verticales (datos + lógica + pantalla). No construir la app completa de golpe. Al terminar cada módulo: explicar qué se hizo, dar una lista de comprobación para que el usuario pruebe y esperar su visto bueno antes de seguir.
- Cualquier cálculo de dinero debe tener pruebas automáticas, contrastadas con números reales del Excel.
- Antes de decidir algo que cambie el plan, preguntar. No inventar reglas de negocio.

## Stack decidido

- Electron + React + TypeScript + Vite. Estilos con Tailwind CSS (tema en su configuración y variables CSS); BEM solo como convención de nombres (ver "Convenciones de código").
- Lógica en TypeScript (proceso principal de Electron). Validación con Zod.
- Base de datos: SQLite (`better-sqlite3`), no MySQL.
- Dinero: enteros en centavos, nunca decimales de punto flotante.
- Importación de Excel: `exceljs`. Pruebas: Vitest. Empaquetado: `electron-builder` (Mac, sin firma de Apple).
- La Mac del patrón y la del vendedor es Apple Silicon (arm64): empaquetar para `arm64`.

## Estructura

- Código de la app: `sistema-salas/`.
- `sistema-salas/datos-origen/`: Excel y PDF originales. **Ignorada por git**; contiene costos, márgenes y datos bancarios. Nunca copiar su contenido a archivos versionados, a logs ni a ejemplos.
- `sistema-salas/docs/`: notas técnicas.
- La base de datos real y las copias de respaldo viven fuera del repositorio (carpeta de datos de la aplicación del sistema) y no se versionan.

## Convenciones de código

**Arquitectura modular**
- Tres capas separadas: `main/` (Electron, acceso a archivos y base de datos), `preload/` (puente seguro, único punto de comunicación) y `renderer/` (React). El renderer nunca toca la base de datos ni el sistema de archivos directamente; todo pasa por canales IPC tipados.
- La lógica de negocio (cadena de ganancias, rangos de tela, redondeo, costos de receta) vive en un módulo `core/` de funciones puras, sin dependencias de Electron, React ni la base de datos. Así se prueba con Vitest sin abrir la app.
- Organización por funcionalidad, no por tipo de archivo: `features/materiales`, `features/telas`, `features/productos`, `features/listas-precios`, `features/pedidos`, `features/historial`. Cada una agrupa sus componentes, hooks, acceso a datos y estilos, y expone solo lo necesario desde su `index.ts`.
- Una feature no importa los archivos internos de otra; solo su `index.ts`. Lo compartido va en `shared/` (tipos, utilidades, componentes de interfaz genéricos).
- Acceso a datos con repositorios (una clase o módulo por tabla) y migraciones numeradas. Ningún SQL suelto dentro de componentes.
- TypeScript estricto, sin `any`. Los tipos compartidos entre `main` y `renderer` se definen una sola vez. ESLint y Prettier configurados desde el inicio.
- Archivos y funciones pequeños, con una sola responsabilidad. Nombres de dominio en español (`lista-precios`, `pedido`, `tela`), nombres técnicos en inglés.

**Estilos: Tailwind + BEM como nombres**
- El aspecto se define con clases de utilidad de Tailwind. Cada elemento relevante lleva además una clase BEM semántica que sirve como identificador legible, para pruebas y depuración, no para estilos: `bloque__elemento--modificador`, en minúsculas y con guiones. Ejemplo: `<div className="product-card flex gap-4 rounded-lg p-4">` y `<span className="product-card__price--manual text-amber-700">`.
- Un bloque BEM por componente. Un solo nivel de elemento: `block__element`, nunca `block__element__subelement`.
- Si un patrón de utilidades se repite en varios sitios, se extrae a un componente de React o a una clase de componente (`@layer components` con `@apply`), no se copia.
- Los ids solo sirven para enlazar `label`/`for`, `aria-*` y anclas, con la misma nomenclatura BEM (`product-form__name`). No se estiliza por id.
- Colores, espacios y tipografía salen del tema de Tailwind; sin valores escritos a mano en los componentes (`text-[#a1b2c3]`, `p-[13px]`).

## Reglas de negocio decididas

**Materiales y telas**
- El catálogo de materiales es único: cada precio vive en un solo lugar y los productos lo referencian con una cantidad.
- Cada material tiene presentación de compra, unidad de uso y precio; el precio por unidad de uso se calcula. Precio guardado sin IVA más una marca de si el proveedor ya lo incluía (IVA 16%).
- Una tela se identifica por proveedor + nombre. El nombre lleva iniciales entre paréntesis: `(MAI) Austin`, `(SIL) Frankfurt`. Iniciales: MAI Maison, SIL Silvana, SUL Sultana, DIC Dicatex, HER Materiales Hernández (DIC y HER pendientes de confirmar con el usuario).
- Solo se guarda el precio de **corte**, nunca el de rollo. Silvana ya incluye IVA; Maison, Dicatex, Sultana y Hernández se suman 16%. Dicatex usa la columna TH5.
- No se importa lo que no sea tela de tapicería (cortinas, mantel, mimbrera, pasto, korean, etc.). Se ignora la hoja "Telas bases" de Sultana.
- Rangos de tela: el usuario los define (por ejemplo 30, 70, 80, 120 "para abajo"). Una tela cae en el rango más bajo que cubre su precio y se cotiza al precio fijo del rango. Una tela por encima del rango más alto avisa y pide precio manual.
- Hules: catálogo de asientos con medida y precio, proveedor único, precio por temporada, con ajuste masivo por porcentaje.

**Productos**
- Cada variante es un producto independiente. No hay "duplicar producto".
- Receta: líneas de material, mano de obra por nombre, "varios", metros de tela y asientos de hule con medida.
- Ver muestra solo costos. La ganancia no vive en el producto: se calcula en las listas de precios. No se importan los márgenes de 30% ni de 50% del Excel.

**Listas de precios**
- Se crean nuevas; las listas anteriores (Zacatecas, Ricardo, Giovany, Colima) se descartan.
- Al crear una lista se elige el rango de tela base. La cadena de ganancias se aplica en orden, cada paso sobre el resultado del anterior (patrón, vendedor y pasos extra con nombre), cada uno en % o pesos, con orden reordenable y alcance por tipo de producto.
- Ejemplo de referencia para pruebas: costo 1,000 → patrón +10% = 1,100 → vendedor +10% = 1,210 → redondeo hacia arriba a múltiplo de 50 = 1,250. Con vendedor +$500 en pesos: 1,600. Redondeos: 3,889 → 3,900; 2,442 → 2,450.
- Se permite precio manual por producto, marcado como tal. La lista se guarda con fecha y avisa si queda desactualizada.
- Exportación (imagen, PDF, impresión): solo "Lista de precios <nombre>" con producto y precio final. Nunca costos ni porcentajes.

**Pedidos**
- Cliente = texto libre, sin alta de clientes. Se elige lista de precios al crear el pedido.
- Línea: producto, color de madera (texto, puede estar vacío), tela del catálogo (con proveedor), orientación (vacío, izquierda, derecha), cantidad, precio.
- "Actualizar" agrega un bloque nuevo con fecha (Pedido 2, 3…) sin tocar los anteriores, con aviso: ¿actualizar precios o conservar los anteriores? "Editar" modifica el pedido existente, incluido el precio.
- Los precios se congelan al pedir. Una línea con precio manual no cambia al "actualizar precios"; en pantalla se ve también el precio de lista original, en lo impreso solo el final.
- Opción especial: solo vive en su pedido.
- Cargos y abonos al pie, con fecha, y saldo pendiente.
- Botón Materiales del pedido: telas agrupadas por proveedor, con la cantidad primero ("15 metros Oslo gris"), y asientos de hule por medida.

## Respaldo, historial y contraseña

- Archivo principal + archivo de historial que solo se agrega, nunca se borra. Eliminar = archivar (papelera). Copias diarias con fecha, últimas 30, en carpeta sincronizada.
- Una sola contraseña, en poder del vendedor. Se pide para editar y borrar (productos, materiales, listas y borrar pedidos). Crear y registrar no la piden. Crear, actualizar y editar pedidos tampoco.

## Importación del Excel (SALAS.xlsx)

- 32 pestañas, solo hojas de producto; ninguna enlaza con otra y todo está escrito a mano.
- El mismo material aparece con precios distintos (ejemplo: hule de 1 cm con cinco precios). La importación necesita una pantalla de revisión para elegir el precio oficial de cada material.
- La mano de obra varía de verdad por producto: se queda por producto.
- Las notas de texto ("PRECIO COLIMA 13,100 TELA 100") se importan como notas de referencia, no como datos de cálculo.

## Fuera de alcance de la primera versión

Productos por pieza (con porcentaje extra aplicado primero en la cadena), cotizaciones, comparar listas, uso desde dos computadoras, conteo de inventario, clientes dados de alta, contabilidad, acceso por internet y usuarios con permisos.

## Fases

0. Proyecto base, modelo de datos y maquetas.
1. Motor de cálculo sin pantallas, con pruebas contra el Excel.
2. Respaldo, historial, papelera y contraseña.
3. Materiales, telas y hules.
4. Productos (Registrar, Ver, Editar) e importación del Excel.
5. Tablas de precios y exportación.
6. Pedidos y resúmenes de tela y hule.
7. Empaquetado, pruebas con el patrón y ajustes.
