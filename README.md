# Liberty Diner — Sistema Web de Pedidos y Cocina

Sistema web para una hamburguesería con dos roles (Administrador y Cocina), flujo completo de pedidos, tickets, persistencia, historial y reportes.

## Arquitectura de despliegue

- Frontend: HTML5 + CSS3 + Jinja2
- Backend: Python + Flask
- Servidor de producción: Gunicorn
- Base local: SQLite
- Base de producción: PostgreSQL
- Hosting: Render
- Repositorio: GitHub

## Flujo principal

`Admin crea pedido → Pendiente → Cocina inicia → En preparación → Cocina finaliza → Lista → Admin entrega → Entregada`

## Credenciales demo

- Administrador: `admin` / `admin123`
- Cocina: `cocina` / `cocina123`

## Ejecución local

### 1. Crear entorno

```bash
python -m venv .venv
```

Windows:

```bash
.venv\Scripts\activate
```

macOS/Linux:

```bash
source .venv/bin/activate
```

### 2. Instalar dependencias

```bash
pip install -r requirements.txt
```

### 3. Ejecutar

```bash
python app.py
```

Abrir `http://127.0.0.1:5000`.

Si `DATABASE_URL` está vacía, se utiliza SQLite automáticamente.

## PostgreSQL local

Si se desea probar PostgreSQL antes de desplegar, definir:

```bash
DATABASE_URL=postgresql://usuario:password@host:5432/liberty_diner
SECRET_KEY=una-clave-secreta
```

La aplicación detecta `DATABASE_URL` y cambia automáticamente de SQLite a PostgreSQL.

## GitHub

```bash
git init
git add .
git commit -m "feat: prepare Liberty Diner for production deployment"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/liberty-diner.git
git push -u origin main



## Nota sobre Render Free

El servicio web gratuito puede entrar en suspensión por inactividad y el PostgreSQL gratuito tiene una ventana de disponibilidad limitada. Para una demostración académica temporal puede ser suficiente; para mantener el sistema disponible durante periodos largos, revisar el plan vigente de Render.
