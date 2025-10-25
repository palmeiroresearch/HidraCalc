# 📖 Instrucciones de Uso - Calculadora Líquidos IV

## 🎯 Descripción general

Calculadora simplificada con 2 módulos:

1. **Calculadora de Líquidos IV** - Para infusiones continuas
2. **Calculadora de Bolos** - Para administración rápida

---

## 💧 Módulo 1: Calculadora de Líquidos IV

### Paso 1: Datos del paciente
- **Peso (kg)** - OBLIGATORIO
- **Talla (cm)** - OPCIONAL (mejora precisión de límites)

### Paso 2: Parámetros de infusión
- **Velocidad (ml/kg/h)** - Máximo 19.9 ml/kg/h
- **Duración (horas)** - Tiempo que durará la infusión
- **Tipo de goteo:**
  - Normogotero (20 gotas/ml) - **Más común**
  - Macrogotero (10 gotas/ml)
  - Microgotero (60 gotas/ml) - Pediátricos

### Resultado obtenido:
```
NaCl 0.9% (o solución indicada)
Administrar 1500 ml a durar 4 horas
a razón de 125 gotas/min (normogotero)
o 375 ml/h en bomba de infusión

Frascos necesarios: 3 × 500ml
Cálculo: 5 ml/kg/h × 75 kg × 4 h = 1500 ml
```

### Guía de velocidades OPS para Dengue incorporada:

| Clasificación | Velocidad |
|--------------|-----------|
| **Dengue con signos de alarma (sin comorbilidad)** | |
| Carga inicial | 10 ml/kg/h × 1h |
| Reducción 1 | 5-7 ml/kg/h × 2-4h |
| Reducción 2 | 3-5 ml/kg/h × 2-4h |
| Mantenimiento | 2-4 ml/kg/h × 24-48h |
| **Dengue con signos de alarma + comorbilidad/adulto mayor** | |
| Carga inicial | 5 ml/kg/h × 1h |
| Reducción 1 | 4 ml/kg/h × 2-4h |
| Reducción 2 | 3 ml/kg/h × 2-4h |
| Mantenimiento | 2 ml/kg/h × 2-4h |
| **Dengue grave (shock)** | |
| Bolo | 20 ml/kg en 15-30 min |
| Post-bolo | 10 ml/kg/h × 1-2h |
| Reducción progresiva | 5-7 → 3-5 → 2-4 ml/kg/h |

### Límites de seguridad automáticos:

La calculadora aplica límites según el peso del paciente:

- **Peso <40 kg:** Sin límite artificial
- **Peso 40-70 kg:** Máximo 2500 ml/4h (proporcional)
- **Peso >70 kg:** Máximo 3000 ml/4h (proporcional)
- **Con talla:** 2000 ml/m²/24h

Si excedes el límite → **Advertencia amarilla**

### Alerta de velocidad excesiva:

Si ingresas velocidad ≥20 ml/kg/h:
- Aparece **error rojo**
- Se limita automáticamente a 19.9
- Sugiere usar calculadora de bolos

---

## 💉 Módulo 2: Calculadora de Bolos

### Activación:
Clic en: **"▶ Calculadora Bolo de Rescate"**

### Parámetros:
- **Volumen (ml/kg)** - Típicamente 10-20
- **Tiempo (minutos)** - Típicamente 15-30

### Resultado:
```
Bolo de rescate:
NaCl 0.9%
Administrar 650 ml en 20 minutos
a razón de 325 gotas/min (normogotero)
o 1950 ml/h en bomba de infusión

Frascos necesarios: 2 × 500ml
```

### Indicaciones típicas incorporadas:

| Indicación | Configuración |
|-----------|--------------|
| Shock hipovolémico | 20 ml/kg en 15-20 min |
| Dengue con shock | 10-20 ml/kg en 15-30 min |
| Deshidratación severa | 10-20 ml/kg en 30-60 min |

**Importante:** Reevaluar después de cada bolo

---

## 💡 Flujo de trabajo recomendado

### Paciente nuevo - Infusión continua:

1. Ingresar **peso** del paciente
2. Determinar **velocidad** según condición clínica (ver guía)
3. Establecer **duración** de la infusión
4. Seleccionar **tipo de goteo** disponible
5. Revisar cálculo y número de frascos
6. Transcribir indicación

### Paciente que requiere bolo:

1. Ingresar **peso** del paciente
2. Expandir **calculadora de bolos**
3. Configurar **volumen** (ml/kg)
4. Establecer **tiempo** de administración
5. Revisar goteo o ml/h
6. Administrar y reevaluar

---

## 📊 Ejemplos prácticos

### Ejemplo 1: Dengue con signos de alarma - Carga inicial
**Paciente:** 70 kg, dolor abdominal intenso, vómitos persistentes

**Configuración:**
- Peso: 70 kg
- Velocidad: 10 ml/kg/h (carga inicial OPS)
- Duración: 1 hora
- Goteo: Normogotero

**Resultado:**
- Volumen: 700 ml en 1h
- Goteo: 233 gotas/min
- Frascos: 2 × 500ml

### Ejemplo 2: Dengue con signos de alarma - Primera reducción
**Paciente:** 25 kg, niño con acumulación de líquidos

**Configuración:**
- Peso: 25 kg
- Velocidad: 6 ml/kg/h (reducción 1: 5-7 ml/kg/h)
- Duración: 3 horas
- Goteo: Microgotero

**Resultado:**
- Volumen: 450 ml en 3h
- Goteo: 150 gotas/min (microgoteo)
- Frascos: 1 × 500ml

### Ejemplo 3: Dengue grave - Bolo de rescate
**Paciente:** 65 kg, shock hipovolémico por dengue

**Configuración:**
- Peso: 65 kg
- Volumen: 20 ml/kg
- Tiempo: 20 minutos

**Resultado:**
- Volumen: 1300 ml en 20 min
- Goteo: 650 gotas/min
- ml/h: 3900 ml/h

### Ejemplo 4: Adulto mayor con comorbilidad - Carga conservadora
**Paciente:** 75 kg, diabético, dengue con signos de alarma

**Configuración:**
- Peso: 75 kg
- Velocidad: 5 ml/kg/h (carga para comorbilidad)
- Duración: 1 hora

**Resultado:**
- Volumen: 375 ml en 1h
- Goteo: 125 gotas/min
- Frascos: 1 × 500ml

---

## ⚠️ Advertencias importantes

### Cuándo NO usar infusión continua:
- Shock establecido → Usar bolos
- Hipotensión severa → Usar bolos
- Necesidad de reanimación → Usar bolos

### Signos que indican usar bolos en lugar de infusión:
- Hipotensión sostenida
- Taquicardia persistente
- Llenado capilar >3 seg
- Oliguria marcada
- Alteración del estado mental
- Perfusión periférica pobre

### Vigilar sobrecarga hídrica:
- Disnea de nueva aparición
- Crepitantes pulmonares
- Ingurgitación yugular
- Edema periférico progresivo
- Hepatomegalia creciente

**Si hay sobrecarga:** Disminuir velocidad o suspender líquidos

---

## 📱 Funciones adicionales

### Modo Offline:
- Funciona sin internet después de primera carga
- Indicador en esquina superior derecha:
  - **Verde oculto** = Online
  - **Naranja visible** = Offline

### Instalación como App:
- **Android:** Menú → "Añadir a pantalla de inicio"
- **iOS:** Compartir → "Añadir a pantalla de inicio"
- Funciona como app nativa

### Diseño Responsive:
- Se adapta automáticamente a móviles
- Inputs grandes para facilitar uso en guardia
- Botones táctiles optimizados

---

## 🔄 Casos de uso específicos

### Caso 1: Guardia nocturna - Paciente con vómitos
**Situación:** Paciente 68 kg, deshidratación moderada por gastroenteritis

**Acción:**
- Velocidad: 7 ml/kg/h (reposición moderada)
- Duración: 6 horas
- **Resultado:** 2856 ml = 95 gotas/min

### Caso 2: Postoperatorio - Ayuno prolongado
**Situación:** Paciente 55 kg, cirugía abdominal, ayuno de 8h

**Acción:**
- Velocidad: 2 ml/kg/h (mantenimiento)
- Duración: 8 horas
- **Resultado:** 880 ml = 29 gotas/min

### Caso 3: Emergencia - Hipotensión
**Situación:** Paciente 70 kg, TA 80/50

**Acción:**
- Usar BOLOS: 10 ml/kg en 15 min
- **Resultado:** 700 ml en 15 min = 467 gotas/min
- Reevaluar TA después del bolo

### Caso 4: Pediátrico - Dengue sin shock
**Situación:** Niño 30 kg, dengue sin signos de alarma

**Acción:**
- Velocidad: 5 ml/kg/h (reposición leve)
- Duración: 4 horas
- **Resultado:** 600 ml = 50 gotas/min

---

## 🎓 Tips para estudiantes

### Conceptos clave:
1. **ml/kg/h** = Velocidad estandarizada por peso
2. **Goteo** = Forma práctica sin bomba de infusión
3. **Límites** = Prevenir sobrecarga hídrica
4. **Bolos** = Para situaciones que requieren respuesta rápida

### Errores comunes a evitar:
- ❌ Usar velocidades muy altas sin considerar bolos
- ❌ No vigilar límites de volumen
- ❌ Olvidar reevaluar después de bolos
- ❌ No considerar tipo de goteo disponible
- ❌ Exceder velocidad sin supervisión

### Buenas prácticas:
- ✅ Empezar con velocidades conservadoras
- ✅ Reevaluar cada 2-4 horas
- ✅ Vigilar balance de líquidos
- ✅ Documentar cambios en velocidad
- ✅ Usar bolos cuando sea apropiado

---

## 🔧 Conversiones útiles

### Goteo a ml/h:
```
ml/h = (gotas/min × 60) / gotas_por_ml

Ejemplo normogotero (20 gotas/ml):
100 gotas/min = (100 × 60) / 20 = 300 ml/h
```

### ml/h a Goteo:
```
gotas/min = (ml/h × gotas_por_ml) / 60

Ejemplo normogotero (20 gotas/ml):
300 ml/h = (300 × 20) / 60 = 100 gotas/min
```

---

## ✅ Checklist antes de indicar

Antes de transcribir la indicación, verificar:

- [ ] Peso del paciente correcto
- [ ] Velocidad apropiada para la condición
- [ ] Duración definida claramente
- [ ] Tipo de goteo disponible en sala
- [ ] Número de frascos suficiente
- [ ] Límites de seguridad respetados
- [ ] Plan de reevaluación establecido

---

**¡Éxito en tu práctica clínica! 💉**

*Herramienta diseñada para estudiantes y profesionales de la salud*  
*Siempre validar con protocolos institucionales*
