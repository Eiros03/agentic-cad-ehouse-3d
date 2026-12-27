# agentic-cad-ehouse-3d
Multi-agent 3D parametric layout generator for industrial electrical rooms (E-Houses) with automated Python clash detection, AI engineering QA, and interactive Three.js assembly.

# ⚡ Agentic CAD: Multi-Agent 3D Electrical Room (E-House) Designer

Sistema **Multi-Agente de diseño paramétrico 3D** para Salas Eléctricas industriales (E-Houses). A partir de requerimientos en lenguaje natural, un agente de IA propone el layout completo en 3D, un motor determinista en Python ejecuta validación geométrica (*clash detection*) y un segundo agente de IA audita el criterio de ingeniería antes de renderizar el montaje animado en el navegador.

## 🧠 Arquitectura del Sistema

```text
Requerimiento (Texto)
        │
        ▼
[Agente 1: Diseñador CAD (Gemini + Pydantic)] ──► Layout 3D en JSON estricto
        │
        ▼
[Capa A: Motor QA Determinista (Python)] ──► Valida límites del Skid y Clash Detection
        │ (Si falla, devuelve errores al Agente 1)
        ▼
[Capa B: Agente 2: Inspector Senior (Gemini)] ──► Audita pasillos, HVAC, doble fila y accesos
        │ (Si aprueba)
        ▼
[Visor Interactivo 3D (Three.js / WebGL)] ──► Montaje animado en 6 fases + Simulación térmica HVAC
