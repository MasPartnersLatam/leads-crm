# Leads +Partners — CRM

CRM de leads independiente, conectado a **la misma base de Notion que la plataforma** [partners_pm](https://sasan-partners.github.io/partners_pm/). Lo que se cambia acá se ve en la solapa Leads de la plataforma, y al revés.

## Cómo se conecta
Usa el mismo proxy que la plataforma (`partners-proxy.sasan-a91.workers.dev`), que tiene guardada **una sola integración de Notion**. Nadie del equipo tiene que conectar su propia cuenta de Notion: abren la página y ya están trabajando sobre los mismos leads.

## Qué tiene
- Las mismas 7 etapas que la plataforma: Nuevo, En conversación, Propuesta Enviada, Negociación, Cerrado ganado, Viaja confirmado y Cerrado Perdido.
- Bandeja **Por confirmar** para aprobar o descartar leads detectados automáticamente o importados.
- Tablero con arrastrar y soltar, tabla ordenable y vista de equipo.
- Filtros por persona, "Mis leads", Fintech Week / Proyectos, servicio, país, fuente y búsqueda. Opción de ver leads de más de 90 días y leads sin servicio, que la plataforma oculta.
- Ficha de cada lead: datos de contacto, etapa, **varios responsables**, categoría A/B/C, servicio de interés, notas y "Anotar seguimiento" (agrega una línea con fecha y autor a las notas en Notion).
- **Equipo**: Sasan, Jorge, Juan, Sol y Natalia vienen cargados. Se puede sumar más gente. Una persona nueva queda visible para todo el equipo en cuanto se la asigna a un lead.
- Importador de los 124 leads armados desde WhatsApp: entran como "Por confirmar" con la etapa sugerida, y no se repiten los que ya están en Notion.
- Exportar a CSV. Se actualiza solo cada 5 minutos.

## Subirlo a un repo nuevo
1. En github.com, con la cuenta **sasan-partners**, tocá **New repository**. Nombre: `leads-crm`. Tocá **Create repository**.
2. Tocá **uploading an existing file** y arrastrá todo el contenido de esta carpeta, incluidas `.github` y `.nojekyll`. Después tocá **Commit changes**.
   - Si GitHub no te deja arrastrar la carpeta `.github`, creá el archivo a mano: **Add file → Create new file**, nombre `.github/workflows/deploy.yml`, y pegá el contenido de ese archivo.
3. Entrá a **Settings → Pages** y en **Source** elegí **GitHub Actions**.
4. En 1 o 2 minutos el CRM queda en `https://sasan-partners.github.io/leads-crm/`.

Subilo en la misma cuenta que la plataforma (`sasan-partners.github.io`). Si el proxy solo acepta pedidos de ciertas páginas, así este CRM queda en la misma dirección de origen que la plataforma y también lo acepta.

## Seguridad
El proxy no pide contraseña: cualquiera que tenga la dirección de la página puede ver y editar los leads de Notion. Esto ya pasa hoy con la plataforma. Si el repo es público, el código también se ve. Para cerrarlo, el próximo paso es agregarle al proxy una clave compartida, en la plataforma y en este CRM a la vez.
