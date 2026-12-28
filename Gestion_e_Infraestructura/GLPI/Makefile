# ==========================================
# 🚀 GLPI DEPLOYMENT MANAGER
# ==========================================

COMPOSE_FILE = docker-compose.yml
PROJECT_NAME = glpi

CYAN := \033[0;36m
GREEN := \033[0;32m
YELLOW := \033[0;33m
RED := \033[0;31m
NC := \033[0m

.PHONY: help check-env init up down restart status logs logs-db logs-web clean

help:
	@echo "$(CYAN)=========================================="
	@echo "🚀 GLPI IT ASSET MANAGEMENT"
	@echo "==========================================$(NC)"
	@echo ""
	@echo "$(CYAN)Servicios disponibles:$(NC)"
	@echo "  • GLPI Web   - http://localhost:8080 (o el GLPI_PORT de tu .env)"
	@echo "  • MariaDB    - Base de datos"
	@echo ""
	@echo "$(CYAN)Comandos disponibles:$(NC)"
	@grep -E '^[a-zA-Z_-]+:.*?## .*$$' $(MAKEFILE_LIST) | sort | awk 'BEGIN {FS = ":.*?## "}; {printf "  $(GREEN)%-18s$(NC) %s\n", $$1, $$2}'

check-env:
	@if [ ! -f .env ]; then \
		echo "$(YELLOW)Creando archivo .env a partir de .env.example...$(NC)"; \
		cp .env.example .env; \
	fi
	@if grep -q '=cambiame_' .env; then \
		echo "$(RED)Error: cambia las contraseñas 'cambiame_' del archivo .env antes de iniciar.$(NC)"; \
		exit 1; \
	fi

init: check-env ## Inicializa carpetas y despliega servicios
	@echo "$(CYAN)Inicializando estructura de carpetas...$(NC)"
	@mkdir -p db_data
	@echo "$(CYAN)Desplegando GLPI...$(NC)"
	@docker compose -f $(COMPOSE_FILE) -p $(PROJECT_NAME) up -d
	@echo "$(GREEN)✓ Stack desplegado con éxito$(NC)"
	@echo "$(GREEN)  Accede a GLPI en: http://$$(docker compose -f $(COMPOSE_FILE) -p $(PROJECT_NAME) port glpi 80)$(NC)"

up: check-env ## Despliega el servicio
	@echo "$(CYAN)Desplegando GLPI...$(NC)"
	@docker compose -f $(COMPOSE_FILE) -p $(PROJECT_NAME) up -d
	@echo "$(GREEN)✓ Servicio iniciado$(NC)"

down: ## Detiene el contenedor
	@echo "$(CYAN)Deteniendo GLPI...$(NC)"
	@docker compose -f $(COMPOSE_FILE) -p $(PROJECT_NAME) down

restart: ## Reinicia el servicio
	@echo "$(CYAN)Reiniciando GLPI...$(NC)"
	@docker compose -f $(COMPOSE_FILE) -p $(PROJECT_NAME) restart

status: ## Muestra estado del contenedor
	@docker compose -f $(COMPOSE_FILE) -p $(PROJECT_NAME) ps

logs: ## Muestra logs en tiempo real
	@docker compose -f $(COMPOSE_FILE) -p $(PROJECT_NAME) logs -f --tail=50

logs-db: ## Logs de MariaDB
	@docker compose -f $(COMPOSE_FILE) -p $(PROJECT_NAME) logs -f mariadb

logs-web: ## Logs de GLPI web
	@docker compose -f $(COMPOSE_FILE) -p $(PROJECT_NAME) logs -f glpi

clean: ## Limpia recursos del proyecto
	@echo "$(CYAN)Limpiando proyecto...$(NC)"
	@docker compose -f $(COMPOSE_FILE) -p $(PROJECT_NAME) down --remove-orphans
	@echo "$(GREEN)✓ Limpieza completada$(NC)"
