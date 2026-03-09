 Projeto Full Stack: Cadastro de Usuários

Este projeto faz parte da minha jornada de especialização como Desenvolvedor Full Stack. Ele consiste em uma API robusta construída com Spring Boot (Back-end), desenhada para fornecer dados de forma eficiente para interfaces modernas em React (Front-end).

 Perfil Acadêmico & Visão Full Stack

Atualmente, foco meus estudos na integração completa de aplicações. Entendo que o Back-end é o "cérebro" que dita as regras de negócio e segurança, enquanto o Front-end é a experiência do usuário. Este repositório foca na estrutura do servidor e na comunicação via JSON.

 O que eu aprendi neste projeto:Desenvolvimento de APIs: 

 Criação de rotas (endpoints) para operações de leitura e escrita.

 Integração Front-Back: Estruturação de respostas JSON prontas para serem consumidas pelo fetch() ou axios no React.

 Persistência de Dados: Gerenciamento de banco de dados com Spring Data JPA.Arquitetura Full Stack: 
 
Entendimento de como as requisições partem do componente React e são processadas pelo Java.

Tecnologias e Ferramentas

Back-endJava 25 & Spring Boot 3 Spring Data JPA & H2 DatabaseMaven (Gerenciamento de dependências)
Front-end (Estudos em andamento)React (Hooks, Componentes e Consumo de APIs)
Postman (Para simular as chamadas que o React fará)

Como testar a API1. ExecuçãoNo terminal da pasta raiz:Bash./mvnw.cmd spring-boot:run

Endpoints para Integração (React)

Método      Endpoint         Função no Front-end

POST        /usuarios      Enviar dados do formulário de cadastro

GET         /usuarios      Alimentar uma lista ou tabela de usuários 

Exemplo de JSON de saída (O que o React recebe):

JSON{
   "id": 1,
   "nome": "Leandro Brito",
   "email": "leandro@mail.com"
   }

Próximos Passos no Ciclo Full Stack[ ] Criar o repositório do Front-end em React para este projeto.

[ ] Implementar o useEffect para carregar a lista de usuários ao abrir a página.

[ ] Configurar o CORS no Spring Boot para permitir a conexão com o servidor local do React (porta 5173 ou 3000). 

Autor Leandro Brito - Estudante Full Stack (React | Java | Spring Boot)

Academia Sem Barreiras - Accenture.