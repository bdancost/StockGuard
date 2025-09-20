# 📦 Sistema de Gerenciamento de Estoque

Este projeto tem como objetivo implementar um sistema de gerenciamento de estoque, baseado em entrevistas com o Domain Expert, seguindo conceitos de **DDD (Domain-Driven Design)**.

---

## 🧩 Entidades de Domínio

- **Produto**

  - ID único
  - Nome, descrição
  - Atributos adicionais (tamanho, cor, etc.)
  - Quantidade em estoque
  - Quantidade mínima (estoque de segurança)

- **Estoque**

  - Movimentações de entrada e saída
  - Registro de quantidades
  - Relacionado a Produto

- **Venda**

  - Produto(s) vendidos
  - Quantidade
  - Data
  - Valor (para cálculo de lucro)

- **Histórico**

  - Consolida dados de estoque e vendas
  - Base para relatórios e tendências

- **Ordem de Compra**

  - ID único
  - Produto(s) requisitados
  - Quantidade a ser comprada
  - Data de criação
  - Status (pendente, confirmada, entregue)

- **Fornecedor**

  - ID único
  - Nome, contato
  - Integração para prazos de entrega
  - Relacionamento com Ordens de Compra

- **Alerta**
  - Associado a Produto
  - Tipo (baixo estoque, ruptura)
  - Meio de notificação (e-mail, sistema)

---

## ⚙️ Casos de Uso (Ações do Sistema)

1. **Cadastrar produto**
2. **Editar informações do produto** (nome, tamanho, cor, etc.)
3. **Definir quantidade mínima de estoque para produto**
4. **Registrar movimentação de estoque** (entrada/saída)
5. **Consultar nível atual de estoque de um produto**
6. **Gerar alerta de baixo estoque** (enviar e-mail e notificação no sistema)
7. **Registrar venda** (com impacto no estoque e no histórico)
8. **Visualizar histórico de vendas e estoque**
   - Produtos mais vendidos
   - Lucro por produto
   - Tendências ao longo do tempo
9. **Gerar ordens de compra automaticamente** (baseado em estoque mínimo e histórico de vendas)
10. **Gerenciar ordens de compra** (criar, atualizar status, cancelar)
11. **Integrar com fornecedores** (atualizar prazos de entrega, receber confirmações)

---

## 🚀 Resumo

- **Entidades**: Produto, Estoque, Venda, Histórico, Ordem de Compra, Fornecedor, Alerta.
- **Casos de uso**: Cadastro/edição de produto, definição de estoque mínimo, movimentação de estoque, registro de vendas, geração de alertas, visualização de relatórios/histórico, criação automática e gestão de ordens de compra, integração com fornecedores.
