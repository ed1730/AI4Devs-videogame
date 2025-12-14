# Tareas Técnicas - Videojuego 2D Platformer

## Fase 1: Configuración Inicial y Estructura Base

### T1.1: Crear estructura HTML básica
- [ ] Crear archivo `index.html` con estructura HTML5 básica
- [ ] Añadir etiquetas `<head>` con meta charset UTF-8 y título del juego
- [ ] Crear contenedor principal del juego en `<body>`
- [ ] Añadir sección `<style>` para CSS inline
- [ ] Añadir sección `<script>` para JavaScript inline

### T1.2: Configurar área de juego (Canvas/Container)
- [ ] Crear elemento contenedor del juego (div o canvas)
- [ ] Definir dimensiones del área de juego (mínimo 800x600px)
- [ ] Aplicar estilos CSS para centrar y posicionar el área de juego
- [ ] Configurar overflow y posicionamiento relativo/absoluto

### T1.3: Establecer sistema de variables globales
- [ ] Definir variables para estado del juego (gameState, score, lives, etc.)
- [ ] Crear objeto de configuración del juego (velocidades, tamaños, colores)
- [ ] Inicializar variables de física (gravedad, velocidad de salto, etc.)
- [ ] Definir constantes para estados del juego (START, PLAYING, GAME_OVER, VICTORY)

---

## Fase 2: Sistema de Renderizado y Bucle del Juego

### T2.1: Implementar bucle principal del juego
- [ ] Crear función `gameLoop()` usando `requestAnimationFrame` o `setInterval`
- [ ] Implementar control de FPS (target 60 FPS)
- [ ] Añadir función de limpieza del canvas/área de juego
- [ ] Integrar delta time para movimiento independiente de FPS

### T2.2: Crear sistema de renderizado
- [ ] Implementar función `clearCanvas()` para limpiar el área de juego
- [ ] Crear función `render()` que dibuje todos los elementos del juego
- [ ] Implementar renderizado de fondo
- [ ] Añadir función para dibujar elementos del juego (personaje, plataformas, enemigos, etc.)

### T2.3: Implementar sistema de coordenadas y posicionamiento
- [ ] Definir sistema de coordenadas 2D (x, y)
- [ ] Crear funciones helper para convertir coordenadas a píxeles
- [ ] Implementar sistema de capas (background, platforms, obstacles, enemies, character, UI)

---

## Fase 3: Personaje y Controles

### T3.1: Crear objeto del personaje
- [ ] Definir objeto `character` con propiedades (x, y, width, height, velocityX, velocityY)
- [ ] Implementar estado del personaje (onGround, isJumping, facing)
- [ ] Crear función `createCharacter()` para inicializar el personaje
- [ ] Definir posición inicial del personaje

### T3.2: Implementar sistema de entrada (Input)
- [ ] Crear objeto para rastrear teclas presionadas (keys = {})
- [ ] Implementar event listeners para `keydown` y `keyup`
- [ ] Mapear teclas: Arrow Left/Right, WASD para movimiento horizontal
- [ ] Mapear teclas: Spacebar, Arrow Up para salto
- [ ] Implementar detección de múltiples teclas simultáneas

### T3.3: Implementar movimiento horizontal del personaje
- [ ] Crear función `handleCharacterMovement()`
- [ ] Implementar movimiento izquierda/derecha con aceleración/desaceleración
- [ ] Añadir límites de velocidad máxima
- [ ] Implementar fricción cuando no hay input
- [ ] Asegurar que el personaje no salga de los límites del área de juego

### T3.4: Implementar sistema de salto y física
- [ ] Crear función `handleJump()` para iniciar salto
- [ ] Implementar detección de suelo (isOnGround)
- [ ] Aplicar gravedad constante al personaje
- [ ] Implementar velocidad de salto inicial
- [ ] Prevenir salto doble (solo saltar cuando está en el suelo)
- [ ] Añadir límite de altura de salto

### T3.5: Renderizar personaje
- [ ] Crear función `drawCharacter()` para dibujar el personaje
- [ ] Implementar representación visual del personaje (rectángulo, círculo, o sprite simple)
- [ ] Añadir animación de dirección (mirar izquierda/derecha)
- [ ] Aplicar estilos CSS o dibujar con JavaScript

---

## Fase 4: Sistema de Plataformas

### T4.1: Definir estructura de plataformas
- [ ] Crear array `platforms` para almacenar todas las plataformas
- [ ] Definir objeto plataforma con propiedades (x, y, width, height)
- [ ] Crear función `createPlatform(x, y, width, height)` para generar plataformas

### T4.2: Diseñar nivel con plataformas
- [ ] Definir múltiples plataformas en diferentes alturas
- [ ] Crear ruta clara desde inicio hasta objetivo
- [ ] Asegurar que las plataformas estén espaciadas apropiadamente para saltos
- [ ] Implementar plataformas de diferentes tamaños

### T4.3: Implementar detección de colisión con plataformas
- [ ] Crear función `checkPlatformCollision(character, platform)`
- [ ] Implementar detección AABB (Axis-Aligned Bounding Box)
- [ ] Detectar colisión desde arriba (personaje aterriza en plataforma)
- [ ] Detectar colisión desde abajo (personaje choca con techo de plataforma)
- [ ] Detectar colisión lateral (personaje choca con lado de plataforma)

### T4.4: Implementar física de plataformas
- [ ] Hacer que el personaje se detenga al aterrizar en plataforma
- [ ] Prevenir que el personaje caiga a través de plataformas
- [ ] Permitir que el personaje salte desde plataformas
- [ ] Manejar casos donde el personaje está entre dos plataformas

### T4.5: Renderizar plataformas
- [ ] Crear función `drawPlatforms()` para dibujar todas las plataformas
- [ ] Aplicar estilos visuales distintivos a las plataformas
- [ ] Asegurar que las plataformas sean claramente visibles

---

## Fase 5: Sistema de Obstáculos

### T5.1: Definir estructura de obstáculos
- [ ] Crear array `obstacles` para almacenar todos los obstáculos
- [ ] Definir objeto obstáculo con propiedades (x, y, width, height, type)
- [ ] Crear función `createObstacle(x, y, width, height, type)` para generar obstáculos

### T5.2: Implementar diferentes tipos de obstáculos
- [ ] Crear obstáculos estáticos (spikes, barreras)
- [ ] Implementar obstáculos móviles (plataformas que se mueven, objetos que caen)
- [ ] Añadir obstáculos con patrones de movimiento (patrullaje, oscilación)

### T5.3: Implementar detección de colisión con obstáculos
- [ ] Crear función `checkObstacleCollision(character, obstacle)`
- [ ] Implementar detección AABB para obstáculos
- [ ] Detectar colisión desde cualquier dirección

### T5.4: Implementar consecuencias de colisión con obstáculos
- [ ] Crear función `handleObstacleCollision()`
- [ ] Implementar sistema de daño (reducir vidas/salud)
- [ ] Implementar opción de reinicio de nivel al colisionar
- [ ] Añadir efecto visual/audio al colisionar

### T5.5: Renderizar obstáculos
- [ ] Crear función `drawObstacles()` para dibujar todos los obstáculos
- [ ] Aplicar estilos visuales distintivos y amenazantes
- [ ] Añadir animación a obstáculos móviles

---

## Fase 6: Sistema de Enemigos

### T6.1: Definir estructura de enemigos
- [ ] Crear array `enemies` para almacenar todos los enemigos
- [ ] Definir objeto enemigo con propiedades (x, y, width, height, velocityX, health, type)
- [ ] Crear función `createEnemy(x, y, type)` para generar enemigos

### T6.2: Implementar IA básica de enemigos
- [ ] Crear función `updateEnemyAI(enemy)` para actualizar comportamiento
- [ ] Implementar enemigos estáticos (que no se mueven)
- [ ] Implementar enemigos con patrullaje (movimiento de ida y vuelta)
- [ ] Implementar enemigos que persiguen al personaje (opcional, avanzado)

### T6.3: Implementar movimiento de enemigos
- [ ] Crear función `moveEnemy(enemy)` para actualizar posición
- [ ] Implementar detección de límites para enemigos patrulleros
- [ ] Añadir cambio de dirección cuando el enemigo alcanza límites
- [ ] Implementar colisión de enemigos con plataformas

### T6.4: Implementar detección de colisión con enemigos
- [ ] Crear función `checkEnemyCollision(character, enemy)`
- [ ] Detectar colisión desde arriba (personaje salta sobre enemigo)
- [ ] Detectar colisión desde otros lados (enemigo daña al personaje)

### T6.5: Implementar sistema de derrota de enemigos
- [ ] Crear función `defeatEnemy(enemy)` para eliminar enemigo
- [ ] Implementar mecanismo de derrota (saltar encima, ataque, etc.)
- [ ] Añadir feedback visual al derrotar enemigo (animación, partículas)
- [ ] Añadir feedback de audio al derrotar enemigo (opcional)
- [ ] Incrementar puntuación al derrotar enemigo

### T6.6: Renderizar enemigos
- [ ] Crear función `drawEnemies()` para dibujar todos los enemigos
- [ ] Aplicar estilos visuales distintivos
- [ ] Añadir animación de movimiento (opcional)

---

## Fase 7: Sistema de Nivel y Objetivo

### T7.1: Definir objetivo del nivel
- [ ] Crear objeto `goal` con propiedades (x, y, width, height)
- [ ] Posicionar el objetivo al final del nivel
- [ ] Asegurar que el objetivo sea claramente visible

### T7.2: Implementar detección de llegada al objetivo
- [ ] Crear función `checkGoalReached(character, goal)`
- [ ] Implementar detección de colisión con el objetivo
- [ ] Cambiar estado del juego a VICTORY cuando se alcanza el objetivo

### T7.3: Diseñar layout completo del nivel
- [ ] Posicionar punto de inicio del personaje
- [ ] Colocar plataformas en secuencia lógica
- [ ] Distribuir obstáculos estratégicamente
- [ ] Colocar enemigos en posiciones desafiantes
- [ ] Posicionar objetivo al final
- [ ] Asegurar progresión: inicio → plataformas → obstáculos → enemigos → objetivo

### T7.4: Renderizar objetivo
- [ ] Crear función `drawGoal()` para dibujar el objetivo
- [ ] Aplicar estilos visuales distintivos y atractivos
- [ ] Añadir efecto visual (brillo, animación) para destacar

---

## Fase 8: Sistema de Estados del Juego

### T8.1: Implementar máquina de estados
- [ ] Crear variable `gameState` con posibles valores (START, PLAYING, GAME_OVER, VICTORY)
- [ ] Crear función `setGameState(newState)` para cambiar estados
- [ ] Implementar lógica de transición entre estados

### T8.2: Implementar estado START
- [ ] Crear pantalla de inicio (opcional) o comenzar inmediatamente
- [ ] Mostrar instrucciones o mensaje de bienvenida
- [ ] Esperar input del usuario para comenzar

### T8.3: Implementar estado PLAYING
- [ ] Inicializar todos los elementos del juego
- [ ] Iniciar bucle del juego
- [ ] Activar controles del personaje
- [ ] Reproducir música de fondo

### T8.4: Implementar estado GAME_OVER
- [ ] Detectar condiciones de fin de juego (sin vidas, caída fuera de pantalla)
- [ ] Detener bucle del juego
- [ ] Mostrar mensaje de "Game Over"
- [ ] Mostrar puntuación final
- [ ] Ofrecer opción de reiniciar

### T8.5: Implementar estado VICTORY
- [ ] Detectar cuando se alcanza el objetivo
- [ ] Detener bucle del juego
- [ ] Mostrar mensaje de victoria
- [ ] Mostrar puntuación final
- [ ] Ofrecer opción de reiniciar

### T8.6: Implementar función de reinicio
- [ ] Crear función `resetGame()` para reiniciar el juego
- [ ] Restablecer posición del personaje
- [ ] Restablecer puntuación y vidas
- [ ] Reinicializar todos los elementos del juego
- [ ] Volver al estado START o PLAYING

---

## Fase 9: Sistema de UI y Feedback Visual

### T9.1: Crear sistema de puntuación
- [ ] Crear variable `score` para almacenar puntuación
- [ ] Crear función `updateScore(points)` para actualizar puntuación
- [ ] Mostrar puntuación en pantalla (elemento HTML o renderizado)
- [ ] Incrementar puntuación al derrotar enemigos
- [ ] Incrementar puntuación al alcanzar hitos (opcional)

### T9.2: Implementar sistema de vidas/salud
- [ ] Crear variable `lives` o `health` para almacenar vidas/salud
- [ ] Mostrar vidas/salud en pantalla
- [ ] Reducir vidas/salud al colisionar con obstáculos o enemigos
- [ ] Cambiar a estado GAME_OVER cuando vidas/salud llega a 0

### T9.3: Crear elementos de UI
- [ ] Crear contenedor de UI (score, lives, etc.)
- [ ] Estilizar elementos de UI con CSS
- [ ] Posicionar UI de forma no intrusiva
- [ ] Asegurar que UI sea visible pero no obstruya el juego

### T9.4: Implementar mensajes de estado
- [ ] Crear función para mostrar mensajes (Game Over, Victory, etc.)
- [ ] Estilizar mensajes con CSS
- [ ] Añadir animaciones a mensajes (fade in/out, slide)

---

## Fase 10: Sistema de Audio

### T10.1: Implementar carga de música de fondo
- [ ] Crear elemento `<audio>` o usar `Audio()` API de JavaScript
- [ ] Cargar música desde URL: https://fi.zophar.net/soundfiles/gameboy-advance-gsf/aladdin/30%20Unknown%20Song%201.mp3
- [ ] Implementar manejo de errores si el audio falla al cargar
- [ ] Añadir mensaje en consola si el audio no se puede cargar

### T10.2: Implementar reproducción de música
- [ ] Crear función `playBackgroundMusic()` para iniciar música
- [ ] Configurar música para que se reproduzca en loop
- [ ] Iniciar música automáticamente al comenzar el juego
- [ ] Asegurar que la música continúe durante el gameplay

### T10.3: Implementar controles de audio (opcional)
- [ ] Crear botón de mute/unmute
- [ ] Implementar función `toggleMute()` para silenciar/activar audio
- [ ] Guardar preferencia de audio (opcional, con localStorage)

### T10.4: Añadir efectos de sonido (opcional)
- [ ] Crear función para reproducir efectos de sonido
- [ ] Añadir sonido al saltar (opcional)
- [ ] Añadir sonido al derrotar enemigo (opcional)
- [ ] Añadir sonido al colisionar con obstáculo (opcional)
- [ ] Añadir sonido al alcanzar objetivo (opcional)

---

## Fase 11: Estilos y Diseño Visual

### T11.1: Estilizar área de juego
- [ ] Aplicar estilos CSS al contenedor del juego
- [ ] Definir colores de fondo
- [ ] Asegurar que el juego sea responsive (mínimo 800x600)
- [ ] Centrar el juego en la pantalla

### T11.2: Estilizar personaje
- [ ] Aplicar colores distintivos al personaje
- [ ] Añadir bordes o sombras para mejor visibilidad
- [ ] Asegurar contraste con el fondo

### T11.3: Estilizar plataformas
- [ ] Aplicar colores distintivos a las plataformas
- [ ] Añadir bordes o efectos visuales
- [ ] Asegurar que sean claramente visibles

### T11.4: Estilizar obstáculos
- [ ] Aplicar colores amenazantes/distintivos a los obstáculos
- [ ] Añadir efectos visuales (spikes, barreras, etc.)
- [ ] Asegurar que sean claramente identificables como peligrosos

### T11.5: Estilizar enemigos
- [ ] Aplicar colores distintivos a los enemigos
- [ ] Añadir efectos visuales para diferenciarlos
- [ ] Asegurar que sean claramente identificables

### T11.6: Estilizar objetivo
- [ ] Aplicar colores atractivos y distintivos al objetivo
- [ ] Añadir efectos visuales (brillo, animación, pulso)
- [ ] Asegurar que sea claramente visible como meta

### T11.7: Estilizar UI
- [ ] Aplicar estilos a elementos de UI (score, lives)
- [ ] Asegurar legibilidad y visibilidad
- [ ] Añadir efectos visuales sutiles

---

## Fase 12: Optimización y Manejo de Edge Cases

### T12.1: Optimizar rendimiento
- [ ] Optimizar bucle del juego para mantener 60 FPS
- [ ] Reducir cálculos innecesarios en cada frame
- [ ] Optimizar detección de colisiones
- [ ] Limpiar elementos no visibles del DOM

### T12.2: Manejar edge cases - Personaje fuera de pantalla
- [ ] Detectar cuando el personaje cae fuera del área de juego
- [ ] Implementar consecuencia (reducir vida, reiniciar nivel, game over)
- [ ] Prevenir que el personaje se salga por los lados

### T12.3: Manejar edge cases - Múltiples colisiones simultáneas
- [ ] Asegurar que las colisiones se manejen correctamente cuando hay múltiples objetos
- [ ] Priorizar colisiones (plataformas sobre enemigos, etc.)
- [ ] Prevenir bugs de colisión múltiple

### T12.4: Manejar edge cases - Audio
- [ ] Manejar fallo de carga de audio sin romper el juego
- [ ] Asegurar que el juego funcione sin audio
- [ ] Manejar políticas de autoplay de navegadores

### T12.5: Manejar edge cases - Input
- [ ] Prevenir que múltiples saltos se acumulen
- [ ] Manejar teclas presionadas cuando el juego está pausado
- [ ] Asegurar que los controles respondan correctamente

---

## Fase 13: Comentarios y Documentación

### T13.1: Añadir comentarios al código
- [ ] Comentar sección de inicialización del juego
- [ ] Comentar funciones de controles y movimiento del personaje
- [ ] Comentar funciones de física y detección de colisiones
- [ ] Comentar funciones de IA de enemigos
- [ ] Comentar funciones de gestión de estados del juego
- [ ] Comentar funciones de renderizado
- [ ] Comentar funciones de audio

### T13.2: Organizar código en secciones lógicas
- [ ] Separar código HTML en secciones claras
- [ ] Separar código CSS en secciones (game area, character, platforms, etc.)
- [ ] Separar código JavaScript en secciones lógicas con comentarios de sección
- [ ] Agrupar funciones relacionadas

### T13.3: Usar nombres descriptivos
- [ ] Revisar y mejorar nombres de variables para claridad
- [ ] Revisar y mejorar nombres de funciones para claridad
- [ ] Asegurar consistencia en convenciones de nombres

---

## Fase 14: Testing y Compatibilidad

### T14.1: Testing en Chrome
- [ ] Probar juego completo en Google Chrome
- [ ] Verificar que todos los controles funcionen
- [ ] Verificar que el audio funcione
- [ ] Verificar que no haya errores en consola
- [ ] Verificar rendimiento (60 FPS)

### T14.2: Testing en Firefox
- [ ] Probar juego completo en Mozilla Firefox
- [ ] Verificar compatibilidad de audio
- [ ] Verificar que todos los controles funcionen
- [ ] Verificar que no haya errores en consola

### T14.3: Testing en Safari
- [ ] Probar juego completo en Safari
- [ ] Verificar compatibilidad de audio
- [ ] Verificar que todos los controles funcionen
- [ ] Verificar que no haya errores en consola

### T14.4: Testing en Edge
- [ ] Probar juego completo en Microsoft Edge
- [ ] Verificar compatibilidad de audio
- [ ] Verificar que todos los controles funcionen
- [ ] Verificar que no haya errores en consola

### T14.5: Testing de gameplay
- [ ] Probar que el personaje puede saltar entre todas las plataformas
- [ ] Probar que los obstáculos funcionan correctamente
- [ ] Probar que los enemigos se pueden derrotar
- [ ] Probar que se puede alcanzar el objetivo
- [ ] Verificar que el juego es jugable para un principiante

### T14.6: Testing de casos límite
- [ ] Probar saltos en el borde de plataformas
- [ ] Probar colisiones rápidas múltiples
- [ ] Probar cuando el personaje cae fuera de pantalla
- [ ] Probar cuando el audio no carga
- [ ] Probar con diferentes tamaños de ventana

---

## Fase 15: Revisión Final

### T15.1: Verificar cumplimiento de requisitos
- [ ] Verificar que el juego corre desde index.html
- [ ] Verificar que todo está en un solo archivo HTML
- [ ] Verificar que usa solo HTML, CSS y JavaScript vanilla
- [ ] Verificar que el personaje salta entre plataformas
- [ ] Verificar que el personaje evita obstáculos
- [ ] Verificar que el personaje derrota enemigos
- [ ] Verificar que hay un nivel completo con objetivo
- [ ] Verificar que la música de fondo se reproduce

### T15.2: Revisión de código
- [ ] Revisar que el código está bien organizado
- [ ] Revisar que hay comentarios adecuados
- [ ] Revisar que los nombres son descriptivos
- [ ] Revisar que no hay código duplicado innecesario

### T15.3: Revisión visual
- [ ] Verificar que todos los elementos son claramente visibles
- [ ] Verificar que hay buen contraste de colores
- [ ] Verificar que el juego es visualmente atractivo
- [ ] Verificar que la UI es clara y no intrusiva

### T15.4: Preparación para entrega
- [ ] Verificar que el archivo index.html está completo
- [ ] Verificar que el juego se puede abrir directamente en navegador
- [ ] Verificar que no hay archivos externos necesarios
- [ ] Hacer prueba final completa del juego

---

## Resumen de Tareas

**Total de Fases**: 15  
**Total de Tareas**: ~120 tareas técnicas

### Prioridad de Implementación:
1. **Alta**: Fases 1-4 (Estructura base, renderizado, personaje, plataformas)
2. **Media**: Fases 5-8 (Obstáculos, enemigos, nivel, estados)
3. **Media-Alta**: Fases 9-11 (UI, audio, estilos)
4. **Baja**: Fases 12-15 (Optimización, testing, revisión)

### Orden Sugerido de Desarrollo:
1. Configurar estructura base y bucle del juego
2. Implementar personaje y controles básicos
3. Añadir plataformas y colisiones
4. Implementar obstáculos y enemigos
5. Crear nivel completo con objetivo
6. Añadir estados del juego y UI
7. Implementar audio
8. Estilizar y pulir
9. Optimizar y testear

