# Instalação e Configuração

Esta seção detalha os passos necessários para instalar e configurar o **SmartWalletInvest** em seu ambiente de desenvolvimento e produção.

---

## Pré-Requisitos

- **Python 3.10+**: Certifique-se de ter o Python 3.10 ou superior instalado.
- **Git**: Para clonar o repositório.
- **Ambiente Virtual**: Recomenda-se utilizar `venv` ou `conda` para isolar as dependências do projeto.
- (Opcional) **Editor de Código**: Como VS Code, PyCharm ou outro de sua preferência.

---

## Passos para Instalação

### 1. Clonando o Repositório
Abra o terminal e execute:
```bash
git clone https://github.com/seu-usuario/SmartWalletInvest.git
cd SmartWalletInvest
```

### 2. Criando e Ativando o Ambiente Virtua

```bash
python -m venv venv
venv\Scripts\activate
```

### 3. Instalando as Dependências
Com o ambiente virtual ativado, execute:
```bash
pip install -r requirements.txt
```
Esse comando instala todas as bibliotecas necessárias listadas no arquivo requirements.txt.

### 4. Aplicando as Migrações do Banco de Dados
Crie as migrações e atualize o banco de dados com:
```bash
python manage.py makemigrations
python manage.py migrate
```
Esses comandos criam e aplicam as migrações necessárias, configurando as tabelas conforme os modelos definidos.

### 5. Criando um Superusuário (Opcional)
Para acessar o painel administrativo do Django, crie um superusuário:
```bash
python manage.py createsuperuser
```
Siga as instruções para definir nome de usuário, e-mail e senha.

### 6. Executando o Servidor de Desenvolvimento
Inicie o servidor com:
```bash
python manage.py runserver
```
O servidor estará disponível em http://127.0.0.1:8000/. Se o redirecionamento estiver configurado, ao acessar essa URL você será direcionado para a documentação interativa /swagger/).