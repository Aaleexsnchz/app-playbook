# Comandos: FastAPI y React

Receta probada el 1-ene-2027 en Linux, en un proyecto de usar y tirar: los tests, los tipos y la compilación pasaron. Las partes sin probar están al final.

**Versiones de la prueba:** uv 0.14.0, FastAPI 0.168.4, Ruff 0.17.8, ty 1.5.0, Pytest 9.2.0, Node 22.24, pnpm 12.31.0, Vite 8.4, React 19.3, TypeScript 7.1, Biome 2.6, Orval 8.55.0, Lefthook 2.3.3 y Betterleaks 2.0.3.

## 1. Backend

```bash
uv init --app backend
cd backend
```

Antes de añadir nada, pon la espera en `pyproject.toml`. Si se pone después, uv puede rechazar lo ya instalado por ser demasiado nuevo.

```toml
[tool.uv]
exclude-newer = "7 days"

[tool.ruff.lint]
extend-select = ["S", "ANN"]

[tool.ruff.lint.per-file-ignores]
"tests/**" = ["S101"]

[tool.ty.rules]
possibly-unresolved-reference = "error"
```

```bash
uv add "fastapi[standard]" pydantic-settings
uv add --dev ruff ty pytest
```

Escribe la ruta `/api/health` y su test. Después, comprueba:

```bash
uv run ruff check
uv run ruff format --check
uv run ty check
uv run pytest
```

## 2. Base de datos

```bash
uv add sqlalchemy "psycopg[binary]" alembic
uv run alembic init -t pyproject migrations
```

Alembic crea archivos que Ruff corrige en el momento:

```bash
uv run ruff check --fix
uv run ruff format
```

## 3. Frontend

Desde la carpeta principal:

```bash
pnpm create vite frontend --template react-ts --no-interactive
cd frontend
```

Crea `pnpm-workspace.yaml` antes de instalar. Orval necesita permiso para el script de instalación de esbuild; sin él, pnpm 12 da error.

```yaml
minimumReleaseAge: 10080
allowBuilds:
  esbuild: true
```

```bash
pnpm install
pnpm add @tanstack/react-router @tanstack/react-query zod
pnpm add -D @tanstack/router-plugin orval vitest tailwindcss @tailwindcss/vite
pnpm build
```

La plantilla de Vite trae Oxlint. Para usar Biome en su lugar:

```bash
pnpm remove oxlint
rm .oxlintrc.json
pnpm add -D @biomejs/biome
pnpm exec biome init
pnpm exec biome check --write
```

Cambia también el script `lint` de `package.json` a `biome check`. Biome marcará varios errores en la página de ejemplo de Vite; desaparecen al sustituirla.

## 4. Tipos de la API

Desde `backend/`, guarda el esquema; desde `frontend/`, genera el cliente:

```bash
uv run python -c "import json; from backend.main import app; print(json.dumps(app.openapi()))" > ../openapi.json
pnpm exec orval --input ../openapi.json --output src/api.ts --client react-query
```

## 5. Antes de cada commit

Instala Betterleaks y Lefthook, y crea `lefthook.yml` en la carpeta principal:

```yaml
pre-commit:
  commands:
    secrets:
      run: git diff --cached -U0 | betterleaks stdin --redact --validate=false --analyze=false --no-banner
    python:
      root: backend/
      glob: "*.py"
      run: uv run ruff format {staged_files}
      stage_fixed: true
    web:
      root: frontend/
      glob: "*.{ts,tsx,css,json}"
      run: pnpm exec biome format --write {staged_files}
      stage_fixed: true
```

```bash
lefthook install
```

En la prueba dejó pasar un commit normal y bloqueó otro con una contraseña de Postgres inventada. La documentación de Betterleaks propone `git --staged`, pero la versión 2.0.3 no reconoció esa opción.

## Sin probar en esta receta

- **shadcn/ui:** el comando oficial es `pnpm dlx shadcn@latest init`, después de configurar Tailwind y el alias `@/*` según [su guía para Vite](https://ui.shadcn.com/docs/installation/vite). Para crear todo de cero: `pnpm dlx shadcn@latest init -t vite`.
- **Conexión real a Postgres y migraciones.**
- **Despliegue y GitHub Actions.**
- **Dependabot con estas versiones de uv y pnpm.**
