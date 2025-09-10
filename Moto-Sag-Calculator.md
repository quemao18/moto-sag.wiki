# 🏍️ Moto Sag Calculator – Wiki

## 📌 Descripción General
Esta PWA permite calcular el **sag estático** y el **sag dinámico** de una motocicleta, ayudando a ajustar la suspensión para un rendimiento óptimo. Ideal para riders que buscan precisión en terrenos variables o durante mantenimiento técnico.

---

## 🚀 Características Principales
- Cálculo automático de sag estático y dinámico
- Soporte para múltiples perfiles de motocicleta
- Guardado local de configuraciones (offline-first)
- Interfaz responsiva y optimizada para dispositivos móviles
- Validación de entrada y sugerencias de ajuste

---

## 📐 Fórmulas Utilizadas


> Las unidades se manejan en milímetros (mm) por defecto. Se puede configurar para pulgadas (in).

---

## 🧪 Flujo de Uso

1. Selecciona o crea un perfil de motocicleta
2. Ingresa las medidas:
   - Altura sin carga
   - Altura con piloto
3. La app calcula automáticamente:
   - Sag estático
   - Sag dinámico
   - Porcentaje de recorrido utilizado
4. Se muestran recomendaciones de ajuste si los valores están fuera del rango óptimo

---

## ⚙️ Configuración Técnica

| Elemento         | Detalle                                   |
|------------------|-------------------------------------------|
| Framework        | Angular + TypeScript                      |
| PWA              | `ngsw` con caché dinámico                 |
| UI               | Material                                  |
| Hosting          | Firebase                                  |

---

## 📊 Rangos Recomendados

| Tipo de moto     | Sag Estático | Sag Dinámico |
|------------------|--------------|--------------|
| Enduro           | 30–40 mm     | 100–110 mm   |
| Motocross        | 25–30 mm     | 95–105 mm    |
| Trail            | 35–40 mm     | 105–115 mm   |

---

## 🛡️ Validaciones y Guardas

- Prevención de inputs negativos o irreales
- Alertas si el sag excede el 35% del recorrido total
- Modo diagnóstico para comparar múltiples configuraciones

---

## 📚 Roadmap Futuro

- 🔧 Integración con sensores Bluetooth para lectura automática
- 📈 Exportación de datos en CSV para análisis
- 🧠 Modo experto con simulación de comportamiento dinámico
