# Arquitetura

O SmartWalletInvest foi desenvolvido utilizando o framework Django aliado ao Django REST Framework (DRF), permitindo a criação de uma API RESTful robusta e escalável para a gestão de investimentos e dividendos. A seguir, descrevemos os principais componentes e como eles se relacionam.

## 1. Estrutura de Aplicações (Apps)
O projeto é dividido em múltiplas aplicações Django para manter a separação de responsabilidades e facilitar a manutenção:

* smart_wallet:
Contém as configurações principais do projeto (como settings.py, urls.py, etc.) e gerencia aspectos centrais, como a configuração de autenticação, middlewares e rotas globais.

* investments:
Responsável por gerenciar os dados relacionados aos investimentos e dividendos.

* Models:
Define os modelos InvestmentTypes, Investments e Dividends, estabelecendo as relações entre usuários e seus investimentos.

* Serializers:
Implementam a lógica de validação e transformação dos dados, garantindo a integridade (ex.: não permitir valores negativos, datas futuras ou inconsistências entre dividendos e investimentos).

* Views:
Gerenciam os endpoints da API, utilizando classes baseadas em APIView ou ViewSets para operações CRUD e agregações (ex.: cálculo do valor total da carteira).

* Tests:
Contém testes automatizados com pytest para garantir que as validações e endpoints funcionem conforme o esperado.

## 2. Fluxo de Dados e Comunicação
* Requisições HTTP:
Os clientes (aplicações front-end, aplicativos mobile ou integrações de terceiros) interagem com a API através de requisições HTTP.

* Views e Serializers:
As views recebem as requisições e delegam a validação e processamento dos dados para os serializers. Estes, por sua vez, convertem os dados do formato JSON para objetos Python, validam as regras de negócio e, se tudo estiver correto, persistem os dados no banco de dados.

* Autenticação e Autorização:
O projeto utiliza JWT para autenticação, garantindo que somente usuários autorizados acessem os recursos protegidos. As configurações relacionadas à autenticação estão definidas no arquivo settings.py.

* Banco de Dados:
Utilizamos o ORM do Django para gerenciar as operações de CRUD. Os modelos definidos no app investments refletem as tabelas do banco de dados, onde são aplicadas restrições e relações (ex.: chave estrangeira para o usuário).

## 3. Configurações e Dependências
### Configuração Global:
No arquivo smart_wallet/settings.py são configuradas as dependências essenciais, como:

* Installed Apps: Lista dos apps ativos (ex.: rest_framework, investments, etc.).
* Middleware: Camadas intermediárias para tratamento de requisições e respostas.
* Autenticação: Configuração do JWT e demais métodos de autenticação.
* Banco de Dados: Parâmetros de conexão e configurações específicas para o ambiente (desenvolvimento, teste, produção).

### Dependências Externas:
As principais bibliotecas utilizadas incluem:

* Django: Framework principal.
* Django REST Framework: Para criação dos endpoints da API.
* djangorestframework-simplejwt: Implementação do JWT.
* drf-yasg: Para geração da documentação interativa (Swagger).
* pytest e pytest-django: Para testes automatizados.

## 4. Boas Práticas e Testes
* Validações Personalizadas:
As regras de negócio são implementadas nos serializers para garantir que somente dados consistentes sejam salvos. Por exemplo, verificações para impedir a inserção de valores negativos, datas inválidas e inconsistências entre os dados de dividendos e os investimentos associados.
* Testes Automatizados:
Toda a lógica de validação e funcionamento dos endpoints é coberta por testes automatizados utilizando pytest. Isso garante a confiabilidade do sistema e facilita futuras modificações sem causar regressões.

## 5. Diagrama Simplificado

![image](https://github.com/user-attachments/assets/1fbb202d-254e-4cba-8ec7-537734cd538c)
### > Legenda:
> As requisições passam pelas URLs definidas em smart_wallet/urls.py, que direcionam para as views do app investments.
> As views processam a lógica de negócio, delegando a validação e a transformação dos dados para os serializers.
> Os serializers interagem com os models para salvar ou recuperar dados do banco de dados.

Esta arquitetura modular e organizada permite que o SmartWalletInvest seja facilmente escalável e mantenha uma alta qualidade de código, facilitando a integração de novos recursos e a manutenção do sistema ao longo do tempo.