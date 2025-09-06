# Documentação Completa do Projeto FastAPI

## Índice
1. [Requisitos do Sistema](#requisitos-do-sistema)
2. [Configuração do Ambiente](#configuração-do-ambiente)
3. [Estrutura do Projeto](#estrutura-do-projeto)
4. [Instalação das Dependências](#instalação-das-dependências)
5. [Código do Projeto](#código-do-projeto)
6. [Executando a API](#executando-a-api)
7. [Endpoints Disponíveis](#endpoints-disponíveis)
8. [Documentação Interativa](#documentação-interativa)
9. [Testando a API](#testando-a-api)
10. [Troubleshooting](#troubleshooting)

## Requisitos do Sistema

- Python 3.7 ou superior
- pip (gerenciador de pacotes Python)
- Terminal/Command Prompt

## Configuração do Ambiente

1. **Criar o diretório do projeto**
   ```bash
   mkdir fastapi_example
   cd fastapi_example
   ```

2. **Criar e ativar o ambiente virtual**
   ```bash
   # Criar o ambiente virtual
   python -m venv .venv

   # Ativar o ambiente virtual no Linux/MacOS
   source .venv/bin/activate

   # Ativar o ambiente virtual no Windows
   # .venv\Scripts\activate
   ```

## Estrutura do Projeto

A estrutura básica do projeto é a seguinte:

```
fastapi_example/
│
├── .venv/                  # Ambiente virtual Python
├── main.py                 # Arquivo principal da aplicação
├── requirements.txt        # Dependências do projeto
└── README.md              # Documentação básica
```

## Instalação das Dependências

1. **Instalar as bibliotecas necessárias**
   ```bash
   pip install fastapi uvicorn
   ```

2. **Criar/Atualizar o arquivo requirements.txt**
   ```bash
   pip freeze > requirements.txt
   ```

   Ou criar manualmente com as seguintes dependências:
   ```
   fastapi>=0.68.0,<0.69.0
   uvicorn>=0.15.0,<0.16.0
   pydantic>=1.8.0,<2.0.0
   ```

3. **Instalar dependências a partir do requirements.txt**
   ```bash
   pip install -r requirements.txt
   ```

## Código do Projeto

O arquivo `main.py` contém o código principal da aplicação:

```python
from fastapi import FastAPI
from typing import Optional

app = FastAPI()

@app.get("/")
async def read_root():
    return {"Hello": "World"}

@app.get("/items/{item_id}")
async def read_item(item_id: int, q: Optional[str] = None):
    return {"item_id": item_id, "q": q}
```

### Explicação do Código

- `from fastapi import FastAPI`: Importa a classe principal do FastAPI
- `from typing import Optional`: Importa o tipo Optional para parâmetros opcionais
- `app = FastAPI()`: Cria uma instância da aplicação FastAPI
- Dois endpoints são definidos:
  - `/`: Rota raiz que retorna uma mensagem "Hello World"
  - `/items/{item_id}`: Rota parametrizada que aceita um ID e um parâmetro de query opcional

## Executando a API

1. **Iniciar o servidor**
   ```bash
   # Usando o uvicorn diretamente do ambiente virtual
   .venv/bin/uvicorn main:app --reload
   ```

   O servidor iniciará em `http://127.0.0.1:8000`

   Flags importantes:
   - `--reload`: Reinicia o servidor automaticamente quando há mudanças no código
   - `--host 0.0.0.0`: Permite acesso externo ao servidor
   - `--port 8080`: Altera a porta padrão (8000)

2. **Parar o servidor**
   - Pressione `Ctrl+C` no terminal
   - Ou use o comando: `pkill -f "uvicorn main:app"`

## Endpoints Disponíveis

1. **GET /** 
   - Descrição: Retorna uma mensagem de boas-vindas
   - Resposta: `{"Hello": "World"}`
   - Exemplo de uso: `curl http://localhost:8000/`

2. **GET /items/{item_id}**
   - Descrição: Retorna informações sobre um item específico
   - Parâmetros:
     - `item_id` (path parameter, int): ID do item
     - `q` (query parameter, opcional): Parâmetro de consulta
   - Resposta: `{"item_id": item_id, "q": q}`
   - Exemplo de uso: 
     - `curl http://localhost:8000/items/5`
     - `curl http://localhost:8000/items/5?q=test`

## Documentação Interativa

O FastAPI gera automaticamente documentação interativa para sua API.

1. **Swagger UI**
   - URL: `http://127.0.0.1:8000/docs`
   - Interface interativa completa
   - Permite testar endpoints diretamente no navegador

2. **ReDoc**
   - URL: `http://127.0.0.1:8000/redoc`
   - Documentação alternativa
   - Mais focada na leitura

## Testando a API

Você pode testar a API de várias maneiras:

1. **Usando o navegador**
   - Acesse `http://localhost:8000/`
   - Acesse `http://localhost:8000/items/5`

2. **Usando cURL**
   ```bash
   # Testar endpoint raiz
   curl http://localhost:8000/

   # Testar endpoint de items
   curl http://localhost:8000/items/5
   curl http://localhost:8000/items/5?q=test
   ```

3. **Usando a documentação interativa**
   - Acesse `http://localhost:8000/docs`
   - Clique no endpoint que deseja testar
   - Clique em "Try it out"
   - Preencha os parâmetros necessários
   - Clique em "Execute"

## Troubleshooting

1. **Erro: Address already in use**
   - Problema: A porta 8000 já está em uso
   - Solução: 
     ```bash
     # Encontrar e matar o processo
     lsof -i :8000
     kill -9 <PID>
     # Ou iniciar o servidor em outra porta
     uvicorn main:app --port 8001 --reload
     ```

2. **Erro: Module not found**
   - Problema: Ambiente virtual não ativado ou dependências não instaladas
   - Solução: 
     ```bash
     source .venv/bin/activate
     pip install -r requirements.txt
     ```

3. **Erro: Permission denied**
   - Problema: Sem permissão para executar o script
   - Solução:
     ```bash
     chmod +x .venv/bin/uvicorn
     ```
