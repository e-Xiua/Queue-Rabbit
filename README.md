# 📬 Queue-Rabbit

Repositorio que contiene la configuración de la cola de mensajería basada en **RabbitMQ**, utilizada para la comunicación entre microservicios en el ecosistema **IWellness**.

Esta cola permite la transmisión eficiente y desacoplada de datos entre módulos como: servicios, usuarios, análisis y base de datos.

---

## 🚀 ¿Cómo usar?

> 💡 **Requisitos previos:** 
> - Tener instalado [Docker Desktop](https://www.docker.com/products/docker-desktop)
> - Red Docker `tesisNetwork` creada
> - El front y el back tienen que estar corriendo

### 1. Crear la red Docker compartida (una sola vez)

```bash
docker network create tesisNetwork
```

### 2. Clonar el repositorio (si no lo has hecho)

```bash
git clone https://github.com/tu-usuario/Queue-Rabbit.git
cd Queue-Rabbit
```

### 3. Configurar variables de entorno (opcional)

```bash
# Copiar el template (si quieres cambiar credenciales)
cp .env.example .env
nano .env
```

### 4. Levantar el contenedor

```bash
# Desplegar en background
docker-compose up -d

# Ver logs en tiempo real
docker-compose logs -f rabbitmq
```

### 5. Verificar que esté corriendo

```bash
# Ver estado del contenedor
docker-compose ps

# Health check
docker exec rabbitmq rabbitmq-diagnostics ping

# Verificar red
docker network inspect tesisNetwork
```

Puedes también acceder a la interfaz web de RabbitMQ en:

🔗 **http://localhost:15672**

**Credenciales por defecto:**
- Usuario: `user`
- Contraseña: `user`

> 📝 **Nota:** Puedes cambiar las credenciales en el archivo `.env`. Si lo haces, debes actualizar también la configuración en los microservicios que se conectan a RabbitMQ.

---

## 🔧 Gestión del Contenedor

### Comandos Útiles

```bash
# Iniciar RabbitMQ
docker-compose up -d

# Detener RabbitMQ
docker-compose down

# Reiniciar RabbitMQ
docker-compose restart

# Ver logs
docker-compose logs -f rabbitmq

# Ver logs recientes
docker-compose logs --tail=100 rabbitmq

# Acceder al contenedor
docker exec -it rabbitmq sh

# Ver estado de colas
docker exec rabbitmq rabbitmqctl list_queues

# Ver conexiones activas
docker exec rabbitmq rabbitmqctl list_connections

# Ver estadísticas
docker exec rabbitmq rabbitmqctl status
```

### Backup y Restauración

```bash
# Backup de definiciones
docker exec rabbitmq rabbitmqctl export_definitions /tmp/definitions.json
docker cp rabbitmq:/tmp/definitions.json ./backup_$(date +%Y%m%d).json

# Restaurar definiciones
docker cp ./backup_20241020.json rabbitmq:/tmp/definitions.json
docker exec rabbitmq rabbitmqctl import_definitions /tmp/definitions.json
```

---

## 🌐 Integración con Microservicios

### Microservicios Conectados

Los siguientes microservicios se conectan a esta instancia de RabbitMQ:

1. **admin_users_api** (puerto 8082)
2. **user_preferences_api** (puerto 8081)
3. **providers_api** (puerto 8080)
4. **Data Services** (análisis y procesamiento)

### Configuración en los Microservicios

Para conectarse desde un microservicio, usa estas variables de entorno:

```env
RABBITMQ_HOST=rabbitmq
RABBITMQ_PORT=5672
RABBITMQ_USERNAME=user
RABBITMQ_PASSWORD=user
```

> ⚠️ **Importante:** El host debe ser `rabbitmq` (nombre del contenedor en la red Docker), no `localhost`.

---

## 📊 Características

- ✅ **Persistencia de datos**: Los mensajes y configuraciones se guardan en volúmenes Docker
- ✅ **Health checks**: Monitoreo automático del estado del servicio
- ✅ **Management UI**: Interfaz web para gestión y monitoreo
- ✅ **Red compartida**: Conectado a `tesisNetwork` para comunicación entre servicios
- ✅ **Restart automático**: Se reinicia automáticamente si falla

---

## 🐳 Estructura Docker

```
Queue-Rabbit/
├── docker-compose.yml    # Configuración del servicio
├── .env                  # Variables de entorno
├── .gitignore           # Archivos ignorados
└── README.md            # Esta documentación
```

---

## � Troubleshooting

### Problema: No puedo acceder a la UI en localhost:15672

```bash
# Verificar que el contenedor esté corriendo
docker-compose ps

# Ver logs de error
docker-compose logs rabbitmq

# Reiniciar el contenedor
docker-compose restart rabbitmq
```

### Problema: Los microservicios no se conectan

```bash
# Verificar que RabbitMQ esté en la red tesisNetwork
docker network inspect tesisNetwork

# Verificar que el microservicio esté en la misma red
docker inspect admin_users_api | grep NetworkMode

# Verificar credenciales
docker exec rabbitmq rabbitmqctl list_users
```

### Problema: Puerto 5672 ya está en uso

```bash
# Ver qué está usando el puerto
sudo lsof -i :5672

# Cambiar puerto en .env
echo "RABBITMQ_AMQP_PORT=5673" >> .env
# Actualizar docker-compose.yml si es necesario
```

---

## 📚 Recursos Adicionales

- [Documentación oficial de RabbitMQ](https://www.rabbitmq.com/documentation.html)
- [RabbitMQ Management Plugin](https://www.rabbitmq.com/management.html)
- [RabbitMQ Docker Hub](https://hub.docker.com/_/rabbitmq)

---

## 🔗 Enlaces Relacionados

- [admin_users_api](https://github.com/IWellnessTesis/admin_users_api)
- [user_preferences_api](https://github.com/IWellnessTesis/user_preferences_api)
- [providers_api](https://github.com/IWellnessTesis/providers_api)
- [Data Services](https://github.com/IWellnessTesis/IWellness_data_services)

