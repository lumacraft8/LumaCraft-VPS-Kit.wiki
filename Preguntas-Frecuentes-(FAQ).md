# ❓ Preguntas Frecuentes

Aquí encontrarás soluciones a los problemas más comunes al usar LumaCraft VPS Kit.

### 1. ¿Por qué me da error al instalar Java?
Asegúrate de ejecutar el script como usuario con permisos `sudo`. Si tu VPS es muy nueva, a veces el repositorio de Adoptium tarda unos segundos en sincronizarse. Intenta actualizar manualmente con `sudo apt update` y vuelve a ejecutar `l-kit`.

### 2. He activado el Firewall y no puedo entrar al servidor
LumaCraft abre los puertos **22 (SSH)** y **25565 (Minecraft)**. Si tu servidor de Minecraft usa un puerto distinto (por ejemplo, el 25566 para un Lobby), deberás abrirlo manualmente con:
`sudo ufw allow 25566/tcp`

### 3. ¿Cómo dejo el servidor encendido si cierro la consola?
El kit instala `screen`. Para iniciar tu servidor y que no se apague, usa:
1. Entra a la carpeta: `cd ~/TuCarpeta/Lobby`
2. Inicia una sesión: `screen -S Lobby ./iniciar.sh`
3. Sal de la sesión (sin apagar el server): Presiona `Ctrl + A` y luego la tecla `D`.

Para volver a ver la consola: `screen -r Lobby`.

### 4. ¿Qué hago si no me aparece el comando `l-kit`?
Asegúrate de haber movido el archivo correctamente. Puedes verificarlo con:
`ls /usr/local/bin/l-kit`
Si no aparece, repite el paso de la Guía de Inicio para mover el archivo con `sudo mv`.

### 5. ¿Puedo cambiar el idioma después de instalar?
El script te pregunta el idioma cada vez que lo ejecutas. No guarda una preferencia fija para permitirte cambiar si lo necesitas en el futuro.