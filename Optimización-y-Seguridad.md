**Título:** `Optimización y Seguridad`
**Contenido:**
```markdown
# 🛡 Seguridad y Rendimiento

### 🔓 Puertos Abiertos
Al seleccionar la opción de Firewall, LumaCraft configurará **UFW** para permitir solo:
- **Puerto 22 (SSH):** Para que no pierdas acceso a tu consola.
- **Puerto 25565 (Minecraft):** El puerto estándar para recibir jugadores.

### ☕ Flags de Java (Aikar's Flags)
Los scripts de inicio (`iniciar.sh`) generados por el kit incluyen optimizaciones para reducir el lag causado por el recolector de basura de Java, asegurando una experiencia fluida.

### 📊 Monitoreo
Recomendamos usar el comando `btop` (instalado mediante el kit) para vigilar el consumo de CPU y RAM de tus servidores en tiempo real.