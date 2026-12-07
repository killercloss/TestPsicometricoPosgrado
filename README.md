# Sistema de Evaluación Psicométrica para Posgrado

**Universidad Autónoma de Nuevo León · Facultad de Ciencias Físico Matemáticas**  
**Corte documental:** 7 de diciembre de 2026  
**Base de código revisada:** `psicometrico_finalhashCSRF.zip` (carpeta `psicometrico_v3`). No constituye una nueva versión publicada.

## 1. Descripción y alcance

Aplicación web cliente-servidor para administrar y aplicar un instrumento de evaluación psicométrica a aspirantes de posgrado, registrar respuestas y tiempos, calcular puntuaciones, generar reportes y apoyar entrevistas. El nombre configurado en el código es `Test Psicométrico Posgrado`.

El sistema apoya la valoración profesional; no sustituye el juicio del personal especializado. La validación psicométrica, los criterios de admisión, el consentimiento informado y la gestión institucional de datos requieren aprobación independiente.

## 2. Estado y fuentes de evidencia

| Elemento | Estado al corte |
|---|---|
| Aplicación PHP y esquema base | Revisados estáticamente en ZIP final |
| Banco de entrevistas, PDF, Excel, hash y CSRF | Presentes en ZIP final |
| Consulta detallada de respuestas | Parche disponible; integración en servidor no comprobada |
| Despliegue Apache/MariaDB | Realizado según historial de trabajo |
| Copia `/dev-test/` | Realizada según confirmación del responsable; aislamiento pendiente de verificar |
| HTTPS público | Última prueba documentada: certificado no correspondiente al dominio |
| Pruebas funcionales en servidor | No ejecutadas durante esta revisión |

## 3. Ficha técnica

| Componente | Tecnología / versión |
|---|---|
| Arquitectura | Web cliente-servidor, PHP procedural sin framework identificado |
| Frontend | HTML, CSS, JavaScript |
| Backend | PHP; versión instalada pendiente de verificar |
| Persistencia | MariaDB, acceso mediante PDO MySQL; versión pendiente |
| Servidor HTTP | Apache2; versión exacta pendiente |
| Sistema operativo | Ubuntu Server; versión exacta pendiente |
| PDF | Dompdf 3.1.5 (archivo `dompdf/VERSION`) |
| Exportaciones | CSV y archivo `.xls` servido como `application/vnd.ms-excel`; no se acredita generación XLSX nativa |
| Codificación | UTF-8 / utf8mb4 |
| Administración | SSH, VPN institucional, transferencia de archivos mediante WinSCP |
| Control de versiones | Git; los paquetes finales incluyen metadatos `.git` |

Para completar la ficha con datos del servidor:

```bash
cat /etc/os-release
php -v
sudo mariadb -e 'SELECT VERSION();'
apache2 -v
uname -r
uname -m
php -m
sudo apache2ctl -M
```

PHP CLI puede diferir del PHP que ejecuta Apache. Verificar también el SAPI y la configuración web sin publicar una página `phpinfo()` accesible.

## 4. Funcionalidades

### 4.1 Aspirantes

- Acceso por folio CENEVAL y código de acceso; validación mediante `password_verify` en la versión final.
- Comprobación de autorización, estado de finalización y disponibilidad programada del examen.
- Preparación de 120 segundos y posibilidad de iniciar inmediatamente.
- Examen por dimensiones con temporizador, navegación secuencial y medidas básicas contra retroceso del navegador (no equivalen a supervisión remota).
- Persistencia de tiempos y respuestas en base de datos; registro de respuestas faltantes con cero puntos al finalizar.
- Pantalla de finalización y contador de intentos de acceso posteriores a la conclusión.

### 4.2 Administración

- Inicio y cierre de sesión administrativa.
- Dashboard y avance por programa académico.
- Alta, edición y eliminación de aspirantes; folio, nombres, correo, programa, autorización y código de acceso.
- Filtros por folio, nombre, correo, programa, autorización, finalización e intentos; ordenamiento de registros.
- Programación de examen y entrevista; fecha de nacimiento, cálculo de edad y observaciones (requieren columnas correspondientes en la BD).
- Catálogo de maestrías y doctorados; selección desde formulario de aspirantes.
- Gestión de dimensiones, tiempos y preguntas, incluyendo reactivos inversos y activos.
- Reportes individuales, resultados generales y por dimensión, tiempos, interpretación y fundamentación.
- Banco editable de preguntas de entrevista, selección de preguntas y registro de respuestas/notas; sugerencias para dimensiones con nivel Medio o Bajo. El parche establece un máximo visual de cinco preguntas.
- Exportación CSV, Excel `.xls` y reporte PDF individual con resultados, entrevista y observaciones.

### 4.3 Consulta de respuestas (parche independiente)

`respuestas_examen_patch.zip` contiene `respuestas_examen.php`, `respuestas_ver.php`, `respuestas_csv.php` e `imprimir_pdf_completo.php`. Permite filtrar por programa, fecha y folio/aspirante, consultar respuestas, descargar CSV y PDF completo. No aparece en el ZIP final hash/CSRF; comprobar instalación, enlace de navegación y controles de seguridad antes de considerarlo operativo.

## 5. Instrumento y puntuación

El SQL base incluye 60 reactivos distribuidos en cinco dimensiones (12 por dimensión), con cinco minutos iniciales por dimensión:

1. Ética e integridad.
2. Compromiso y responsabilidad.
3. Agresividad y control emocional.
4. Toma de decisiones y juicio ético.
5. Manipulación y conductas de riesgo.

Escala Likert de 1 a 5. Puntuación directa: `v`; inversa: `6 - v`; valores fuera del rango: cero. El máximo nominal es 60 por dimensión y 300 general.

| Nivel | Por dimensión (`level_dimension`) | General (`level_general`) |
|---|---:|---:|
| Bajo | 0–27 | 0–140 |
| Medio | 28–44 | 141–200 |
| Alto | 45 o más | 201 o más |

Estos umbrales están codificados en `includes/functions.php`, no se recalculan automáticamente al editar reactivos. Las interpretaciones por dimensión se recuperan por nivel desde `interpretaciones_dimension`. El cero por omisión puede afectar la interpretación; no confundir ausencia de respuesta con un rasgo psicológico. Revisar coherencia de baremos, reactivos activos, orden de dimensiones y criterios de validez antes de modificar el instrumento.

## 6. Estructura del código

```text
psicometrico/
├── index.php                 # Acceso de aspirantes
├── preparacion.php           # Cuenta regresiva inicial
├── examen.php                # Aplicación por dimensión
├── finalizar.php             # Cálculo y persistencia de resultados
├── resultado.php             # Confirmación de finalización
├── logout.php
├── includes/
│   ├── config.php            # Configuración y credenciales (proteger)
│   ├── db.php                # Conexión PDO
│   └── functions.php         # Seguridad, puntuación y utilidades
├── admin/
│   ├── login.php / logout.php / index.php / _nav.php
│   ├── aspirantes.php / aspirante_form.php
│   ├── programas.php / programa_form.php
│   ├── dimensiones.php / dimension_form.php
│   ├── preguntas.php / pregunta_form.php
│   ├── entrevista_banco.php
│   ├── reportes.php / reporte.php
│   ├── exportar_csv.php / exportar_excel.php
│   └── imprimir_pdf.php
├── assets/style.css
├── resources/                # Identidad gráfica y recursos
├── dompdf/                   # Biblioteca PDF y dependencias
├── database.sql              # Esquema base histórico; destructivo
├── entrevista_banco_seed.sql
└── README.md
```

El ZIP también incluye `.git` y un archivo auxiliar `no-leer01`; no publicar estos elementos ni archivos SQL, documentación interna o secretos dentro del directorio servido. No se reproduce su contenido en este documento.

## 7. Modelo de datos

| Tabla | Propósito |
|---|---|
| `programas` | Catálogo académico |
| `aspirantes` | Identidad, acceso, programa y estado |
| `dimensiones` | Secciones, orden y tiempo |
| `preguntas` | Reactivos, inversión y actividad |
| `interpretaciones_dimension` | Interpretación y fundamentación por nivel |
| `intentos` | Estado y progreso de cada aplicación |
| `tiempos_dimension` | Inicio, fin, límite y agotamiento por sección |
| `respuestas` | Valor original y puntuado por intento/reactivo |
| `resultados` | Resultado general y carta |
| `resultados_dimension` | Resultado detallado por dimensión |
| `entrevista_banco_preguntas` | Catálogo de entrevista |
| `entrevista_preguntas_aplicadas` | Preguntas y notas asociadas al reporte |

Relaciones principales: aspirante → intentos → respuestas/tiempos/resultados → resultados por dimensión y entrevista. Las preguntas pertenecen a dimensiones. El esquema base almacena el programa del aspirante como texto (`maestria`), no como FK a `programas`. Existen eliminaciones en cascada: borrar aspirantes, preguntas o dimensiones puede afectar el historial.

### 7.1 Migraciones y diferencias detectadas

**No ejecutar `database.sql` en producción:** comienza con `DROP DATABASE IF EXISTS psicometrico_db`. Además, el nombre de la BD de ese archivo difiere del nombre reportado en producción (`psicometrico`).

El esquema base no incorpora todas las columnas que usa el código posterior. El parche `ajustes_psicometrico.zip` documenta `fecha_nacimiento`, `entrevista_at` y `observaciones`; el código también usa `inicio_examen_at`, ausente en la definición base. Verificar con:

```sql
SHOW CREATE TABLE aspirantes;
SHOW TABLES;
```

Preparar migraciones versionadas y no destructivas según el esquema real; no aplicar ALTER a ciegas ni repetir semillas sin revisar duplicados. El SQL base incluye un código de acceso de demostración en texto plano, incompatible con la validación por hash de la versión final. Crear aspirantes de prueba mediante el formulario actualizado y retirar las cuentas de ejemplo. No copiar registros reales a desarrollo.

## 8. Infraestructura y entornos

| Parámetro | Producción | Desarrollo |
|---|---|---|
| URL | `https://testpsicometrico.fcfm.uanl.mx/psicometrico/` | `https://testpsicometrico.fcfm.uanl.mx/dev-test/` |
| Directorio | `/var/www/html/psicometrico/` | `/var/www/html/dev-test/` |
| Base de datos | `psicometrico` | `psicometrico_dev` (prevista; verificar) |
| Usuario BD | Exclusivo de producción | Exclusivo de DEV (verificar permisos) |
| Datos | Institucionales | Ficticios únicamente |

Las URL HTTPS son las direcciones objetivo, no una afirmación de certificado válido. El servidor usa Apache con VirtualHost para el dominio y DocumentRoot `/var/www/html`; se documentó la desactivación del sitio predeterminado duplicado. El índice raíz redirige a producción.

La última consulta HTTP desde el servidor devolvió redirección a HTTPS con encabezado nginx. La consulta HTTPS presentó un certificado con nombre pfSense distinto al dominio. Esto sugiere intermediación de infraestructura institucional, pero no prueba la topología ni el punto exacto de terminación TLS para clientes externos. Consultar al administrador antes de instalar Certbot o modificar firewall/proxy.

## 9. Instalación y mantenimiento

### Instalación nueva (no sobre producción)

1. Preparar Apache, PHP y MariaDB. Habilitar PDO MySQL, DOM y mbstring; revisar GD y demás requisitos de Dompdf.
2. Obtener la versión aprobada del código y excluir secretos, metadatos Git y archivos auxiliares del directorio público.
3. Crear una BD vacía y un usuario exclusivo con permisos mínimos sobre esa BD.
4. Adaptar el esquema base a una instalación nueva, retirar instrucciones destructivas y aplicar migraciones verificadas y catálogos necesarios.
5. Configurar conexión y credenciales administrativas seguras fuera del directorio público; no usar valores de demostración.
6. Configurar Apache, TLS, sesiones y permisos; comprobar acceso y generación de PDF.
7. Ejecutar las pruebas de aceptación y documentar la versión desplegada.

### Desarrollo para manual de usuario

La copia de archivos se reportó realizada. Antes de entregar acceso al becario:

- Restringir acceso al entorno DEV mientras se configura; comprobar que no contiene credenciales ni datos reales.
- Crear BD y usuario independientes; copiar estructura y catálogos revisados, no aspirantes, respuestas ni reportes reales.
- Revisar rutas absolutas, enlaces, redirecciones y cualquier integración externa.
- Separar nombre, almacenamiento y ruta de cookies de sesión; configurar según SAPI PHP. Considerar un subdominio independiente para mayor aislamiento de origen.
- Crear cuentas ficticias exclusivas; el código revisado utiliza una cuenta administrativa configurada en PHP, no un módulo multiusuario con roles. No compartir la contraseña de producción.
- Marcar pantallas y PDF como pruebas; restringir por VPN o control de acceso institucional.
- Validar HTTPS y comprobar que las operaciones DEV no alteran producción.

### Comprobaciones de operación

```bash
sudo apache2ctl configtest
sudo apache2ctl -S
sudo systemctl status apache2 mariadb --no-pager
sudo mariadb -e 'SHOW TABLES FROM psicometrico;'
sudo mariadb -e 'SHOW TABLES FROM psicometrico_dev;'
curl -I https://testpsicometrico.fcfm.uanl.mx/psicometrico/
curl -I https://testpsicometrico.fcfm.uanl.mx/dev-test/
```

Revisar logs de Apache y MariaDB según la configuración real. No publicar errores PHP detallados. Respaldar BD y código antes de actualizar, fuera de la raíz web, con permisos restrictivos y prueba periódica de restauración. No incluir secretos en Git ni en documentación compartida.

## 10. Seguridad: estado y hallazgos

| Control | Evidencia / acción pendiente |
|---|---|
| Hash de acceso | `password_verify` en ambos accesos y `password_hash` en configuración/formulario; revisar migración de códigos antiguos y persistencia segura del hash administrativo |
| Consultas SQL | PDO y consultas preparadas en múltiples operaciones; no equivale a auditoría completa |
| Escape HTML | Función `h()` con `htmlspecialchars` |
| Sesiones | `require_admin()` y `require_candidate()`; revisar regeneración de ID, expiración y cookies |
| CSRF | Token aleatorio, `hash_equals`, campo oculto y validación POST en numerosas páginas administrativas y login |
| CSRF incompleto | `examen.php` incluye campo pero no llama `csrf_check()`; revisar también finalización y demás acciones que cambian estado |
| HTTPS | Certificado público no validado en última prueba; prioridad alta |
| Archivos sensibles | ZIP contiene `.git`, SQL y configuración; verificar bloqueo HTTP o retirar de raíz pública |
| Integridad de resultados | Revisar transacciones, concurrencia, finalización repetida y límites de tiempo en servidor |
| Historial | Revisar borrado en cascada y versionado del instrumento; evitar modificar reactivos históricos |
| Roles | No se identificó gestión multiusuario administrativa; implementar permisos y auditoría si se requiere |
| Privacidad | Definir acceso, retención, consentimiento, respaldo y eliminación conforme a política institucional |

Los parches posteriores deben recibir la misma revisión de autenticación, autorización, CSRF y exportación segura. El parche de respuestas advierte que vincula respuestas por aspirante; si existen múltiples intentos, relacionar por `intento_id` para evitar mezclar resultados. Revisar también fórmulas maliciosas en CSV/Excel y el acceso directo a reportes por ID. No se realizó pentest ni se certifica seguridad.

## 11. Pruebas de aceptación pendientes de registrar

- [ ] Login válido e inválido de aspirante y administrador; autorización y horario.
- [ ] Preparación, recarga, agotamiento del tiempo y continuidad de examen.
- [ ] Puntuación directa/inversa, omisiones y límites de clasificación.
- [ ] Finalización única, reintento posterior y consistencia de resultados.
- [ ] Alta/edición de aspirantes, programas, dimensiones y preguntas.
- [ ] Filtros, agenda de entrevista, banco de preguntas y persistencia de observaciones.
- [ ] Reporte individual, CSV, Excel y PDF con identidad institucional.
- [ ] Consulta de respuestas y PDF completo si se integra el parche.
- [ ] Rechazo de peticiones sin autorización o CSRF válido.
- [ ] Certificado HTTPS válido desde red externa y VPN.
- [ ] Aislamiento de BD, sesiones, archivos y credenciales DEV/producción.
- [ ] Restauración de respaldo en entorno separado.

## 12. Historial de cambios reconstruido

No se asignan fechas ni números de release no acreditados. El orden refleja los paquetes disponibles y el historial de trabajo, no una reconstrucción exhaustiva de cada commit.

| Etapa / fuente | Cambios documentados |
|---|---|
| `psicometrico_app.zip` | Prototipo inicial: acceso, examen, finalización, administración básica, alta de aspirantes, consulta y CSV |
| `psicometrico_v2.zip` | CRUD de aspirantes, dimensiones y reactivos; preparación, tiempos por sección, puntuación, dashboard, reportes y control posterior a finalización |
| `psicometrico_v3.zip` | Catálogo editable de programas y selección en formulario |
| `ajustes_psicometrico.zip` | Fecha de nacimiento, edad, agenda de entrevista, observaciones y ajustes de interfaz |
| `entrevista_patch.zip` | Banco de preguntas, semillas, selección y registro de respuestas/notas, sugerencias por dimensión |
| `psicometrico_final.zip` | Consolidación del proyecto con recursos institucionales, biblioteca Dompdf y exportaciones |
| `psicometrico_finalhashCSRF.zip` | Hash de credenciales, ampliación de columna de código, tokens CSRF y cambios de formularios administrativos; cobertura incompleta identificada |
| `respuestas_examen_patch.zip` | Consulta de respuestas, filtros, CSV y PDF completo; integración no confirmada |
| Despliegue institucional | VPN/SSH, Apache, PHP, MariaDB, importación de BD, usuario dedicado, VirtualHost y publicación en `/psicometrico/` |
| Configuración HTTPS | Diagnóstico de redirección y discrepancia de certificado; resolución pendiente de infraestructura |
| Entorno DEV | Copia en `/dev-test/` para elaboración del manual; verificar aislamiento antes de acceso |
| 2026-12-07 | Consolidación de documentación técnica en este README; sin cambios al código ni al servidor |

## 13. Próximos pasos y registro de cambios

Prioridad inmediata: proteger DEV y confirmar TLS, retirar archivos sensibles, consolidar migraciones y verificar la cobertura CSRF. Después: validar el parche de respuestas, realizar pruebas de aceptación, completar ficha técnica con versiones reales, elaborar manual de usuario y formalizar respaldo, roles y auditoría.

Para cada actualización futura registrar fecha, versión/commit, responsable, archivos modificados, migraciones, motivo, pruebas realizadas, entorno desplegado y procedimiento de reversión. Mantener un `CHANGELOG.md` cuando el historial crezca y usar etiquetas Git para releases aprobadas.

## 14. Fuentes y límites de esta documentación

Se inspeccionaron los listados de los siete ZIP de aplicación/parches disponibles, el README previo, el esquema SQL y archivos PHP relevantes de la versión final hash/CSRF, así como instrucciones de los parches. La infraestructura y el entorno DEV se documentan según el historial de conversación y confirmaciones del responsable. No se tuvo acceso directo al servidor ni a su BD actual, no se ejecutó la aplicación y no se reconstruyó el historial completo de Git. Las versiones instaladas, las migraciones efectivas y la integración de parches deben cotejarse con el despliegue real. No se incluyen contraseñas, direcciones privadas ni credenciales de demostración.
