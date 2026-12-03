<div align="center">
  <img src="./public/prodhub.png" alt="ProdHub Logo" width="72" />
  <h1>ProdHub — Frontend</h1>
  <p><a href="#english">English</a> | <a href="#español">Español</a></p>
</div>

<p align="center">
  <img src="./docs/screenshots/prodhub_1.png" alt="ProdHub - Product Catalog" width="49%" />
  <img src="./docs/screenshots/prodhub_2.png" alt="ProdHub - Register Product" width="49%" />
</p>

---

<a name="english"></a>

## English

Frontend application for **ProdHub**, a full-stack product management app built with the PERN stack (PostgreSQL, Express, React, and Node.js).

### What the project does

This repository contains the client-side web application used to manage a product catalog. The goal of this frontend is to provide a clean and responsive interface to view, create, edit, update availability, and delete products by connecting to the ProdHub REST API.

### Tech Stack

* **Library & Language:** React 19, TypeScript
* **Build Tool:** Vite
* **Styling:** Tailwind CSS v4
* **Routing:** React Router
* **HTTP & Validation:** Axios, Valibot

### Roadmap

- [x] Initial project setup with React, TypeScript, Vite, and Tailwind CSS
- [x] Routing and main application layout
- [x] Connect to the ProdHub REST API and validate data
- [x] Product list view and product creation form
- [x] Edit products and update availability
- [x] Delete products from the catalog

### Local Installation

1. Clone this repository:
   ```bash
   git clone https://github.com/ThePuchadesProject/prodhub_frontend.git
   cd prodhub_frontend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Configure your environment variables using the template:
   ```bash
   cp .env.example .env.local
   ```
   Open `.env.local` and set `VITE_API_URL` to your backend server URL (for example, `http://localhost:4000`).

4. Start the development server:
   ```bash
   npm run dev
   ```
   The app will run locally at `http://localhost:5173`.

---

<a name="español"></a>

## Español

Aplicación frontend para **ProdHub**, una aplicación full-stack de administración de productos construida con el stack PERN (PostgreSQL, Express, React y Node.js).

### Qué hace el proyecto

Este repositorio contiene la aplicación web del lado del cliente para gestionar un catálogo de productos. El objetivo de este frontend es ofrecer una interfaz limpia y práctica para ver, crear, editar, actualizar la disponibilidad y eliminar productos conectándose a la REST API de ProdHub.

### Tech Stack

* **Librería y Lenguaje:** React 19, TypeScript
* **Herramienta de compilación:** Vite
* **Estilos:** Tailwind CSS v4
* **Enrutamiento:** React Router
* **HTTP y Validación:** Axios, Valibot

### Roadmap

- [x] Configuración inicial del proyecto con React, TypeScript, Vite y Tailwind CSS
- [x] Enrutamiento y layout principal de la aplicación
- [x] Conexión con la REST API de ProdHub y validación de datos
- [x] Listado de productos y formulario de creación
- [x] Edición de productos y cambio de disponibilidad
- [x] Eliminación de productos del catálogo

### Instalación local

1. Clona este repositorio:
   ```bash
   git clone https://github.com/ThePuchadesProject/prodhub_frontend.git
   cd prodhub_frontend
   ```

2. Instala las dependencias:
   ```bash
   npm install
   ```

3. Configura tus variables de entorno a partir de la plantilla:
   ```bash
   cp .env.example .env.local
   ```
   Abre `.env.local` y configura `VITE_API_URL` con la URL de tu servidor backend (por ejemplo, `http://localhost:4000`).

4. Inicia el servidor de desarrollo:
   ```bash
   npm run dev
   ```
   La aplicación estará disponible localmente en `http://localhost:5173`.

---

## Author / Autor

* **The Puchades Project** - [thepuchadesproject.com](https://thepuchadesproject.com)
