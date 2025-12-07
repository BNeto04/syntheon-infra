# Arquitetura da SYNTHÉON Agency

Este documento descreve a arquitetura de infraestrutura local para o projeto SYNTHÉON Agency, detalhando o papel de cada componente e como eles interagem.

## 1. O Papel de Cada Serviço

A stack de serviços foi escolhida para fornecer uma base robusta e escalável para as operações da agência:

-   **Traefik**: Atua como nosso reverse proxy e load balancer. Ele é a porta de entrada para todas as requisições HTTP, roteando o tráfego para o serviço correto com base no hostname (ex: `n8n.localhost`). Isso simplifica o acesso aos serviços e centraliza a gestão de rede.

-   **PostgreSQL**: É o nosso sistema de gerenciamento de banco de dados relacional. Ele serve como a principal fonte de dados para serviços críticos como Odoo e n8n, garantindo consistência e persistência das informações.

-   **Odoo**: É o sistema de gestão integrada (ERP/CRM) da agência. Será usado para gerenciar clientes, projetos, faturamento, e outras operações de negócio.

-   **n8n**: É a nossa plataforma de automação de fluxos de trabalho. Com o n8n, podemos criar automações complexas que integram diferentes serviços (internos e externos), otimizando processos e conectando agentes de IA.

-   **pgAdmin**: Uma ferramenta de administração visual para o PostgreSQL. Facilita a gestão de bancos de dados, a execução de queries e a visualização de dados, sendo essencial para desenvolvimento e manutenção.

-   **Portainer**: É uma interface de gerenciamento para o ambiente Docker. Permite visualizar e gerenciar containers, volumes e redes de forma gráfica, simplificando a administração do ambiente local.

## 2. Comunicação e Redes

A comunicação entre os serviços é organizada em duas redes isoladas para garantir segurança e organização:

-   **Rede `proxy`**: É a rede pública (externa). Apenas os serviços que precisam ser acessados pelo usuário final (ou por Traefik) estão conectados a ela. Traefik escuta nesta rede e roteia o tráfego para os serviços apropriados.
    -   *Membros*: Traefik, n8n, Odoo, pgAdmin, Portainer.

-   **Rede `backend`**: É a rede privada (interna). Usada para a comunicação segura entre os serviços que não precisam de exposição externa direta. Por exemplo, Odoo e n8n se conectam ao PostgreSQL através desta rede.
    -   *Membros*: PostgreSQL, n8n, Odoo, pgAdmin.

## 3. Motivos Técnicos da Arquitetura

Esta arquitetura foi projetada com os seguintes objetivos em mente:

-   **Simplificar o Acesso Local**: O uso de Traefik com hostnames `.localhost` permite que os desenvolvedores acessem cada serviço por um nome amigável, sem precisar decorar portas ou editar arquivos `hosts`.
-   **Isolamento de Responsabilidades**: Cada serviço roda em seu próprio container, com dependências isoladas. As redes `proxy` e `backend` garantem que os serviços só se comuniquem quando necessário.
-   **Preparação para o Futuro**: A arquitetura baseada em containers e reverse proxy é facilmente migrável para um ambiente de produção em nuvem ou um cluster Kubernetes. A transição para HTTPS com Let's Encrypt, por exemplo, é uma simples mudança de configuração no Traefik.

## 4. Diagrama Lógico

O fluxo de uma requisição do usuário até um serviço é o seguinte:

```
           +------------------+
           |      Usuário     |
           +------------------+
                   |
           (n8n.localhost, odoo.localhost, etc.)
                   |
                   v
           +------------------+
     :80   |     Traefik      |  :8080 (Dashboard)
(HTTP) --> | (Reverse Proxy)  |
           +------------------+
             |      |      |      |
             |      |      |      |
+------------+------+------+------+------------+
|            |             |                   |
v            v             v                   v
+------+ +-------+ +-----------+ +---------+
| n8n  | | Odoo  | | Portainer | | pgAdmin |
+------+ +-------+ +-----------+ +---------+
   |        |                       |
   |        | (via rede 'backend')  |
   |        |                       |
   +--------+-----------+-----------+
                        |
                        v
                  +------------+
                  | PostgreSQL |
                  +------------+
```

## 5. Possíveis Expansões

Esta infraestrutura é o ponto de partida. Futuramente, podemos expandi-la com:

-   **Ativação de HTTPS**: Ao migrar para um servidor público com um domínio real, podemos configurar o Traefik para obter certificados SSL/TLS automaticamente via Let's Encrypt, garantindo comunicação segura.
-   **Adição de Novos Serviços**: Novos serviços, como uma API customizada da agência ou um painel web, podem ser facilmente adicionados ao `docker-compose.yml` e expostos via Traefik com uma nova regra de hostname.
-   **Conexão com Frameworks de Agentes**: O n8n pode ser o "cérebro" orquestrador, conectando-se a frameworks como o Autogen (ADK) ou outros sistemas de agentes de IA para executar tarefas complexas.
