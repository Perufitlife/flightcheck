# FlightCheck Landing Page

Landing page para capturar emails de usuarios interesados en verificar problemas con sus documentos de viaje.

---

## Guía Completa de Configuración

### Paso 1: Crear cuenta en Formspree (Captura de Emails)

Formspree es un servicio gratuito que te permite recibir los emails directamente en tu correo.

1. Ve a **https://formspree.io**
2. Haz clic en **"Get Started"** o **"Sign Up"**
3. Regístrate con tu email (o usa Google/GitHub)
4. Una vez dentro, haz clic en **"+ New Form"**
5. Dale un nombre como "FlightCheck Leads"
6. Formspree te dará un **Form ID** que se ve así: `https://formspree.io/f/xyzabcde`
7. Copia el ID (la parte después de `/f/`, por ejemplo: `xyzabcde`)

### Paso 2: Configurar el Form ID en tu página

1. Abre el archivo `index.html`
2. Busca esta línea (aproximadamente línea 284):
   ```html
   action="https://formspree.io/f/YOUR_FORM_ID"
   ```
3. Reemplaza `YOUR_FORM_ID` con tu ID real:
   ```html
   action="https://formspree.io/f/xyzabcde"
   ```
4. Guarda el archivo

### Paso 3: Crear repositorio en GitHub

1. Ve a **https://github.com** (crea cuenta si no tienes)
2. Haz clic en el botón **"+"** arriba a la derecha → **"New repository"**
3. Configura así:
   - **Repository name:** `flightcheck` (o el nombre que quieras)
   - **Description:** "Landing page for FlightCheck"
   - **Visibility:** `Public` (obligatorio para GitHub Pages gratis)
   - **NO marques** "Add a README file" (ya tenemos uno)
4. Haz clic en **"Create repository"**

### Paso 4: Subir archivos a GitHub

#### Opción A: Desde la web (más fácil)

1. En tu nuevo repositorio, haz clic en **"uploading an existing file"**
2. Arrastra los archivos `index.html` y `README.md` al navegador
3. Abajo escribe un mensaje como "Initial commit"
4. Haz clic en **"Commit changes"**

#### Opción B: Desde la terminal (más profesional)

Ejecuta estos comandos en la carpeta del proyecto:

```bash
git init
git add .
git commit -m "Initial commit - landing page"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/flightcheck.git
git push -u origin main
```

*(Reemplaza `TU_USUARIO` con tu nombre de usuario de GitHub)*

### Paso 5: Activar GitHub Pages

1. Ve a tu repositorio en GitHub
2. Haz clic en **"Settings"** (pestaña arriba)
3. En el menú izquierdo, busca **"Pages"**
4. En **"Source"**, selecciona:
   - **Branch:** `main`
   - **Folder:** `/ (root)`
5. Haz clic en **"Save"**
6. Espera 1-2 minutos
7. GitHub te mostrará tu URL: `https://TU_USUARIO.github.io/flightcheck/`

---

## Tu URL Final

Una vez completados todos los pasos, tu página estará disponible en:

```
https://TU_USUARIO.github.io/flightcheck/
```

---

## Dónde ver los emails capturados

1. Ve a **https://formspree.io** e inicia sesión
2. Haz clic en tu formulario "FlightCheck Leads"
3. Verás todos los emails recibidos en la pestaña **"Submissions"**
4. También recibirás cada email directamente en tu correo personal

---

## Especificaciones de Diseño

### Colores
| Nombre | Hex | Uso |
|--------|-----|-----|
| Primary | `#0ea5e9` | Botones, acentos |
| Primary Light | `#38bdf8` | Hover states |
| Background Dark | `#0f172a` | Fondo principal |
| Card Background | `#1e293b` | Tarjetas |
| Text Primary | `#f8fafc` | Texto principal |
| Text Secondary | `#94a3b8` | Texto secundario |
| Success | `#10b981` | Mensajes de éxito |

### Tipografía
- **Familia:** Inter (Google Fonts)
- **Pesos:** 300 (light), 400 (regular), 500 (medium), 600 (semibold), 700 (bold), 800 (extrabold)

### Breakpoints (Responsive)
- **Desktop:** > 768px
- **Tablet:** 481px - 768px  
- **Mobile:** ≤ 480px

---

## Características

- ✅ Diseño responsive (móvil, tablet, desktop)
- ✅ Animaciones sutiles y elegantes
- ✅ Formulario de captura de email
- ✅ Integración con Formspree
- ✅ Carga ultra rápida (un solo archivo HTML)
- ✅ SEO optimizado
- ✅ Favicon incluido

---

## Soporte

Si tienes problemas:
1. Verifica que el Form ID de Formspree esté correcto
2. Asegúrate de que el repositorio sea público
3. Espera 2-3 minutos después de activar GitHub Pages

---

*Creado con ❤️ para FlightCheck*
