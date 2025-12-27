# CC Partner Marketplace

Marketplace de plugins para construir software con IA usando Claude Code.

## Instalacion

### 1. Agregar el marketplace

```bash
claude plugins add-marketplace https://github.com/adriestevezdev/cc-partner-marketplace
```

### 2. Instalar el plugin

```bash
claude plugins install cc-partner@cc-partner-marketplace
```

## Plugins disponibles

### cc-partner

Skills para construir software con IA - desde cero hasta produccion.

| Skill | Comando | Descripcion |
|-------|---------|-------------|
| Empezar | `/empezar` | Inicia un proyecto desde cero con guia paso a paso |
| Brainstorm | `/brainstorm` | Disena features antes de implementar |
| Planificar | `/planificar` | Divide tareas complejas en subtareas |
| Ejecutar | `/ejecutar` | Ejecuta tareas con subagentes |

## Para quien es

- **Principiantes**: Guia paso a paso, explicaciones claras
- **Desarrolladores**: Workflows profesionales, automatizacion

## Contribuir

1. Fork este repositorio
2. Agrega tu plugin al `marketplace.json`
3. Crea un PR

## Licencia

MIT
