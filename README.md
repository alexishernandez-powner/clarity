# CLARITY — AI Photo Enhancer

Herramienta profesional de mejora de fotografías con IA.
Super-resolución conservadora: misma foto, mejor cámara.

---

## Despliegue en 5 pasos (sin instalar nada)

### Paso 1 — Obtén tu token de Replicate (gratis)

1. Ve a https://replicate.com
2. Haz clic en **Sign up** (puedes usar tu cuenta de GitHub o Google)
3. Ve a https://replicate.com/account/api-tokens
4. Haz clic en **Create token**
5. Copia el token — se ve así: `r8_xxxxxxxxxxxxxxxxxxxx`
6. **Guárdalo**, lo necesitas en el Paso 4

---

### Paso 2 — Sube el código a GitHub

1. Ve a https://github.com y crea una cuenta gratuita (si no tienes)
2. Haz clic en el botón verde **New** (repositorio nuevo)
3. Nombre del repositorio: `clarity-photo-enhancer`
4. Déjalo en **Public**
5. Haz clic en **Create repository**
6. En la página del repositorio vacío, haz clic en **uploading an existing file**
7. Arrastra TODOS los archivos de esta carpeta al recuadro
8. Haz clic en **Commit changes**

---

### Paso 3 — Conecta con Vercel

1. Ve a https://vercel.com
2. Haz clic en **Sign Up** → **Continue with GitHub**
3. Autoriza a Vercel a acceder a tu GitHub
4. Haz clic en **Add New Project**
5. Busca `clarity-photo-enhancer` y haz clic en **Import**

---

### Paso 4 — Agrega la variable de entorno

En la pantalla de configuración de Vercel, antes de hacer Deploy:

1. Busca la sección **Environment Variables**
2. Agrega:
   - **Name:** `REPLICATE_API_TOKEN`
   - **Value:** el token que copiaste en el Paso 1
3. Haz clic en **Add**

---

### Paso 5 — Deploy

1. Haz clic en **Deploy**
2. Espera ~2 minutos
3. Vercel te da una URL como: `https://clarity-photo-enhancer.vercel.app`
4. ¡Listo! Tu herramienta está en línea.

---

## Cómo usar la herramienta

1. **Sube fotos** — arrastra JPG o PNG a la ventana (máximo 20 fotos, 25 MB c/u)
2. **Elige configuración** — selecciona preset y ajusta parámetros
3. **Haz clic en "Mejorar fotos →"**
4. **Descarga** — individual o todas en ZIP

---

## Presets disponibles

| Preset | Uso | Escala | Nitidez | Ruido |
|--------|-----|--------|---------|-------|
| Retrato | Personas, retratos | 2× | 45 | 70 |
| Inmobiliaria | Espacios, arquitectura | 4× | 75 | 35 |
| Producto | E-commerce, catálogo | 4× | 85 | 25 |
| Manual | Control total | libre | libre | libre |

---

## Reglas del procesamiento (NO negociables)

✅ Permitido:
- Super-resolución (escalar sin perder detalle)
- Reducción de ruido
- Nitidez controlada
- Mejora de claridad

❌ Prohibido (nunca ocurre):
- Modificar rostros
- Cambiar fondo
- Agregar objetos
- Inventar detalles
- Aplicar estilo artístico

---

## Costo estimado

| Uso | Costo |
|-----|-------|
| Vercel hosting | Gratis |
| Replicate (primera foto del mes) | Gratis* |
| Replicate (100 fotos 2×) | ~$0.10 |
| Replicate (100 fotos 4×) | ~$0.25 |

*Replicate tiene créditos gratuitos al registrarse.

---

## Actualizar la herramienta en el futuro

1. Ve a tu repositorio en GitHub
2. Haz clic en el archivo que quieres cambiar
3. Haz clic en el ícono de lápiz (editar)
4. Guarda los cambios
5. Vercel redespliega automáticamente en ~1 minuto
