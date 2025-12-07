# SYNTHÉON Agency - Infraestrutura

Bem-vindo ao repositório de infraestrutura da **SYNTHÉON Agency**. Este projeto contém a configuração de ambiente de desenvolvimento local, orquestrado com Docker Compose e gerenciado por um reverse proxy Traefik.

## 1. Descrição da Stack

Esta stack foi projetada para fornecer um ambiente de desenvolvimento completo e robusto, incluindo:

-   **Reverse Proxy**: **Traefik** atua como a porta de entrada para todos os serviços, roteando o tráfego com base em `Hostnames` amigáveis (ex: `n8n.localhost`). Ele simplifica o acesso e prepara o terreno para futuras configurações de HTTPS.
-   **Banco de Dados**: **PostgreSQL** é o banco de dados principal, usado pelo Odoo e n8n para persistir dados de forma confiável.
-   **Automação**: **n8n** é a ferramenta de automação de fluxos de trabalho, permitindo criar integrações e orquestrar agentes de IA.
-   **ERP/CRM**: **Odoo** é o sistema de gestão integrada para gerenciar clientes, projetos e finanças da agência.
-   **Gestão de Banco de Dados**: **pgAdmin** fornece uma interface gráfica para administrar o PostgreSQL.
-   **Gestão de Containers**: **Portainer** oferece uma UI para visualizar e gerenciar o ambiente Docker.

## 2. Como Subir a Infraestrutura

Siga os passos abaixo para iniciar todos os serviços.

### Pré-requisitos

-   Docker
-   Docker Compose

### Passos

1.  **Configure o `.env`**:
    Copie o arquivo `.env.example` para um novo arquivo chamado `.env`:
    ```bash
    cp .env.example .env
    ```
    Abra o arquivo `.env` e altere as senhas (`trocar_senha`) para valores seguros.

2.  **Inicie os Containers**:
    Execute o comando abaixo para iniciar todos os serviços em modo "detached" (em segundo plano):
    ```bash
    docker compose up -d
    ```

## 3. Como Acessar os Serviços

Após iniciar os containers, os serviços estarão disponíveis nos seguintes endereços. O sufixo `.localhost` é resolvido automaticamente para `127.0.0.1`, então não é necessário editar seu arquivo `hosts`.

-   **Dashboard do Traefik**: [http://traefik.localhost:8080](http://traefik.localhost:8080)
-   **n8n**: [http://n8n.localhost](http://n8n.localhost)
-   **Odoo**: [http://odoo.localhost](http://odoo.localhost)
-   **Portainer**: [http://portainer.localhost](http://portainer.localhost)
-   **pgAdmin**: [http://pgadmin.localhost](http://pgadmin.localhost)

## 4. Configuração Inicial

### Criando o Banco de Dados do Odoo

Por padrão, o Odoo não cria um banco de dados automaticamente. Para criar o banco de dados que o Odoo irá usar:

1.  Acesse o **pgAdmin** em [http://pgadmin.localhost](http://pgadmin.localhost).
2.  Faça login com as credenciais definidas em seu arquivo `.env` (`PGADMIN_DEFAULT_EMAIL` e `PGADMIN_DEFAULT_PASSWORD`).
3.  Adicione um novo servidor para se conectar ao container do PostgreSQL:
    -   **Host name/address**: `postgres` (o nome do serviço no `docker-compose.yml`)
    -   **Port**: `5432`
    -   **Username**: O valor de `POSTGRES_USER` do seu `.env`.
    -   **Password**: O valor de `POSTGRES_PASSWORD` do seu `.env`.
4.  Após conectar, clique com o botão direito em `Databases` e selecione `Create > Database`.
5.  Dê ao banco o nome que desejar (ex: `odoo_db`) e salve.
6.  Agora, acesse o Odoo em [http://odoo.localhost](http://odoo.localhost) e, na tela de configuração inicial, use as mesmas credenciais do banco de dados para conectá-lo.

## 5. Como Parar e Remover os Containers

-   **Para parar os containers** (sem remover os dados):
    ```bash
    docker compose down
    ```

-   **Para parar e remover os volumes** (isso apagará todos os dados de desenvolvimento, como bancos, configurações do n8n, etc.):
    ```bash
    docker compose down -v
    ```

## 6. Próximos Passos

Esta infraestrutura é a base. Aqui estão algumas sugestões para expandi-la:

-   **Ativar HTTPS em Produção**: Quando mover esta stack para um servidor público com um domínio real, você pode configurar o Traefik para usar Let's Encrypt e obter certificados SSL/TLS automaticamente. Isso envolverá a adição de um "certificateresolver" e a configuração de um entrypoint na porta 443.

-   **Adicionar Novos Serviços**: Para adicionar um novo serviço (ex: uma API customizada), basta adicioná-lo ao `docker-compose.yml`, conectá-lo à rede `proxy` e adicionar `labels` do Traefik para definir como ele será acessado.

-   **Conectar Agentes no n8n**: Use os workflows do n8n para se conectar a APIs de modelos de linguagem (LLMs), frameworks de agentes (como Autogen) ou outras ferramentas para construir as automações da SYNTHÉON Agency.
