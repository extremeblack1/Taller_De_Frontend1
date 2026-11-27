# Taller 2: Investigación Teórica y Práctica sobre React

**Estudiante:** Miguel Ángel Núñez T00063303
**Curso:** Desarrollo Frontend

---

## Punto 1 · ¿Qué es React?

**¿Qué es React y para qué sirve?**
React es una biblioteca de JavaScript de código abierto diseñada para construir interfaces de usuario (UI) interactivas, eficientes y escalables. En el desarrollo web, su propósito principal es permitir la creación de *Single Page Applications* (SPA), donde la pantalla se actualiza dinámicamente sin necesidad de que el navegador recargue la página completa.

**Creador y Año de Aparición**
Fue creado por Jordan Walke, un ingeniero de software de Facebook (actualmente Meta). El primer prototipo (llamado FaxJS) se usó en 2011 para el *News Feed* de Facebook, pero fue lanzado públicamente como proyecto de código abierto en mayo de 2013.

**¿Es una librería o un framework?**
Técnicamente, React es una **librería**. La diferencia radica en el alcance: un framework (como Angular) te impone una estructura completa, herramientas de enrutamiento y un patrón arquitectónico estricto. React, por el contrario, solo se encarga de la "Vista" en el patrón Modelo-Vista-Controlador. Sin embargo, en la práctica suele llamársele framework porque requiere apoyarse en un vasto ecosistema de herramientas de terceros (como Vite, React Router y Redux) para construir una aplicación completa.

**¿Qué significa que sea declarativo?**
Significa que el desarrollador solo debe describir *qué* quiere que se muestre en la pantalla en función del estado actual de los datos, sin preocuparse por el *cómo*. React se encarga por debajo de la mesa de hacer las transiciones y actualizaciones necesarias en el DOM para que la interfaz coincida con esa descripción.

---

## Punto 2 · ¿Qué problema resuelve React?

**Dificultad de construir interfaces con Vanilla JS**
Antes de React, modificar el HTML se hacía manipulando el DOM directamente (con comandos como `document.querySelector` o `appendChild`). En aplicaciones pequeñas esto es funcional, pero en sistemas grandes, rastrear qué elemento de la interfaz debe cambiar cuando una variable se actualiza se vuelve un proceso lento, difícil de mantener y propenso a errores ("código espagueti").

**Enfoque Imperativo vs Declarativo**
- *Imperativo (Vanilla JS):* Es como dar instrucciones paso a paso. "Busca este botón, añádele un evento, cuando hagan clic busca este párrafo, bórralo, crea un texto nuevo y pégalo".
- *Declarativo (React):* Es como dar una orden final. "Si la variable 'cargando' es verdadera, muestra un símbolo de carga; si es falsa, muestra los datos". 

**Sincronización de Interfaz y Datos (Virtual DOM)**
React mantiene la interfaz sincronizada mediante el **Virtual DOM**, que es una copia en memoria RAM de la interfaz. Cuando el estado cambia, React crea un nuevo árbol Virtual DOM, lo compara con el anterior (algoritmo de *diffing* o Reconciliación) y actualiza en el DOM real **únicamente** los nodos que sufrieron cambios, lo que optimiza enormemente el rendimiento.

**El rol de los componentes reutilizables**
Los componentes encapsulan lógica y diseño visual en bloques independientes (como piezas de Lego). Esto resuelve el problema de la duplicación de código. Si hay un error en un botón o en una tarjeta de producto, solo se arregla en el componente original y el cambio se refleja en todo el sistema.

---

## Punto 3 · Principales componentes de React

### 1. Componentes
- **Definición:** Son las unidades básicas de construcción en React. Son funciones de JavaScript que devuelven código visual (HTML).
- **Características:** Son modulares, independientes y reutilizables. Permiten dividir una interfaz compleja en piezas muy pequeñas.
- **Ejemplo:**
```jsx
// Un componente simple que puede ser llamado múltiples veces en la app
function BotonGuardar() {
  return <button className="btn-primario">Guardar Cambios</button>;
}
```

### 2. JSX (JavaScript XML)
- **Definición:** Es una extensión de sintaxis que permite escribir marcado similar a HTML directamente dentro de los archivos de JavaScript.
- **Características:** Requiere que todas las etiquetas se cierren correctamente. Permite inyectar lógica matemática o variables de JS directamente en la interfaz usando llaves `{}`.
- **Ejemplo:**
```jsx
const nombreUsuario = "Miguel";
// Mezclando HTML visual con la variable de JavaScript
const saludo = <h1>Bienvenido al panel, {nombreUsuario}</h1>;
```

### 3. Props (Propiedades)
- **Definición:** Son parámetros de configuración que un componente "padre" le envía a un componente "hijo". 
- **Características:** Son de solo lectura (inmutables); el componente hijo no puede modificar las props que recibe, solo usarlas para renderizarse.
- **Ejemplo:**
```jsx
// El componente recibe 'titulo' a través de las props para personalizarse
function TarjetaProducto(props) {
  return <h2>{props.titulo}</h2>;
}
// Al usarlo: <TarjetaProducto titulo="Monitor ASUS"/>
```

### 4. Estado (useState)
- **Definición:** Es la "memoria" a corto plazo de un componente. El hook `useState` permite declarar variables que, al cambiar, obligan a React a redibujar el componente.
- **Características:** Se declara con un valor inicial y una función actualizadora. Es el motor principal de la interactividad.
- **Ejemplo:**
```jsx
import { useState } from 'react';

function Interruptor() {
  // 'encendido' es el estado, 'setEncendido' es la función que lo modifica
  const [encendido, setEncendido] = useState(false);

  return (
    <button onClick={() => setEncendido(!encendido)}>
      {encendido ? "Apagar" : "Encender"}
    </button>
  );
}
```

### 5. Eventos
- **Definición:** Son las acciones que ocurren cuando el usuario interactúa con la interfaz (clics, teclear, mover el ratón).
- **Características:** En React, los eventos se nombran en *camelCase* (`onClick`, `onChange`) y se pasan como funciones directamente en la etiqueta JSX, en lugar de usar `addEventListener`.
- **Ejemplo:**
```jsx
function Buscador() {
  const procesarBusqueda = (evento) => {
    console.log("Buscando: ", evento.target.value);
  };

  // Se intercepta cada pulsación del teclado con onChange
  return <input type="text" onChange={procesarBusqueda} />;
}
```

---

## Punto 4 · Importancia de React en la industria

**Elección de las empresas**
Las grandes compañías eligen React por su alto rendimiento (gracias al Virtual DOM), su facilidad para mantener código a largo plazo y la posibilidad de reutilizar componentes en distintas partes de una plataforma gigantesca, reduciendo costos de desarrollo.

**Aporte al ecosistema**
React ha impulsado toda una industria a su alrededor. Ha popularizado herramientas de compilación modernas (como Vite), gestores de estado (Zustand, Redux) y ha dado origen a frameworks "Full-Stack" ultra potentes como Next.js. Además, con React Native, permite usar la misma lógica web para compilar aplicaciones móviles nativas para iOS y Android.

**Comunidad y Mantenimiento**
Actualmente, sigue siendo mantenido activamente por ingenieros de Meta (Facebook) junto con miles de contribuyentes de código abierto. Esta comunidad masiva asegura que cualquier error, duda o necesidad de librerías de terceros (gráficos, calendarios, mapas) ya esté resuelta y documentada.

**Relevancia para un Frontend Developer**
Hoy en día, React es el estándar dominante en la industria. Dominarlo no es solo una ventaja competitiva, sino un requisito indispensable en la inmensa mayoría de ofertas laborales para desarrollo web a nivel global.

---

## Punto 5 · Grandes empresas que utilizan React

### 1. Netflix
- **Uso:** Netflix utiliza React en su plataforma web para el catálogo y la reproducción, y creó una variante llamada React-Gibbon para renderizar interfaces de alto rendimiento en Smart TVs.
- **Relevancia:** Demuestra la capacidad de React para manejar aplicaciones con cargas extremas de datos asíncronos y animaciones pesadas, garantizando fluidez en dispositivos con hardware limitado (como los televisores).
- **Fuente:** *Netflix Technology Blog* - "React Foundation" / Conferencias de React (React Conf).

### 2. Airbnb
- **Uso:** Todo el flujo central de búsqueda, filtrado de propiedades y sistema de reservas en su plataforma web está construido con componentes de React.
- **Relevancia:** Airbnb fue uno de los pioneros en adoptar React. Desarrollaron y liberaron múltiples librerías de código abierto (como herramientas de testeo para React y guías de estilo de código) que hoy son estándar en la industria.
- **Fuente:** *Airbnb Engineering & Data Science Blog*.

---

## Fuentes consultadas
- Documentación oficial de React: [react.dev](https://react.dev/)
- Meta Engineering Blog: [engineering.fb.com](https://engineering.fb.com/)
- Documentación histórica y de ecosistema (Vite, Next.js).
