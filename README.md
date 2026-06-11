# BOVA11 — Spreads Semanais de Opções

Visualizador de spreads semanais de opções CALL do BOVA11, com dados do [oplab.com.br](https://opcoes.oplab.com.br/mercado/acoes/opcoes/BOVA11).

## O que faz

- Busca automaticamente o preço atual do BOVA11
- Identifica os **dois vencimentos mais próximos** (semana atual e próxima semana)
- Exibe **20 strikes acima e 20 abaixo** do ATM em tabela comparativa
- Calcula a **diferença de preço** entre a mesma opção nas duas semanas

## Como usar

1. Dê duplo clique em **`Iniciar Servidor BOVA11.bat`**
2. O Chrome abrirá automaticamente com a tabela
3. Clique em **Atualizar** para buscar dados frescos (~12s)
4. Mantenha o terminal aberto enquanto usa o app

## Arquivos

| Arquivo | Função |
|---|---|
| `Iniciar Servidor BOVA11.bat` | Ponto de entrada — duplo clique para usar |
| `bova11_server.ps1` | Servidor local PowerShell (porta 8765) |
| `bova11_spreads.html` | Interface web da tabela |

## Requisitos

- Windows com PowerShell 5+
- Google Chrome
- Conexão com internet (para buscar dados do oplab.com.br)

## Interface

| Coluna | Descrição |
|---|---|
| Ticker (semana atual) | Código da opção no vencimento mais próximo |
| Último R$ | Preço do último negócio |
| Strike | Preço de exercício |
| Ticker (próxima semana) | Código da opção no vencimento seguinte |
| Último R$ | Preço do último negócio |
| Diferença | Spread entre as duas semanas (maior − menor) |

> ⚠️ Cotações com 15 minutos de atraso (fonte: oplab.com.br)
