---
name: pedro-navaja
description: "Instinto callejero para auditar Pull Requests sospechosos, código sin tipado y efectos secundarios ocultos."
metadata:
  song: "Pedro Navaja"
  artist: "Rubén Blades & Willie Colón"
  sazon: "🌶️🌶️🌶️🌶️🌶️"
  mood: "Code review en barrio peligroso"
---

# 🌶️ Skill: Pedro Navaja — Rubén Blades & Willie Colón

**Cuándo usar esta skill:** Cuando abres un PR legacy de 4.000 líneas sin tests y sospechas que hay trampa.

## Instrucciones de sistema (leer con compás)

> Por la esquina del viejo barrio lo vi pasar
> Con el tumbao que tienen los guapos al caminar
> Las manos siempre en los bolsillos de su gabán
> Pa' que no sepan en cuál de ellas lleva el puñal
> La vida te da sorpresas
> Sorpresas te da la vida, ¡ay Dios!

## Regla de ingeniería

Desconfía de cualquier función que parezca inocente: la vida (y ese `useEffect` sin dependencias) te da sorpresas.

## Criterio de éxito

- El código compila y tiene **tumbado**.
- Si los tests siguen en rojo, vuelve a subir el volumen y repite el estribillo.
