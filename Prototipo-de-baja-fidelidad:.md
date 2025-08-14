## Prototipo de Baja Fidelidad – "Alarma Activa"

El prototipo de baja fidelidad fue creado en papel y digitalizado para representar la estructura y funcionalidad base de la aplicación **"Alarma Activa"** antes de su desarrollo.  
Este prototipo permite validar el flujo principal y la interacción del usuario sin invertir tiempo en el diseño visual final.

---

### 1. Pantallas Incluidas
1. **Pantalla de Inicio**
   - Lista de alarmas activas e inactivas.
   - Botón **"Agregar Alarma"** (+).
   - Indicador rápido de tipo de reto asignado (Foto-Reto, Movi-Reto, Ubi-Reto).

2. **Configuración de Nueva Alarma**
   - Selector de hora y días de repetición.
   - Selección de tipo de reto:
     - 📸 Foto-Reto.
     - 🚶 Movi-Reto.
     - 📍 Ubi-Reto.
     - 🎤 Comando de Voz.
   - Botón **Guardar**.

3. **Pantalla de Reto Activo**
   - Muestra instrucciones del reto asignado.
   - Ejemplo: *"Toma una foto de tu cafetera para apagar la alarma"*.
   - Botón **Enviar Foto** o **Validar**.

4. **Pantalla de Estadísticas**
   - Gráficos simples con:
     - Tiempo promedio para desactivar la alarma.
     - Porcentaje de cumplimiento de retos.
     - Alarmas más utilizadas.

---

### 2. Flujo de Usuario (User Flow)
```mermaid
flowchart TD
    A[Inicio] --> B[Agregar Alarma]
    B --> C[Configurar Hora y Días]
    C --> D[Seleccionar Tipo de Reto]
    D --> E[Guardar Alarma]
    E --> F[Alarma Activa]
    F --> G[Usuario Realiza Reto]
    G --> H[Alarma Desactivada]
    H --> I[Registro en Estadísticas]
