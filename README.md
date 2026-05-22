# Banco de Dados Vetorizado com PostgreSQL + pgvector

Este repositório fornece uma infraestrutura **Plug & Play** para IA com suporte a embeddings e busca semântica, usando PostgreSQL com a extensão **pgvector**.

## Subir

```bash
docker-compose up -d
```

## Destruir
```bash
docker-compose down -v
```

## Credenciais
```bash
Usuário: admin
Senha: admin123
Banco: vector_db
Porta: 5432
```

## Verificação pgvector

Após subir o container, executar:
```bash
docker exec -it ia-vector-db psql -U admin -d vector_db -c "\dx"
```
Deve listar a extensão vector.

## Estrutura
```bash
docker-compose.yml → Configuração do container PostgreSQL com pgvector.
```
```bash
init.sql → Script inicial que ativa a extensão e cria tabela de exemplo.
```
```bash
README.md → Instruções de uso e credenciais.
```