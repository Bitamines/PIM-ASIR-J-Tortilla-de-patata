2. 🔐 Infraestructura segura para una empresa
Este es bastante diferente.
Aquí tu objetivo principal es:
Diseñar una infraestructura informática para una empresa intentando protegerla frente a accesos no autorizados, ataques y fallos.
No se trata simplemente de instalar un servidor.
Tienes que pensar:
"¿Cómo diseño la red para que sea segura?"

Imagina una empresa
Supongamos una empresa de 50 trabajadores.
Tiene:
    • 40 ordenadores.
    • 5 servidores.
    • Wi-Fi para empleados.
    • Wi-Fi para invitados.
    • Cámaras.
    • Impresoras.
    • Acceso a Internet.
    • Trabajadores que trabajan desde casa.
Una mala configuración podría ser:
                  INTERNET
                     │
                     ▼
              ┌────────────┐
              │   SWITCH   │
              └────────────┘
               │ │ │ │ │
               PC PC PC PC SERVIDORES
Todo está prácticamente en la misma red.
Si un atacante consigue acceder a un ordenador...
podría intentar acceder a todo lo demás.

¿Qué harías tú?
Crearías diferentes redes mediante VLANs.
Por ejemplo:
                    INTERNET
                        │
                    FIREWALL
                        │
                     SWITCH
                        │
       ┌────────────────┼────────────────┐
       │                │                │
    VLAN 10          VLAN 20          VLAN 30
   EMPLEADOS        SERVIDORES        INVITADOS
       │                │                │
     PCs           ┌────┼────┐          WiFi
                   │    │    │
                  WEB  DNS   DB
Ahora puedes controlar quién puede comunicarse con quién.
Por ejemplo:
INVITADOS
   ❌ → SERVIDORES
   ❌ → EMPLEADOS
   ✅ → INTERNET
Mientras que:
EMPLEADOS
   ✅ → WEB
   ✅ → DNS
   ❌ → BASE DE DATOS directamente

¿Qué componentes podrías utilizar?
Firewall
Por ejemplo:
    • OPNsense.
    • pfSense.
El firewall controla el tráfico.
Podrías crear reglas como:
Internet → Servidor web       PERMITIR HTTPS
Internet → Base de datos     BLOQUEAR
Invitados → Servidores       BLOQUEAR
Empleados → Internet         PERMITIR
Administrador → Servidores   PERMITIR

VPN
Los trabajadores que estén en casa podrían conectarse mediante VPN:
CASA
  │
  │ VPN cifrada
  ▼
FIREWALL
  │
  ▼
RED EMPRESA
Así no expones directamente determinados servicios a Internet.

DMZ
Podrías crear una DMZ para servicios que deben ser accesibles desde Internet.
Por ejemplo:
                 INTERNET
                     │
                 FIREWALL
                     │
              ┌──────▼──────┐
              │     DMZ     │
              │             │
              │ WEB SERVER  │
              └─────────────┘

              RED INTERNA
                    │
             ┌──────┴──────┐
             │             │
           AD/DNS          DB
Si el servidor web fuese comprometido, el atacante no debería tener acceso directo a toda la red interna.

Active Directory
También podrías utilizar Windows Server y crear:
    • Usuarios.
    • Grupos.
    • Políticas.
    • Permisos.
    • Equipos.
    • Unidades organizativas.
Por ejemplo:
EMPRESA
│
├── Dirección
│   ├── Ana
│   └── Carlos
│
├── Administración
│   ├── María
│   └── Pedro
│
└── Informática
    ├── Juan
    └── Luis
Y establecer políticas.
Por ejemplo:
Los usuarios de Administración no pueden acceder a determinadas carpetas de Dirección.

Copias de seguridad
La seguridad no solamente consiste en evitar ataques.
También tienes que protegerte frente a:
    • Borrado accidental.
    • Fallos de disco.
    • Ransomware.
    • Corrupción de datos.
    • Fallos de servidor.
Podrías implementar:
SERVIDOR
    │
    ▼
BACKUP
    │
    ├── Diario
    ├── Semanal
    └── Mensual
Y después demostrar que puedes restaurar los datos.

Monitorización
Puedes utilizar herramientas como:
    • Zabbix.
    • Grafana.
    • Prometheus.
    • Wazuh.
Para detectar cosas como:
⚠️ CPU > 90%

⚠️ Disco casi lleno

⚠️ Servidor caído

⚠️ Muchos intentos de login

⚠️ Servicio detenido

¿Qué demostrarías?
Podrías hacer una demostración muy buena:
    1. Creas un usuario.
    2. Le das determinados permisos.
    3. Intentas acceder a un recurso que no debería poder utilizar.
    4. El firewall bloquea una conexión.
    5. Te conectas mediante VPN.
    6. Simulas que un servidor se cae.
    7. Recuperas los datos desde backup.
    8. Enseñas el dashboard de monitorización.
⭐ Dificultad
Alta.
Pero es un proyecto muy completo porque combina:
    • Redes.
    • Sistemas.
    • Seguridad.
    • Virtualización.
    • Servicios.
    • Backups.
    • Monitorización.

