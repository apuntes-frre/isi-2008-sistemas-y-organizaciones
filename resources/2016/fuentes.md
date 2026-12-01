# Fuentes 2016

## Origen e inventario

Carpeta canónica en OneDrive: `Facultad/Materias ISI/Sistemas y Organizaciones`.
Inventario del 2026-12-01: 13 archivos, 13 SHA-256 distintos (sin duplicados
exactos) y sin subcarpetas. La carpeta no tiene software ni comprimidos. Las
copias de trabajo se verificaron por SHA-256 con
`.github/transcription/preflight.py`; los originales no se modificaron.

La pertenencia a la materia consta en el encabezado de los documentos («Sistemas
y Organizaciones», Ingeniería en Sistemas de Información, UTN-FRRe). La carpeta
de año se eligió así: 2016 consta en el nombre y en la fecha de creación del PDF
(2016-10-26) y en el nombre de las fotos (2016-02-22). Ninguno de los dos
documentos imprime su año de edición.

| Original | SHA-256 | Extensión | Destino |
| -- | -- | -- | -- |
| `Guia-TP123y4-2016Final.pdf` | `cb34c123c18d8a20372645ea13340fe5de90b39d33192ab0035776a0ea9f8dc3` | 22 páginas | [guía de TP](../../notes/2016/practica/guia-de-trabajos-practicos.md) |
| `2016-02-22 22.28.17.jpg` | `a31ef2e689bd9200ed640c8a8d61d03ee20d4d34b5cb7f91e0d4dd5765c971b5` | página impresa 19 | [apunte](../../notes/2016/teoria/organizacion-funciones-administrativas-y-empresa.md) |
| `2016-02-22 22.28.34.jpg` | `1b9a26337c80237152bfc2383d1d1e979c0b4db231f92693561f4c49d33f1454` | página impresa 20 | apunte |
| `2016-02-22 22.28.43.jpg` | `ab76283b1e3b109deb954623ca1a2a81eb7993a9a69ea72cb676a8f3789ed71d` | página impresa 21 | apunte |
| `2016-02-22 22.29.02.jpg` | `03641b17858b4dcbc145533ca8423ddc4abd4b5d73082ea824325a87f792a74c` | página impresa 22 | apunte |
| `2016-02-22 22.29.10.jpg` | `ab53d81f8c201276fad20aa616acd72def09fad2cf26df1ea6b73f42b3a85255` | página impresa 23 | apunte |
| `2016-02-22 22.29.21.jpg` | `bba035eb986d446daca9ac8315a1662469a249fb5c9e83f7a4f0d9e51fcc7334` | página impresa 24 | apunte y figura |
| `2016-02-22 22.29.29.jpg` | `8e0adb1eb025f6221b35554faa02d7ac38748192568f7a919efd986e68b64667` | página impresa 25 | apunte |
| `2016-02-22 22.29.44.jpg` | `0ce8d5fcbc4e8bc8e34df0ba27febd3690881c872ca3aa1c4913535a8de67754` | página impresa 26 | apunte |
| `2016-02-22 22.29.51.jpg` | `30ede18e27487a8198c2a329567b30e67ccd77599175b9aabd948fc68961a868` | página impresa 27 | apunte |
| `2016-02-22 22.30.06.jpg` | `33536510b913e353ec7aa49a916882719c38cf60648016fe1a9ff32aa25e2a70` | página impresa 28 | apunte |
| `2016-02-22 22.30.13.jpg` | `8d4920cd0a92c69745e6b7f90b48baa2d931b89ba8c1bd31b1098ecb2286ec5b` | página impresa 29 | apunte |
| `2016-02-22 22.30.25.jpg` | `f7e54ed743204876ce8b545e88f3482085cfeb7d1ff929e240948df3d5dad258` | página impresa 30 | apunte |

Autoría: la guía imprime «Elaborado por la Cátedra». El apunte no indica autor;
su encabezado es el de la cátedra. No se publican los nombres de autor de los
metadatos del PDF ni las fotos originales. El encabezado repetido de cada página
(emblema y membrete) tampoco se reproduce.

## Guía de trabajos prácticos

### Herramientas

- Base: PyMuPDF4LLM 1.28.2, sin OCR. Docling 2.133.0 se comparó y se descartó
  porque alteraba el orden de lectura.
- Reparación manual: orden de lectura, tres cuadros partidos entre páginas
  (ejercicios 1.4 y 2.2 y primer cuadro del ejercicio 2 de la Unidad IV),
  opciones y cuadros mal reconocidos.
- Figuras: PyMuPDF a 150 dpi, recortadas según sus coordenadas en la página, de
  modo que solo incluyen lo visible. En los tres diagramas vectoriales se quitó,
  sobre una copia en memoria, la línea de texto vecina que invadía el recorte.
- `pdftoppm` no muestra las negritas ni cursivas de las fuentes no incrustadas;
  los estilos se comprobaron con el render de PyMuPDF.

### Comprobaciones

- Revisadas las 22 páginas renderizadas. La 22 solo tiene encabezado y pie.
- Comparación por página con `pdftotext -raw`: mismas palabras en el mismo
  orden. Las únicas diferencias son los títulos en mayúsculas pasados a tipo
  oración, el `.` o `:` final quitado a encabezados y los rótulos de dos
  diagramas, que quedan dentro de las imágenes. Coinciden además los signos
  `¿?¡!`, comillas, apóstrofos, `%` y `@`.
- Ejercicios: Unidad 1, 9 (1.1 a 1.9); Unidad 2, 11 (2.1 a 2.7 y 2.9 a 2.12);
  Unidad Temática III, ejercicio 1 (incisos a a f) y ejercicio 2 (2.1 a 2.12);
  Unidad Temática IV, 8. Dos anexos y dos casos de estudio.
- 18 cuadros del original, más 3 transcripciones del contenido de figuras
  (formulario de pedido, diagrama de flechas y cuadro de tareas).
- 8 figuras y los 8 enlaces a Wikipedia de la página 2.
- La captura de la ventana de correo (página 20) es parte del enunciado; muestra
  un nombre de pila, «Laura», y el rótulo «Goya».

### Erratas y particularidades conservadas

| Página | Texto del original |
| -- | -- |
| 1 | «países de américa» |
| 3 | «Cara artista»; «las mas votadas» |
| 4 | «lo que retraso» |
| 5 | «Azcar» |
| 8 | La Unidad 2 salta del ejercicio 2.7 al 2.9; queda la nota «AGREGAR LIDERAZGO» |
| 10 | «realizar la el pago»; «no trabajo»; «archiva la misma es su Carpeta» |
| 11 | «de de Compra»; «asienta y almacenas» |
| 12 | «Ubique las etapas el gráfico» |
| 13 | En la figura, «DIVICIÓN Y REBOLLADO» |
| 14 | El ejercicio 2.8, de restauración, pide la secuencia de «elaboración de galletas» |
| 16 | «jerraquía» |
| 17 | El «Anexo II» contiene los subtítulos «ANEXO I» y «ANEXO II» |
| 18 | «plástios»; «las diagnósticos»; «frecuntes»; «en en México» |
| 19 | «produtos» |
| 20 | «dertermina»; «parametros»; «Dulcilandia SA» |
| 21 | Comilla de cierre sin apertura en «Cuentas Corrientes”»; «para a analizar»; «sistemascorresponde» |

Lectura con reserva: los rótulos de la figura de la página 13 son una imagen de
baja resolución (473 × 502 píxeles). La más dudosa es «REBOLLADO».

## Apunte de la cátedra (páginas impresas 19 a 30)

### Herramientas

- Las fotos se enderezaron y se les normalizó el fondo (Pillow y NumPy) sobre
  copias.
- La transcripción es una lectura visual, página por página, hecha por un modelo
  con visión (Claude Sonnet 5.5). No hubo revisión humana.
- Contraste independiente: OCRmyPDF 17.14.2 y Tesseract 5.5.5, idioma `spa`,
  sobre las fotos giradas, las preprocesadas y franjas enderezadas por separado.
  El OCR no se usó como texto base.

### Comprobaciones

- Revisadas las 12 páginas. La numeración impresa va de 19 a 30 sin saltos.
- Proporción de palabras de la nota confirmadas por el OCR (en secuencias de
  tres): 93 a 100 % en diez páginas, 87 % en la 25 y 86 % en la 26. Las
  secuencias largas sin confirmar de esas dos páginas están en zonas
  desenfocadas y se volvieron a cotejar con ampliaciones.
- 1 figura: la
  [pirámide de necesidades](organizacion-funciones-administrativas-y-empresa/piramide-de-necesidades.png)
  de la página 24, recortada de la foto y guardada sin metadatos. No hay cuadros
  ni fórmulas.
- Se ven resaltados de color y marcas a mano (por ejemplo, un trazo al margen en
  la página 19). No se reproducen.

### Alcance y faltantes

- El texto empieza a mitad de una oración de la sección anterior a la 2.5. Las
  páginas impresas 1 a 18 no están en la carpeta de origen.
- La página 30 termina con el apartado de macroentorno y microentorno y el resto
  queda en blanco. No consta si el apunte sigue en otro documento.
- La página 22 remite a la Unidad Temática III, y la 26, dos veces, a la guía de
  trabajos prácticos de la Unidad Temática 2.

### Lecturas con reserva

- Parte superior de la página 26 (desde «Medios electrónicos» hasta el final de
  la lista de barreras) y parte superior de la página 25 (primeros párrafos):
  las fotos están movidas. Todo se pudo leer, pero conviene cotejar la
  puntuación.

### Erratas principales conservadas

La tabla recoge las más visibles; pueden quedar otras de puntuación o
acentuación, conservadas igual que en el original.

| Página | Texto del original |
| -- | -- |
| 19 | «se establece mas»; «los miembros sobrepasas activamente»; «entre ella u los otros» |
| 20 | «Buchey»; «causalidad reciproca» |
| 21 | «cuando se practica» (minúscula inicial); «Esa el punto de partida»; «Planificación al largo plazo»; «tienen lo objetivos» |
| 22 | «se incluirán, ,»; «ser refiere»; «las actividades de las Organización»; «como sean posible» |
| 23 | «pueden tipificarse»; «de la relaciones»; «delas»; «las organización»; «quienes administran debe»; «que que ocasiona, canalizan» |
| 25 | «metas. su apoyo»; «supera su cumplimiento»; «asi mismo»; «organizaci6n»; «que lo receptor»; «como el receptor-» |
| 26 | «Cada uno de estos canales poseen»; «Entre las dificultades en la comunicación.» (frase inconclusa); «Cada barrera influyen» |
| 27 | «Posicional o superior.» (punto en lugar de dos puntos) |
| 28 | «llevarla acabo» |
| 29 | «profesiones, liberales»; «reaccionan o a las fuerzas»; «quiere está y dispuesta»; «las cosa»; «Si el hay inestabilidad»; «no este relacionado» |
| 30 | «sobre los que» (por variables) |
