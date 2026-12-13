# Sistemas de Información — Práctica 2: Cuadro de mando de seguridad

> 🎓 Grado en Ingeniería de la Ciberseguridad (URJC) · Asignatura: **Sistemas de Información**

Aplicación web en **Flask** que funciona como cuadro de mando (CMI) de seguridad a partir de alertas y dispositivos de red.

**Funcionalidades:**
- Registro e inicio de sesión de usuarios (contraseñas con hash)
- Top de IPs más problemáticas, dispositivos y dispositivos más peligrosos, con gráficas
- Últimas vulnerabilidades (CVE) publicadas, consultadas desde la API de CIRCL
- Clasificación de dispositivos peligrosos con **Machine Learning** (regresión lineal, árbol de decisión y Random Forest)

**Tecnologías:** Python · Flask · SQLite · Pandas · Scikit-learn · Matplotlib

```bash
pip install flask pandas scikit-learn matplotlib graphviz requests
python main.py
```
