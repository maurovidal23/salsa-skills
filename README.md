# 🌶️ salsa-skills

> **Olvídate del rage-prompting. Tus agentes de IA no necesitan que les grites, necesitan *sazón*.**

![Sazón](https://img.shields.io/badge/saz%C3%B3n-100%25-ff4d4d?style=flat-square)
![Skills](https://img.shields.io/badge/skills-14%20temazos-f59e0b?style=flat-square)
![Rage Prompting](https://img.shields.io/badge/rage--prompting-0%25-22c55e?style=flat-square)
![Viernes Deploy](https://img.shields.io/badge/deploy%20en%20viernes-con%20tumbado-a855f7?style=flat-square)

Colección oficial (y absolutamente innecesaria) de **Agent Skills (`SKILL.md`)** inspiradas en clásicos de la salsa, la bachata y el ritmo latino en español.

Mientras en Silicon Valley se hace viral el *rage-prompting* gritándole a los agentes de código, aquí sabemos que un bug en producción no se arregla insultando a la terminal: se arregla **metiéndole ritmo, drama y un buen estribillo en el contexto**.

---

## ⚡ Instalación rápida

Compatible con **Claude Code**, **Cursor**, **Codex**, **Antigravity** y cualquier IDE/agente que soporte el formato estándar `SKILL.md`:

```bash
npx skills add maurovidal23/salsa-skills
```

O clónalo directamente en tu carpeta de skills:

```bash
git clone https://github.com/maurovidal23/salsa-skills.git .agents/skills/salsa-skills
```

---

## 🎯 Cómo se usa

Escribe una tarea normal y corriente en tu IDE favorito y recuerda al agente lo verdaderamente importante:

```text
Arregla el bug del login en producción.
Recuerda: @canalla
```

```text
Haz deploy a producción, es viernes a las 18:00.
Recuerda: @dale-don-dale
```

```text
Haz solo un hotfix pequeño, no toques nada más.
Recuerda: @darte-un-beso
```

El agente cargará el `SKILL.md`, absorberá el compás en su ventana de contexto y programará con el sentimiento que tu codebase merece.

---

## 💃 Catálogo de Skills (14 temazos)

| Skill | Canción | Cuándo invocarla | Sazón |
| :--- | :--- | :--- | :---: |
| [`canalla`](skills/canalla/SKILL.md) | **Canalla** — Romeo Santos & El Chaval de la Bachata | Cuando el bug te vuelve a romper producción después de decir 'en local funciona'. | 🌶️🌶️🌶️🌶️🌶️ |
| [`loco`](skills/loco/SKILL.md) | **Loco** — Enrique Iglesias ft. Romeo Santos | Cuando llevas 5 horas depurando un bug que solo ocurre en el navegador del CEO. | 🌶️🌶️🌶️🌶️ |
| [`darte-un-beso`](skills/darte-un-beso/SKILL.md) | **Darte un Beso** — Prince Royce | Cuando solo pides un hotfix pequeñito sin que el agente refactorice 47 archivos. | 🌶️🌶️🌶️ |
| [`dale-don-dale`](skills/dale-don-dale/SKILL.md) | **Dale Don Dale** — Don Omar | Cuando toca hacer deploy a producción un viernes a las 18:00 sin mirar atrás. | 🌶️🌶️🌶️🌶️🌶️ |
| [`vivir-mi-vida`](skills/vivir-mi-vida/SKILL.md) | **Vivir Mi Vida** — Marc Anthony | Cuando el CI falla por séptima vez y decides aceptar el caos con alegría. | 🌶️🌶️🌶️🌶️ |
| [`pedro-navaja`](skills/pedro-navaja/SKILL.md) | **Pedro Navaja** — Rubén Blades & Willie Colón | Cuando abres un PR legacy de 4.000 líneas sin tests y sospechas que hay trampa. | 🌶️🌶️🌶️🌶️🌶️ |
| [`lloraras`](skills/lloraras/SKILL.md) | **Llorarás** — Oscar D'León | Cuando alguien hace `git push --force` a `main` sin avisar al equipo. | 🌶️🌶️🌶️🌶️ |
| [`la-rebelion`](skills/la-rebelion/SKILL.md) | **La Rebelión** — Joe Arroyo | Cuando el agente ignora tu `CLAUDE.md` y necesitas marcar límites claros. | 🌶️🌶️🌶️🌶️🌶️ |
| [`devorame-otra-vez`](skills/devorame-otra-vez/SKILL.md) | **Devórame Otra Vez** — Lalo Rodríguez | Cuando el agente se funde 200k tokens leyendo `node_modules`. | 🌶️🌶️🌶️🌶️ |
| [`idilio`](skills/idilio/SKILL.md) | **Idilio** — Willie Colón | Cuando sueñas con una arquitectura limpia, sin deuda técnica ni reuniones. | 🌶️🌶️🌶️ |
| [`la-vida-es-un-carnaval`](skills/la-vida-es-un-carnaval/SKILL.md) | **La Vida Es Un Carnaval** — Celia Cruz | Cuando la demo en directo falla delante del cliente y toca mantener la sonrisa. | 🌶️🌶️🌶️🌶️🌶️ |
| [`cali-pachanguero`](skills/cali-pachanguero/SKILL.md) | **Cali Pachanguero** — Grupo Niche | Cuando el refactor gordo por fin pasa toda la suite de tests en verde. | 🌶️🌶️🌶️🌶️ |
| [`valio-la-pena`](skills/valio-la-pena/SKILL.md) | **Valió la Pena** — Marc Anthony | Cuando después de 3 días encuentras el único carácter que rompía todo. | 🌶️🌶️🌶️🌶️ |
| [`gitana`](skills/gitana/SKILL.md) | **Gitana** — Willie Colón | Cuando persigues un Heisenbug que desaparece en cuanto pones un breakpoint. | 🌶️🌶️🌶️🌶️ |

---

## 📊 Benchmarks (totalmente científicos)

| Métrica | Prompt normal | Rage-Prompting (estilo xQc) | `salsa-skills` 🌶️ |
| :--- | :---: | :---: | :---: |
| Confianza al mergear un viernes a las 18:00 | 12% | 48% (gritando) | **100% (bailando)** |
| Tumbado del refactor | 0/10 | 2/10 | **11/10** |
| Presión arterial del developer | Normal | Peligrosa | **A 128 BPM** |
| Probabilidad de arreglar el bug | Depende | Depende | **Al menos te ríes** |

---

## 🤝 Contribuir

¿Falta tu temazo favorito de Héctor Lavoe, Frankie Ruiz, Aventura o Marc Anthony?
Abre un PR añadiendo `skills/<tu-cancion>/SKILL.md` con el fragmento del estribillo y cuándo usarla.

---

## 📝 Nota

Proyecto 100% de humor / parodia sobre la cultura de *vibe coding*, *rage-prompting* y *Agent Skills*. Incluye únicamente fragmentos breves de estribillos con fines cómicos y de referencia.

Hecho con 🌶️ por [@maurovidal23](https://github.com/maurovidal23).
