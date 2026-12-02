# 🏠 homelab — mi servidor casero

> Una PC vieja que reviví como servidor 24/7: películas, música, fotos, contraseñas, backups y servers de juegos para mis amigos, todo autoalojado y sin depender de la nube.

![Ubuntu](https://img.shields.io/badge/Ubuntu_Server-E95420?style=flat-square&logo=ubuntu&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![CasaOS](https://img.shields.io/badge/CasaOS-1E90FF?style=flat-square)
![Tailscale](https://img.shields.io/badge/Tailscale-242424?style=flat-square&logo=tailscale&logoColor=white)
![Home Assistant](https://img.shields.io/badge/Home_Assistant-18BCF2?style=flat-square&logo=homeassistant&logoColor=white)

---

## 📖 Introducción
Quería dejar de tener mis fotos y archivos repartidos en servicios de terceros, y también tener un lugar donde mis amigos y yo pudiéramos jugar juntos. Así que armé un servidor con piezas recicladas de PCs viejas y lo fui llenando de servicios.

## 🧰 Hardware
| Componente | Detalle |
|---|---|
| CPU | Intel i7-3770K |
| Placa | ASUS P8Z77-M |
| RAM | 32 GB DDR3 |
| Disco del sistema | SSD Lexar NF100 500 GB |
| Almacenamiento | WD Blue 1 TB (medios y backups) + HDD 120 GB (segunda copia de backups) |
| Energía | UPS 500 VA |

## ⚙️ Servicios
| Categoría | Apps |
|---|---|
| 🎬 Multimedia | Jellyfin, Jellyseerr, Navidrome, Audiobookshelf, Bazarr |
| 📸 Fotos | Immich (backup automático desde el celular) |
| 🔐 Seguridad | Vaultwarden, AdGuard Home, Tailscale (sin puertos abiertos) |
| 🗂️ Archivos y documentos | Syncthing, Filebrowser, Paperless-ngx, Stirling-PDF |
| 💸 Finanzas | Actual Budget + bot de Telegram para cargar gastos |
| 🎮 Juegos | Minecraft (modpack Prominence II), Valheim |
| 📊 Monitoreo | Home Assistant, Dozzle, Portainer, alertas por ntfy |
| 💾 Backups | Duplicati + copia nocturna con rsync a un segundo disco |

## ✨ Qué puede hacer
- Ver películas, series y música desde cualquier lado, también desde el iPhone.
- Hacer backup automático de las fotos del celular.
- Prender y apagar los servers de juego con un botón desde Home Assistant.
- Avisarme al celular si un disco se calienta, si se cae una app o si falla un backup.
- Actualizar las apps solo una vez por semana.

## 🛠️ Cómo lo armé
1. Instalé **Ubuntu Server** en modo headless y puse **CasaOS** + **Portainer** para manejar contenedores Docker.
2. Para el acceso remoto usé **Tailscale** en vez de abrir puertos en el router: más simple y más seguro.
3. Fui sumando servicios de a uno, cada uno con su propio `docker-compose` y contraseña guardada en Vaultwarden.
4. Agregué monitoreo (SMART de discos, temperatura, RAM) con avisos por **ntfy**.
5. Hice el upgrade de hardware (RAM de 16 a 32 GB, SSD nuevo) y migré el sistema completo al SSD, dejando el disco viejo como respaldo.

## 📚 Qué aprendí
- Linux por terminal, SSH con claves y administración de discos (ext4, fstab, SMART).
- Docker y docker-compose, permisos y usuarios sin privilegios.
- Redes: VPN mesh, DNS, diagnóstico de cuellos de botella en el mesh de casa.
- Que **un backup que no probaste no es un backup**.

## 🔮 Qué mejoraría
- [ ] Unir los nodos del mesh por cable y sumar un switch.
- [ ] Conectar la UPS por USB para que el server se apague solo en un corte de luz.
- [ ] Mejorar la ventilación (hoy está en un ático).
- [ ] Un dashboard con un resumen diario.
- [ ] Subir acá los `docker-compose` de cada servicio (sin contraseñas).

## 📸 Capturas
<!-- Agregá acá capturas de Homepage, Jellyfin o Home Assistant -->
