Resumen de Sesión: ubuntu-cybersec (192.168.64.2)
Fecha: 2026-12-10
1. Qué hicimos y por qué
Deshabilitamos named (BIND9), avahi-daemon y avahi-daemon.socket: Redujimos la superficie de ataque cerrando servicios innecesarios (DNS y mDNS) para una VM de práctica de ciberseguridad, evitando puertos o sockets expuestos sin función activa.
Limpiamos dependencias con sudo apt autoremove -y: Eliminamos paquetes residuales para mantener el sistema ordenado y sin restos innecesarios.
Escaneamos desde la Mac con Nmap (nmap -sV -Pn 192.168.64.2): Verificamos desde el exterior qué ve un escáner a través del cortafuegos y confirmamos que servicios como DNS (53) y mDNS (5353) ya no aparecen abiertos.
Revisamos logs (journalctl y /var/log/fail2ban.log) y probamos Fail2Ban: Comprobamos el ciclo de arranque/sesiones y validamos el bloqueo (banip) y desbloqueo (unbanip) manual usando una IP de prueba (198.51.100.50) sin arriesgar la IP de la Mac (192.168.64.1).
2. Cómo quedó la VM
Superficie de red externa: Desde la Mac, Nmap reportó 22/tcp open ssh (OpenSSH 10.2p1 Ubuntu 2ubuntu3.8) y 999 filtered tcp ports (no-response).
Servicios innecesarios: named y avahi-daemon (incluido avahi-daemon.socket) deshabilitados e inactivos; solo queda sshd escuchando hacia la red en el puerto 22.
Controles activos previos: Acceso SSH por clave pública ED25519 (sin contraseña ni root), UFW activo y Fail2Ban vigilando sshd (maxRetry: 3, findtime: 600s, banTime: 3600s), con el evento de prueba 198.51.100.50 ya desbaneado y registrado en /var/log/fail2ban.log.
3. Siguiente paso
Hacer un chequeo rápido final de sudo ufw status verbose y sudo fail2ban-client status sshd (y, si querés, un respaldo/snapshot en UTM) para dejar fijada esta base limpia y retomar en la próxima sesión con reglas más finas de UFW, análisis de logs o scripts defensivos en Python.
