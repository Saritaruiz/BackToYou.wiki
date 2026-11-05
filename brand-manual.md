# Manual de Marca — BackToYou

> **Lost. Found. Back to You.**
> Plataforma de objetos perdidos y encontrados de la comunidad EAFIT.

| Versión | Fecha | Responsables |
|---------|-------|--------------|
| 1.0 | _2026-09-30_ | Sara Ruiz · Isabel Acevedo Acosta |

---

## Índice

1. Esencia de marca
2. Nombre y slogan
3. Logo
4. Paleta de color
5. Tipografía
6. Iconografía
7. Fotografía e imágenes
8. Distribución de la página
9. Componentes de interfaz
10. Animaciones y movimiento
11. Voz y tono
12. Accesibilidad
13. Aplicaciones de la marca
14. Recursos y archivos

---

## 1. Esencia de marca

### 1.1 Propósito
_¿Por qué existe BackToYou?_
Tu termo, tu carné, tus audífonos o esa calculadora que te salvó en el parcial no deberían quedarse olvidados en un salón. BackToYou existe para que las cosas que te acompañan todos los días encuentren el camino de vuelta a ti.

### 1.2 Misión
Acompañarte desde el momento en que notas que algo te falta hasta que lo tienes de vuelta, con un espacio confiable, revisado y pensado para que no tengas que preocuparte de más.

### 1.3 Visión
Ser lo primero en lo que piensa la comunidad EAFIT cuando pierde o encuentra algo, y que "búscalo en BackToYou" se vuelva un consejo de pasillo.

### 1.4 Público objetivo
**Valentina, la que perdió algo** · 20 años, estudiante de Ingeniería
Salió corriendo del parcial y dejó su calculadora en el salón. Está estresada y
quiere saber ya si alguien la encontró.
→ Necesita: encontrar su objeto rápido y sentir que alguien la está ayudando.

**Mateo, el que encontró algo** · 22 años, estudiante de Diseño
Encontró un carné tirado en la cafetería y quiere devolverlo, pero no sabe a quién
ni cómo.
→ Necesita: una forma fácil y segura de devolverlo sin complicarse.

**Laura, la que cuida el orden** · Administradora de BackToYou
Revisa que los reportes sean reales, claros y respetuosos antes de publicarlos.
→ Necesita: herramientas simples para moderar sin perder tiempo.


### 1.5 Valores y personalidad
Si BackToYou fuera una persona, sería esa amiga del salón que siempre sabe dónde
quedó todo, que te tranquiliza cuando entras en pánico y que devuelve lo que
encuentra sin pensarlo dos veces.

**Nuestros valores**
- **Solidaridad:** lo que encuentras, lo devuelves.
- **Confianza:** cada reporte se revisa antes de publicarse.
- **Empatía:** sabemos lo que se siente perder algo.
- **Sencillez:** reportar o buscar toma minutos, no horas.

**Así somos / Así no somos**

| Somos | No somos |
|-------|----------|
| Cercanas, como una amiga | Formales, como un trámite |
| Tranquilas, aunque tú estés en pánico | Alarmistas |
| Alegres cuando algo vuelve | Infantiles |
| Ordenadas | Rígidas o frías |
| Cálidas y cuidadas | Llamativas o recargadas |


### 1.6 Concepto visual
Todo en BackToYou cuenta una misma historia: algo se pierde, alguien lo encuentra y
vuelve a casa. El diseño acompaña ese recorrido.

- **Lost (perdido):** tonos de salvia oscuro, firmes y serios. Un objeto perdido
  merece atención.
- **Found (encontrado):** aparece el ciruela, el color de la buena noticia.
- **Back to you (de vuelta):** tonos claros y luminosos, la sensación de alivio.

La base es siempre el verde salvia en sus distintos tonos, con el ciruela como
acento. Usamos pocos colores y muchos tonos para que todo se sienta parte de la
misma historia.

---

## 2. Nombre y slogan

### 2.1 Nombre
- **Forma correcta:** BackToYou 

### 2.2 Slogan principal
> **Lost. Found. Back to You.**

**Reglas de uso:**
- Siempre con los puntos.

### 2.3 Slogans secundarios (opcional)
🔲 Pendiente
- _Opción 1:_ Lost it? It's coming BackToYou.
- _Opción 2:_ Not gone. Just on its way back.

---

## 3. Logo
<img width="1290" height="855" alt="image" src="https://github.com/user-attachments/assets/c6a6ec37-4e67-4d5f-8543-c8b9aa825636" />
<img width="1200" height="2050" alt="Logos-BTY-ideas-2" src="https://github.com/user-attachments/assets/da746a22-818f-4ffa-8475-9c08022298ab" />
<img width="1200" height="2050" alt="Logos-BTY-ideas-3" src="https://github.com/user-attachments/assets/1d87c92a-32a8-477d-b579-694411640f6e" />


### 3.1 Concepto elegido
Monograma **BTY** junto al nombre **BackToYou** (versión horizontal). En pantallas pequeñas se usa solo el monograma, que también es el favicon. Los archivos están en `static/images`.
**Justificación del concepto:** _(¿qué representa y por qué se eligió?)_


## 4. Paleta de color — Salvia + Ciruela

**Regla principal:** el color base es **Salvia** (verde grisáceo) en 8 tonos. **Ciruela** (morado apagado) es solo un acento.

### 4.1 Base — Salvia
| Token | Hex | Uso |
|-------|-----|-----|
| Salvia 900 | `#1C2621` | Texto principal, títulos, botones principales, pie de página y etiqueta *Lost* |
| Salvia 800 | `#2B3B33` | Texto de los mensajes de éxito |
| Salvia 700 | `#3F564A` | Texto secundario, metadatos e íconos |
| Salvia 500 | `#647C6E` | Borde punteado del estado *Pending Review* |
| Salvia 300 | `#A3B5A9` | Bordes fuertes, barras de gráficas |
| Salvia 200 | `#CDD9D0` | Bordes, divisores y estado *Recovered* |
| Salvia 100 | `#E6EDE8` | Secciones y superficies secundarias |
| Salvia 50 | `#F5F8F5` | Fondo de la página |

> El texto secundario va en Salvia 700 y no en Salvia 500: Salvia 500 sobre el fondo Salvia 50 no alcanza el contraste mínimo en letra pequeña.

### 4.2 Acento — Ciruela
| Token | Hex | Uso |
|-------|-----|-----|
| Ciruela claro | `#EDE7EE` | Fondo de los mensajes de error y de los campos que llenó la descripción automática |
| Ciruela suave | `#D8CEDA` | Fondo de *Found* y detalle relleno de los íconos de categoría |
| Ciruela medio | `#B2A3B6` | Acento sobre fondos oscuros (pie de página) |
| Ciruela fuerte | `#56425C` | Logo, palabra destacada de los títulos, antetítulos, enlaces, texto de *Found* y *Rejected*, botones secundarios (borde) y de peligro (relleno), mensajes de error |

**El acento solo aparece en:** el logo, la palabra destacada de los títulos y los antetítulos, los enlaces, los estados *Found* y *Rejected*, los botones secundarios y de peligro, el detalle de los íconos, los mensajes de error y el valor destacado de una gráfica.

### 4.3 Colores de estado de reportes
Los estados se distinguen por **color y forma**, no solo por color.

| Estado | Fondo | Texto | Forma |
|--------|-------|-------|-------|
| Lost | Salvia 900 | Salvia 50 | Sólido |
| Found | Ciruela suave | Ciruela fuerte | Sólido suave |
| Active | Transparente | Salvia 900 | Borde Salvia 900 |
| Recovered | Salvia 200 | Salvia 900 | Tinte claro |
| Pending Review | Transparente | Salvia 700 | Borde punteado Salvia 500 |
| Rejected | Transparente | Ciruela fuerte | Borde Ciruela fuerte |
| Expired | Transparente | Salvia 900 | Borde Salvia 900 |

*Lost* y *Found* son el tipo del reporte; los demás son su estado. Todas las etiquetas van en mayúsculas espaciadas, con esquinas de 2 px.

### 4.4 Colores de mensajes del sistema
Los mensajes llevan una línea de 3 px a la izquierda, sin esquinas redondeadas.

| Mensaje | Fondo | Texto | Línea |
|---------|-------|-------|-------|
| Éxito | Salvia 100 | Salvia 800 | Salvia 700 |
| Error | Ciruela claro | Ciruela fuerte | Ciruela fuerte |
| Información | Blanco | Salvia 900 | Salvia 900 |
| Objeto recuperado | Se llena de Salvia 200 y aparece un check (sección 10.4) | Salvia 800 | Salvia 700 |

### 4.5 Proporción de uso
- **70 %** Salvia claro (50–200): fondos y superficies
- **20 %** Salvia oscuro (500–900): texto y elementos principales
- **10 %** Ciruela: acentos

---

## 5. Tipografía

### 5.1 Familias
| Rol | Fuente | Fuente de respaldo | Licencia |
|-----|--------|--------------------|----------|
| Títulos y nombre de marca | **DM Serif Display** | Georgia, Times New Roman, serif | Gratuita (Google Fonts) |
| Texto, menús, botones, datos | **DM Sans** | Arial, Helvetica, sans-serif | Gratuita (Google Fonts) |

### 5.2 Escala tipográfica
| Nivel | Fuente | Computador / Celular | Peso |
|-------|--------|----------------------|------|
| Pregunta del inicio ("What did you lose?") | DM Serif Display | 120 px / 60 px, nunca más del 12 % del ancho | Regular |
| Título de las vistas principales | DM Serif Display | 60 px / 44 px | Regular |
| Título de página (H1) | DM Serif Display | 48 px / 36 px | Regular |
| Título de sección (H2) | DM Serif Display | 36 px / 30 px | Regular |
| Subtítulo (H3) | DM Serif Display | 28 px / 24 px | Regular |
| Título de tarjeta | DM Serif Display | 22 px / 20 px | Regular |
| Texto | DM Sans | 16 px | Regular |
| Texto secundario | DM Sans | 14 px | Regular |
| Etiquetas y estados | DM Sans, MAYÚSCULAS, espaciado | 11–12 px | Semibold / Bold |

La palabra destacada de un título va en cursiva y en Ciruela fuerte (por ejemplo, "What did you *lose?*").

### 5.3 Reglas
- Ancho máximo de párrafos: unos 75 caracteres.
- La jerarquía se marca con tamaño, peso y espacio, no solo con color.
- No usar más de dos familias tipográficas.

---

## 6. Iconografía
<img width="1200" height="1900" alt="Iconos-BackToYou" src="https://github.com/user-attachments/assets/da78241b-f97c-4cb1-ab02-6a3993991a27" />

- **Estilo:** lineal, trazo de 1.5 px, esquinas redondeadas, sobre una cuadrícula de 24 × 24 px, con un solo detalle relleno en Ciruela suave.
- **Librería:** ninguna. Son íconos propios de BackToYou, dibujados como SVG dentro de la página (`reports/templatetags/icons.py`).
- **Tamaños:** 20 a 24 px junto a un nombre (filtros, atajos, detalle); 28 a 32 px en las filas; 64 px en las tarjetas sin foto y 96 px en el detalle sin foto.
- **Color:** línea Salvia 700 y detalle Ciruela suave. Sobre fondo oscuro (categoría elegida en el filtro) la línea pasa a Salvia 50 y el detalle a Ciruela fuerte.
- **Sin foto:** el ícono va sobre blanco, con borde fino Salvia 200.

### Íconos de categorías
| Categoría | Ícono |
|-----------|-------|
| Electronics | Portátil |
| IDs & cards | Carné con foto (también *Documents*) |
| Bottles | Botella con agua |
| Clothing | Camiseta |
| Bags & cases | Morral (también *Bags*) |
| Keys | Llave |
| Books & notebooks | Libro con separador |
| Accessories | Gafas |
| Other | Etiqueta |
| Todas (filtro) | Cuadrícula de cuatro |

Una categoría nueva sin ícono propio usa el de *Other*.

---

## 8. Distribución de la página

### 8.1 Contenedor y márgenes
| Elemento | Valor |
|----------|-------|
| Ancho máximo del contenido | 1120 px, centrado |
| Margen lateral en computador | 32 px |
| Margen lateral en celular | 16 px |
| Escala de espacios | 4 · 8 · 12 · 16 · 24 · 32 · 48 · 64 px |

### 8.2 Puntos de quiebre
| Dispositivo | Ancho | Columnas de reportes | Menú |
|-------------|-------|----------------------|------|
| Computador | Más de 1080 px | 4 | Horizontal |
| Tablet | 600 a 1080 px | 2 | Botón "Menu" |
| Celular | Menos de 600 px | 1 | Botón "Menu" |

### 8.3 Estructura de las páginas
| Página | Orden de secciones |
|--------|--------------------|
| Inicio | Cabecera de periódico (fecha, logo centrado, menú) → Franja de datos → Slogan y pregunta "What did you lose?" con buscador → Atajos por categoría → Llamados para reportar un objeto perdido o encontrado → BackToYou en números → Qué pasa después de reportar y entrega segura → Pie |
| Lista de reportes | Encabezado compacto → Título y conteo → Filtros (buscador, tipo, ubicación, fechas, orden y categorías con ícono) → Con foto (tarjetas) → Sin foto (filas) → Pie |
| Detalle de reporte | Encabezado compacto → Ruta (Reports / categoría / Nº) → Foto o ícono a la izquierda; etiquetas, título, datos, descripción y acciones a la derecha → Entrega segura → Zona de riesgo → Posibles coincidencias (solo el creador) → Mensajes (el creador los ve todos; quien escribió, solo los suyos) → Pie |
| Formularios | Encabezado → Tarjeta centrada (680 px) → Pie |
| Administración | Encabezado → Título → Accesos a secciones → Pie |

---

## 9. Componentes de interfaz

### 9.1 Botones
| Tipo | Estilo | Uso |
|------|--------|-----|
| Principal | Fondo Salvia 900, texto claro; al pasar el mouse, Salvia 700 | La acción más importante de la página |
| Secundario | Borde y texto Ciruela fuerte, fondo transparente; al pasar el mouse se rellena | Acción alternativa |
| Fantasma | Texto subrayado | Volver, cancelar |
| Peligro | Fondo Ciruela fuerte, texto claro | Eliminar, rechazar, desactivar |

En el detalle del reporte, *Delete Report* va aparte, en la **zona de riesgo** al final.

**Estados:** normal · hover · foco (teclado) · presionado · desactivado.

### 9.2 Otros componentes
| Componente | Descripción | Captura |
|------------|-------------|---------|
| Encabezado y menú | En el inicio, cabecera de periódico con el logo centrado; en las demás páginas, logo a la izquierda y menú a la derecha. Botón "Menu" en celular | 🔲 |
| Tarjeta de reporte | Foto 4:3 (o ícono sobre blanco), número, etiquetas, título, datos y enlace *View Details*, sin caja | 🔲 |
| Etiqueta de estado | Ver sección 4.3 | 🔲 |
| Campos de formulario | Etiqueta arriba, error debajo del campo | 🔲 |
| Filtros y buscador | Campos que se reparten el ancho; las categorías son casillas con ícono | 🔲 |
| Mensajes del sistema | Arriba del contenido, mismo ancho que el formulario, con línea a la izquierda | 🔲 |
| Tablas | Deslizables dentro de su panel en celular | 🔲 |
| Estado vacío | Mensaje + sugerencia de qué hacer | 🔲 |
| Confirmaciones | Tarjeta con resumen y dos botones | 🔲 |
| Pie de página | Siempre al final de la pantalla | 🔲 |

### 9.3 Forma
| Elemento | Radio de esquinas |
|----------|-------------------|
| Botones | 2 px |
| Tarjetas | Sin caja ni esquinas: las separan líneas finas |
| Campos | Solo línea inferior |
| Etiquetas de estado | 2 px |

**Sombras:** el estilo editorial no usa sombras; separa con líneas finas y dobles. Solo el menú desplegable lleva una sombra suave del mismo tono Salvia.

---

## 10. Animaciones y movimiento

### 10.1 Principios
1. **Discreto:** el movimiento acompaña, nunca es el protagonista.
2. **Con propósito:** cada animación explica algo (qué cambió, de dónde viene, qué se puede tocar).
3. **Rápido:** la persona nunca espera a que termine una animación para seguir.
4. **Consistente:** las mismas duraciones y curvas en toda la app.

### 10.2 Duraciones
| Token | Duración | Uso |
|-------|----------|-----|
| Rápida | 150 ms | Hover de botones, cambio de color |
| Media | 250 ms | Abrir menú, aparecer mensajes, tarjetas |
| Lenta | 400 ms | Entrada de secciones al cargar la página |

### 10.3 Curvas de movimiento
| Uso | Curva |
|-----|-------|
| Elementos que entran | `ease-out` — `cubic-bezier(0.2, 0, 0, 1)` |
| Elementos que salen | `ease-in` — `cubic-bezier(0.4, 0, 1, 1)` |
| Cambios de estado | `ease-in-out` |

### 10.4 Catálogo de microinteracciones
| Elemento | Animación |
|----------|-----------|
| Botón (hover) | Oscurece un tono y sube 1 px |
| Tarjeta de reporte (hover) | Sube 3 px, la foto se acerca y el título se subraya |
| Enlace (hover) | Sobre la línea suave se dibuja la línea Ciruela de izquierda a derecha |
| Menú de celular | Se despliega hacia abajo con aparición suave |
| Mensajes del sistema | Aparecen deslizándose 8 px desde arriba |
| Botón de IA (FR22) | Indicador de carga mientras analiza la foto |
| Carga de la página | Las secciones aparecen una tras otra, con 60 ms de diferencia |
| Cambio de página | Fundido suave entre una página y la otra, si el navegador lo permite |
| "Photos first" / "All as list" | El bloque oscuro se desliza a la opción elegida |
| Números del inicio | Cuentan desde 0 la primera vez que se ven |
| Marcar como recuperado | El aviso se llena de Salvia de izquierda a derecha y aparece un check |

### 10.5 Lo que no se hace
- Rebotes exagerados, giros o parpadeos.
- Animaciones de más de 500 ms.
- Movimiento constante o en bucle sin que la persona lo pida.

### 10.6 Movimiento reducido
Si la persona activó "reducir movimiento" en su dispositivo (`prefers-reduced-motion`), las animaciones se desactivan y los cambios ocurren al instante.

---

## 11. Voz y tono

### 11.1 Cómo hablamos
| Somos | Ejemplo |
|-------|---------|
| Claras | "Your report is pending review." |
| Empáticas | "We hope it finds its way back to you." |
| Directas | "Upload a photo of the item first." |
| Sin culpa | "That page is not available." (no "You did something wrong") |

### 11.2 Reglas de escritura
- La interfaz está en **español e inglés**; cada persona elige con el selector ES / EN de la cabecera. Los textos fuente se escriben en inglés y el slogan no se traduce.
- Frases cortas y en voz activa.
- Los botones dicen exactamente lo que hacen: "Create report", "Save changes", "Deactivate account".
- Los errores explican qué pasó y cómo seguir.
- Términos fijos: *Lost, Found, Pending Review, Active, Recovered, Rejected, Expired*.

### 11.3 Mensajes clave
| Situación | Mensaje |
|-----------|---------|
| Reporte enviado | "Report submitted successfully. It is currently Pending Review…" |
| Sin permiso | "You don't have permission to access that page." |
| Página no disponible | "That page is not available." |
| Lista vacía | "No active reports are currently available." + "Try adjusting your filters or check again later." |
| Objeto recuperado | "The item was marked as recovered. It is back with its owner." |

---

## 12. Accesibilidad

- [ ] Contraste WCAG AA en todo el texto.
- [x] Estados identificables sin depender del color.
- [x] Todo se puede usar con teclado y el foco siempre es visible.
- [ ] Imágenes con texto alternativo (`alt`).
- [ ] Formularios con etiquetas visibles y errores explicados.
- [x] Respeta "reducir movimiento".
- [x] Funciona desde 360 px de ancho sin desplazamiento horizontal.

---

ideas de vistas 
<img width="1320" height="4300" alt="Vistas-1-Inicio-Editorial" src="https://github.com/user-attachments/assets/44a61568-3924-4623-9758-cd33f514f469" />
<img width="1320" height="4300" alt="Vistas-2-Reportes" src="https://github.com/user-attachments/assets/8ab156d7-1037-425f-8cd7-7bf08a3cdbe0" />
<img width="1320" height="4500" alt="Vistas-3-Detalle" src="https://github.com/user-attachments/assets/4b60f391-afa8-467d-8dab-1b072bf5608a" />
<img width="1320" height="3800" alt="Vistas-4-Registro" src="https://github.com/user-attachments/assets/2e0c31b1-6f8f-4ffc-955d-4c8e15739aa7" />
<img width="1320" height="3400" alt="Vistas-5-Login" src="https://github.com/user-attachments/assets/2588263b-6a6b-40cb-863d-971999a421d6" />
<img width="1320" height="4300" alt="Vistas-6-Crear-Perdido" src="https://github.com/user-attachments/assets/d5ba0e8d-7659-4a32-b03e-a4b57e458412" />








