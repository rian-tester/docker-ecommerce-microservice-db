# Enhanced Ecommerce Microservices with Multiple Database Technologies

This is an enhanced version of the [docker-ecommerce-microservice](https://github.com/rian-tester/docker-ecommerce-microservice) project, demonstrating the power and flexibility of Docker technology with multiple database systems.

## 🚀 Overview

This project showcases a complete microservices-based ecommerce platform that demonstrates how Docker can seamlessly orchestrate services with different database technologies:

- **MySQL** - for Profile Management
- **PostgreSQL** - for Product Inventory  
- **MongoDB** - for Product Catalog, Order Management, Contact Support, and Shipping

The key advantage of this setup is demonstrating how simple and efficient Docker technology is for managing complex, multi-database microservices architectures without the need for source code modifications.

## 🏗️ Architecture

### Microservices & Their Database Technologies

| Service | Port | Database | Technology |
|---------|------|----------|------------|
| **Profile Management** | 3003 | MySQL 8.0 | User profiles and authentication |
| **Product Inventory** | 3002 | PostgreSQL | Stock management and inventory |
| **Product Catalog** | 3001 | MongoDB | Product information and catalog |
| **Order Management** | 9090 | MongoDB | Order processing and management |
| **Contact Support** | 8000 | MongoDB | Customer support and tickets |
| **Shipping & Handling** | 8080 | MongoDB | Shipping logistics |
| **Ecommerce UI** | 4000 | - | React frontend application |

## 🐳 Docker Images

All microservices use the latest **v2.0.0** images from Docker Hub:

- `fitransyah/profile-management:2.0.0`
- `fitransyah/product-inventory:2.0.0`
- `fitransyah/product-catalog:2.0.0`
- `fitransyah/order-management:2.0.0`
- `fitransyah/contact-support-team:2.0.0`
- `fitransyah/shipping-and-handling:2.0.0`
- `fitransyah/ecommerce-ui:latest`

View all images: [https://hub.docker.com/search?q=fitransyah](https://hub.docker.com/search?q=fitransyah)

## 📋 Prerequisites

Before running this project, ensure you have the following installed:

- **Docker Desktop** (v20.10 or higher)
- **Docker Compose** (v2.0 or higher)
- **Minimum 4GB RAM** available for Docker
- **Ports Available**: 3001, 3002, 3003, 4000, 8000, 8080, 9090

### System Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| RAM | 4GB | 8GB+ |
| CPU | 2 cores | 4+ cores |
| Storage | 10GB | 20GB+ |
| OS | Windows 10, macOS 10.14, Ubuntu 18.04+ | Latest versions |

## 🚀 Quick Start

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd ecommerce-microservices-db
```

### 2. Start All Services

```bash
docker-compose up -d
```

This command will:
- Pull all required Docker images
- Create and configure all databases
- Start all microservices
- Set up the complete networking

### 3. Verify Services

Check if all services are running:

```bash
docker-compose ps
```

You should see all services in "Up" state.

### 4. Access the Application

- **Frontend UI**: http://localhost:4000
- **Profile Management API**: http://localhost:3003
- **Product Inventory API**: http://localhost:3002
- **Product Catalog API**: http://localhost:3001
- **Order Management API**: http://localhost:9090
- **Contact Support API**: http://localhost:8000
- **Shipping & Handling API**: http://localhost:8080

## 🛠️ Management Commands

### Start Services
```bash
docker-compose up -d
```

### Stop Services
```bash
docker-compose down
```

### View Logs
```bash
# All services
docker-compose logs

# Specific service
docker-compose logs profile-management
```

### Restart Services
```bash
docker-compose restart
```

### Update Images
```bash
docker-compose pull
docker-compose up -d
```

## 🗄️ Database Access

### MySQL (Profile Management)
```bash
docker exec -it mysql_profile_management mysql -u profile_user -p
# Password: profile_password
```

### PostgreSQL (Product Inventory)
```bash
docker exec -it postgres_product_inventory psql -U inventory_user -d product_inventory
# Password: inventory_password
```

### MongoDB (Multiple Services)
```bash
# Product Catalog
docker exec -it mongodb_product_catalog mongosh

# Order Management
docker exec -it mongodb_order_management mongosh

# Contact Support
docker exec -it mongodb_contact_support mongosh

# Shipping
docker exec -it mongodb_shipping mongosh
```

## 🔧 Configuration

### Environment Variables

Each service is configured with specific environment variables for database connections:

#### Profile Management (MySQL)
- `MYSQL_HOST=mysql_profile_management`
- `MYSQL_PORT=3306`
- `MYSQL_USER=profile_user`
- `MYSQL_PASSWORD=profile_password`
- `MYSQL_DATABASE=profile_management`

#### Product Inventory (PostgreSQL)
- `POSTGRES_HOST=postgres_product_inventory`
- `POSTGRES_PORT=5432`
- `POSTGRES_DB=product_inventory`
- `POSTGRES_USER=inventory_user`
- `POSTGRES_PASSWORD=inventory_password`

#### MongoDB Services
Various MongoDB connection strings are configured for each service, all running on port 27017.

## 🔍 Troubleshooting

### Common Issues

1. **Port Conflicts**
   ```bash
   # Check what's using the ports
   netstat -an | findstr "3001 3002 3003 4000 8000 8080 9090"
   ```

2. **Memory Issues**
   - Increase Docker Desktop memory allocation to at least 4GB
   - Close other resource-intensive applications

3. **Services Not Starting**
   ```bash
   # Check service status
   docker-compose ps
   
   # View detailed logs
   docker-compose logs [service-name]
   ```

4. **Database Connection Issues**
   - Ensure all database containers are healthy
   - Check environment variable configurations
   - Verify network connectivity between services

### Reset Everything
```bash
# Stop and remove all containers, networks, and volumes
docker-compose down -v
docker system prune -f

# Start fresh
docker-compose up -d
```

## 🌟 Key Features

- **Multi-Database Architecture**: Demonstrates MySQL, PostgreSQL, and MongoDB in one system
- **Microservices Design**: Each service is independently deployable and scalable
- **Docker Orchestration**: Complete containerization with docker-compose
- **Service Discovery**: Internal networking between microservices
- **Data Persistence**: Volume mounting for database data persistence
- **Environment Configuration**: Flexible configuration through environment variables

## 📝 Notes

- This project focuses on demonstrating Docker's efficiency in managing multi-database microservices
- Source code is intentionally not included to highlight Docker's abstraction capabilities
- The same application logic from the previous version is used, with additional database connectivity code
- All services are production-ready and use official database images

## 🤝 Contributing

This project is designed to showcase Docker capabilities. For improvements or issues:

1. Fork the repository
2. Create a feature branch
3. Submit a pull request

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🔗 Related Projects

- [Original Ecommerce Microservice](https://github.com/rian-tester/docker-ecommerce-microservice)
- [Docker Hub Images](https://hub.docker.com/search?q=fitransyah)

---

**Built with ❤️ and Docker**