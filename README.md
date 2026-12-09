# 180DC Awards 2026 — modelo inicial

Proyecto independiente de CENDIIWISH. Vite + Supabase Auth + PostgreSQL. No incluye claves privadas.

## Vista previa
1. `npm install`
2. `npm run dev`
Sin variables de entorno se muestra una demostración: los votos se guardan únicamente en memoria y no son reales.

## Publicación en Vercel o Netlify
1. Extraer el ZIP, subir los archivos a un repositorio privado mediante GitHub Desktop. No subir node_modules ni .env.
2. Crear un proyecto nuevo de Supabase (no reutilizar tablas de CENDII). En SQL Editor ejecutar setup.sql una única vez en la base nueva.
3. En Authentication activar email/password y confirmación de correo. Configurar Site URL y Redirect URLs con el dominio final. Configurar SMTP propio y probar correo antes de invitar a los integrantes.
4. En Vercel importar el repositorio, preset Vite, build npm run build y output dist. En Environment Variables agregar VITE_SUPABASE_URL y VITE_SUPABASE_ANON_KEY (clave anon/publishable pública, nunca service_role ni contraseña Postgres). En Netlify usar las mismas variables de entorno y el archivo netlify.toml.
5. Crear cuenta de administración desde la página, verificar correo. En SQL Editor asignar acceso a la cuenta exacta, reemplazando el correo de ejemplo:

```sql
insert into public.admins(id)
select id from auth.users where email = 'admin@example.com';
```

6. Volver a iniciar sesión y completar perfil. Administración permite abrir/cerrar votación y ver/exportar participación. Por defecto cerrada. Antes de abrir, revisar datos y probar con dos cuentas distintas: un voto por categoría, rechazo de segundo voto, acceso privado a reportes, cierre efectivo, verificación de correo y vista móvil.

## Pendientes antes de uso oficial
- La hoja Nominaciones de BBDD.xlsx es la fuente de las nueve categorías generales. Se deduplicaron nombres idénticos por categoría; no se inventó la décima categoría que aparece en la captura de la página anterior. Top Member queda fuera de votación general hasta confirmar reglas.
- Se completaron nombres usando BBDD y las variantes de los archivos suministrados. Revisar grafías divergentes y fotografías antes de publicar. Las descripciones de categorías son propuestas, las individuales son marcadores neutros pendientes de validación. No se publicaron anécdotas personales ni links de Drive. Se excluyó un título sin contexto que parecía una respuesta desplazada. La autoría de frases requiere validación.
- Las fotografías seleccionadas están en fotos-para-storage. No subir esa carpeta a GitHub: cargar únicamente las fotos autorizadas al bucket privado nominee-photos de Supabase Storage (mantener nombres de archivo). La interfaz genera enlaces temporales para usuarios autenticados; en demostración muestra iniciales. Revisar consentimiento antes de cargar. El registro por correo verificado no demuestra pertenencia a 180DC: antes de abrir a público, implementar padrón de correos autorizados o invitaciones administradas. El padrón entregado solo contiene nombres y apellidos, no correos.
- Los datos personales de votantes no son públicos; el administrador autorizado puede consultar votos individuales en base de datos. Informar de ello y acordar plazo de conservación. La interfaz exporta solo participación, no la elección individual. No hay publicación automática de ganadores ni migración de votos previos.
- El símbolo de marca es provisional, sustituir por logotipo oficial autorizado. No se reutilizaron las credenciales o datos de CENDII.
- Validación realizada: sintaxis JavaScript con node --check. No se ha probado autenticación o base real ni despliegue en Vercel/Netlify.

## Versión visual final
- Dos pistas instrumentales originales sintetizadas incluidas. Administración permite subir MP3 autorizado o pegar URL HTTPS directa (no enlaces de YouTube). La música empieza tras el primer clic si el navegador lo permite; volumen y pista son locales, catálogo compartido.
- Los ocho recuerdos suministrados están en public/assets/recuerdos. Confirma autorización de publicación de todas las personas o elimina las imágenes antes de subir. Las fotos de nominados no se inventaron: usa iniciales cuando no hay retrato.
- setup.sql es para una base NUEVA, no ejecutar sobre tablas existentes.
