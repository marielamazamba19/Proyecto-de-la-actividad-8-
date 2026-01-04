# Proyecto-de-la-actividad-8-
# Sistema de Gestión de Inventario

## Descripción
Este proyecto corresponde a un sistema básico de gestión de inventario desarrollado con Node.js y MySQL. Permite administrar usuarios, productos, categorías y registrar movimientos de entrada y salida, aplicando buenas prácticas de organización de base de datos y estructura de proyecto.

El sistema fue desarrollado como actividad académica individual para la asignatura correspondiente.

## Tecnologías utilizadas
- Node.js
- MySQL
- Express.js
- MySQL Workbench

## Estructura del proyecto



# Sistema de Gestión de Inventario

## Descripción del proyecto
Este proyecto consiste en el desarrollo de un sistema básico de gestión de inventario que permite administrar usuarios, categorías, productos y movimientos de entrada y salida. El sistema está diseñado con una arquitectura cliente-servidor y utiliza una base de datos relacional MySQL.

## Tecnologías utilizadas
- Node.js
- Express.js
- MySQL
- MySQL Workbench
- JavaScript
- HTML / CSS

  proyecto-inventario/
│
├── backend/
│   ├── app.js
│   └── db.js
│
├── frontend/
│
├── db/
│   └── inventario.sql
│
├── docs/
│   └── capturas.pdf
│
└── README.md


const express = require('express');
const db = require('./db');

const app = express();
app.use(express.json());

app.get('/', (req, res) => {
    res.send('Servidor funcionando correctamente');
});

app.listen(3000, () => {
    console.log('Servidor ejecutándose en el puerto 3000');
});



