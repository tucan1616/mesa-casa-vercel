# Informe diario de Venezuela desde YouTube

Este servicio usa Composio para conectar **YouTube**, **Notion** y **Gmail**. A las 07:00 de `Europe/Madrid` busca cobertura reciente sobre Venezuela, redacta un resumen con fuentes, crea una página de Notion y manda un correo con el resultado.

## Preparación

1. Instala Node.js 20 o posterior y ejecuta `npm install`.
2. Copia `.env.example` a `.env` y completa `COMPOSIO_API_KEY` y `OPENAI_API_KEY`.
3. En Notion, crea una página que servirá de carpeta de informes, copia su ID y úsalo como `NOTION_PARENT_PAGE_ID`. Al conectar Notion, concede a Composio acceso a esa página.
4. Define `RECIPIENT_EMAIL` con tu dirección de destino.
5. Inicia el servicio con `npm run dev`.

## Conectar las cuentas

Con el servicio en ejecución, pide cada enlace seguro de conexión y abre el valor `redirectUrl` que devuelve. En PowerShell:

```powershell
Invoke-RestMethod -Method Post http://localhost:3000/connections/youtube
Invoke-RestMethod -Method Post http://localhost:3000/connections/notion
Invoke-RestMethod -Method Post http://localhost:3000/connections/gmail
```

Comprueba que las tres constan como `connected: true` en `http://localhost:3000/connections`.

## Primera prueba

Lanza una ejecución manual antes de esperar al día siguiente:

```powershell
Invoke-RestMethod -Method Post http://localhost:3000/run
```

El proceso debe permanecer activo en un equipo o servidor encendido a las 07:00. Para producción, despliega este servicio en un host persistente (por ejemplo, un VPS o contenedor) y configura las mismas variables de entorno.

## Alcance editorial

El informe se basa en resultados de YouTube de las últimas 24 horas y mantiene los enlaces y canales como fuentes. No sustituye verificación editorial independiente. El agente no envía el correo hasta haber creado la página correspondiente en Notion.
