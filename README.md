# Python SCA Demo — Task Manager API

A small Flask REST API designed for Software Composition Analysis (SCA) and dependency-scanning demonstrations with **Trivy**, **pip-audit**, **OSV-Scanner**, **Safety**, and similar tools.

The repository contains two dependency manifests:

- `requirements.txt` — compatible dependencies to run the application.
- `requirements-sca-lab.txt` — intentionally old package pins for **scanner-only classroom practice**. This file is not needed to run the app. Do not install it into your normal environment or deploy it.

This separation lets you demonstrate how an SCA scanner identifies known vulnerable package versions without making the working application depend on deliberately outdated software.

## Features

- Create, list, view, update, and delete tasks
- SQLite database through Flask-SQLAlchemy
- Input validation and serialization with Marshmallow
- Environment-based configuration
- Basic rate limiting and CORS integration
- Pytest API tests
- GitHub Actions Trivy filesystem scan

## Project structure

```text
sca-demo/
├── app/
│   ├── __init__.py
│   ├── config.py
│   ├── extensions.py
│   ├── models.py
│   ├── routes.py
│   └── schemas.py
├── tests/
│   └── test_api.py
├── .github/workflows/
│   └── dependency-scan.yml
├── .gitignore
├── requirements.txt
├── requirements-dev.txt
├── requirements-sca-lab.txt
├── run.py
└── README.md
```

## 1. Run the application

Use Python 3.10 or newer.

```bash
git clone https://github.com/Shibil-Basith/sca-demo.git
cd sca-demo

python -m venv .venv
source .venv/bin/activate
# Windows PowerShell: .venv\Scripts\Activate.ps1

python -m pip install --upgrade pip
pip install -r requirements.txt
python run.py
```

The API starts at `http://127.0.0.1:5000`.

## 2. Try the API

Health check:

```bash
curl http://127.0.0.1:5000/health
```

Create a task:

```bash
curl -X POST http://127.0.0.1:5000/api/tasks \
  -H "Content-Type: application/json" \
  -d '{"title":"Run an SCA scan","description":"Scan Python dependencies"}'
```

List tasks:

```bash
curl http://127.0.0.1:5000/api/tasks
```

Get a task (replace `1` with an ID returned by the API):

```bash
curl http://127.0.0.1:5000/api/tasks/1
```

Update a task:

```bash
curl -X PUT http://127.0.0.1:5000/api/tasks/1 \
  -H "Content-Type: application/json" \
  -d '{"completed":true}'
```

Delete a task:

```bash
curl -X DELETE http://127.0.0.1:5000/api/tasks/1
```

## 3. Run tests

```bash
pip install -r requirements-dev.txt
pytest -v
```

## 4. Run an SCA scan

Run scanners from the repository root. Trivy and OSV-Scanner can inspect the dependency manifests as files. Use `requirements-sca-lab.txt` to demonstrate findings from intentionally outdated package pins; use `requirements.txt` to audit the runnable application.

### Trivy

Scan all supported dependency manifests in the repository:

```bash
trivy fs --scanners vuln .
```

Or scan the lab manifest directly (scanner support and command syntax may vary by Trivy version):

```bash
trivy fs --scanners vuln --file-patterns '**/requirements-sca-lab.txt' .
```

For a classroom demo, keep the exit code non-blocking while you review the report:

```bash
trivy fs --scanners vuln --exit-code 0 .
```

### pip-audit

```bash
pip install pip-audit
pip-audit -r requirements.txt
```

### OSV-Scanner

```bash
osv-scanner scan source -r .
```

### Safety

```bash
pip install safety
safety scan
```

The package-audit commands above inspect the runnable application manifest. Use Trivy or OSV-Scanner for the scanner-only lab manifest, avoiding installation of its intentionally outdated pins.

Scanner databases and advisory feeds change. The exact findings and severity can differ by scan date and scanner version. Verify each reported advisory against its source before deciding whether an upgrade resolves it.

## 5. Suggested classroom exercise

1. Scan the repository and save the initial report.
2. Compare `requirements.txt` with `requirements-sca-lab.txt`.
3. Explain direct dependencies versus transitive dependencies.
4. Review a finding and identify its installed version, fixed version (if available), severity, and advisory reference.
5. Upgrade a lab package to a fixed version in a copy of the manifest.
6. Re-run the scanner and compare the before/after reports.

**Important:** `requirements-sca-lab.txt` is intentionally outdated and exists only to produce findings in an isolated training scan. Do not install it, expose it as a service, or use it in production.

## Dependencies in the runnable application

The runtime requirements include Flask, Flask-CORS, Flask-Limiter, Flask-Marshmallow, Flask-SQLAlchemy, Marshmallow, Requests, urllib3, PyYAML, and python-dotenv. Their transitive dependencies add more packages to the resolved graph.

## Notes

- SQLite data is stored under `instance/`, which is excluded from Git.
- The default secret key is only for local demonstration. Set `SECRET_KEY` for any real deployment.
- The app binds to localhost by default. Change the bind address deliberately when testing in a lab network.
#
# DevSecOps
