# Registro de depuração — Ler+ v1.1

**Testador:** [Seu nome]
**Data:** [dd/mm/aaaa]
**Navegador:** [Chrome, Edge…]

> Copie para `entregas/DEPURACAO-LerMais.md`. Preencha uma ficha por bug. Os 3 primeiros são os guiados; copie a ficha para cada bug do desafio.

---

## Bug A — Multa cobrada no último dia do prazo

- **Issue:** #[número]
- **Regra violada:** RN12
- **Ação que dispara o defeito:** Clicar Registar Devolução
- **Breakpoint (arquivo e linha):** regras.js, linha 66
- **Valores que observei:**
  - `prazoDia` = 14
  - `diaDevolucao` = 14
  - `atraso` = 1
- **Causa (com suas palavras):** no calculo de dias e somado + 1 ao valor maximo total
- **Linha antes:**
  ```js
  const atraso = Math.max(0, diaDevolucao - prazoDia + 1);
  ```
- **Linha depois:**
  ```js
  const atraso = Math.max(0, diaDevolucao - prazoDia);
  ```
- **Teste de confirmação (refiz os passos da Issue):** Passou
- **Testes de regressão (o que mais testei e o resultado):**
  -
  -
- **Commit:** [mensagem do commit]
- **Evidência:** ''

---

## Bug B — Limite de 3 livros ignora os empréstimos

- **Issue:** #[número]
- **Regra violada:** RN06
- **Ação que dispara o defeito:**
- **Breakpoint (arquivo e linha):**
- **Valores que observei:**
  - `itens` (quantos e de que tipo) =
  - `contarAtivos(itens)` =
- **Causa (com suas palavras):**
- **Linha antes:**

  ```js

  ```

- **Linha depois:**

  ```js

  ```

- **Teste de confirmação:** [Passou / Falhou]
- **Testes de regressão:**
  -
  -
- **Commit:**
- **Evidência:**

---

## Bug C — Empréstimo renovado duas vezes

- **Issue:** #[número]
- **Regra violada:** RN11
- **Ação que dispara o defeito:**
- **Breakpoint (arquivo e linha):**
- **Valores que observei:**
  - `item.renovado` =
- **Causa (com suas palavras):**
- **Linha antes:**

  ```js

  ```

- **Linha depois:**

  ```js

  ```

- **Teste de confirmação:** [Passou / Falhou]
- **Testes de regressão:**
  -
  -
- **Commit:**
- **Evidência:**

---

## Desafio — [nome do bug]

- **Issue:** #[número]
- **Regra violada:**
- **Ação que dispara o defeito:**
- **Breakpoint (arquivo e linha):**
- **Valores que observei:**
- **Causa (com suas palavras):**
- **Linha antes:**

  ```js

  ```

- **Linha depois:**

  ```js

  ```

- **Teste de confirmação:** [Passou / Falhou]
- **Testes de regressão:**
- **Commit:**
- **Evidência:**

---

## Reflexão final

1. Qual bug foi mais difícil de achar? Por quê?
2. Em qual bug o breakpoint ajudou mais do que só testar pela tela?
3. Algum teste de regressão falhou depois de uma correção? O que você fez?
