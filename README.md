# Formulario de depósito en historiaDistros

## Qué hace

- **Recoge los ficheros** a preservar y valida sus extensiones contra la
  lista de formatos aceptados del Esquema Nacional de Interoperabilidad (ENI).
- **Calcula automáticamente** los metadatos técnicos de cada fichero:
  - nombre y extensión del archivo,
  - formato (con aviso si no es ENI),
  - tamaño exacto en bytes,
  - huella digital SHA-256,
  - fecha de última modificación (AAAA-MM-DD HH:MM:SS).
- **Genera un fichero `.mtd` por cada fichero subido** (`nombre_original.mtd`),
  con las claves definidas en el HOWTO (nombre, descripción, idioma, autor,
  formato, tamaño, huella, fecha, licencia e identificador persistente).
- **Añade un resumen del depósito** (`00_resumen_deposito.txt`) con los datos
  comunes: contacto, autor, licencia, identificador, origen e importancia del
  material, y lista de ficheros incluidos.
- **Descarga todo como un único ZIP**, que la persona aportadora entrega
  según las instrucciones del equipo de preservación.

## Qué NO hace

- No envía nada a ningún servidor: los ficheros y los datos se procesan
  íntegramente en el navegador de quien lo usa.
- No genera el paquete TGZ definitivo: ese paso lo realiza el equipo de
  preservación a partir del ZIP recibido.
- No sustituye al aviso por correo posterior al depósito.

## Cómo usarlo

1. Abre la página del formulario.
2. Sube uno o varios ficheros (el formulario avisa si alguno no es formato ENI).
3. Rellena la descripción, autor, idioma, licencia, origen e importancia del
   material, y un email de contacto.
4. Pulsa **Generar paquete ZIP** y descarga el resultado.

## Detalles técnicos

- Página única HTML/CSS/JS sin dependencias ni CDN: funciona incluso sin
  conexión una vez cargada.
- Los checksums SHA-256 se calculan con la API nativa `crypto.subtle`.
- El ZIP se genera en el navegador con un escritor propio (método STORE).
- Límite de 200 MB por envío.

