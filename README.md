# Microservice Configuration Repository

This repository contains centralized configuration files for all microservices in the system.

## Database Configuration

Each service has its own PostgreSQL database with the following port assignments:

| Service | Database Port | Database Name | Schema |
|---------|---------------|---------------|---------|
| User Service | 1001 | userdb | user_schema |
| Product Service | 1002 | productdb | product_schema |
| Order Service | 1003 | orderdb | order_schema |
| Inventory Service | 1004 | inventorydb | inventory_schema |

## Environment Profiles

- **Default**: Base configuration
- **dev**: Development environment with debug logging and create-drop DDL
- **prod**: Production environment with optimized settings and validate DDL

## Usage

Configure your Config Server to point to this repository:

```yaml
spring:
  cloud:
    config:
      server:
        git:
          uri: file:///path/to/this/configuration
          default-label: main
```