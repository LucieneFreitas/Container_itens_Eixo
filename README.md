# 📦 Flexbox - Entenda na Prática!

Este repositório contém um Playground Interativo simples, projetado para ajudar a visualizar e experimentar as propriedades essenciais do CSS **Flexbox** em tempo real.

---

## 💡 Os 3 Pilares do Flexbox

A arquitetura do Flexbox se baseia em três componentes principais, que são a chave para entender como a organização dos elementos funciona:

| Pilar | Descrição | Propriedades Chave |
| :--- | :--- | :--- |
| **1. Container (Pai)** | O elemento onde você aplica `display: flex;`. Ele **controla** como os filhos se organizam. | `flex-direction`, `justify-content`, `align-items`, `flex-wrap`, `gap` |
| **2. Itens (Filhos)** | Os elementos diretos dentro do Container. Ficam flexíveis automaticamente e se adaptam às regras do Container. | `flex-grow`, `flex-shrink`, `flex-basis`, `order` |
| **3. Eixos** | As linhas de referência que guiam o posicionamento. | - |
| &nbsp;&nbsp;&nbsp;&nbsp;**Eixo Principal** | Define a direção dos itens (horizontal por padrão em `row`). | `justify-content` atua neste eixo. |
| &nbsp;&nbsp;&nbsp;&nbsp;**Eixo Cruzado** | É **perpendicular** ao Eixo Principal (vertical por padrão em `row`). | `align-items` atua neste eixo. |

---

## 🛠️ Propriedades no Playground

O playground permite interagir e visualizar o efeito imediato das seguintes propriedades do **Container**:

1.  **`flex-direction` (Direção dos Itens):**
    * Controla a direção principal (**Eixo Principal**) em que os itens são dispostos.
    * *Valores comuns:* `row` (padrão), `row-reverse`, `column`, `column-reverse`.
2.  **`justify-content` (Eixo Principal):**
    * Define como os itens são distribuídos ao longo do **Eixo Principal**.
    * *Valores comuns:* `flex-start`, `flex-end`, `center`, `space-between`, `space-around`.
3.  **`align-items` (Eixo Cruzado):**
    * Define como os itens são alinhados ao longo do **Eixo Cruzado**.
    * *Valores comuns:* `stretch` (padrão), `flex-start`, `flex-end`, `center`, `baseline`.
4.  **`flex-wrap` (Quebra de Linha):**
    * Controla se os itens devem quebrar para a próxima linha quando não há espaço suficiente.
    * *Valores comuns:* `nowrap` (padrão), `wrap`, `wrap-reverse`.
5.  **`gap` (Espaçamento):**
    * Define o espaçamento entre as linhas e as colunas dos itens flexíveis.

> **Dica Importante:** Os eixos mudam de posição quando você altera o `flex-direction`! Se mudar para `column`, o Eixo Principal fica **vertical** e o Cruzado fica **horizontal**.

---

