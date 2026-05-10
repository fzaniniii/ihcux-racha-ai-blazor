# RachaAí Dashboard - Blazor

## 👥 Integrantes

- Fábio Henrique Zanini Ferreira  

**Curso:** Análise e Desenvolvimento de Sistemas (ADS)  
**Instituição:** Centro Universitário UNA – Belo Horizonte  

---

## 📌 Sobre o Projeto

O RachaAí Dashboard é uma interface desenvolvida em Blazor com foco na visualização de finanças coletivas, permitindo que usuários acompanhem grupos de divisão de despesas de forma clara e intuitiva.

A aplicação foi construída a partir dos wireframes desenvolvidos no Miro, transformando a hierarquia visual planejada em componentes reutilizáveis utilizando C#/.NET.

---

## 🎯 Objetivo da Aplicação

O projeto foi criado para aplicar conceitos de:

- componentização em Blazor;
- hierarquia visual;
- responsividade com Bootstrap;
- experiência do usuário (UX);
- heurísticas de Nielsen;
- visualização de status financeiros.

---

## 🧩 Implementação Blazor

A estrutura da aplicação foi organizada utilizando componentização para facilitar reutilização e manutenção da interface.

O componente `GrupoCard.razor` foi criado para representar os grupos de despesas, exibindo:

- nome do grupo;
- categoria;
- valor pendente formatado em real (R$);
- indicadores visuais de crédito ou débito utilizando cores.

A página principal `Dashboard.razor` utiliza Grid do Bootstrap (`row` e `col`) para manter a responsividade da interface em diferentes tamanhos de tela.

---

## 🔍 Funcionalidades

- Dashboard financeiro;
- Cards de resumo;
- Listagem de grupos;
- Componente reutilizável para grupos;
- Indicadores visuais de saldo;
- Tratamento de dados vazios;
- Botão de ação rápida (FAB);
- Campo de busca com filtragem em tempo real.

---

## 🧠 Heurística de UX Aplicada

O projeto foi desenvolvido com foco na heurística:

### Visibilidade do Status do Sistema

O usuário consegue identificar rapidamente:

- valores a receber;
- valores a pagar;
- saldo geral;
- grupos em débito ou crédito.

As cores e a hierarquia visual foram utilizadas para melhorar a leitura e reduzir esforço cognitivo.

---

## ⚠️ Dificuldade Técnica

O principal desafio técnico foi componentizar o `GrupoCard.razor`, organizando corretamente o recebimento de parâmetros entre componentes e estruturando a renderização dinâmica da lista de grupos.

Outro desafio foi implementar a busca em tempo real utilizando `@bind:event="oninput"` com renderização interativa no Blazor.

---

## 🖥️ Tecnologias Utilizadas

- Blazor
- C#
- .NET
- Bootstrap
- HTML
- CSS

---

## 🚀 Objetivo Acadêmico

O projeto foi desenvolvido como atividade prática da disciplina de Interação Humano Computador e UX, com foco na transformação de wireframes em interfaces funcionais utilizando Blazor e conceitos de UX/UI.