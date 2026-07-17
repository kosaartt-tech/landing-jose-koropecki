---
name: atelier-surgical-workflow
description: Aplica un flujo de trabajo quirúrgico para auditar, planificar, implementar y validar cambios de software con alcance estricto. Usar al modificar código, corregir errores, agregar funciones o cerrar bloques. No usar para conversación conceptual sin cambios en repositorio.
---

# Atelier Surgical Workflow

## Objetivo

Reducir regresiones, deuda técnica, cambios fuera de alcance y cierres falsos.

## Flujo obligatorio

1. **Auditar**
   - Leer `AGENTS.md`, memoria vigente y bloque actual.
   - Revisar `git status --short` y commits recientes.
   - Inspeccionar solo los archivos relevantes.
   - Identificar errores previos que puedan contaminar la validación.

2. **Delimitar**
   - Definir objetivo único.
   - Enumerar alcance permitido y fuera de alcance.
   - Identificar archivos probables.
   - Clasificar riesgo: bajo, medio, alto o crítico.

3. **Planificar**
   - Proponer la mínima intervención suficiente.
   - Explicar riesgos, dependencias y rollback.
   - No modificar todavía cuando la tarea sea ambigua, amplia o de riesgo alto.

4. **Implementar**
   - Hacer cambios pequeños, localizados y reversibles.
   - No refactorizar por conveniencia.
   - No corregir problemas ajenos salvo que bloqueen directamente la tarea.
   - No agregar dependencias sin aprobación.
   - No desplegar, commitear, pushear o migrar sin solicitud explícita.

5. **Validar**
   - Ejecutar únicamente comandos existentes o claramente justificados.
   - Priorizar pruebas directamente relacionadas con el cambio.
   - Incluir pruebas negativas cuando haya permisos, validación o seguridad.
   - Revisar el diff final.

6. **Informar**
   - Objetivo.
   - Archivos modificados.
   - Comandos ejecutados.
   - Resultados `PASS`, `FAIL`, `BLOCKED` o `NOT RUN`.
   - Riesgos pendientes.
   - Próximo paso recomendado.

## Condiciones de detención

Detenerse antes de implementar o continuar cuando:

- el alcance sea contradictorio;
- aparezcan cambios no reconocidos en Git;
- sea necesario modificar producción;
- se requiera una dependencia no aprobada;
- el cambio afecte autenticación, autorización, pagos, roles, tenancy, secretos o migraciones sin plan específico;
- la validación falle de forma ambigua;
- la memoria del repositorio contradiga el código.

## Prohibiciones

- No afirmar que un bloque está cerrado solo porque pasó `lint`.
- No ocultar fallos como advertencias irrelevantes.
- No mezclar múltiples objetivos en un mismo cambio.
- No reemplazar arquitectura existente sin demostrar necesidad.
- No usar “mejoras” estéticas como justificación para alterar lógica.
