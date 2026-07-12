# Guía de Instalación — MCP Packet Tracer con Claude Desktop
### Windows (Microsoft Store / MSIX)

---

## ¿Qué hace esto?
Conecta Claude Desktop con Cisco Packet Tracer para que puedas crear redes completas con lenguaje natural. Claude planea, valida y despliega la topología directamente en Packet Tracer en tiempo real.

---

## Requisitos previos
- Windows 10/11
- Python 3.11 o superior
- Git instalado
- Cisco Packet Tracer 8.2 o superior (recomendado v9)
- Claude Desktop instalado desde Microsoft Store

---

## PASO 1 — Verificar Python

Abre **PowerShell** y ejecuta:

```
python --version
```

Debe mostrar `Python 3.11.x` o superior. Si no lo tienes, descárgalo desde python.org marcando "Add to PATH".

---

## PASO 2 — Clonar el repositorio

En PowerShell, navega a la carpeta donde quieres instalarlo y ejecuta:

```
cd D:\MPC
git clone https://github.com/Mats2208/MCP-Packet-Tracer
```

Esto crea la carpeta `D:\MPC\MCP-Packet-Tracer`.

---

## PASO 3 — Instalar el paquete

```
cd D:\MPC\MCP-Packet-Tracer
pip install -e .
```

Espera 1-2 minutos hasta que termine.

---

## PASO 4 — Crear el archivo de configuración de Claude Desktop

> ⚠️ IMPORTANTE: La versión Microsoft Store de Claude Desktop usa una ruta diferente.

En PowerShell ejecuta:

```
notepad "$env:LOCALAPPDATA\Packages\Claude_pzs8sxrjxfjjc\LocalCache\Roaming\Claude\claude_desktop_config.json"
```

El archivo ya existe con preferencias del sistema. Agrega la sección `"mcpServers"` al inicio del JSON, quedando así:

```json
{
  "mcpServers": {
    "packet-tracer": {
      "command": "python",
      "args": ["-m", "packet_tracer_mcp", "--stdio"]
    }
  },
  "preferences": {
    ... (dejar el contenido existente tal cual)
  }
}
```

Guarda con **Ctrl+S** y cierra el Notepad.

---

## PASO 5 — Reiniciar Claude Desktop

1. Abre el **Administrador de Tareas** (Ctrl+Shift+Esc)
2. Busca todos los procesos **Claude** y ciérralos con "Finalizar tarea"
3. Vuelve a abrir Claude Desktop desde el menú inicio

---

## PASO 6 — Verificar conexión del MCP

Abre Claude Desktop y escribe en el chat:

> "Lista todos los dispositivos disponibles usando pt_list_devices"

Cuando Claude te pida permiso para usar la herramienta, haz clic en **Permitir siempre**.

Si ves una lista de routers, switches y dispositivos → ✅ el MCP está conectado correctamente.

Para confirmar con logs, en PowerShell:

```
type "$env:LOCALAPPDATA\Packages\Claude_pzs8sxrjxfjjc\LocalCache\Roaming\Claude\logs\mcp.log"
```

Debe mostrar: `Server started and connected successfully`

---

## PASO 7 — Instalar la extensión en Packet Tracer (Live Deploy)

1. Descarga el archivo **V4.0.pts** desde:
   `https://github.com/Mats2208/MCP-Packet-Tracer/releases/latest`

2. Abre Cisco Packet Tracer

3. Ve a **Extensions → Scripting → Configure PT Script Modules**

4. Haz clic en **Add** y selecciona el archivo `V4.0.pts` descargado

5. Selecciona **MCP-BUILDER** en la lista y haz clic en **Start**

6. Se abre la ventana **MCP Control Center** — debe mostrar: `PT connected`

---

## PASO 8 — Verificar el puente desde Claude

En Claude Desktop escribe:

> "Usa pt_bridge_status para verificar que el puente está conectado a Packet Tracer"

Debe responder: **Bridge ACTIVO y CONECTADO en puerto 54321** ✅

---

## PASO 9 — Primer despliegue

En Claude Desktop escribe:

> "Despliega una red con 2 routers, 2 switches, 4 PCs, DHCP y OSPF directamente en Packet Tracer"

Observa la pantalla de Packet Tracer — los dispositivos aparecen solos en tiempo real. 🎉

---

## Verificación de rutas importantes

| Elemento | Ruta |
|----------|------|
| Repositorio MCP | `D:\MPC\MCP-Packet-Tracer` |
| Config Claude Desktop (MS Store) | `%LOCALAPPDATA%\Packages\Claude_pzs8sxrjxfjjc\LocalCache\Roaming\Claude\claude_desktop_config.json` |
| Logs MCP | `%LOCALAPPDATA%\Packages\Claude_pzs8sxrjxfjjc\LocalCache\Roaming\Claude\logs\mcp.log` |
| Extensión PT | `V4.0.pts` (descargar de GitHub Releases) |

---

## Comandos de ejemplo para usar con Claude

Una vez todo conectado, puedes pedirle a Claude:

- *"Crea una red con 3 routers en topología estrella, OSPF y DHCP"*
- *"Agrega un firewall ASA 5506-X entre R1 e internet"*
- *"Crea una topología hub and spoke con 5 sucursales y EIGRP"*
- *"Genera una red con VLANs, trunks e inter-VLAN routing"*
- *"Añade ACLs para bloquear tráfico entre las VLANs 10 y 20"*
- *"Configura NAT/PAT en el router de borde"*

---

## Solución de problemas frecuentes

**El MCP no aparece en Claude Desktop**
→ Verificar que el archivo de configuración está en la ruta correcta de MS Store (no en `%APPDATA%\Claude`)

**Error "python no se reconoce"**
→ Usar la ruta absoluta en el config: `C:\\Python313\\python.exe` en lugar de `python`

**PT connected no aparece en MCP Control Center**
→ Verificar que el módulo MCP-BUILDER está en estado Started, no Stopped

**git no se reconoce**
→ Instalar Git desde git-scm.com y reiniciar PowerShell

---

*Guía generada el 11 de julio de 2026 — Compatible con Packet Tracer v9 y Claude Desktop (MS Store)*
