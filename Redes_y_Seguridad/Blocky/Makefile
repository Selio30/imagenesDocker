# ==========================================
# 🚀 BLOCKY DNS (GitOps Sinkhole)
# ==========================================

COMPOSE_FILE = docker-compose.yml
PROJECT_NAME = blocky-dns

CYAN := \033[0;36m
GREEN := \033[0;32m
YELLOW := \033[0;33m
RED := \033[0;31m
NC := \033[0m

.PHONY: help check-env init up down restart status logs clean validate reload refresh-lists

help:
	@echo "$(CYAN)=========================================="
	@echo "🚀 BLOCKY GITOPS DNS"
	@echo "==========================================$(NC)"
	@grep -E '^[a-zA-Z_-]+:.*?## .*$$' $(MAKEFILE_LIST) | sort | awk 'BEGIN {FS = ":.*?## "}; {printf "  $(GREEN)%-18s$(NC) %s\n", $$1, $$2}'

check-env: ## Verifica que .env existe
	@if [ ! -f .env ]; then \
		echo "$(YELLOW)⚠️  Archivo .env no encontrado. Creando desde .env.example...$(NC)"; \
		cp .env.example .env; \
	fi
	@echo "$(GREEN)✓ Archivo .env validado.$(NC)"

init: check-env ## Despliega el stack por primera vez
	@echo "$(CYAN)Desplegando Blocky DNS...$(NC)"
	@docker compose -f $(COMPOSE_FILE) -p $(PROJECT_NAME) up -d
	@echo "$(GREEN)✓ Blocky desplegado$(NC)"

up: check-env ## Levanta los contenedores
	@docker compose -f $(COMPOSE_FILE) -p $(PROJECT_NAME) up -d

down: ## Detiene los contenedores
	@docker compose -f $(COMPOSE_FILE) -p $(PROJECT_NAME) down

restart: ## Reinicia el contenedor
	@docker compose -f $(COMPOSE_FILE) -p $(PROJECT_NAME) restart

status: ## Muestra el estado del servicio
	@docker compose -f $(COMPOSE_FILE) -p $(PROJECT_NAME) ps

logs: ## Muestra los logs en tiempo real
	@docker compose -f $(COMPOSE_FILE) -p $(PROJECT_NAME) logs -f --tail=50

validate: check-env ## Comprueba que config.yml es correcto
	@docker compose -f $(COMPOSE_FILE) -p $(PROJECT_NAME) run --rm --no-deps blocky validate --config /app/config.yml

reload: validate ## Aplica los cambios de config.yml (lo valida antes y reinicia el contenedor)
	@docker compose -f $(COMPOSE_FILE) -p $(PROJECT_NAME) restart blocky
	@echo "$(GREEN)✓ Configuración aplicada$(NC)"

refresh-lists: ## Vuelve a descargar las listas de bloqueo sin reiniciar
	@if curl -s -f -X POST http://127.0.0.1:4000/api/lists/refresh > /dev/null; then \
		echo "$(GREEN)✓ Listas actualizadas$(NC)"; \
	else \
		echo "$(RED)❌ No se pudieron actualizar las listas (revisa que el contenedor esté corriendo)$(NC)"; \
		exit 1; \
	fi

clean: ## Detiene y borra contenedores huérfanos
	@docker compose -f $(COMPOSE_FILE) -p $(PROJECT_NAME) down --remove-orphans
