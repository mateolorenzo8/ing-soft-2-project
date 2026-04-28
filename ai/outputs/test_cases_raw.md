ID: TC_ALTA_001  
Título_ Mostrar botón Alta beneficiario para póliza activa

Pasos:  
1. Ingresar al sistema con usuario válido.  
2. Cargar número de cuenta cuya póliza está en estado **Activo**.  
3. Navegar a la vista de póliza.

Expected:  
Se muestra el botón **Alta beneficiario**.

---

ID: TC_ALTA_002  
Título_ No mostrar botón Alta beneficiario para póliza suspendida

Pasos:  
1. Ingresar al sistema con usuario válido.  
2. Cargar número de cuenta cuya póliza está en estado **Suspendido**.  
3. Navegar a la vista de póliza.

Expected:  
No se muestra el botón **Alta beneficiario**.

---

ID: TC_ALTA_003  
Título_ No mostrar botón Alta beneficiario para póliza dada de baja

Pasos:  
1. Ingresar al sistema con usuario válido.  
2. Cargar número de cuenta cuya póliza está en estado **Dado de baja**.  
3. Navegar a la vista de póliza.

Expected:  
No se muestra el botón **Alta beneficiario**.

---

ID: TC_ALTA_004  
Título_ Abrir formulario de alta beneficiario

Pasos:  
1. Cargar póliza **Activa**.  
2. Hacer clic en **Alta beneficiario**.

Expected:  
Se abre el formulario con secciones **Datos personales** y **Domicilio** y catálogos cargados.

---

ID: TC_ALTA_005  
Título_ Autocompletar persona existente (coincidencia única)

Pasos:  
1. Abrir formulario de alta.  
2. Ingresar **Tipo documento = DNI** y **Número documento** que existe en el sistema (única coincidencia).  
3. Salir del campo o confirmar.

Expected:  
Campos personales y domicilio se autocompletan; todos los campos autocompletados quedan bloqueados excepto **Porcentaje de beneficio**.

---

ID: TC_ALTA_006  
Título_ Manejo de múltiples coincidencias al buscar persona

Pasos:  
1. Abrir formulario de alta.  
2. Ingresar **Tipo documento + Número** que devuelve varias personas en la búsqueda.  
3. Seleccionar una coincidencia de la lista.

Expected:  
Se muestra selector de coincidencias; tras selección, se autocompletan y bloquean los campos correspondientes.

---

ID: TC_ALTA_007  
Título_ Crear persona nueva: campos obligatorios faltantes

Pasos:  
1. Abrir formulario de alta.  
2. Ingresar **Tipo documento + Número** que no existe en el sistema.  
3. Dejar vacíos algunos campos obligatorios (ej. Nombre, Calle, Código postal).  
4. Presionar **Guardar**.

Expected:  
Se muestran errores inline por cada campo obligatorio faltante; no se permite guardar.

---

ID: TC_ALTA_008  
Título_ Alta persona nueva con todos los campos correctos

Pasos:  
1. Abrir formulario de alta.  
2. Ingresar datos personales completos (Tipo, Número, Fecha nacimiento ≥1940, Nombre, Apellido, Sexo, Nacionalidad, Condición IVA, Estado civil, Discapacidad si aplica).  
3. Ingresar domicilio completo (Calle, Número, CP, Localidad, Provincia, País).  
4. Ingresar porcentaje > 0 y ajustar según reglas.  
5. Presionar **Guardar**.

Expected:  
Validaciones pasan; se muestra mensaje de alta exitosa; se redirige a pantalla de beneficiarios con el nuevo beneficiario listado.

---

ID: TC_ALTA_009  
Título_ Generación automática de CUIT para DNI (sexo informado)

Pasos:  
1. Abrir formulario de alta.  
2. Ingresar **Tipo = DNI**, **Número** válido y **Sexo** (masculino/femenino/otro).  
3. Observar campo CUIT.

Expected:  
CUIT se autogenera y valida correctamente (incluye dígito verificador) y se muestra en el formulario.

---

ID: TC_ALTA_010  
Título_ Error generación CUIT cuando falta sexo para DNI

Pasos:  
1. Abrir formulario de alta.  
2. Ingresar **Tipo = DNI** y **Número** válido; dejar **Sexo** sin completar.  
3. Intentar guardar.

Expected:  
Se muestra error indicando que el sexo es obligatorio para generar CUIT; no se permite guardar (ERR004).

---

ID: TC_ALTA_011  
Título_ Validación fecha de nacimiento límite 1940

Pasos:  
1. Abrir formulario de alta.  
2. Ingresar **Fecha de nacimiento = 1940-01-01**.  
3. Completar demás campos obligatorios y presionar **Guardar**.

Expected:  
Fecha aceptada; alta permitida si el resto de validaciones pasan.

---

ID: TC_ALTA_012  
Título_ Rechazo por fecha de nacimiento anterior a 1940

Pasos:  
1. Abrir formulario de alta.  
2. Ingresar **Fecha de nacimiento = 1939-12-31**.  
3. Intentar guardar.

Expected:  
Se muestra error de fecha inválida (ERR003); no se permite guardar.

---

ID: TC_ALTA_013  
Título_ Validación de domicilio: campos obligatorios

Pasos:  
1. Abrir formulario de alta para persona nueva.  
2. Completar datos personales pero dejar vacíos Calle o Número o CP o Localidad o Provincia o País.  
3. Presionar **Guardar**.

Expected:  
Se muestran errores inline indicando que Calle, Número, CP, Localidad, Provincia y País son obligatorios; no se permite guardar (ERR006).

---

ID: TC_ALTA_014  
Título_ Primer beneficiario sugerido 100% y guardado

Pasos:  
1. En póliza sin beneficiarios, abrir formulario de alta.  
2. Completar datos válidos y dejar porcentaje en 100% (sugerido).  
3. Presionar **Guardar**.

Expected:  
Alta exitosa; beneficiario creado con 100% y listado en pantalla.

---

ID: TC_ALTA_015  
Título_ Agregar segundo beneficiario y ajuste de porcentajes (suma 100%)

Pasos:  
1. Tener una póliza con un beneficiario al 100%.  
2. Iniciar alta de nuevo beneficiario.  
3. Ingresar datos válidos y asignar porcentaje (ej. 50%).  
4. Ajustar porcentaje del beneficiario existente a 50%.  
5. Presionar **Guardar**.

Expected:  
Validación pasa; suma de porcentajes = 100%; cambios persistidos y listados.

---

ID: TC_ALTA_016  
Título_ Bloqueo al guardar si suma de porcentajes ≠ 100%

Pasos:  
1. Tener una póliza con un beneficiario al 100%.  
2. Agregar nuevo beneficiario y asignar 30% sin ajustar el existente.  
3. Presionar **Guardar**.

Expected:  
Se muestra error ERR005 indicando que la suma debe ser 100%; no se permite guardar.

---

ID: TC_ALTA_017  
Título_ Rechazo si algún beneficiario tiene 0%

Pasos:  
1. Intentar guardar un beneficiario con porcentaje = 0% (ya sea único o entre varios).  
2. Presionar **Guardar**.

Expected:  
Se muestra error ERR005 indicando que ningún beneficiario puede tener 0%; no se permite guardar.

---

ID: TC_ALTA_018  
Título_ Autocompletado bloquea domicilio y flujo de solicitud de actualización

Pasos:  
1. Ingresar Tipo+Nro que coincide con persona existente con domicilio antiguo.  
2. Verificar que domicilio se autocompleta y queda bloqueado.  
3. Iniciar **Solicitud de actualización** y completar motivo.  
4. Enviar solicitud y verificar registro.

Expected:  
Domicilio autocompletado y bloqueado; solicitud de actualización registrada y visible en el módulo de aprobaciones.

---

ID: TC_ALTA_019  
Título_ Intento de alta por API en póliza no activa (rechazo)

Pasos:  
1. Realizar llamada API de alta beneficiario para una póliza en estado **Suspendido**.  
2. Enviar payload válido.

Expected:  
API responde con error ERR001 y no crea beneficiario.

---

ID: TC_ALTA_020  
Título_ Mensajes de error inline y resumen de errores

Pasos:  
1. Intentar guardar formulario con múltiples errores (ej. Fecha inválida, CP vacío, porcentaje 0).  
2. Presionar **Guardar**.

Expected:  
Se muestran mensajes inline junto a cada campo con errores y un resumen de errores en la parte superior del formulario.

---

ID: TC_ALTA_021  
Título_ Visualización de pantalla de beneficiarios tras alta con paginación

Pasos:  
1. Tener una póliza con más beneficiarios de los que caben en una página (simular > página límite).  
2. Realizar alta exitosa de un beneficiario.  
3. Ser redirigido a pantalla de beneficiarios.

Expected:  
Se muestra la lista de beneficiarios con paginación; el nuevo beneficiario aparece en la lista; columnas incluyen Nombre, Tipo+Nro, CUIT, Porcentaje, Fecha de alta.

---

ID: TC_ALTA_022  
Título_ Manejo de coincidencia por documento en múltiples cuentas

Pasos:  
1. Buscar persona por Tipo+Nro que existe en la base pero asociada a varias cuentas.  
2. Intentar iniciar alta desde una cuenta específica.

Expected:  
Si la búsqueda devuelve múltiples cuentas/personas, el sistema solicita seleccionar la cuenta correcta antes de autocompletar; evita alta en cuenta equivocada.

---

ID: TC_ALTA_023  
Título_ Edición de porcentajes desde pantalla de beneficiarios (póliza activa)

Pasos:  
1. Tener una póliza activa con varios beneficiarios.  
2. Desde la pantalla de beneficiarios, seleccionar editar porcentajes.  
3. Modificar porcentajes para que la suma sea 100%.  
4. Guardar cambios.

Expected:  
Cambios validados y persistidos; auditoría registrada; suma final = 100%.

---

ID: TC_ALTA_024  
Título_ Intento de crear nueva persona cuando existe coincidencia parcial (datos conflictivos)

Pasos:  
1. Ingresar Tipo+Nro que coincide con persona existente pero con datos personales distintos (ej. distinto apellido).  
2. Seleccionar opción **Crear nueva persona** en el selector de coincidencias.  
3. Completar datos y guardar.

Expected:  
Sistema permite crear nueva persona solo si el usuario confirma intención; registra posible duplicado y crea beneficiario asociado a la nueva persona.

---

Si querés, convierto estos casos en un **archivo CSV** o en un **plan de pruebas estructurado** con pasos detallados, datos de prueba y criterios de prioridad. ¿Lo genero ahora?
