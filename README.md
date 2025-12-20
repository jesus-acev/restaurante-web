# 🍽️ Restaurante - Aplicación Web

Aplicación web de restaurante construida con **Node.js**, **Express**, **EJS**, **Tailwind CSS** y **PostgreSQL**.

## 🚀 Inicio Rápido

### Prerrequisitos

- Node.js (v14 o superior)
- PostgreSQL (v12 o superior)
- npm o yarn

### Instalación

```bash
# 1. Clonar el repositorio
git clone <tu-repositorio>
cd servidor-web

# 2. Instalar dependencias
cd api
npm install

# 3. Configurar PostgreSQL (automático)
cd ..
./setup-postgres.sh

# 4. Poblar base de datos
cd api
npm run seed

# 5. Iniciar servidor
npm start
```

La aplicación estará disponible en: **http://localhost:3000**

---

## 📋 Configuración Manual de PostgreSQL

Si prefieres configurar PostgreSQL manualmente:

```bash
# Instalar PostgreSQL
sudo apt install postgresql postgresql-contrib

# Crear base de datos
sudo -u postgres psql
CREATE DATABASE restaurante_dev;
GRANT ALL PRIVILEGES ON DATABASE restaurante_dev TO postgres;
\q

# Configurar variables de entorno
cp .env.example .env
# Editar .env con tus credenciales

# Poblar base de datos
cd api
npm run seed
npm start
```

---

## 🗂️ Estructura del Proyecto

```
servidor-web/
├── api/
│   ├── models/              # Modelos de Sequelize
│   │   ├── Platillo.js
│   │   ├── Bebestible.js
│   │   └── Empresa.js
│   ├── routes/              # Rutas de la API y vistas
│   │   ├── platillos.js
│   │   ├── bebestibles.js
│   │   ├── empresa.js
│   │   └── views.js
│   ├── views/               # Plantillas EJS
│   │   ├── partials/
│   │   │   ├── header.ejs
│   │   │   └── footer.ejs
│   │   ├── index.ejs
│   │   ├── platillos.ejs
│   │   ├── bebestibles.ejs
│   │   └── contacto.ejs
│   ├── public/              # Archivos estáticos
│   │   └── css/
│   ├── db.js                # Configuración de PostgreSQL
│   ├── seed.js              # Datos de inicialización
│   ├── index.js             # Servidor Express
│   └── package.json
├── .env                     # Variables de entorno (NO subir a Git)
├── .env.example             # Plantilla de variables
├── .gitignore
├── setup-postgres.sh        # Script de configuración
└── README.md
```

---

## 🛠️ Scripts Disponibles

```bash
# Desarrollo
npm start              # Iniciar servidor
npm run dev            # Iniciar con nodemon (auto-reload)
npm run seed           # Poblar base de datos con datos de prueba

# Base de datos
npm run db:reset       # Resetear base de datos completamente
npm run db:migrate     # Ejecutar migraciones (futuro)

# Producción
npm run prod:seed      # Poblar datos iniciales de producción
```

---

## 🌐 Páginas Disponibles

- **/** - Página de inicio
- **/platillos** - Menú de platillos
- **/bebestibles** - Menú de bebidas
- **/contacto** - Información de contacto

### API Endpoints

- `GET /api/platillos` - Obtener todos los platillos
- `POST /api/platillos` - Crear nuevo platillo
- `GET /api/bebestibles` - Obtener todos los bebestibles
- `POST /api/bebestibles` - Crear nuevo bebestible
- `GET /api/empresa` - Obtener información de la empresa
- `POST /api/empresa` - Actualizar información de la empresa

---

## 🔧 Configuración

### Variables de Entorno

Crea un archivo `.env` en la raíz del proyecto:

```env
# Database
NODE_ENV=development
DB_HOST=localhost
DB_PORT=5432
DB_NAME=restaurante_dev
DB_USER=postgres
DB_PASSWORD=postgres

# Application
PORT=3000
```

### Base de Datos

El proyecto usa **PostgreSQL**. Los modelos incluyen:

- **Platillos**: nombre, descripción, precio, categoría
- **Bebestibles**: nombre, descripción, precio, tipo
- **Empresa**: nombre, dirección, teléfono, email, redes sociales

---

## 🎨 Tecnologías Utilizadas

- **Backend**: Node.js, Express
- **Base de Datos**: PostgreSQL, Sequelize ORM
- **Frontend**: EJS (plantillas), Tailwind CSS
- **Variables de Entorno**: dotenv

---

## 📦 Despliegue en Producción

### 1. Configurar PostgreSQL en el servidor

```bash
sudo apt install postgresql
sudo -u postgres psql

CREATE USER restaurante_prod WITH PASSWORD 'password_seguro';
CREATE DATABASE restaurante_prod;
GRANT ALL PRIVILEGES ON DATABASE restaurante_prod TO restaurante_prod;
```

### 2. Configurar variables de entorno

```env
NODE_ENV=production
DB_HOST=localhost
DB_NAME=restaurante_prod
DB_USER=restaurante_prod
DB_PASSWORD=password_seguro
PORT=3000
```

### 3. Poblar datos iniciales

```bash
NODE_ENV=production npm run seed
```

### 4. Iniciar aplicación

```bash
npm start
```

O usar un gestor de procesos como **PM2**:

```bash
npm install -g pm2
pm2 start api/index.js --name restaurante
pm2 save
pm2 startup
```

---

## 🐛 Solución de Problemas

### PostgreSQL no se conecta

```bash
# Verificar que PostgreSQL esté corriendo
sudo systemctl status postgresql

# Iniciar PostgreSQL
sudo systemctl start postgresql
```

### Error de autenticación

Edita `/etc/postgresql/*/main/pg_hba.conf` y cambia `peer` por `md5`:

```
local   all   postgres   md5
```

Luego reinicia:
```bash
sudo systemctl restart postgresql
```

### Base de datos no existe

```bash
sudo -u postgres createdb restaurante_dev
```

---

## 📝 Datos de Ejemplo

El script `seed.js` crea:

- **2 Platillos**: Cazuela de Vacuno, Pastel de Choclo
- **2 Bebestibles**: Mote con Huesillo, Pisco Sour
- **Información de Empresa**: Restaurante Sabores de Chile

---

## 🤝 Contribuir

1. Fork el proyecto
2. Crea una rama para tu feature (`git checkout -b feature/nueva-funcionalidad`)
3. Commit tus cambios (`git commit -m 'Agregar nueva funcionalidad'`)
4. Push a la rama (`git push origin feature/nueva-funcionalidad`)
5. Abre un Pull Request

---

## 📄 Licencia

Este proyecto está bajo la Licencia MIT.

---

## 👨‍💻 Autor

Tu nombre - [tu-email@ejemplo.com](mailto:tu-email@ejemplo.com)

---

## 🔗 Enlaces Útiles

- [Documentación de Express](https://expressjs.com/)
- [Documentación de Sequelize](https://sequelize.org/)
- [Documentación de PostgreSQL](https://www.postgresql.org/docs/)
- [Tailwind CSS](https://tailwindcss.com/)
