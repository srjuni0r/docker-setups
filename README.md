
# 🐳 docker-setups

Colección de configuraciones Docker Compose para servicios autoalojados y despliegues de homelab. Cada servicio está en su propia carpeta con todo lo necesario para levantarlo rápidamente.

---

## 📁 Estructura

```
docker-setups/
└── nombre-servicio/
    ├── docker-compose.yml
    ├── .env.example
    └── README.md
```

Cada carpeta corresponde a un servicio o stack. Las variables sensibles van en un `.env` (incluyo siempre un `.env.example` como plantilla).

---

## 🚀 Uso general

```bash
# 1. Entra en la carpeta del servicio
cd nombre-servicio

# 2. Copia el archivo de ejemplo y rellena los valores
cp .env.example .env

# 3. Levanta el servicio
docker compose up -d
```

---

## 📋 Requisitos

- Docker Engine 24+
- Docker Compose v2+
- Linux (recomendado Debian/Ubuntu)

---

## 🤝 Contribuciones

Si tienes alguna mejora o encuentras un error, abre un issue o un pull request.

---


# 🐳 docker-setups

Collection of Docker Compose configurations for self-hosted services and homelab deployments. Each service has its own folder with everything needed to get it running quickly.

---

## 📁 Structure

```
docker-setups/
└── service-name/
    ├── docker-compose.yml
    ├── .env.example
    └── README.md
```

Each folder corresponds to a service or stack. Sensitive variables go in a `.env` file (I always include a `.env.example` as a template).

---

## 🚀 General usage

```bash
# 1. Enter the service folder
cd service-name

# 2. Copy the example file and fill in the values
cp .env.example .env

# 3. Start the service
docker compose up -d
```

---

## 📋 Requirements

- Docker Engine 24+
- Docker Compose v2+
- Linux (Debian/Ubuntu recommended)

---

## 🤝 Contributions

If you have an improvement or find a bug, open an issue or a pull request.
