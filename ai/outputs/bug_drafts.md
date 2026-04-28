### Resumen rápido
Detecté **ambigüedades y vacíos** en el documento que pueden provocar interpretaciones distintas entre desarrollo, QA y negocio. Abajo tienes un mapa de las áreas problemáticas, su impacto y propuestas concretas para resolverlas.

---

| **Área** | **Ambigüedad** | **Impacto** |
|---|---:|---|
| **Estados de póliza** | ¿Qué define exactamente "activo", "suspendido" y "dado de baja"? ¿Hay subestados o causas que cambian el comportamiento? | Botón de alta mostrado/oculto incorrectamente; flujos inconsistentes. |
| **Búsqueda de cuenta** | ¿Qué pasa si la búsqueda devuelve múltiples cuentas para un mismo documento? | Alta en cuenta equivocada; datos inconsistentes. |
| **Existencia de persona** | ¿Qué criterios determinan que "la persona ya existe en el sistema"? ¿Por documento único o combinación de campos? | Autocompletado erróneo o duplicados. |
| **Autogeneración de CUIT** | Regla: solo si tipo = DNI. ¿Formato exacto, validación de dígito verificador, y qué pasa con sexo indefinido? | CUIT inválido; validaciones fallidas. |
| **Campos obligatorios** | Se indica que si persona no existe, *todos* los datos personales son OBLIGATORIOS; ¿incluye CUIT cuando tipo ≠ DNI? | Rechazo de alta por validaciones contradictorias. |
| **Porcentaje de beneficio** | "No debe ser 0" y "siempre debe ser 100%, en caso de ya existir uno o más beneficiarios cargados, se debe habilitar la edición..." ¿Regla inicial vs. múltiples beneficiarios? | Reglas contradictorias sobre valores permitidos y suma total. |
| **Edición de campos al autocompletar** | ¿Qué campos exactamente se bloquean? ¿Incluye domicilio? ¿Qué pasa si los datos existentes están desactualizados? | Imposibilidad de corregir datos reales; necesidad de proceso de actualización. |
| **Validaciones de fecha** | "Fecha de nacimiento (de 1940 en adelante)" ¿Significa >= 01/01/1940 o año >= 1940? ¿Límite superior (persona viva)? | Rechazo de fechas válidas; confusión en pruebas. |
| **Sexo y CUIT** | Sexo es checkbox (¿múltiple selección posible?) y se usa para CUIT. ¿Valores permitidos y cómo afectan el CUIT? | CUIT mal calculado; UX confusa. |
| **Localidad/Provincia/País** | ¿Se usan catálogos normalizados? ¿Qué validaciones (coherencia CP-localidad-provincia)? | Datos inconsistentes; errores en integraciones. |
| **Mensajes de error** | No hay ejemplos ni códigos de error. ¿Qué mensajes mostrar por cada validación? | UX pobre; pruebas de mensajes imposibles. |
| **Flujo post-alta** | "Mostrar la pantalla de beneficiario con todos los beneficiarios cargados" ¿orden, paginación, datos mostrados? | Expectativas distintas sobre UI y datos visibles. |

---

### Ambigüedades clave y cómo resolverlas
#### Estados de póliza
- **Ambigüedad**: Falta definición operativa de cada estado y si hay transiciones temporales (p. ej. suspensión temporal por falta de pago).
- **Propuesta**: Definir lista de estados permitidos, condiciones que los activan, y una tabla que indique si el botón de alta debe mostrarse por estado.

#### Existencia de persona y criterios de matching
- **Ambigüedad**: No está claro si el matching es por tipo+numero de documento únicamente o incluye otros campos.
- **Propuesta**: Especificar la clave única (ej. *tipoDocumento + numeroDocumento*). Definir comportamiento si hay múltiples coincidencias (mostrar lista para seleccionar).

#### Autogeneración y validación de CUIT
- **Ambigüedad**: No se especifica formato ni reglas de validación (dígito verificador).
- **Propuesta**: Incluir algoritmo de generación y validación; definir comportamiento si sexo no está informado o es no binario.

#### Reglas del porcentaje de beneficio
- **Ambigüedad**: Contradicción entre "no debe ser 0" y "siempre debe ser 100%".
- **Propuesta**: Definir regla general:  
  - Si es **primer beneficiario**, el porcentaje por defecto puede ser 100% pero editable;  
  - Si ya existen beneficiarios, permitir edición de todos para que la **suma total sea 100%**;  
  - Validar que ningún beneficiario tenga 0% y que la suma final sea exactamente 100%.

#### Campos bloqueados tras autocompletar
- **Ambigüedad**: No se lista qué campos quedan bloqueados ni si existe un proceso para actualizar datos.
- **Propuesta**: Enumerar campos bloqueados; permitir "solicitar actualización" con workflow separado (o permiso de edición con auditoría).

#### Domicilio y validaciones geográficas
- **Ambigüedad**: No se indica si se usan catálogos ni reglas de coherencia entre CP, localidad y provincia.
- **Propuesta**: Definir catálogos maestros y reglas de validación; especificar comportamiento offline (sin coincidencia).

#### Validaciones y mensajes de error
- **Ambigüedad**: No hay mensajes ni códigos de error esperados.
- **Propuesta**: Proveer lista de errores por campo con texto exacto y severidad (bloqueante/no bloqueante).

#### Reglas de obligatoriedad condicional
- **Ambigüedad**: CUIT obligatorio solo si tipo = DNI; pero también se dice "si la persona no existe, todos los campos personales son OBLIGATORIOS" — ¿incluye CUIT si tipo ≠ DNI?
- **Propuesta**: Clarificar excepciones: CUIT obligatorio solo cuando tipo = DNI; en otros tipos CUIT opcional.

#### Fecha de nacimiento
- **Ambigüedad**: Rango "de 1940 en adelante" sin formato.
- **Propuesta**: Definir validación: año >= 1940 y fecha <= fecha actual; especificar formato de entrada.

#### Sexo como checkbox
- **Ambigüedad**: Checkbox sugiere múltiples selecciones; se necesita un control de selección única.
- **Propuesta**: Cambiar a radio o dropdown; definir valores permitidos y su uso en CUIT.

---

### Casos límite y escenarios de prueba sugeridos
- **Cuenta con estado suspendido**: verificar que el botón no aparece; intentar forzar alta vía API y validar rechazo.
- **Mismo documento en varias cuentas**: búsqueda devuelve 2 cuentas; validar selección de cuenta correcta.
- **Persona existente con domicilio distinto**: autocompletado bloquea domicilio; probar flujo para actualizar domicilio.
- **Primer beneficiario vs. segundo beneficiario**: crear primer beneficiario con 100%; luego agregar segundo y verificar edición de porcentajes y suma = 100%.
- **CUIT generación**: tipo DNI con sexo masculino/femenino/no informado; validar CUIT y manejo de error.
- **Fecha de nacimiento límite**: 01/01/1940 y fecha actual; probar formatos inválidos.
- **Porcentaje 0 o suma ≠ 100%**: intentar guardar y verificar mensajes de error.
- **Campos obligatorios vacíos**: calle, número, CP, localidad, provincia, país — validar mensajes y bloqueo.

---

### Criterios de aceptación recomendados
- **Mostrar/ocultar botón**: tabla de estados con regla booleana clara (ej. *Activo = mostrar; Suspendido/Dado de baja = ocultar*).
- **Matching de persona**: único por *tipo+numero*; si hay múltiples coincidencias, mostrar selector.
- **Autogenerar CUIT**: algoritmo documentado; CUIT validado antes de guardar.
- **Campos obligatorios**: lista explícita por escenario (persona existente vs. nueva).
- **Porcentajes**: no permitir 0; al guardar, la suma de porcentajes debe ser exactamente 100%; mensajes claros si no.
- **Bloqueo de campos**: lista de campos bloqueados tras autocompletar y proceso para solicitar edición.
- **Mensajes de error**: textos exactos y códigos para cada validación.
- **UX post-alta**: pantalla de beneficiarios muestra todos los beneficiarios con porcentajes y opción de editar porcentajes si aplica.

---

Si querés, puedo convertir estas ambigüedades en **un checklist de preguntas para negocio** y en **casos de prueba detallados** (paso a paso) listos para ejecutar en QA. ¿Querís que los genere ahora?
