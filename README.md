-- Tabela de produtores
CREATE TABLE pais (
  id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  nome TEXT,
  website TEXT
);

-- Tabela de bebidas com chave estrangeira
CREATE TABLE regulamentação ambiental (
  id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  nome TEXT,
  fonte energetica TEXT,
  reuso da agua TEXT,
  produtor_id BIGINT REFERENCES produtores(id)  -- 🔗 Aqui está a conexão!
);
