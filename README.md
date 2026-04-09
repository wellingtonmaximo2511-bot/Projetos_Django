Projeto: exemplo1

1. Instalar o Django (se ainda não tiver)

Primeiro, garanta que você tem o Python instalado. Depois:

pip install django

2. Navegar até a pasta do projeto

Entre no diretório onde está o arquivo manage.py:

cd caminho/do/seu/projeto

3. Aplicar migrações (banco de dados)

Antes de rodar, prepare o banco:

python manage.py migrate

4. Criar um superusuário (opcional, mas útil)
python manage.py createsuperuser

Siga as instruções para criar login e senha.

5. Rodar o servidor

Agora sim:

python manage.py runserver

Você verá algo como:

Starting development server at http://127.0.0.1:8000/


Tecnologias usadas

1. Um projeto Django normalmente envolve:

Linguagem: Python
Framework: Django
Banco de dados (padrão): SQLite
Outros comuns:
PostgreSQL (produção)
MySQL
HTML, CSS, JavaScript (frontend)

2. Criando o ambiente virtual (muito importante)

O ambiente virtual isola as dependências do projeto.

Criar:
python -m venv venv

Ativar:
Windows:
venv\Scripts\activate

Linux/Mac:
source venv/bin/activate

Se deu certo, você verá (venv) no terminal.

3. Instalar o Django

Com o ambiente ativo:

pip install django

Opcional (salvar dependências):

pip freeze > requirements.txt

4. Criar um projeto Django
django-admin startproject meu_projeto
cd meu_projeto

Estrutura criada:

meu_projeto/
 ├── manage.py
 └── meu_projeto/
     ├── settings.py
     ├── urls.py
     └── ...

5. Rodar o projeto
python manage.py runserver

Acesse:

http://127.0.0.1:8000/

7. Banco de dados

Por padrão, o Django usa:

SQLite (já vem configurado)

Criar tabelas:
python manage.py makemigrations
python manage.py migrate
Trocar banco (exemplo PostgreSQL)

Instale:

pip install psycopg2

Altere o settings.py:

DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'nome_db',
        'USER': 'usuario',
        'PASSWORD': 'senha',
        'HOST': 'localhost',
        'PORT': '5432',
    }
}
8. Criar usuário admin
python manage.py createsuperuser

Acesse:

http://127.0.0.1:8000/admin/
Resumo rápido
Criar venv
Ativar venv
Instalar Django
Criar projeto
Rodar servidor
Criar app
Migrar banco
