# Fail2Ban
IPS de analisis de logs

## Instalación
Instalar repositorio epel:
`dnf install -y epel-release`

Instalar Fail2Ban
`dnf install -y fail2ban`

## Configuración
Copiar modulo de firewalld a directorio de configuración
`mv /etc/fail2ban/jail.d/00-firewalld.conf /etc/fail2ban/jail.d/00-firewalld.local`

Crear el archivo `/etc/fail2ban/jail.local` con el siguiente contenido:
```
[DEFAULT]
bantime = 3m
findtime = 10m
maxretry = 2

[sshd]
enabled = true
```
Iniciar fail2ban y firewalld
```bash
systemctl enable --now firewalld
systemctl enable --now fail2ban
```

