
-- =====================================================
-- PROJETO FINANCEIRO
-- Banco de dados PostgreSQL
-- =====================================================


-- 1. CRIACAO DAS TABELAS
-- =====================================================

CREATE TABLE IF NOT EXISTS usuarios (
    id_usuario SERIAL PRIMARY KEY,
    nome VARCHAR(100),
    email VARCHAR(150),
    senha VARCHAR(255),
    saldo_inicial DECIMAL(10,2) DEFAULT 0,
    limite_mensal DECIMAL(10,2) DEFAULT 0
);


CREATE TABLE IF NOT EXISTS categorias (
    id_categoria SERIAL PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    tipo VARCHAR(20) NOT NULL
);


CREATE TABLE IF NOT EXISTS transacoes (
    id_transacao SERIAL PRIMARY KEY,
    descricao VARCHAR(150) NOT NULL,
    valor DECIMAL(10,2) NOT NULL,
    tipo VARCHAR(20) NOT NULL,
    data_transacao DATE NOT NULL,
    id_usuario INTEGER NOT NULL REFERENCES usuarios(id_usuario),
    id_categoria INTEGER NOT NULL REFERENCES categorias(id_categoria)
);


-- 2. CADASTRO DAS CATEGORIAS
-- =====================================================

INSERT INTO categorias (nome, tipo)
SELECT 'Alimentação', 'Saída'
WHERE NOT EXISTS (
    SELECT 1 FROM categorias WHERE nome = 'Alimentação'
);

INSERT INTO categorias (nome, tipo)
SELECT 'Transporte', 'Saída'
WHERE NOT EXISTS (
    SELECT 1 FROM categorias WHERE nome = 'Transporte'
);

INSERT INTO categorias (nome, tipo)
SELECT 'Moradia', 'Saída'
WHERE NOT EXISTS (
    SELECT 1 FROM categorias WHERE nome = 'Moradia'
);

INSERT INTO categorias (nome, tipo)
SELECT 'Lazer', 'Saída'
WHERE NOT EXISTS (
    SELECT 1 FROM categorias WHERE nome = 'Lazer'
);

INSERT INTO categorias (nome, tipo)
SELECT 'Salário', 'Entrada'
WHERE NOT EXISTS (
    SELECT 1 FROM categorias WHERE nome = 'Salário'
);

INSERT INTO categorias (nome, tipo)
SELECT 'Investimentos', 'Entrada'
WHERE NOT EXISTS (
    SELECT 1 FROM categorias WHERE nome = 'Investimentos'
);


-- 3. EXEMPLO DE CADASTRO DE USUARIOS
-- =====================================================
-- Os usuarios reais ja cadastrados nao precisam
-- ser inseridos novamente.
--
-- Exemplo para um banco novo:
--
-- INSERT INTO usuarios
-- (nome, email, senha, saldo_inicial, limite_mensal)
-- VALUES
-- ('Gustavo', 'gustavo@exemplo.com',
--  'HASH_DE_EXEMPLO', 0, 300),
-- ('Vinicio', 'vinicio@exemplo.com',
--  'HASH_DE_EXEMPLO', 0, 200),
-- ('Francesco', 'francesco@exemplo.com',
--  'HASH_DE_EXEMPLO', 0, 200);


-- 4. EXEMPLO DE LANCAMENTO DE TRANSACOES
-- =====================================================
-- IDs de exemplo:
-- Usuario 1 = Gustavo
-- Usuario 2 = Vinicio
-- Usuario 3 = Francesco
--
-- Categorias:
-- 1 = Alimentação
-- 2 = Transporte
-- 3 = Moradia
-- 4 = Lazer
-- 5 = Salário
-- 6 = Investimentos
--
-- Confira os IDs antes de executar os exemplos.
--
-- INSERT INTO transacoes
-- (descricao, valor, tipo, data_transacao,
--  id_usuario, id_categoria)
-- VALUES
-- ('Salário', 600, 'Entrada', CURRENT_DATE, 1, 5),
-- ('Passagem de ônibus', 100, 'Saída', CURRENT_DATE, 1, 2),
-- ('Almoço', 25, 'Saída', CURRENT_DATE, 2, 1);


-- 5. FUNCAO PARA VERIFICAR O SALDO
-- =====================================================

CREATE OR REPLACE FUNCTION verificar_saldo()
RETURNS TRIGGER AS $$
DECLARE
    saldo_disponivel DECIMAL(10,2);
BEGIN

    SELECT
        u.saldo_inicial + COALESCE(
            SUM(
                CASE
                    WHEN LOWER(TRIM(t.tipo)) = 'entrada'
                        THEN t.valor
                    WHEN LOWER(TRIM(t.tipo)) IN ('saída', 'saida')
                        THEN -t.valor
                    ELSE 0
                END
            ), 0
        )
    INTO saldo_disponivel
    FROM usuarios u
    LEFT JOIN transacoes t
        ON t.id_usuario = u.id_usuario
        AND t.id_transacao IS DISTINCT FROM NEW.id_transacao
    WHERE u.id_usuario = NEW.id_usuario
    GROUP BY u.id_usuario, u.saldo_inicial;

    IF LOWER(TRIM(NEW.tipo)) IN ('saída', 'saida')
       AND NEW.valor > saldo_disponivel THEN

        RAISE EXCEPTION
        'Saldo insuficiente! Saldo disponível: R$ %',
        saldo_disponivel;

    END IF;

    RETURN NEW;
END;
$$ LANGUAGE plpgsql;


-- 6. TRIGGER PARA IMPEDIR SALDO NEGATIVO
-- =====================================================

DROP TRIGGER IF EXISTS impedir_saldo_negativo
ON transacoes;

CREATE TRIGGER impedir_saldo_negativo
BEFORE INSERT OR UPDATE ON transacoes
FOR EACH ROW
EXECUTE FUNCTION verificar_saldo();


-- 7. RELATORIO DE LIMITE MENSAL
-- =====================================================

CREATE OR REPLACE VIEW relatorio_limite_mensal AS
SELECT
    u.id_usuario,
    u.nome AS usuario,
    u.limite_mensal,

    COALESCE(SUM(
        CASE
            WHEN LOWER(TRIM(t.tipo)) IN ('saída', 'saida')
            THEN t.valor
            ELSE 0
        END
    ), 0) AS total_gasto,

    u.limite_mensal - COALESCE(SUM(
        CASE
            WHEN LOWER(TRIM(t.tipo)) IN ('saída', 'saida')
            THEN t.valor
            ELSE 0
        END
    ), 0) AS limite_restante,

    CASE
        WHEN u.limite_mensal = 0
            THEN 'Defina um limite'
        WHEN COALESCE(SUM(
            CASE
                WHEN LOWER(TRIM(t.tipo)) IN ('saída', 'saida')
                THEN t.valor ELSE 0
            END
        ), 0) > u.limite_mensal
            THEN 'Limite ultrapassado'
        WHEN COALESCE(SUM(
            CASE
                WHEN LOWER(TRIM(t.tipo)) IN ('saída', 'saida')
                THEN t.valor ELSE 0
            END
        ), 0) >= u.limite_mensal * 0.8
            THEN 'Limite atingido'
        WHEN COALESCE(SUM(
            CASE
                WHEN LOWER(TRIM(t.tipo)) IN ('saída', 'saida')
                THEN t.valor ELSE 0
            END
        ), 0) >= u.limite_mensal * 0.6
            THEN 'Atenção'
        ELSE 'Normal'
    END AS situacao

FROM usuarios u
LEFT JOIN transacoes t
    ON u.id_usuario = t.id_usuario
    AND DATE_TRUNC('month', t.data_transacao) =
        DATE_TRUNC('month', CURRENT_DATE)

GROUP BY
    u.id_usuario,
    u.nome,
    u.limite_mensal;


-- 8. RELATORIO FINANCEIRO MENSAL
-- =====================================================

CREATE OR REPLACE VIEW relatorio_financeiro_mensal AS
SELECT
    u.id_usuario,
    u.nome AS usuario,

    COALESCE(SUM(
        CASE
            WHEN LOWER(TRIM(t.tipo)) = 'entrada'
            THEN t.valor ELSE 0
        END
    ), 0) AS total_entradas,

    COALESCE(SUM(
        CASE
            WHEN LOWER(TRIM(t.tipo)) IN ('saída', 'saida')
            THEN t.valor ELSE 0
        END
    ), 0) AS total_saidas,

    COALESCE(SUM(
        CASE
            WHEN LOWER(TRIM(t.tipo)) = 'entrada'
            THEN t.valor
            WHEN LOWER(TRIM(t.tipo)) IN ('saída', 'saida')
            THEN -t.valor
            ELSE 0
        END
    ), 0) AS resultado_mensal

FROM usuarios u
LEFT JOIN transacoes t
    ON u.id_usuario = t.id_usuario
    AND DATE_TRUNC('month', t.data_transacao) =
        DATE_TRUNC('month', CURRENT_DATE)

GROUP BY u.id_usuario, u.nome;


-- 9. RELATORIO DE GASTOS POR CATEGORIA
-- =====================================================

CREATE OR REPLACE VIEW relatorio_gastos_categoria AS
SELECT
    u.nome AS usuario,
    c.nome AS categoria,
    SUM(t.valor) AS total_gasto

FROM transacoes t
INNER JOIN usuarios u
    ON t.id_usuario = u.id_usuario

INNER JOIN categorias c
    ON t.id_categoria = c.id_categoria

WHERE LOWER(TRIM(t.tipo)) IN ('saída', 'saida')
AND DATE_TRUNC('month', t.data_transacao) =
    DATE_TRUNC('month', CURRENT_DATE)

GROUP BY u.nome, c.nome;


-- 10. RELATORIO HISTORICO MENSAL
-- =====================================================

CREATE OR REPLACE VIEW relatorio_historico_mensal AS
SELECT
    u.nome AS usuario,

    DATE_TRUNC('month', t.data_transacao)::DATE AS mes,

    SUM(
        CASE
            WHEN LOWER(TRIM(t.tipo)) = 'entrada'
            THEN t.valor ELSE 0
        END
    ) AS total_entradas,

    SUM(
        CASE
            WHEN LOWER(TRIM(t.tipo)) IN ('saída', 'saida')
            THEN t.valor ELSE 0
        END
    ) AS total_gastos,

    SUM(
        CASE
            WHEN LOWER(TRIM(t.tipo)) = 'entrada'
            THEN t.valor
            WHEN LOWER(TRIM(t.tipo)) IN ('saída', 'saida')
            THEN -t.valor
            ELSE 0
        END
    ) AS resultado_mensal

FROM transacoes t
INNER JOIN usuarios u
    ON t.id_usuario = u.id_usuario

GROUP BY
    u.nome,
    DATE_TRUNC('month', t.data_transacao);


-- 11. PAINEL FINANCEIRO COMPLETO
-- =====================================================

CREATE OR REPLACE VIEW painel_completo AS

WITH movimentacoes AS (
    SELECT
        u.id_usuario,
        u.nome AS usuario,
        u.saldo_inicial,
        u.limite_mensal,

        t.id_transacao,
        t.descricao,
        t.valor,
        t.tipo,
        t.data_transacao,

        c.nome AS categoria

    FROM usuarios u

    LEFT JOIN transacoes t
        ON u.id_usuario = t.id_usuario

    LEFT JOIN categorias c
        ON t.id_categoria = c.id_categoria
),

resumos AS (
    SELECT
        u.id_usuario,

        COALESCE(SUM(
            CASE
                WHEN LOWER(TRIM(t.tipo)) = 'entrada'
                THEN t.valor
                ELSE 0
            END
        ), 0) AS total_entradas,

        COALESCE(SUM(
            CASE
                WHEN LOWER(TRIM(t.tipo)) IN ('saída', 'saida')
                THEN t.valor
                ELSE 0
            END
        ), 0) AS total_gastos,

        COALESCE(SUM(
            CASE
                WHEN LOWER(TRIM(t.tipo)) = 'entrada'
                THEN t.valor
                WHEN LOWER(TRIM(t.tipo)) IN ('saída', 'saida')
                THEN -t.valor
                ELSE 0
            END
        ), 0) AS movimentacao_total

    FROM usuarios u

    LEFT JOIN transacoes t
        ON u.id_usuario = t.id_usuario

    GROUP BY u.id_usuario
),

resumos_mes AS (
    SELECT
        u.id_usuario,

        COALESCE(SUM(
            CASE
                WHEN LOWER(TRIM(t.tipo)) = 'entrada'
                THEN t.valor
                ELSE 0
            END
        ), 0) AS entradas_mes,

        COALESCE(SUM(
            CASE
                WHEN LOWER(TRIM(t.tipo)) IN ('saída', 'saida')
                THEN t.valor
                ELSE 0
            END
        ), 0) AS gastos_mes

    FROM usuarios u

    LEFT JOIN transacoes t
        ON u.id_usuario = t.id_usuario
        AND DATE_TRUNC('month', t.data_transacao) =
            DATE_TRUNC('month', CURRENT_DATE)

    GROUP BY u.id_usuario
)

SELECT
    m.id_usuario,
    m.usuario,

    m.id_transacao,
    m.descricao,
    m.categoria,
    m.valor,
    m.tipo,
    m.data_transacao,

    r.total_entradas,
    r.total_gastos,

    rm.entradas_mes,
    rm.gastos_mes,

    rm.entradas_mes - rm.gastos_mes
        AS resultado_mensal,

    m.saldo_inicial + r.movimentacao_total
        AS saldo_atual,

    m.limite_mensal,

    m.limite_mensal - rm.gastos_mes
        AS limite_restante,

    CASE
        WHEN m.limite_mensal = 0
            THEN 'Defina um limite'
        WHEN rm.gastos_mes > m.limite_mensal
            THEN 'Limite ultrapassado'
        WHEN rm.gastos_mes >= m.limite_mensal * 0.8
            THEN 'Em risco'
        WHEN rm.gastos_mes >= m.limite_mensal * 0.6
            THEN 'Atenção'
        ELSE 'Normal'
    END AS situacao

FROM movimentacoes m

INNER JOIN resumos r
    ON m.id_usuario = r.id_usuario

INNER JOIN resumos_mes rm
    ON m.id_usuario = rm.id_usuario;


-- 12. CONSULTAS PARA VISUALIZAR OS RESULTADOS
-- =====================================================

-- Ver todos os usuarios
SELECT * FROM usuarios;

-- Ver todas as categorias
SELECT * FROM categorias;

-- Ver todas as transacoes
SELECT * FROM transacoes;

-- Ver limite mensal e situacao
SELECT * FROM relatorio_limite_mensal;

-- Ver entradas, saidas e resultado
SELECT * FROM relatorio_financeiro_mensal;

-- Ver gastos por categoria
SELECT * FROM relatorio_gastos_categoria;

-- Ver historico mensal
SELECT *
FROM relatorio_historico_mensal
ORDER BY mes DESC, usuario;

-- Ver o painel completo
SELECT *
FROM painel_completo
ORDER BY usuario, data_transacao;
