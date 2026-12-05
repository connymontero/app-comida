# FoodApp: pedidos de comida

Aplicación web de una sola página para registrar pedidos de comida, hecha con Angular y Bootstrap.

Proyecto en equipo desarrollado en la carrera de Ingeniería en Informática (INACAP).

<!-- Agrega aquí una captura de la página de pedidos:
![Pedidos](docs/pedido.png) -->

## Funcionalidades

- Inicio de sesión simulado; la página de pedidos redirige al inicio si no hay sesión.
- Formulario de pedido (nombre, producto y cantidad) con validación y aviso tipo *toast* al registrar.
- Los pedidos se guardan en `localStorage`, así que siguen ahí al recargar la página.
- Navegación con Angular Router entre Inicio, Pedido y Acerca de, con barra de navegación reutilizable.

Usuario de prueba: `cliente` / contraseña `1234`.

## Tecnologías

Angular 21 (componentes standalone) · TypeScript · Angular Router · FormsModule · Bootstrap 5

## Cómo ejecutarlo

Requisitos: Node.js 20 o superior.

```bash
git clone https://github.com/connymontero/app-comida.git
cd app-comida
npm install
npm start
```

Abre http://localhost:4200/.

## Estructura

```
src/app/pages/inicio/    Login y portada
src/app/pages/pedido/    Formulario y lista de pedidos
src/app/pages/about/     Acerca de FoodApp
src/app/components/navbar/
```

## Equipo

Proyecto desarrollado en equipo por:

- Constanza Montero · [GitHub](https://github.com/connymontero) · [LinkedIn](https://www.linkedin.com/in/constanza-alejandra-montero-flores-5157942ba)
- Luis Contreras
