# Informe de Criterios de Evaluación UX/UI - "Mi Comisariato"

A continuación, se resume el cumplimiento de los criterios de evaluación solicitados (20 pts), basándose en el diseño de wireframe interactivo implementado en el sistema web. 

---

## 1. Implementación de las 10 Heurísticas de Nielsen (5 pts)

El wireframe incluye detalles y funcionalidades precisas para asegurar el cumplimiento de las 10 heurísticas mundiales de usabilidad propuestas por Jakob Nielsen:

1. **Visibilidad del estado del sistema:** 
   - Se implementaron *Breadcrumbs* (`Inicio > Alimentos`) que indican constantemente la ubicación.
   - En la vista de pago, existe un subtítulo explícito: *"Paso 2 de 2: Pago"* para orientar sobre la progresión de la tarea.
   - Al agregar algo al carrito, salta un **Toast Modal** (`✅ Producto añadido al carrito`).

2. **Correspondencia entre el sistema y el mundo real:**
   - Se utiliza el lenguaje y simbología del usuario natural introduciendo el icono universal del *"Carrito de Compras"* (`🛒`) y secciones legibles como *"Abarrotes"* en lugar de términos de base de datos como *"Matriz de Transacción"*.

3. **Control y libertad del usuario (Salidas de emergencia):**
   - El modal de "Login Obligatorio" cuenta no solo con un botón explícito de *Cancelar*, sino con una *[ X ]* en la esquina para abortar la pantalla intrusiva.
   - El carrito cuenta con un botón de *"Vaciar Carrito"* para restablecer el estado sin fricción.

4. **Consistencia y estándares:**
   - El sistema ubica convencionalmente el *Logo a la izquierda*, la *barra de búsqueda al centro* y los conectores de *Cuenta/Carrito a la derecha del Header principal*, respetando el estándar universal del E-commerce web.

5. **Prevención de errores:**
   - En la vista del carrito, el botón **"Proceder al Pago" se desactiva (estado disabled)** automáticamente si el usuario intenta avanzar sin tener artículos (Carrito = 0).

6. **Reconocimiento antes que recuerdo:**
   - En lugar de una barra de búsqueda completamente vacía que exige rememorar catálogos, el *placeholder* asiste la carga cognitiva dictando: *"Ej: Arroz, Aceite..."*.
   - El botón de "Sign In/Register" siempre está visible en el tope, evitando que el usuario deba buscar "dónde" crear su cuenta.

7. **Flexibilidad y eficiencia de uso:**
   - Se ha documentado la integración arquitectónica de un **Mega-menú** ("TODO EL CATÁLOGO"), sirviendo como *acelerador* para que los usuarios frecuentes y expertos naveguen instantáneamente por múltiples categorías directamente, sin pasar por filtros o páginas intermedias.

8. **Diseño estético y minimalista:**
   - Al tratarse de un Wireframe en Escala de Grises (*Zero Load*), no existe ruido visual irrelevante. Los márgenes están definidos por bordes puros (high-contrast). La relación señal-ruido garantiza foco cognitivo total.

9. **Ayudar a los usuarios a reconocer, diagnosticar y recuperarse de errores:**
   - Dentro del modal del Login Obligatorio, si el usuario falla el registro (Ej. enviando un correo que no tiene la arroba `@`), el sistema no colapsa en silencio; proyecta un texto explícito que enuncia puntualmente la falla: *"Error: El correo debe contener un '@'. Por favor revisa."*.

10. **Ayuda y documentación:**
    - Al llegar a la pantalla cruda del Checkout, los modales de método de pago vienen acompañados de un incono microscópico (*Hover Tooltip*: `[?]`), que explica al usuario, in-situ y sin sacarlo de la vía, la diferencia entre Escanear QR vs Tarjetón Magnético.

---

## 2. Accesibilidad y Robustez (5 pts)
El diseño cumple con el criterio de **Robustez** mediante el desarrollo de una arquitectura responsiva de 1440px a 375px:
- En la transición de **PC a Móvil**, la estructura lógica subyacente no se pierde; los elementos como el menú de navegación se encapsulan modularmente (Menú Hamburguesa en móvil) manteniendo el orden en el DOM, fundamental para los lectores de pantalla.
- Se implementaron pautas **WCAG 2.2** estrictas como estados `focus-visible` (contornos gruesos negros) que aseguran que los usuarios navegando vía Tabulador comprendan el flujo. 

## 3. Diseño de Interacción y Tarea de Compra (5 pts)
El flujo fue diseñado bajo la premisa de **Eficiencia de Tareas de 2-Clics**. 
- **Flujo Requerido:** Exploración libre del catálogo (fricción cero). Clic Instantáneo en "Add to Cart" (con retroalimentación Toast).
- **Gatillado (Gating):** Seleccionar la acción "Proceder al Pago" desencadena la Compuerta Lógica u obligatoriedad (*Mandatory Registration/Login*). Este bloqueo cognitivo canaliza la transacción exitosamente porque atrapa la atención humana en el clímax transaccional.
- Al superarse la compuerta, el sistema dirige al usuario en 500ms al **Checkout Dual** (QR / Tarjeta).

## 4. Conclusiones sobre Arquitecturas Cognitivas (5 pts)
1. **Gestión de la Carga Extrínseca:** El uso de un entorno Visual Wireframe sin estímulos decorativos transfiere toda la potencia cognitiva al "Modelo Operativo" del viaje transaccional E-commerce.
2. **Ley de Fitts aplicada:** El dimensionamiento jerárquico masivo del Call-to-Action transaccional minimiza los costos motores de apunte con el mouse/dedo.
3. **Control Volitivo Total:** Implementar métodos GOMS estructurados permite que cada hito alcanzado por el usuario entregue recompensas visuales inmediatas (Validaciones in-line, Toast, Notificaciones), reduciendo el efecto de "parálisis por análisis".
4. **Ley de Hick / Simplificación Binarizada:** La exclusión de salidas infinitas al forzar un checkout encapsulado restringe la velocidad de decisión. Se presentan solo 2 elementos críticos paralelos al pagar (QR || CreditCard). 
5. **Andamiaje Psicológico Positivo:** Forzar al usuario a "Logearse" después de que *ha construido* una cesta temporal explota el principio del "Efecto de Dotación". Como el sujeto siente de forma ilusoria que lo que cargó le pertenece, su disposición a sufrir la burocracia humana del inicio de sesión aumenta geométricamente en comparación a un log-in pre-frontpage.
