# 💧 Calculadora Líquidos IV - Dengue OPS

Herramienta web para calcular líquidos IV y bolos de rescate en pacientes con dengue, basada en los algoritmos oficiales de la OPS (Junio 2020).

## 🚀 Acceso rápido
[Abrir calculadora](https://tu-usuario.github.io/Calculadora-Liquidos-IV/)

## 📋 Características principales

### Calculadora de Líquidos IV
- **Cálculo automático** de volumen total basado en peso y velocidad
- **Conversión a gotas/minuto** según tipo de goteo (normogotero, macrogotero, microgotero)
- **Cálculo en ml/h** para bombas de infusión
- **Límites de seguridad** inteligentes según peso y superficie corporal
- **Alerta automática** si velocidad ≥20 ml/kg/h
- **Cálculo de frascos** necesarios (500ml)
- **Guía de velocidades** comunes incorporada

### Calculadora de Bolos de Rescate
- Sección colapsable para bolos de emergencia
- Cálculo rápido de goteo para administración rápida
- Configuración típica: 10-20 ml/kg en 15-30 minutos
- Indicaciones clínicas incorporadas

## 🎨 Características técnicas

- **PWA (Progressive Web App):** Funciona offline después de la primera carga
- **Responsive:** Diseño adaptable para móviles y tablets
- **Instalable:** Se puede instalar en dispositivos móviles
- **Sin dependencias:** No requiere frameworks externos
- **Ligero:** Archivo único HTML con CSS y JS integrados (< 15 KB)

## 📦 Instalación y despliegue

### Opción 1: GitHub Pages (Recomendado)

1. **Crear repositorio en GitHub:**
   ```bash
   mkdir Calculadora-Liquidos-IV
   cd Calculadora-Liquidos-IV
   ```

2. **Copiar archivos del proyecto:**
   - `index.html`
   - `sw.js`
   - `manifest.json`
   - `README.md`

3. **Crear iconos (opcional):**
   - `icon-192.png` (192x192 px)
   - `icon-512.png` (512x512 px)
   - Usa herramientas como Canva
   - Temática: gota de agua 💧, cruz médica ➕, colores azul/cyan

4. **Subir a GitHub:**
   ```bash
   git init
   git add .
   git commit -m "Initial commit - Calculadora Líquidos IV"
   git branch -M main
   git remote add origin https://github.com/tu-usuario/Calculadora-Liquidos-IV.git
   git push -u origin main
   ```

5. **Activar GitHub Pages:**
   - Settings → Pages
   - Source: Deploy from a branch
   - Branch: `main` → `/ (root)`
   - Save
   - Tu app estará en: `https://tu-usuario.github.io/Calculadora-Liquidos-IV/`

### Opción 2: Servidor local para pruebas

```bash
# Con Python 3
python -m http.server 8000

# Luego abre: http://localhost:8000
```

## 💡 Guía de uso

### Calculadora de Líquidos IV

1. **Ingresa datos del paciente:**
   - Peso (kg) - **Obligatorio**
   - Talla (cm) - Opcional, mejora precisión con límites por superficie corporal

2. **Configura la infusión:**
   - Velocidad (ml/kg/h) - Máximo 19.9
   - Duración (horas) - Tiempo que durará la infusión
   - Tipo de goteo - Normogotero (20), Macrogotero (10) o Microgotero (60)

3. **Obtén el resultado:**
   - Volumen total a administrar
   - Gotas por minuto
   - ml/h para bomba de infusión
   - Número de frascos necesarios

### Guía de velocidades OPS para Dengue incorporada:

**Dengue con signos de alarma (sin comorbilidad):**
- Carga inicial: 10 ml/kg/h × 1 hora
- Reducción 1: 5-7 ml/kg/h × 2-4 horas
- Reducción 2: 3-5 ml/kg/h × 2-4 horas
- Mantenimiento: 2-4 ml/kg/h × 24-48 horas

**Dengue con signos de alarma + comorbilidad/adulto mayor:**
- Carga inicial: 5 ml/kg/h × 1 hora
- Reducción 1: 4 ml/kg/h × 2-4 horas
- Reducción 2: 3 ml/kg/h × 2-4 horas
- Mantenimiento: 2 ml/kg/h × 2-4 horas

**Dengue grave (shock):**
- Bolo: 20 ml/kg en 15-30 minutos
- Post-bolo: 10 ml/kg/h × 1-2 horas
- Reducir progresivamente: 5-7 → 3-5 → 2-4 ml/kg/h

### Calculadora de Bolos

1. **Clic en "Calculadora Bolo de Rescate"** para expandir

2. **Configura el bolo:**
   - Volumen (ml/kg) - Típico: 10-20
   - Tiempo (minutos) - Típico: 15-30

3. **Indicaciones típicas incorporadas:**
   - Shock hipovolémico: 20 ml/kg en 15-20 min
   - Dengue con signos de shock: 10-20 ml/kg en 15-30 min
   - Deshidratación severa: 10-20 ml/kg en 30-60 min

## 🔧 Límites de seguridad automáticos

- **Peso <40 kg:** Sin límite artificial
- **Peso 40-70 kg:** Máximo 2500 ml/4h (proporcional según duración)
- **Peso >70 kg:** Máximo 3000 ml/4h (proporcional según duración)
- **Si hay talla:** Límite por superficie corporal: 2000 ml/m²/24h

Si se excede el límite → Aparece advertencia amarilla

## 📱 Uso como PWA

### En dispositivos móviles:

**Android Chrome:**
- Menú (⋮) → "Añadir a pantalla de inicio"

**iOS Safari:**
- Botón compartir (📤) → "Añadir a pantalla de inicio"

La app funcionará incluso sin conexión después de la primera carga.

## ⚠️ Consideraciones médicas

### Uso apropiado:
- Herramienta de **apoyo al cálculo clínico**
- No reemplaza el juicio médico
- Los cálculos son **orientativos**
- Ajustar según condición clínica del paciente
- Validar con protocolos institucionales

### Limitaciones:
- No incluye criterios de diagnóstico
- No sustituye monitoreo continuo
- Requiere interpretación médica
- Los límites son referenciales

## 🐛 Solución de problemas

**La app no funciona offline:**
- Recarga con Ctrl+F5
- Verifica que `sw.js` esté presente

**No se instala como PWA:**
- Verifica usar HTTPS (GitHub Pages lo usa automáticamente)
- Localhost también funciona para pruebas

## 🎯 Casos de uso

### Ejemplo 1: Paciente adulto - Reposición moderada
- Peso: 70 kg
- Velocidad: 7 ml/kg/h
- Duración: 6 horas
- **Resultado:** 2940 ml en 6h = 98 gotas/min (normogotero)

### Ejemplo 2: Paciente pediátrico - Mantenimiento
- Peso: 20 kg
- Velocidad: 2 ml/kg/h
- Duración: 8 horas
- **Resultado:** 320 ml en 8h = 10.7 gotas/min (normogotero)

### Ejemplo 3: Bolo de rescate
- Peso: 65 kg
- Volumen: 10 ml/kg
- Tiempo: 20 minutos
- **Resultado:** 650 ml en 20 min = 325 gotas/min (normogotero)

## 📚 Referencias

- [OPS - Algoritmos para el Manejo Clínico de Casos de Dengue (Junio 2020)](https://iris.paho.org/handle/10665.2/52402)
- [OPS - Dengue: Guías para la atención de enfermos en la Región de las Américas (2ª edición)](https://iris.paho.org/handle/10665.2/28232)

Esta calculadora implementa los algoritmos oficiales de la OPS para:
- **Grupo B2:** Dengue con signos de alarma
- **Grupo C:** Dengue grave (shock hipovolémico)

## 👨‍⚕️ Desarrollado para

- Estudiantes de Medicina en práctica preprofesional
- Médicos generales y de emergencia
- Personal de enfermería
- Servicios de urgencias y hospitalización

## 📄 Licencia

Uso libre para fines educativos y asistenciales.

## 🤝 Contribuciones

Mejoras o sugerencias son bienvenidas:
1. Fork del proyecto
2. Crea una rama (`git checkout -b feature/Mejora`)
3. Commit cambios (`git commit -m 'Agregar mejora'`)
4. Push (`git push origin feature/Mejora`)
5. Abre un Pull Request

---

**⚠️ Disclaimer:** Herramienta de apoyo clínico. El manejo definitivo debe basarse en evaluación individual del paciente y protocolos institucionales.

**Desarrollado con ❤️ para facilitar la práctica clínica**
