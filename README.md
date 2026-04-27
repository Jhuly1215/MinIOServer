# 🚀 MinIO Standalone Server

Este proyecto despliega una instancia de **MinIO Object Storage** utilizando Docker Compose. Está configurado para ser utilizado como almacenamiento backend para logs (**Loki**) y trazas (**Tempo**).

## 🛠️ Requisitos

- [Docker](https://docs.docker.com/get-docker/)
- [Docker Compose](https://docs.docker.com/compose/install/)

## 📂 Estructura del Proyecto

- `docker-compose.yml`: Definición de los servicios (MinIO y script de inicialización).
- `.env`: Variables de entorno para configuración (Usuario, Password, Puertos).
- `data/`: Directorio local donde se almacenan los datos de forma persistente (ignorado por Git).

## 🚀 Guía de Inicio Rápido

### 1. Configuración de Variables de Entorno
Copia el archivo `.env.example` a `.env` y ajusta las credenciales si es necesario:

```bash
cp .env.example .env
```

### 2. Levantar el Servidor
Inicia el contenedor de MinIO en segundo plano:

```bash
docker compose up -d
```

### 3. Inicializar Buckets
Ejecuta el perfil de configuración para crear automáticamente los buckets de Loki y Tempo:

```bash
docker compose --profile setup run --rm minio-init
```

## 🌐 Acceso a la Consola

Una vez levantado, puedes acceder a la interfaz web de administración:

- **URL**: [http://localhost:9001](http://localhost:9001)
- **API (S3)**: [http://localhost:9000](http://localhost:9000)
- **Credenciales**: Definidas en tu archivo `.env` (`MINIO_ROOT_USER` y `MINIO_ROOT_PASSWORD`).

## 🧹 Comandos Útiles

- **Ver logs**: `docker compose logs -f minio`
- **Detener servicios**: `docker compose down`
- **Reiniciar todo**: `docker compose restart`

---
> [!NOTE]
> Los datos se guardan en la carpeta `./data` del host para asegurar persistencia entre reinicios.
