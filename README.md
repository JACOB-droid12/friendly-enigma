# Interpolation & Polynomial Approximation Workbench

Compare numerical methods on point data or an analytic function. The workbench
shows formulas, difference tables, evaluations, and plots so you can inspect
how each method builds its result and where its estimates diverge.

## Supported methods

- Lagrange, Newton divided differences, Barycentric Lagrange, and Neville.
- Newton Forward and Backward, and Stirling using direct centered finite differences.
- Hermite divided differences and Hermite basis, Taylor/Maclaurin, and natural cubic splines.

Osculating interpolation and spline boundary conditions other than natural
are deferred.

## Numerical accuracy and accessibility

FastAPI owns parsing, validation, calculations, warnings, and graph data. Exact
mode uses SymPy rationals where possible, and numeric mode uses high-precision
mpmath and SymPy arithmetic. The interface surfaces warnings for extrapolation,
close nodes, high degree, Runge behavior, and method disagreement.

KaTeX formulas and their plain-text display use 6, 12, 25, or Full precision.
Copying a formula always gives the unrounded backend text. The UI targets
WCAG AA with labeled inputs, keyboard navigation, and clear validation feedback.

## Stack and repository

| Path | Role |
| --- | --- |
| [backend/](backend/) | FastAPI and Pydantic API, SymPy and mpmath computation, SciPy, pytest, and Ruff |
| [frontend/](frontend/) | React, TypeScript, Vite, Tailwind CSS, KaTeX, and Recharts |
| [api/](api/) | Vercel entry point that imports the FastAPI application |
| [vercel.json](vercel.json) | Frontend build, output directory, and API rewrites |
| [PRODUCT.md](PRODUCT.md), [DESIGN.md](DESIGN.md), [RELEASE_NOTES.md](RELEASE_NOTES.md) | Product scope, UI design, and release history |

## API

- `GET /health` checks backend availability.
- `POST /api/interpolate` calculates the selected methods and returns results,
  warnings, and optional plot data.
- `POST /api/validate-function` validates an analytic function expression.

See the [API contract](docs/API_CONTRACT.md) for request and response details.

## Local development

Use Python 3.11 or newer and Node.js 22.13 or newer. From the repository root,
start the backend in a PowerShell terminal.

~~~powershell
cd backend
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -e ".[dev]"
python -m uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
~~~

On macOS or Linux, activate with `source .venv/bin/activate`. From another
terminal at the repository root, start Vite and open http://localhost:5173.
Vite proxies `/api` and `/health` to port 8000.

~~~sh
cd frontend
npm ci
npm run dev
~~~

Run verification in separate terminals or stop the dev servers first.

| Directory | Tests | Lint | Build |
| --- | --- | --- | --- |
| `backend/` | `python -m pytest` | `python -m ruff check .` | `python -m pip wheel --no-deps . --wheel-dir dist` |
| `frontend/` | `npm test` | `npm run lint` | `npm run build` |
