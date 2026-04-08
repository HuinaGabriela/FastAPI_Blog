🧠 Instalando e usando Poetry + FastAPI no Windows

🔹 1. Instalar o Poetry no Windows

Execute este comando no PowerShell:
(Invoke-WebRequest -Uri https://install.python-poetry.org -UseBasicParsing).Content | python -

Depois verifique se instalou corretamente:
poetry --version

⚠️ Se der erro:
Pode ser que o Poetry não esteja no PATH
Durante a instalação aparece um caminho (ex: C:\Users\SeuUsuario\AppData\Roaming\Python\Scripts)
Você precisa adicionar esse caminho nas variáveis de ambiente

🔁 Muito importante:
Reinicie o computador
Só fechar e abrir o PowerShell não resolve

🔹 2. Criar um projeto com Poetry

No diretório do projeto:

poetry init

Você vai responder algumas perguntas:
Package name: (nome do projeto)
Version: (padrão 0.1.0)
Description: (pode deixar vazio)
Author: (seu nome/email)
License: (opcional)
Python: >=3.12 (ou sua versão)

Quando perguntar:
Would you like to define your main dependencies interactively?

Digite:

no

Depois:

Would you like to define your development dependencies interactively?

Digite:

no

📄 Arquivo gerado: pyproject.toml
Ele será criado automaticamente com estrutura parecida com:

[project]
name = "apis assincronas com fastapi"
version = "0.1.0"
description = ""
authors = [
    {name = "Gabyh",email = "82336854+HuinaGabriela@users.noreply.github.com"}
]
requires-python = ">=3.12"
dependencies = []

[build-system]
requires = ["poetry-core>=2.0.0,<3.0.0"]
build-backend = "poetry.core.masonry.api"

Confirme com:
yes

🔹 3. Criar ambiente virtual + instalar FastAPI

Execute:

poetry add fastapi
✔️ O que acontece aqui:
O Poetry cria automaticamente um ambiente virtual
Instala o FastAPI e suas dependências

Exemplo de caminho criado:
C:\Users\Administrador\AppData\Local\pypoetry\Cache\virtualenvs\...

🔹 4. Ver informações do ambiente virtual
poetry env info

👉 Copie o caminho completo do ambiente virtual

Exemplo:
C:\Users\Administrador\AppData\Local\pypoetry\Cache\virtualenvs\dio-blog-xxxx-py3.12

🔹 5. Configurar no VS Code

Pressione:

Ctrl + Shift + P

Digite:

Python: Select Interpreter
Cole o caminho copiado
Pressione Enter

📌 Resultado esperado:
O VS Code passa a usar o ambiente virtual do Poetry
Arquivo poetry.lock aparece no projeto

🔹 6. Instalar Uvicorn (servidor)

Entre na pasta do projeto (se necessário):

cd .\Dio-blog\

Instale o Uvicorn:

poetry add "uvicorn[standard]"
✔️ Verificação:

No pyproject.toml deve aparecer algo como:

"uvicorn[standard] (>=0.42.0,<0.43.0)"

🔹 7. Testar instalação no Python

Abra o terminal e digite:

python

Depois:

import fastapi

Se não der erro, está funcionando ✅

🔍 Verificar conteúdos do pacote:
dir(fastapi)
🔢 Ver versão instalada:
fastapi.__version__

Exemplo:

'0.116.1'

🔹 8. Executar aplicação FastAPI

Use um dos comandos:

poetry run uvicorn main:app --reload

ou

poetry run uvicorn src.main:app --reload

(depende da estrutura do seu projeto)

🌐 Acessar no navegador

Abra:

http://127.0.0.1:8000
📌 Exemplos de rotas:
http://127.0.0.1:8000/posts/flask
http://127.0.0.1:8000/posts/fastapi
http://127.0.0.1:8000/posts/django
🔹 9. Executar testes

(Espaço reservado — você pode adicionar depois os comandos de teste como pytest)

🔹 10. Estudo importante

👉 Estudar:

Tratamento de rotas (endpoints)
Estrutura de APIs

Repositório:

🔗 https://github.com/digitalinnovationone/trilha-python-dio

Curso:

13 - APIs Assíncronas com FastAPI

🔹 11. Arquitetura utilizada
   Na aplicação foi utilizado:
   🧱 Padrão MVC (adaptado)

Com 4 camadas:
Model → dados / banco
View → resposta da API
Controller → recebe requisição
Service → regras de negócio

✅ Observações finais importantes
Sempre use poetry run para garantir que está usando o ambiente correto
O ambiente virtual é automático (não precisa usar venv)
O poetry.lock garante que versões fiquem travadas
Se algo parar de funcionar, tente:
poetry install
ou recriar ambiente com poetry env remove + poetry install
