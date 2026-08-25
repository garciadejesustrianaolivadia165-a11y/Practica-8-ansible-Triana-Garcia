# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Qué es este repo

Práctica 8 de Ansible (ITLA). Un laboratorio autocontenido: levanta 5 "servidores" Ubuntu como
contenedores Docker con SSH expuesto, y contra ellos corre un playbook de configuración inicial.
No hay código de aplicación, tests ni CI: el "build" es `docker compose` y la "prueba" es correr
el playbook.

## Comandos

```bash
# 1) Levantar los 5 servidores (construye la imagen del Dockerfile)
docker compose up -d --build

# 2) Verificar conectividad con todos los hosts del inventario
ansible servidores -m ping

# 3) Ejecutar el playbook completo
ansible-playbook playbook.yml

# Simulación sin aplicar cambios
ansible-playbook playbook.yml --check --diff

# Ejecutar contra un solo servidor
ansible-playbook playbook.yml --limit server1

# Ejecutar una sola tarea (equivalente a "correr un test suelto"): el playbook
# no tiene tags, así que se filtra por nombre de tarea
ansible-playbook playbook.yml --start-at-task="Crear el usuario \"itla\""

# Salida detallada para depurar
ansible-playbook playbook.yml -vvv

# Destruir el laboratorio (única forma de volver a estado limpio)
docker compose down
```

Requisito local: `sshpass` instalado, porque el inventario usa autenticación por contraseña
(`ansible_password`), no por llave.

## Arquitectura

El laboratorio son tres piezas acopladas por número de puerto; si cambias una, tienes que
cambiar las otras dos:

- **`Dockerfile`** — imagen Ubuntu con `openssh-server`, `sudo` y `python3` (Ansible necesita
  Python en el destino). Crea el usuario `ansible` con contraseña `ansible` y `NOPASSWD: ALL` en
  sudoers. `CMD` es `sshd -D`, o sea el contenedor *es* el demonio SSH: si sshd muere, el
  contenedor muere.
- **`docker-compose.yml`** — cinco servicios (`server1`..`server5`) de esa misma imagen, mapeando
  `2201:22` .. `2205:22`. Todos escuchan en `127.0.0.1` del host.
- **`inventario.ini`** — el grupo `[servidores]` apunta a `127.0.0.1` con esos mismos puertos.
  `[all:vars]` define usuario/contraseña/`become_pass`, todos `ansible`.

`ansible.cfg` fija `inventory = inventario.ini` (por eso los comandos no llevan `-i`) y
`host_key_checking = False`, necesario porque cada `docker compose up --build` regenera las host
keys y si no fallaría la verificación de SSH.

`playbook.yml` es una sola play plana sobre `hosts: servidores` con `become: yes`, sin roles ni
variables: actualiza APT, crea el usuario `itla`, crea `/app`, escribe `/app/hola.txt` (propiedad
de `itla`) e instala `cowsay` y `htop`.

## Convenciones al modificar

- Los nombres de tareas están en español y describen el requisito de la práctica. Mantén ese
  estilo al añadir tareas.
- Las credenciales en texto plano son intencionales para el laboratorio; no las muevas a Vault ni
  a llaves SSH salvo que se pida explícitamente, porque el `Dockerfile` depende de ellas.
- Para añadir un sexto servidor hay que tocar `docker-compose.yml` (servicio + puerto) e
  `inventario.ini` a la vez.
- La tarea de `copy` asigna `owner: itla`, así que depende de que la tarea `user` corra antes:
  el orden dentro de la play importa.
