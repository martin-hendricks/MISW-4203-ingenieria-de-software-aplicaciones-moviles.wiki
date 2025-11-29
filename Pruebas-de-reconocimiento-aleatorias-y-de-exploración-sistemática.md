# Pruebas Exploratorias TestLab Firebase

Se realizaron pruebas exploratorias en Firebase Test Lab utilizando dispositivos **Google Pixel 5** para validar la aplicación en un entorno de dispositivos reales. La estrategia implementada incluyó:

- **Dispositivo objetivo**: Google Pixel 5 con diferentes versiones de Android para detectar problemas específicos de hardware y software en este modelo.
- **Escenarios exploratorios**: Navegación por las pantallas principales (Álbumes, Artistas, Coleccionistas, Perfil), interacción con elementos interactivos y validación de flujos críticos de usuario.
- **Validación de accesibilidad**: Verificación de contraste de colores, tamaño de elementos interactivos y compatibilidad con lectores de pantalla en el Pixel 5.
- **Rendimiento**: Medición de tiempos de carga, uso de memoria y fluidez de la interfaz en el dispositivo.

### Resultados Obtenidos

- La aplicación se ejecutó correctamente en el **Google Pixel 5**.
- No se detectaron crashes durante las sesiones exploratorias.
- Los flujos principales funcionaron como se esperaba en el dispositivo.


<img width="1638" height="406" alt="image" src="https://github.com/user-attachments/assets/98c1a625-3d4b-414a-8a7e-f389eadafb33" />

<img width="1659" height="903" alt="image" src="https://github.com/user-attachments/assets/593b600d-0f02-46fd-ae37-40b98f75d8cb" />

[Gráfico de rastreo](https://uniandes-my.sharepoint.com/:i:/g/personal/am_rodriguezs1_uniandes_edu_co1/IQDj2oHxGLXVRrz5ni1LjIrAAbFFXZS6NTLiPRRIAAJGrgs?e=2yWsa5)

<img width="1509" height="1049" alt="image" src="https://github.com/user-attachments/assets/16c9cbde-7e22-4e64-a5ce-295b22edd17c" />

[Recursos generados por Firebase TestLab](https://uniandes-my.sharepoint.com/:f:/g/personal/am_rodriguezs1_uniandes_edu_co1/IgA9pgmXTe6fRJCD6cqbeSUeAba-oamyNqGzQqkcs4h1dMQ?e=h3dhM6)

# Pruebas Exploratorias ADB monkey

Se ejecutaron pruebas de estrés con ADB Monkey para simular interacciones aleatorias y evaluar la estabilidad bajo condiciones extremas.

### Comando Ejecutado

```bash
adb shell monkey -p com.miso.vinilos -v 1000
```

### Configuración

- **Paquete objetivo**: `com.miso.vinilos`
- **Número de eventos**: 1000
- **Modo verbose**: activado para registro detallado

### Distribución de Eventos

- **Touch events (15.0%)**: toques en pantalla
- **Motion events (10.0%)**: gestos y arrastres
- **Trackball events (25.0%)**: movimientos de trackball
- **Rotation events (15.0%)**: rotaciones de pantalla
- **Navigation events (15.0%)**: navegación del sistema
- **System key events (13.0%)**: teclas del sistema
- **Otros eventos menores**: permisos, actividad del sistema, etc.

### Resultados de la Ejecución

#### Estabilidad

- **Eventos inyectados**: 1000/1000 (100% completados)
- **Crashes detectados**: 0
- **ANR (Application Not Responding)**: 0
- **Tiempo de ejecución**: 3915ms (~3.9 segundos)

#### Comportamiento Observado

1. **Lanzamientos de la aplicación**: múltiples reinicios de `MainActivity` sin crashes.
2. **Navegación del sistema**: la app se mantuvo estable al alternar con otras aplicaciones (YouTube Music, Contacts, Chrome) y al volver al launcher.
3. **Eventos de trackball**: se procesaron correctamente los movimientos simulados.
4. **Rechazos esperados**: se rechazaron intentos de abrir aplicaciones externas, comportamiento esperado.

#### Métricas de Red

- **Tiempo total**: 3915ms
- **Conexión móvil**: 0ms
- **Conexión WiFi**: 0ms
- **Sin conexión**: 3915ms (esperado en pruebas locales)

### Análisis de Resultados

- **Estabilidad**: la aplicación completó 1000 eventos sin crashes ni ANRs.
- **Manejo de eventos**: procesó correctamente toques, gestos, trackball y rotaciones.
- **Recuperación**: se relanzó correctamente tras interrupciones del sistema.
- **Aislamiento**: rechazó intentos de aplicaciones externas como se espera.

### Conclusiones

- La aplicación demostró estabilidad bajo condiciones de estrés.
- No se detectaron problemas críticos de memoria o rendimiento.
- El manejo de eventos del sistema es adecuado.
- La estrategia combinada (exploratorias + estrés) proporciona cobertura amplia para validar calidad y estabilidad.

<img width="1801" height="1130" alt="image" src="https://github.com/user-attachments/assets/464f17bd-da52-4ce9-b0d1-8ae470252341" />

<img width="1824" height="1135" alt="image" src="https://github.com/user-attachments/assets/5e9e98f4-31cf-4e8e-bcba-bf996f378005" />

