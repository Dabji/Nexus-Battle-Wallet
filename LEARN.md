# 🎓 Aprende con Wallet / Learn with Wallet

> **ES:** Guía de estudio del repositorio: el reto, las decisiones y ejercicios para practicar.
> **EN:** A study guide to this repository: the challenge, the decisions and exercises to practice.

---

# 🇪🇸 Español

**Wallet** forma parte de **Nexus Battles VI**, un videojuego web construido por 18 estudiantes de la **Universidad Pontificia Bolivariana (UPB)** entre agosto y octubre de 2026. Esta guía explica qué se puede aprender de él, aunque no conozcas el resto del proyecto.

## 🎯 El reto

> ¿Cómo mover créditos entre servicios sin que aparezca o desaparezca ninguno?

## Paso 1: Escribir la historia, no solo el resultado

El saldo dice cuánto hay. El libro dice por qué. Si no coinciden, el libro permite averiguarlo.

> **Aprendizaje clave:** un número sin historia no se puede auditar.

## Paso 2: Poner la última defensa en la base

Una restricción impide el saldo negativo. Aunque una versión nueva tenga un error, el dato queda a salvo.

> **Aprendizaje clave:** el código cambia cada semana; las restricciones te protegen de esos cambios.

## Paso 3: Comprobar lo que importa

El control de salud decía que el proceso vivía, no que las tablas existieran.

> **Aprendizaje clave:** «healthy» responde solo a la pregunta que le hiciste.

## 🧪 Ejercicios

1. Envía dos veces la misma operación desde `/api/docs` y compara las respuestas.
2. Busca las restricciones `CHECK` en las migraciones y anota qué error evita cada una.
3. Diseña un control de salud que habría detectado la base vacía.

## 📚 Para seguir

- El [README](README.md) cuenta qué hace el proyecto y cómo ejecutarlo.
- La [guía técnica](docs/guia-tecnica.md) entra en el detalle.
- Las decisiones de arquitectura de todo el juego están en [Infrastructure](https://github.com/Dabji/Nexus-Battle-Infrastructure/tree/main/docs/adr).

---

---

# 🇺🇸 English

**Wallet** is part of **Nexus Battles VI**, a browser game built by 18 students at **Universidad Pontificia Bolivariana (UPB)**, Colombia, between August and October 2026. This guide covers what you can learn from it, even if you do not know the rest of the project.

## 🎯 The challenge

> How do you move credits between services without creating or losing any?

## Step 1: Write the history, not just the result

The balance says how much. The ledger says why. If they disagree, the ledger tells you what happened.

> **Key takeaway:** a number without a history cannot be audited.

## Step 2: Put the last defense in the database

A constraint blocks negative balances. Even if a new version has a bug, the data stays safe.

> **Key takeaway:** code changes every week; constraints protect you from those changes.

## Step 3: Check what matters

The health check said the process was alive, not that the tables existed.

> **Key takeaway:** "healthy" only answers the question you asked.

## 🧪 Exercises

1. Send the same operation twice from `/api/docs` and compare the responses.
2. Find the `CHECK` constraints in the migrations and note which mistake each one prevents.
3. Design a health check that would have caught the empty database.

## 📚 Keep going

- The [README](README.md) has an English summary and how to run the project.
- The game's architecture decisions, in Spanish, live in [Infrastructure](https://github.com/Dabji/Nexus-Battle-Infrastructure/tree/main/docs/adr).
