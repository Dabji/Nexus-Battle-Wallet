<div align="center">

<img src="docs/media/logo.webp" alt="The Nexus Battles VI" width="420" />

# 💰 Nexus Battles VI — Wallet

**El banco del juego: saldo, reservas, apuestas y un libro de movimientos que no se borra.**

<img src="https://img.shields.io/badge/NestJS-11-E0234E?style=for-the-badge&logo=nestjs&logoColor=white" alt="NestJS 11" />
<img src="https://img.shields.io/badge/TypeScript-5.9-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript 5.9" />
<img src="https://img.shields.io/badge/PostgreSQL-datos-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL datos" />
<img src="https://img.shields.io/badge/Pruebas-45%20archivos-C21325?style=for-the-badge&logo=jest&logoColor=white" alt="Pruebas 45 archivos" />
<img src="https://img.shields.io/badge/Licencia-MIT-F2C14E?style=for-the-badge" alt="Licencia MIT" />

<img src="docs/media/demo.gif" alt="Apuesta en el lobby, victoria con créditos y cofre, y actividad de subastas" width="800" />

[🎯 Qué hace](#-qué-hace) · [🧱 Arquitectura](#-arquitectura) · [⏳ Reservas](#-la-vida-de-una-reserva) · [🔧 Cómo se hizo](#-cómo-se-hizo) · [🚀 Pruébalo](#-pruébalo-en-tu-equipo) · [🇺🇸 English](#-english)

</div>

---

## 🎯 Qué hace

Wallet es el **único lugar donde existen los créditos**. Ningún otro servicio guarda saldos: todos le piden reservar, cobrar o abonar, y él deja constancia de cada movimiento.

|                           |                                                          |
| ------------------------- | -------------------------------------------------------- |
| 💵 **Saldo**              | Disponible y reservado, por jugador                      |
| ⏳ **Reservas**           | Con fecha de caducidad: se cobran, se liberan o vencen   |
| ⚔️ **Batallas**           | 1, 2 o 4 créditos por victoria, y apuestas entre equipos |
| 🎁 **Cofres**             | Uno cada 20 créditos ganados, máximo dos por semana      |
| 🔨 **Subastas**           | Comisiones, pujas y compra inmediata                     |
| 🗺️ **Misiones y torneos** | Recompensas, entradas y premios                          |
| 📒 **Movimientos**        | Cada cambio queda escrito para siempre                   |

<table>
<tr>
<td align="center" width="50%"><img src="docs/media/victoria.webp" alt="Resultado con créditos, cofre y apuesta" /><br /><sub>Créditos, cofre y apuesta tras ganar</sub></td>
<td align="center" width="50%"><img src="docs/media/subastas.webp" alt="Subastas activas" /><br /><sub>Las pujas reservan créditos aquí</sub></td>
</tr>
</table>

<sub>Las pantallas son de [Nexus-Battle-Web](https://github.com/Dabji/Nexus-Battle-Web), grabadas con datos de prueba.</sub>

## 🧱 Arquitectura

Clean + Hexagonal: el dominio no conoce NestJS ni la base de datos, y ESLint lo comprueba en cada PR.

```mermaid
flowchart LR
  web["🎮 Web"] -->|"HTTP + token"| entrada
  otros["⚔️ Combat · 🔨 Auction<br/>🗺️ Missions · 🏆 Tournament"] -->|"HTTP firmado (HMAC)"| entrada
  subgraph srv["💰 Wallet"]
    direction LR
    entrada["Adaptadores<br/>de entrada"] --> casos["Casos de uso"] --> dominio["Dominio<br/>saldo, reserva, movimiento"]
    casos --> salida["Adaptadores<br/>de salida"]
  end
  salida --> base[("PostgreSQL")]

```

- **No llama a ningún otro servicio.** Todos dependen de él; él, de nadie.
- La base de datos **rechaza un saldo negativo** aunque el código se equivoque.
- Los movimientos **se añaden, nunca se editan ni se borran**.
- Repetir una operación con el mismo identificador devuelve el mismo resultado; con otro contenido, es un error.

## ⏳ La vida de una reserva

```mermaid
stateDiagram-v2
  direction LR
  [*] --> Activa: se aparta el dinero
  Activa --> Cobrada: ganaste la subasta
  Activa --> Liberada: te superaron
  Activa --> Vencida: nadie respondió a tiempo
  Cobrada --> [*]
  Liberada --> [*]
  Vencida --> [*]
```

Una reserva siempre termina en un único estado. Si el servicio que la pidió se cae, **vence sola** y el dinero vuelve.

La semana de los cofres se cuenta en hora de Bogotá, no en UTC: el límite se renueva cuando el jugador lo espera.

## 🔧 Cómo se hizo

A cargo de **Team Gama**. Empezó con las recompensas de batalla y fue sumando apuestas, subastas, misiones y torneos, siempre con la misma regla: apartar, y después cobrar o devolver.

**Lo que se complicó**

- **Sano por fuera, vacío por dentro.** El servicio respondía «healthy» en producción, pero su base no tenía ni una tabla: las migraciones eran un paso aparte que nadie ejecutó. Consultar el saldo fallaba para todo el mundo.
- **Ganar sin haber apostado.** El reparto exigía que cada ganador tuviera su propia reserva. Quien ganaba en equipo sin apostar rompía la liquidación. Se corrigió la regla, no el caso.
- **¿Cuándo empieza la semana?** El límite de cofres es semanal, y en UTC el día cambia a las 7 de la noche de Colombia. El Product Owner fijó la hora de Bogotá.

## 🚀 Pruébalo en tu equipo

Necesitas **Node.js 24**. Por defecto guarda en memoria, así que no hace falta Docker ni base de datos:

```bash
git clone https://github.com/Dabji/Nexus-Battle-Wallet.git
cd Nexus-Battle-Wallet
npm ci
npm run build
npm start
```

|                         |                                          |
| ----------------------- | ---------------------------------------- |
| Documentación de la API | <http://localhost:3009/api/docs>         |
| Estado del servicio     | <http://localhost:3009/api/health/ready> |
| Tu saldo                | <http://localhost:3009/api/v1/wallet/me> |

Sin autenticación real, el saldo es el de un jugador de desarrollo. Los demás servicios lo mueven con peticiones firmadas.

<details>
<summary><b>🧪 Pruebas</b></summary>

```bash
npm run test:unit
npm run test:integration
npm run test:coverage   # falla por debajo del 80 %
npm run test:db         # PostgreSQL real con Testcontainers; requiere Docker
```

</details>

<details>
<summary><b>📁 Estructura</b></summary>

```text
src/
├── domain/          Saldo, reservas y recompensas, sin dependencias
├── application/     Casos de uso y puertos
├── adapters/        HTTP y PostgreSQL
└── infrastructure/  Configuración, migraciones, salud y arranque
```

</details>

## 📖 Documentación

- [Guía técnica](docs/guia-tecnica.md): contratos, configuración y detalle de cada historia
- [Arquitectura](docs/architecture.md) · [Recompensas y cofres](docs/hu-22-battle-rewards.md) · [Misiones](docs/hu-10-mission-reward-credits.md)
- [Entradas de torneo](docs/hu-84-entry-fees.md) · [Premios de torneo](docs/hu-86-tournament-prize.md)
- [🎓 Aprende con este repositorio](LEARN.md) · [Cómo contribuir](CONTRIBUTING.md) · [Seguridad](SECURITY.md) · [Cambios](CHANGELOG.md)

## 🧩 Parte de Nexus Battles VI

|     | Repositorio                                                                | Qué hace                                   | Datos / tecnología |
| --- | -------------------------------------------------------------------------- | ------------------------------------------ | ------------------ |
| 🎮  | [Web](https://github.com/Dabji/Nexus-Battle-Web)                           | La aplicación: todo lo que ve el jugador   | React              |
| 🔐  | [Account](https://github.com/Dabji/Nexus-Battle-Account)                   | Registro, sesión, roles y sanciones        | PostgreSQL         |
| 🎒  | [Player-Inventory](https://github.com/Dabji/Nexus-Battle-Player-Inventory) | Héroes, equipamiento, cofres e inventario  | MongoDB            |
| 📚  | [Catalog](https://github.com/Dabji/Nexus-Battle-Catalog)                   | Productos, habilidades y su administración | MongoDB            |
| 🛒  | [Commerce](https://github.com/Dabji/Nexus-Battle-Commerce)                 | Carrito, pedidos y pago simulado           | PostgreSQL         |
| ⚔️  | [Combat](https://github.com/Dabji/Nexus-Battle-Combat)                     | Batallas por turnos, chat e IA de combate  | MongoDB            |
| 🗺️  | [Missions](https://github.com/Dabji/Nexus-Battle-Missions)                 | Misiones, dificultades y recompensas       | PostgreSQL         |
| 🏆  | [Tournament](https://github.com/Dabji/Nexus-Battle-Tournament)             | Torneos de doble eliminación               | PostgreSQL         |
| 🔨  | [Auction](https://github.com/Dabji/Nexus-Battle-Auction)                   | Subastas, pujas y puja automática          | PostgreSQL         |
| 💰  | **Wallet** ← estás aquí                                                    | Créditos, reservas y apuestas              | PostgreSQL         |
| 💬  | [Community](https://github.com/Dabji/Nexus-Battle-Community)               | Comentarios, reseñas y moderación          | PostgreSQL         |
| 🔔  | [Notifications](https://github.com/Dabji/Nexus-Battle-Notifications)       | Avisos en la campana y correos             | MongoDB            |
| 🤖  | [Chatbot](https://github.com/Dabji/Nexus-Battle-Chatbot)                   | Asistente propio en Python, sin LLM        | PostgreSQL         |
| ☁️  | [Infrastructure](https://github.com/Dabji/Nexus-Battle-Infrastructure)     | AWS con Terraform, ADR y despliegue        | Terraform          |
| 📋  | [Management](https://github.com/Dabji/Nexus-Battle-Management)             | Backlog, historias de usuario y Scrum      | GitHub Projects    |

## 👥 Quiénes lo construyeron

<table>
<tr>
<td align="center" width="140"><a href="https://github.com/Dabji"><img src="https://github.com/Dabji.png?size=120" width="64" alt="Dabji" /><br /><sub><b>Dabji</b></sub></a><br /><sub>Team Alfa</sub></td>
<td align="center" width="140"><a href="https://github.com/Santiagovi2006"><img src="https://github.com/Santiagovi2006.png?size=120" width="64" alt="Santiagovi2006" /><br /><sub><b>Santiagovi2006</b></sub></a><br /><sub>Team Gama</sub></td>
<td align="center" width="140"><a href="https://github.com/josemora090525"><img src="https://github.com/josemora090525.png?size=120" width="64" alt="josemora090525" /><br /><sub><b>josemora090525</b></sub></a><br /><sub>Team Alfa</sub></td>
<td align="center" width="140"><a href="https://github.com/mateo181230-cmyk"><img src="https://github.com/mateo181230-cmyk.png?size=120" width="64" alt="mateo181230-cmyk" /><br /><sub><b>mateo181230-cmyk</b></sub></a><br /><sub>Team Beta</sub></td>
<td align="center" width="140"><a href="https://github.com/Richard117297"><img src="https://github.com/Richard117297.png?size=120" width="64" alt="Richard117297" /><br /><sub><b>Richard117297</b></sub></a><br /><sub>Team Alfa</sub></td>
<td align="center" width="140"><a href="https://github.com/xocamacho"><img src="https://github.com/xocamacho.png?size=120" width="64" alt="xocamacho" /><br /><sub><b>xocamacho</b></sub></a><br /><sub>Team Gama</sub></td>
</tr>
</table>

<sub>Según el historial de este repositorio. El equipo completo, de 18 personas, está en [Nexus-Battle-Web](https://github.com/Dabji/Nexus-Battle-Web#-equipo).</sub>

## 📄 Licencia

Código bajo [licencia MIT](LICENSE). Proyecto académico de la Universidad Pontificia Bolivariana (UPB). El arte y la marca que aparecen en las capturas se rigen por el [inventario de recursos de Web](https://github.com/Dabji/Nexus-Battle-Web/blob/main/docs/assets/inventario-activos.md).

---

<div align="center">

## 🇺🇸 English

</div>

**Wallet** is the only place where credits exist in Nexus Battles VI. Other services ask it to hold, charge or pay; it records every movement.

- **Append-only ledger:** entries are never edited or deleted.
- **Holds that expire**, so a crashed caller never traps a player's money.
- **The database refuses negative balances**, even if the code is wrong.
- **Idempotent operations** for battles, auctions, missions and tournaments.
- **Clean + Hexagonal**, 45 test files and an 80% coverage floor.

**Run it:** `npm ci && npm run build && npm start` with Node.js 24. It stores data in memory by default; API docs at <http://localhost:3009/api/docs>.

<details>
<summary><b>All 15 repositories</b></summary>

|     | Repository                                                                 | What it does                            | Data / tech     |
| --- | -------------------------------------------------------------------------- | --------------------------------------- | --------------- |
| 🎮  | [Web](https://github.com/Dabji/Nexus-Battle-Web)                           | The app: everything the player sees     | React           |
| 🔐  | [Account](https://github.com/Dabji/Nexus-Battle-Account)                   | Sign-up, sessions, roles and sanctions  | PostgreSQL      |
| 🎒  | [Player-Inventory](https://github.com/Dabji/Nexus-Battle-Player-Inventory) | Heroes, gear, chests and inventory      | MongoDB         |
| 📚  | [Catalog](https://github.com/Dabji/Nexus-Battle-Catalog)                   | Products, skills and their back office  | MongoDB         |
| 🛒  | [Commerce](https://github.com/Dabji/Nexus-Battle-Commerce)                 | Cart, orders and simulated checkout     | PostgreSQL      |
| ⚔️  | [Combat](https://github.com/Dabji/Nexus-Battle-Combat)                     | Turn-based battles, chat and combat AI  | MongoDB         |
| 🗺️  | [Missions](https://github.com/Dabji/Nexus-Battle-Missions)                 | Missions, difficulties and rewards      | PostgreSQL      |
| 🏆  | [Tournament](https://github.com/Dabji/Nexus-Battle-Tournament)             | Double-elimination tournaments          | PostgreSQL      |
| 🔨  | [Auction](https://github.com/Dabji/Nexus-Battle-Auction)                   | Auctions, bids and auto-bid             | PostgreSQL      |
| 💰  | **Wallet** ← you are here                                                  | Credits, holds and stakes               | PostgreSQL      |
| 💬  | [Community](https://github.com/Dabji/Nexus-Battle-Community)               | Comments, reviews and moderation        | PostgreSQL      |
| 🔔  | [Notifications](https://github.com/Dabji/Nexus-Battle-Notifications)       | In-app alerts and emails                | MongoDB         |
| 🤖  | [Chatbot](https://github.com/Dabji/Nexus-Battle-Chatbot)                   | In-house Python assistant, no LLM       | PostgreSQL      |
| ☁️  | [Infrastructure](https://github.com/Dabji/Nexus-Battle-Infrastructure)     | AWS with Terraform, ADRs and deployment | Terraform       |
| 📋  | [Management](https://github.com/Dabji/Nexus-Battle-Management)             | Backlog, user stories and Scrum         | GitHub Projects |

</details>

Code under the [MIT License](LICENSE). Academic project of the Universidad Pontificia Bolivariana (UPB).
