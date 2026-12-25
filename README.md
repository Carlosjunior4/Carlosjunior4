# Carlos Eduardo Júnior

**Backend & Full Stack Developer** · Minas Gerais, Brazil · [Connect on LinkedIn](https://www.linkedin.com/in/carlos-junior-3b532a31b/)

I build REST APIs with Java and Spring Boot and web applications with TypeScript and React. I'm studying Software Engineering at Estácio and looking for **remote backend and full-stack roles** with teams in Brazil and abroad.

Before moving into software, I managed operations and finances in food service. That experience shapes the questions I ask when building software. What happens if a cashier removes one of two identical items? Can a client safely retry a payment after a timeout?

## Selected projects

Each demo runs in your browser with sample data. The repositories include the implementation, automated tests and instructions for running the projects locally.

| Project | What I built | Core technologies | Demo |
| --- | --- | --- | --- |
| [**Payment Gateway Simulator**](https://github.com/Carlosjunior4/payment-gateway-simulator) | An asynchronous payment API that recognizes retries and verifies signed bank callbacks. | Java, Spring Boot, Redis, PostgreSQL | [Try it](https://raw.githack.com/Carlosjunior4/payment-gateway-simulator/main/docs/index.html) |
| [**Banking Transactions API**](https://github.com/Carlosjunior4/banking-transactions-api) | An account transfer service that locks rows in a consistent order and commits balances and history together. | Java, Spring Boot, PostgreSQL | [Try it](https://raw.githack.com/Carlosjunior4/banking-transactions-api/main/docs/index.html) |
| [**Food Service POS**](https://github.com/Carlosjunior4/food-service-pdv) | A restaurant register that handles duplicate items and calculates totals in integer centavos. | Next.js, React, TypeScript | [Try it](https://raw.githack.com/Carlosjunior4/food-service-pdv/main/docs/index.html) |
| [**VaultX**](https://github.com/Carlosjunior4/vaultx-trading-platform) | A trading simulator that checks available funds and applies each debit under a single lock. | Go, Node.js, Express | [Try it](https://raw.githack.com/Carlosjunior4/vaultx-trading-platform/main/docs/index.html) |

## A closer look at concurrency

In VaultX, two simultaneous orders each try to spend $7,500 from a $10,000 wallet. Both could pass a separate balance check. I wrote a [concurrency test](https://github.com/Carlosjunior4/vaultx-trading-platform/blob/main/main_test.go) that verifies only one debit succeeds, then spends the remaining $2,500 to check the final balance.

The [banking API tests](https://github.com/Carlosjunior4/banking-transactions-api/tree/main/src/test/java/br/com/transacoes) explore the same problem across database transactions, using JUnit, Mockito and PostgreSQL. GitHub Actions runs the checks on every pull request.
