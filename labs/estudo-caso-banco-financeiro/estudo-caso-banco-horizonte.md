# Estudo de caso Banco Horizonte | Oracle SQL e PL/SQL

O Banco Horizonte é um banco fictício que oferece conta-corrente e cartão de crédito. A equipe de operações precisa conferir extratos, acompanhar faturas e registrar transferências e pagamentos. Você vai preparar os dados e implementar dez rotinas para atender a essas demandas.

O cenário usa reais e tem como data de referência **5 de julho de 2025**, até o fim do dia. A carga gera **18.991 registros fictícios** de forma determinística.

## Como executar

1. Conecte-se a um esquema de treinamento vazio no Oracle Database 19c ou posterior. A conta precisa ter quota de armazenamento e privilégios para criar tabelas, sequências, funções e procedures no próprio esquema.
2. Copie o bloco da seção **Estrutura** para uma planilha SQL no Oracle SQL Developer e execute com **F5 (Executar Script)**. No SQLcl ou SQL*Plus, você pode colar o conteúdo SQL ou executá-lo como script.
3. Execute o bloco da seção **Carga de dados** e, em seguida, as consultas de **Conferência da carga**. A primeira seção cria os objetos e a segunda carrega e confirma os dados em uma única transação. Execute a instalação uma vez por esquema.
4. Para os exercícios com blocos anônimos, execute `SET SERVEROUTPUT ON` no modo script e mantenha a barra `/` em uma linha própria depois de `END;`. Crie as funções e procedures antes de iniciar os testes transacionais que as chamam, pois DDL confirma a transação no Oracle.

## Modelo e regras do cenário

| Tabela | Papel | Linhas na carga |
|---|---|---:|
| `bn_agencia` | Agências das contas | 12 |
| `bn_cliente` | Titulares fictícios | 240 |
| `bn_conta` | Contas e saldos de abertura | 360 |
| `bn_transferencia` | Operações entre duas contas | 720 |
| `bn_movimento` | Créditos e débitos no extrato | 6.244 |
| `bn_estabelecimento` | Lojas e categorias | 60 |
| `bn_cartao` | Cartões vinculados às contas dos titulares | 300 |
| `bn_fatura` | Competências mensais por cartão | 2.100 |
| `bn_compra` | Compras aprovadas, canceladas e recusadas | 7.888 |
| `bn_pagamento` | Pagamentos integrais ou parciais de faturas | 1.067 |

- O saldo de uma conta em determinada data é o saldo de abertura mais os créditos menos os débitos até aquela data. Para campos `DATE` com horário, use um limite superior exclusivo no dia seguinte, como `dt_movimento < TRUNC(p_data) + 1`.
- Uma transferência gera dois movimentos de mesmo valor, um débito na origem e um crédito no destino. O status cadastral atual da conta permite testar bloqueios e encerramentos mesmo quando há histórico anterior.
- Cada compra pertence a uma fatura. Só as compras aprovadas compõem seu total. Os pagamentos são registrados separadamente e podem ser parciais. Neste cenário o pagamento ocorre por um canal externo à conta-corrente.
- A fatura fecha no último dia da competência e vence no dia 10 do mês seguinte. O estado da fatura é calculado na consulta, conforme a data de referência. O dia do fechamento ainda conta como aberto e o dia do vencimento ainda está no prazo.
- A carga tem uma fotografia dos status cadastrais e das situações das compras. As consultas de data de corte filtram lançamentos e pagamentos pelas suas datas. O exercício de limite calcula a exposição com a fotografia de 05/07/2025.

## 1. Estrutura

```sql
CREATE TABLE bn_agencia (
    id_agencia NUMBER(6) CONSTRAINT pk_bn_agencia PRIMARY KEY,
    codigo     VARCHAR2(4) CONSTRAINT nn_bn_agencia_cod NOT NULL,
    nome       VARCHAR2(80) NOT NULL,
    cidade     VARCHAR2(60) NOT NULL,
    uf         CHAR(2) NOT NULL,
    CONSTRAINT uq_bn_agencia_cod UNIQUE (codigo)
);

CREATE TABLE bn_cliente (
    id_cliente NUMBER(8) CONSTRAINT pk_bn_cliente PRIMARY KEY,
    nome       VARCHAR2(100) NOT NULL,
    email      VARCHAR2(120) NOT NULL,
    segmento   VARCHAR2(12) NOT NULL,
    dt_cadastro DATE NOT NULL,
    CONSTRAINT uq_bn_cliente_email UNIQUE (email),
    CONSTRAINT ck_bn_cliente_seg CHECK (segmento IN ('VAREJO', 'EXCLUSIVO', 'PRIVATE'))
);

CREATE TABLE bn_conta (
    id_conta      NUMBER(8) CONSTRAINT pk_bn_conta PRIMARY KEY,
    id_cliente    NUMBER(8) NOT NULL REFERENCES bn_cliente (id_cliente),
    id_agencia    NUMBER(6) NOT NULL REFERENCES bn_agencia (id_agencia),
    numero        VARCHAR2(12) NOT NULL,
    dt_abertura   DATE NOT NULL,
    status        VARCHAR2(10) NOT NULL,
    saldo_inicial NUMBER(14,2) DEFAULT 0 NOT NULL,
    CONSTRAINT uq_bn_conta_num UNIQUE (id_agencia, numero),
    CONSTRAINT ck_bn_conta_status CHECK (status IN ('ATIVA', 'BLOQUEADA', 'ENCERRADA')),
    CONSTRAINT ck_bn_conta_saldo CHECK (saldo_inicial >= 0)
);

CREATE TABLE bn_transferencia (
    id_transferencia NUMBER(10) CONSTRAINT pk_bn_transferencia PRIMARY KEY,
    id_origem        NUMBER(8) NOT NULL REFERENCES bn_conta (id_conta),
    id_destino       NUMBER(8) NOT NULL REFERENCES bn_conta (id_conta),
    dt_transferencia DATE NOT NULL,
    valor            NUMBER(12,2) NOT NULL,
    CONSTRAINT ck_bn_transf_contas CHECK (id_origem <> id_destino),
    CONSTRAINT ck_bn_transf_valor CHECK (valor > 0)
);

CREATE TABLE bn_movimento (
    id_movimento     NUMBER(12) CONSTRAINT pk_bn_movimento PRIMARY KEY,
    id_conta         NUMBER(8) NOT NULL REFERENCES bn_conta (id_conta),
    id_transferencia NUMBER(10) REFERENCES bn_transferencia (id_transferencia),
    dt_movimento     DATE NOT NULL,
    tipo             CHAR(1) NOT NULL,
    categoria        VARCHAR2(15) NOT NULL,
    valor            NUMBER(12,2) NOT NULL,
    descricao        VARCHAR2(100) NOT NULL,
    CONSTRAINT ck_bn_mov_tipo CHECK (tipo IN ('C', 'D')),
    CONSTRAINT ck_bn_mov_valor CHECK (valor > 0),
    CONSTRAINT ck_bn_mov_categoria CHECK (
        (categoria = 'TRANSFERENCIA' AND id_transferencia IS NOT NULL)
        OR (categoria = 'DEPOSITO' AND tipo = 'C' AND id_transferencia IS NULL)
        OR (categoria IN ('SAQUE', 'TARIFA') AND tipo = 'D' AND id_transferencia IS NULL)
    )
);

CREATE TABLE bn_estabelecimento (
    id_estabelecimento NUMBER(8) CONSTRAINT pk_bn_estab PRIMARY KEY,
    nome               VARCHAR2(100) NOT NULL,
    categoria          VARCHAR2(20) NOT NULL,
    CONSTRAINT ck_bn_estab_cat CHECK (
        categoria IN ('MERCADO', 'TRANSPORTE', 'RESTAURANTE', 'SAUDE', 'LAZER', 'SERVICOS')
    )
);

CREATE TABLE bn_cartao (
    id_cartao     NUMBER(8) CONSTRAINT pk_bn_cartao PRIMARY KEY,
    id_conta      NUMBER(8) NOT NULL REFERENCES bn_conta (id_conta),
    final_cartao  CHAR(4) NOT NULL,
    bandeira      VARCHAR2(12) NOT NULL,
    status        VARCHAR2(10) NOT NULL,
    limite_total  NUMBER(12,2) NOT NULL,
    CONSTRAINT ck_bn_cartao_status CHECK (status IN ('ATIVO', 'BLOQUEADO', 'CANCELADO')),
    CONSTRAINT ck_bn_cartao_limite CHECK (limite_total > 0)
);

CREATE TABLE bn_fatura (
    id_fatura      NUMBER(10) CONSTRAINT pk_bn_fatura PRIMARY KEY,
    id_cartao      NUMBER(8) NOT NULL REFERENCES bn_cartao (id_cartao),
    competencia    DATE NOT NULL,
    dt_fechamento  DATE NOT NULL,
    dt_vencimento  DATE NOT NULL,
    CONSTRAINT uq_bn_fatura_comp UNIQUE (id_cartao, competencia),
    CONSTRAINT ck_bn_fatura_datas CHECK (
        competencia <= dt_fechamento AND dt_fechamento < dt_vencimento
    )
);

CREATE TABLE bn_compra (
    id_compra          NUMBER(12) CONSTRAINT pk_bn_compra PRIMARY KEY,
    id_fatura          NUMBER(10) NOT NULL REFERENCES bn_fatura (id_fatura),
    id_estabelecimento NUMBER(8) NOT NULL REFERENCES bn_estabelecimento (id_estabelecimento),
    dt_compra          DATE NOT NULL,
    status             VARCHAR2(10) NOT NULL,
    valor              NUMBER(12,2) NOT NULL,
    CONSTRAINT ck_bn_compra_status CHECK (status IN ('APROVADA', 'CANCELADA', 'RECUSADA')),
    CONSTRAINT ck_bn_compra_valor CHECK (valor > 0)
);

CREATE TABLE bn_pagamento (
    id_pagamento NUMBER(12) CONSTRAINT pk_bn_pagamento PRIMARY KEY,
    id_fatura    NUMBER(10) NOT NULL REFERENCES bn_fatura (id_fatura),
    dt_pagamento DATE NOT NULL,
    valor        NUMBER(12,2) NOT NULL,
    canal        VARCHAR2(10) NOT NULL,
    CONSTRAINT ck_bn_pag_valor CHECK (valor > 0),
    CONSTRAINT ck_bn_pag_canal CHECK (canal IN ('PIX', 'BOLETO'))
);

CREATE INDEX ix_bn_conta_cliente ON bn_conta (id_cliente);
CREATE INDEX ix_bn_transf_origem ON bn_transferencia (id_origem);
CREATE INDEX ix_bn_transf_destino ON bn_transferencia (id_destino);
CREATE INDEX ix_bn_mov_conta_data ON bn_movimento (id_conta, dt_movimento);
CREATE INDEX ix_bn_mov_transf ON bn_movimento (id_transferencia);
CREATE INDEX ix_bn_cartao_conta ON bn_cartao (id_conta);
CREATE INDEX ix_bn_compra_fatura ON bn_compra (id_fatura);
CREATE INDEX ix_bn_compra_estab ON bn_compra (id_estabelecimento);
CREATE INDEX ix_bn_pag_fatura ON bn_pagamento (id_fatura);

CREATE SEQUENCE bn_seq_transferencia START WITH 1000000 INCREMENT BY 1;
CREATE SEQUENCE bn_seq_movimento START WITH 1000000 INCREMENT BY 1;
CREATE SEQUENCE bn_seq_pagamento START WITH 1000000 INCREMENT BY 1;
```

## 2. Carga de dados

Os IDs 1 a 6 das contas e o ID 1 do cartão têm dados definidos para os testes. Os demais dados são gerados com `CONNECT BY LEVEL`, aritmética modular e combinações entre conjuntos. As sequências começam acima dos IDs da carga para uso nos exercícios. A primeira instrução usa o calendário gregoriano na sessão para que `ADD_MONTHS` gere as competências esperadas.

```sql
ALTER SESSION SET NLS_CALENDAR = 'GREGORIAN';

BEGIN
    SAVEPOINT inicio_carga;

    INSERT INTO bn_agencia (id_agencia, codigo, nome, cidade, uf)
    SELECT n, LPAD(n, 4, '0'), 'Agencia Horizonte ' || LPAD(n, 2, '0'),
           CASE MOD(n, 6)
               WHEN 0 THEN 'Curitiba'
               WHEN 1 THEN 'Sao Paulo'
               WHEN 2 THEN 'Rio de Janeiro'
               WHEN 3 THEN 'Belo Horizonte'
               WHEN 4 THEN 'Recife'
               ELSE 'Salvador'
           END,
           CASE MOD(n, 6)
               WHEN 0 THEN 'PR'
               WHEN 1 THEN 'SP'
               WHEN 2 THEN 'RJ'
               WHEN 3 THEN 'MG'
               WHEN 4 THEN 'PE'
               ELSE 'BA'
           END
    FROM (SELECT LEVEL AS n FROM dual CONNECT BY LEVEL <= 12);

    INSERT INTO bn_cliente (id_cliente, nome, email, segmento, dt_cadastro)
    SELECT n, 'Cliente Ficticio ' || LPAD(n, 3, '0'),
           'cliente' || LPAD(n, 3, '0') || '@horizonte.invalid',
           CASE
               WHEN MOD(n, 10) = 0 THEN 'PRIVATE'
               WHEN MOD(n, 3) = 0 THEN 'EXCLUSIVO'
               ELSE 'VAREJO'
           END,
           DATE '2023-01-01' + MOD(n * 7, 365)
    FROM (SELECT LEVEL AS n FROM dual CONNECT BY LEVEL <= 240);

    INSERT INTO bn_conta
        (id_conta, id_cliente, id_agencia, numero, dt_abertura, status, saldo_inicial)
    SELECT n, MOD(n - 1, 240) + 1, MOD(n - 1, 12) + 1,
           LPAD(10000 + n, 8, '0'), DATE '2024-01-01' + MOD(n, 180),
           CASE
               WHEN n = 4 OR MOD(n, 29) = 0 THEN 'ENCERRADA'
               WHEN n = 3 OR MOD(n, 17) = 0 THEN 'BLOQUEADA'
               ELSE 'ATIVA'
           END,
           CASE n
               WHEN 1 THEN 1000
               WHEN 2 THEN 100
               WHEN 3 THEN 500
               WHEN 4 THEN 0
               WHEN 5 THEN 0
               WHEN 6 THEN 50
               ELSE 1000 + MOD(n * 47, 8000)
           END
    FROM (SELECT LEVEL AS n FROM dual CONNECT BY LEVEL <= 360);

    INSERT INTO bn_transferencia (id_transferencia, id_origem, id_destino, dt_transferencia, valor)
    SELECT n,
           7 + MOD(n * 7, 324),
           7 + MOD(n * 7 + 1 + MOD(n * 11, 323), 324),
           DATE '2025-01-01' + MOD(n * 13, 181) + 14/24,
           15 + MOD(n * 19, 180) + MOD(n * 7, 100)/100
    FROM (SELECT LEVEL AS n FROM dual CONNECT BY LEVEL <= 720);

    INSERT INTO bn_movimento
        (id_movimento, id_conta, id_transferencia, dt_movimento, tipo, categoria, valor, descricao)
    SELECT n, 7 + MOD(n - 1, 354), NULL,
           DATE '2025-01-01' + MOD(n * 7, 181) + MOD(n, 24)/24,
           CASE WHEN MOD(n, 5) < 3 THEN 'C' ELSE 'D' END,
           CASE
               WHEN MOD(n, 5) < 3 THEN 'DEPOSITO'
               WHEN MOD(n, 5) = 3 THEN 'SAQUE'
               ELSE 'TARIFA'
           END,
           CASE WHEN MOD(n, 5) = 4 THEN 7 + MOD(n, 20)/10
                ELSE 25 + MOD(n * 31, 600) + MOD(n, 100)/100 END,
           'Movimento simulado'
    FROM (SELECT LEVEL AS n FROM dual CONNECT BY LEVEL <= 4800);

    INSERT ALL
        INTO bn_movimento VALUES
            (10001, 1, NULL, DATE '2025-01-10' + 9/24, 'C', 'DEPOSITO', 300, 'Deposito')
        INTO bn_movimento VALUES
            (10002, 1, NULL, DATE '2025-01-31' + 18/24, 'D', 'SAQUE', 120, 'Saque')
        INTO bn_movimento VALUES
            (10003, 1, NULL, DATE '2025-04-12', 'D', 'SAQUE', 80, 'Saque')
        INTO bn_movimento VALUES
            (10004, 6, NULL, DATE '2025-01-18', 'D', 'TARIFA', 100, 'Tarifa acumulada')
    SELECT 1 FROM dual;

    INSERT INTO bn_movimento
        (id_movimento, id_conta, id_transferencia, dt_movimento, tipo, categoria, valor, descricao)
    SELECT 20000 + 2 * t.id_transferencia + lados.n,
           CASE lados.n WHEN 0 THEN t.id_origem ELSE t.id_destino END,
           t.id_transferencia, t.dt_transferencia,
           CASE lados.n WHEN 0 THEN 'D' ELSE 'C' END,
           'TRANSFERENCIA', t.valor, 'Transferencia entre contas'
    FROM bn_transferencia t
    CROSS JOIN (SELECT 0 AS n FROM dual UNION ALL SELECT 1 FROM dual) lados;

    INSERT INTO bn_estabelecimento (id_estabelecimento, nome, categoria)
    SELECT n, 'Estabelecimento Ficticio ' || LPAD(n, 2, '0'),
           CASE MOD(n, 6)
               WHEN 0 THEN 'MERCADO'
               WHEN 1 THEN 'TRANSPORTE'
               WHEN 2 THEN 'RESTAURANTE'
               WHEN 3 THEN 'SAUDE'
               WHEN 4 THEN 'LAZER'
               ELSE 'SERVICOS'
           END
    FROM (SELECT LEVEL AS n FROM dual CONNECT BY LEVEL <= 60);

    INSERT INTO bn_cartao (id_cartao, id_conta, final_cartao, bandeira, status, limite_total)
    SELECT id_conta, id_conta, LPAD(id_conta, 4, '0'),
           CASE MOD(id_conta, 3) WHEN 0 THEN 'ELO' WHEN 1 THEN 'VISA' ELSE 'MASTERCARD' END,
           CASE
               WHEN id_conta = 3 OR status = 'ENCERRADA' OR MOD(id_conta, 31) = 0
                   THEN 'CANCELADO'
               WHEN id_conta = 2 OR status = 'BLOQUEADA' OR MOD(id_conta, 13) = 0
                   THEN 'BLOQUEADO'
               ELSE 'ATIVO'
           END,
           CASE WHEN id_conta = 1 THEN 1500 ELSE 800 + MOD(id_conta * 131, 8500) END
    FROM bn_conta
    WHERE id_conta <= 300;

    INSERT INTO bn_fatura (id_fatura, id_cartao, competencia, dt_fechamento, dt_vencimento)
    SELECT (c.id_cartao - 1) * 7 + meses.n, c.id_cartao,
           ADD_MONTHS(DATE '2025-01-01', meses.n - 1),
           ADD_MONTHS(DATE '2025-01-01', meses.n) - 1,
           ADD_MONTHS(DATE '2025-01-01', meses.n) + 9
    FROM bn_cartao c
    CROSS JOIN (SELECT LEVEL AS n FROM dual CONNECT BY LEVEL <= 7) meses;

    INSERT INTO bn_compra
        (id_compra, id_fatura, id_estabelecimento, dt_compra, status, valor)
    SELECT f.id_fatura * 10 + itens.n, f.id_fatura,
           1 + MOD(f.id_fatura * 3 + itens.n * 7, 60),
           f.competencia + CASE
               WHEN f.competencia = DATE '2025-07-01' THEN MOD(itens.n - 1, 5)
               ELSE MOD(f.id_fatura + itens.n * 3, 26)
           END + 15/24,
           CASE
               WHEN MOD(f.id_fatura, 19) = 0 OR MOD(f.id_fatura + itens.n, 11) = 0
                   THEN 'CANCELADA'
               WHEN MOD(f.id_fatura + itens.n, 13) = 0 THEN 'RECUSADA'
               ELSE 'APROVADA'
           END,
           12 + MOD(f.id_fatura * 23 + itens.n * 31, 270) + MOD(f.id_fatura + itens.n, 100)/100
    FROM bn_fatura f
    CROSS JOIN (SELECT LEVEL AS n FROM dual CONNECT BY LEVEL <= 6) itens
    WHERE f.id_cartao <> 1
      AND MOD(f.id_fatura, 17) <> 0
      AND itens.n <= 2 + MOD(f.id_fatura, 5);

    INSERT ALL
        INTO bn_compra VALUES (1, 1, 1, DATE '2025-01-05', 'APROVADA', 200)
        INTO bn_compra VALUES (2, 2, 2, DATE '2025-02-07', 'APROVADA', 300)
        INTO bn_compra VALUES (3, 3, 3, DATE '2025-03-09', 'APROVADA', 150)
        INTO bn_compra VALUES (4, 4, 4, DATE '2025-04-11', 'CANCELADA', 75)
        INTO bn_compra VALUES (5, 5, 5, DATE '2025-05-13', 'APROVADA', 400)
        INTO bn_compra VALUES (6, 6, 6, DATE '2025-06-15', 'APROVADA', 500)
        INTO bn_compra VALUES (7, 7, 7, DATE '2025-07-05' + 15/24, 'APROVADA', 120)
        INTO bn_compra VALUES (8, 7, 8, DATE '2025-07-05', 'RECUSADA', 65)
    SELECT 1 FROM dual;

    INSERT INTO bn_pagamento (id_pagamento, id_fatura, dt_pagamento, valor, canal)
    SELECT f.id_fatura, f.id_fatura, f.dt_fechamento + 2 + 10/24,
           CASE
               WHEN MOD(f.id_fatura, 4) = 0 THEN ROUND(t.total * 0.4, 2)
               ELSE t.total
           END,
           CASE WHEN MOD(f.id_fatura, 2) = 0 THEN 'PIX' ELSE 'BOLETO' END
    FROM bn_fatura f
    JOIN (
        SELECT id_fatura, SUM(valor) AS total
        FROM bn_compra
        WHERE status = 'APROVADA'
        GROUP BY id_fatura
    ) t ON t.id_fatura = f.id_fatura
    WHERE f.id_cartao <> 1
      AND f.dt_fechamento + 2 < DATE '2025-07-06'
      AND MOD(f.id_fatura, 3) <> 0;

    INSERT ALL
        INTO bn_pagamento VALUES (5001, 1, DATE '2025-02-05', 120, 'PIX')
        INTO bn_pagamento VALUES (5002, 1, DATE '2025-02-08', 80, 'BOLETO')
        INTO bn_pagamento VALUES (5003, 2, DATE '2025-03-06', 100, 'PIX')
        INTO bn_pagamento VALUES (5004, 5, DATE '2025-06-05', 400, 'PIX')
    SELECT 1 FROM dual;

    COMMIT;
EXCEPTION
    WHEN OTHERS THEN
        ROLLBACK TO inicio_carga;
        RAISE;
END;
/
```

## 3. Conferência da carga

A primeira consulta mostra a quantidade de linhas por tabela. As outras duas devem retornar zero inconsistências.

```sql
SELECT 'BN_AGENCIA' AS tabela, COUNT(*) AS linhas FROM bn_agencia
UNION ALL SELECT 'BN_CLIENTE', COUNT(*) FROM bn_cliente
UNION ALL SELECT 'BN_CONTA', COUNT(*) FROM bn_conta
UNION ALL SELECT 'BN_TRANSFERENCIA', COUNT(*) FROM bn_transferencia
UNION ALL SELECT 'BN_MOVIMENTO', COUNT(*) FROM bn_movimento
UNION ALL SELECT 'BN_ESTABELECIMENTO', COUNT(*) FROM bn_estabelecimento
UNION ALL SELECT 'BN_CARTAO', COUNT(*) FROM bn_cartao
UNION ALL SELECT 'BN_FATURA', COUNT(*) FROM bn_fatura
UNION ALL SELECT 'BN_COMPRA', COUNT(*) FROM bn_compra
UNION ALL SELECT 'BN_PAGAMENTO', COUNT(*) FROM bn_pagamento
ORDER BY tabela;

WITH transferencias_inconsistentes AS (
    SELECT t.id_transferencia
    FROM bn_transferencia t
    LEFT JOIN bn_movimento m ON m.id_transferencia = t.id_transferencia
    GROUP BY t.id_transferencia
    HAVING COUNT(m.id_movimento) <> 2
       OR SUM(CASE WHEN m.tipo = 'D' AND m.id_conta = t.id_origem
                        AND m.valor = t.valor AND m.dt_movimento = t.dt_transferencia
                   THEN 1 ELSE 0 END) <> 1
       OR SUM(CASE WHEN m.tipo = 'C' AND m.id_conta = t.id_destino
                        AND m.valor = t.valor AND m.dt_movimento = t.dt_transferencia
                   THEN 1 ELSE 0 END) <> 1
)
SELECT COUNT(*) AS transferencias_inconsistentes
FROM transferencias_inconsistentes;

WITH compras AS (
    SELECT id_fatura, SUM(valor) AS total
    FROM bn_compra
    WHERE status = 'APROVADA'
    GROUP BY id_fatura
),
pagamentos AS (
    SELECT id_fatura, SUM(valor) AS total
    FROM bn_pagamento
    GROUP BY id_fatura
)
SELECT COUNT(*) AS faturas_com_pagamento_excedente
FROM pagamentos p
LEFT JOIN compras c ON c.id_fatura = p.id_fatura
WHERE p.total > NVL(c.total, 0);
```

### Mapa para os testes

| Conta | Status | Saldo em 05/07/2025 |
|---:|---|---:|
| 1 | ATIVA | 1.100,00 |
| 2 | ATIVA | 100,00 |
| 3 | BLOQUEADA | 500,00 |
| 4 | ENCERRADA | 0,00 |
| 5 | ATIVA | 0,00 |
| 6 | ATIVA | -50,00 |

A conta 5 tem saldo inicial zero e nenhum movimento. O cartão 1 está ativo, tem limite de R$ 1.500,00 e pertence à conta 1. O cartão 2 está bloqueado e o cartão 3 está cancelado.

| Fatura do cartão 1 | Competência | Compras aprovadas | Pagamentos | Saldo | Estado em 05/07/2025 |
|---:|---|---:|---:|---:|---|
| 1 | Jan/2025 | 200,00 | 200,00 | 0,00 | PAGA |
| 2 | Fev/2025 | 300,00 | 100,00 | 200,00 | VENCIDA |
| 3 | Mar/2025 | 150,00 | 0,00 | 150,00 | VENCIDA |
| 4 | Abr/2025 | 0,00 | 0,00 | 0,00 | SEM_CONSUMO |
| 5 | Mai/2025 | 400,00 | 400,00 | 0,00 | PAGA |
| 6 | Jun/2025 | 500,00 | 0,00 | 500,00 | A_VENCER |
| 7 | Jul/2025 | 120,00 | 0,00 | 120,00 | ABERTA |

## 4. Exercícios

Use a carga original como ponto de partida. Nos exercícios 8 e 9, desfaça cada alteração de teste com `ROLLBACK` antes de partir para o próximo cenário. Ao conferir valores exibidos, considere que as configurações regionais da sessão podem mudar o separador decimal.

### 1. Resumo de conta em bloco anônimo

Declare um ID de conta e uma data de corte. Busque o nome do titular, o status e o saldo de abertura via `SELECT INTO`. Calcule os totais de crédito e débito até a data de corte, e imprima o resumo com `DBMS_OUTPUT.PUT_LINE`. Use `%TYPE` nas variáveis que correspondem a colunas e trate `NO_DATA_FOUND` para um ID inexistente.

**Confira** a conta 1 em 31/01/2025. O crédito é 300,00, o débito é 120,00 e o saldo é 1.180,00. A conta 5 tem totais iguais a zero. O ID 9999 deve exibir uma mensagem de conta inexistente.

### 2. Classificação das faturas com `CASE WHEN`

Monte uma consulta com ID da fatura, competência, vencimento, total aprovado, total pago, saldo e situação para o cartão 1. Agregue compras e pagamentos separadamente antes de juntá-los à fatura. Traga também faturas sem compras aprovadas ou sem pagamentos.

Aplique as condições nesta ordem:

1. `SEM_CONSUMO` se o total aprovado for zero.
2. `PAGA` se o saldo for zero após os pagamentos.
3. `ABERTA` se a data de corte for igual ou anterior ao fechamento.
4. `VENCIDA` se a data de corte for posterior ao vencimento.
5. `A_VENCER` nos demais casos.

**Confira** as sete linhas na tabela de testes. A fatura 1 tem dois pagamentos e deve mostrar 200,00 em cada total. A compra recusada da fatura 7 fica fora do total.

### 3. Extrato com cursor explícito

Em um bloco anônimo, declare um cursor para os movimentos de uma conta entre duas datas inclusivas. Utilize `OPEN`, `FETCH`, `EXIT WHEN cursor%NOTFOUND` e `CLOSE`. Ordene por data e ID do movimento. Calcule o saldo imediatamente anterior ao início do período e atualize o saldo acumulado a cada linha. Exiba data, descrição, valor com sinal e saldo após o lançamento. Informe quando o período estiver sem movimentos.

**Confira** a conta 1 de 01/01/2025 a 31/01/2025. O saldo parte de 1.000,00 e passa por 1.300,00 e 1.180,00. Para 01/04/2025 a 30/04/2025, o saldo inicial do período é 1.180,00 e o final é 1.100,00. A conta 5 deve exibir a mensagem de extrato vazio.

### 4. Gastos por categoria com cursor parametrizado

Declare um cursor com parâmetros para cartão e competência. Agrupe as compras aprovadas pela categoria do estabelecimento. Use `FOR registro IN cursor(...)` para imprimir categoria, número de compras e valor total. Ordene do maior para o menor gasto e use a categoria como desempate. Ao final, mostre o total geral do mês, mesmo quando ele for zero.

**Confira** o cartão 1. Em fevereiro, existe uma compra de 300,00 em `RESTAURANTE`. Em abril, o total é zero. Em julho, existe uma compra aprovada de 120,00 em `TRANSPORTE`.

### 5. Função de saldo em uma data

Implemente `fn_saldo_conta(p_id_conta NUMBER, p_data DATE) RETURN NUMBER`. A função deve somar saldo de abertura e movimentos até o fim do dia indicado. Use `RAISE_APPLICATION_ERROR` para parâmetros obrigatórios ausentes, conta inexistente e data anterior à abertura. O status da conta é cadastral e o saldo pode ser consultado para qualquer status.

**Confira** com `SELECT fn_saldo_conta(1, DATE '2025-01-31') FROM dual`. O retorno deve ser 1.180,00. Na data de referência, as contas 3, 5 e 6 retornam 500,00, 0,00 e -50,00, respectivamente. Teste também o ID 9999 e uma data como 01/01/2023.

### 6. Função de limite disponível no cartão

Implemente `fn_limite_disponivel(p_id_cartao NUMBER) RETURN NUMBER` para a fotografia de 05/07/2025. Para cada fatura do cartão, some compras aprovadas e subtraia pagamentos até essa data. Some os saldos em aberto, incluindo a fatura que ainda está aberta. Subtraia esse total do limite cadastrado. Quando o resultado for negativo, retorne zero. Retorne zero para cartões bloqueados ou cancelados e gere um erro de aplicação para cartão inexistente ou parâmetro nulo.

**Confira** o cartão 1. A exposição é 970,00 e o limite disponível é 530,00. Os cartões 2 e 3 retornam zero.

### 7. Encerramento antecipado com `GOTO`

Em um bloco anônimo, percorra em ordem crescente de ID as contas de 1 a 5 usando um cursor `FOR LOOP`. Ao identificar a primeira conta bloqueada ou encerrada, guarde o ID, o status e a quantidade de contas examinadas. Use `GOTO` para saltar para o rótulo `<<emitir_resultado>>`, que fica depois do laço e imediatamente antes da instrução que imprime o resultado. Ao chegar ao fim do laço sem encontrar restrição, mostre uma mensagem de ausência de ocorrências.

**Confira** o intervalo de 1 a 5. A saída identifica a conta 3, com status `BLOQUEADA`, após examinar três contas. Repita com o intervalo de 1 a 2 para exercitar o fluxo sem ocorrência. Consulte as restrições de salto entre blocos na [referência de `GOTO` da Oracle](https://docs.oracle.com/en/database/oracle/oracle-database/19/lnpls/GOTO-statement.html).

### 8. Procedure de transferência

Implemente `pr_transferir(p_id_origem IN NUMBER, p_id_destino IN NUMBER, p_valor IN NUMBER, p_id_transferencia OUT NUMBER)`. Fixe a data dos lançamentos em `DATE '2025-07-05'` para o treino. Valide parâmetros obrigatórios, contas distintas e valor positivo, representável em `NUMBER(12,2)` e com até duas casas decimais. Exija que as duas contas existam, estejam abertas na data da operação e tenham status `ATIVA`.

Bloqueie as duas linhas de conta com `SELECT ... FOR UPDATE`, em ordem crescente de ID, antes de consultar o saldo. Use a função do exercício 5 para rejeitar saldo insuficiente. Registre a transferência e os dois movimentos com as respectivas sequências e devolva o ID criado. Use `SAVEPOINT` e `ROLLBACK TO` se houver erro, e propague a falha ao chamador. Deixe a decisão de confirmar ou desfazer a transação para quem chama.

**Confira** uma transferência de 250,00 da conta 1 para a 2. Os saldos passam para 850,00 e 350,00 e aparecem dois movimentos associados ao mesmo ID. Teste origem igual ao destino, valor zero, valor de 2.000,00 e destino bloqueado (conta 3). Nos casos rejeitados, as tabelas devem manter as contagens originais.

### 9. Procedure de pagamento parcial de fatura

Implemente `pr_pagar_fatura(p_id_fatura IN NUMBER, p_valor IN NUMBER, p_canal IN VARCHAR2, p_id_pagamento OUT NUMBER)`, com data de pagamento fixa em `DATE '2025-07-05'`. Valide os campos obrigatórios, o valor positivo com até duas casas decimais e o canal `PIX` ou `BOLETO`. O cenário permite pagar faturas após o dia do fechamento, inclusive vencidas. Um cartão bloqueado ou cancelado ainda pode ter suas faturas quitadas.

Bloqueie a linha da fatura com `SELECT ... FOR UPDATE` antes de apurar as compras aprovadas e os pagamentos já registrados até a data. Rejeite valor acima do saldo e fatura sem dívida. Grave o pagamento usando a sequência e devolva o ID criado. Use `SAVEPOINT` para desfazer as alterações da chamada caso ela falhe. O chamador decide se confirma ou desfaz a transação.

**Confira** pagamentos de 60,00 e 140,00 na fatura 2, na mesma transação. Após o primeiro, o saldo fica em 140,00 e o limite disponível do cartão 1 sobe para 590,00. Após o segundo, a fatura fica `PAGA` e o limite sobe para 730,00. Na carga original, tente também pagar 201,00 na fatura 2, pagar a fatura 7 ainda aberta e usar um canal inválido.

### 10. Procedure de relatório de cobrança

Implemente `pr_relatorio_cobranca(p_data IN DATE)`. Use um cursor parametrizado para percorrer cartões de qualquer status que tenham faturas vencidas com saldo positivo em `p_data`. Mostre uma linha por cartão com ID, titular, status do cartão, quantidade de faturas vencidas, saldo vencido total e maior número de dias em atraso. Conte os dias a partir do vencimento mais antigo ainda em aberto. Some os saldos pendentes das faturas vencidas para obter um total geral.

Use `CASE WHEN` para classificar como `ALTA` os cartões com pelo menos 60 dias de atraso ou R$ 1.000,00 vencidos. Classifique como `MEDIA` os demais com pelo menos 30 dias de atraso ou R$ 500,00 vencidos, e como `BAIXA` os restantes. Ordene pelo maior saldo vencido e desempate pelo ID do cartão. Exiba uma mensagem quando o cursor estiver vazio.

**Confira** em 05/07/2025. O cartão 1 tem duas faturas vencidas, R$ 350,00 em atraso, 117 dias desde o vencimento mais antigo e prioridade `ALTA`. A fatura 6 ainda está no prazo. Repita em 10/02/2025 para obter um relatório sem cartões em atraso.

## Referências Oracle

- [Blocos PL/SQL](https://docs.oracle.com/en/database/oracle/oracle-database/19/lnpls/plsql-block.html)
- [Processamento de resultados com cursores](https://docs.oracle.com/en/database/oracle/oracle-database/19/lnpls/processing-query-result-sets.html)
- [Literais SQL, incluindo datas](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/Literals.html)
