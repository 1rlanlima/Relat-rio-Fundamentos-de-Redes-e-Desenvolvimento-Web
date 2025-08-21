# Relatório – Fundamentos de Redes e Desenvolvimento Web

## 1. Git e GitHub

### O que é o Git
O **Git** é um sistema de controle de versão distribuído, desenvolvido por **Linus Torvalds** em 2005. Ele permite que múltiplos desenvolvedores trabalhem simultaneamente no mesmo projeto, mantendo um histórico de alterações, facilitando a colaboração e permitindo que o código seja gerenciado de forma eficaz.

- **Função:** Gerenciar e controlar versões de arquivos, especialmente código-fonte.
- **Benefícios:** Histórico de versões, ramificações (branches), fusões (merges), e recuperação de versões anteriores.
- **Exemplo de uso:** Quando um desenvolvedor faz alterações no código, ele pode realizar um commit para salvar essas alterações localmente e posteriormente sincronizar com o repositório remoto utilizando o comando `git push`.

### O que é o GitHub
O **GitHub** é uma plataforma baseada em nuvem que oferece repositórios Git para controle de versões e ferramentas de colaboração. Ele facilita o gerenciamento de projetos, com funcionalidades como pull requests, issues, wikis e integração contínua.

- **Função:** Hospedar repositórios Git, permitindo colaboração entre desenvolvedores.
- **Principais características:** Controle de versões em tempo real, integração com ferramentas CI/CD (Continuous Integration/Continuous Delivery), e visibilidade pública ou privada de projetos.
- **Exemplo de uso:** Desenvolvedores utilizam o GitHub para hospedar seus repositórios, compartilhar código, e colaborar com outros desenvolvedores ao redor do mundo.

---

## 2. Protocolos de Rede e Comunicação

### HTTP
O **HTTP** (Hypertext Transfer Protocol) é o protocolo utilizado para transferir dados na web.

- **O que é:** Protocolo de comunicação entre clientes (navegadores) e servidores web.
- **Para que serve:** Enviar e receber dados, como páginas HTML, imagens, vídeos, entre outros.
- **Porta padrão:** 80.
- **Exemplo de requisição:** Quando você acessa um site, o navegador envia uma requisição HTTP para o servidor, que retorna a página solicitada.

### HTTPS
O **HTTPS** é a versão segura do HTTP, utilizando criptografia para garantir a privacidade e segurança das informações transmitidas.

- **O que é:** HTTP sobre SSL/TLS (Secure Sockets Layer/Transport Layer Security).
- **Para que serve:** Garantir que a comunicação entre o cliente e o servidor seja criptografada e segura, evitando interceptação de dados.
- **Porta padrão:** 443.
- **Exemplo de uso:** Sites bancários e de e-commerce utilizam HTTPS para proteger transações financeiras e dados sensíveis.

### WebSockets
O **WebSocket** permite comunicação bidirecional e contínua entre o cliente e o servidor, ideal para aplicações em tempo real.

- **O que é:** Protocolo de comunicação bidirecional e em tempo real sobre uma única conexão TCP.
- **Para que serve:** Usado em aplicações como chats, jogos online e streaming, onde a comunicação precisa ser rápida e contínua.
- **Porta padrão:** 80 (ws) ou 443 (wss).

### FTP
O **FTP** (File Transfer Protocol) é utilizado para transferir arquivos entre sistemas em uma rede.

- **O que é:** Protocolo para transferência de arquivos entre servidor e cliente.
- **Para que serve:** Enviar ou receber arquivos de servidores remotos.
- **Porta padrão:** 21.

### SSH
O **SSH** (Secure Shell) é um protocolo de rede utilizado para acesso remoto seguro a computadores.

- **O que é:** Protocolo de comunicação para acesso remoto e execução de comandos de maneira segura.
- **Para que serve:** Administrar servidores e transferir arquivos com segurança.
- **Porta padrão:** 22.

### SSL/TLS
O **SSL/TLS** é utilizado para criptografar dados durante a transmissão, garantindo que os dados não sejam interceptados.

- **O que é:** Camada de segurança que criptografa a comunicação entre o cliente e o servidor.
- **Para que serve:** Proteger dados durante a comunicação na internet.
- **Exemplo de uso:** Garantir que os dados de um cartão de crédito, por exemplo, sejam transmitidos de forma segura em um site de compras.

---

## 3. Arquitetura Cliente-Servidor
A arquitetura **cliente-servidor** é um modelo de comunicação onde o cliente solicita serviços e o servidor os fornece.

- **Cliente:** Dispositivo ou aplicação que faz requisições (por exemplo, um navegador de internet).
- **Servidor:** Sistema que responde às requisições dos clientes e fornece os serviços solicitados (por exemplo, servidores web como Apache ou Nginx).
- **Fluxo de dados:** O cliente envia uma solicitação para o servidor → O servidor processa a solicitação e responde com os dados ou informações solicitadas.

---

## 4. Funcionamento do DNS
O **DNS** (Domain Name System) é o sistema responsável por converter nomes de domínio legíveis (como `google.com`) em endereços IP que os computadores utilizam para se comunicarem.

- **Como funciona:** Quando você digita um endereço de site no navegador, o DNS converte o nome do domínio em um IP correspondente.
- **Etapas do processo:** Navegador → Solicitação DNS → Resposta IP.

---

## 5. Funcionamento de Proxies
Um **proxy** atua como intermediário entre o cliente e o servidor.

- **Funções:** Cache de conteúdo, controle de acesso, anonimização de tráfego e balanceamento de carga.
- **Exemplo:** Em empresas, proxies são usados para monitorar e controlar o acesso à internet.

---

## 6. Diferenças entre HTTP e HTTPS
- **HTTP:** Não utiliza criptografia, tornando os dados suscetíveis a ataques.
- **HTTPS:** Criptografa os dados utilizando SSL/TLS, garantindo maior segurança durante a comunicação.

---

## 7. Categorias de Códigos HTTP
Os códigos de resposta HTTP são divididos em três categorias principais:

- **2xx – Sucesso:** A requisição foi processada com êxito.
  - Exemplo: `200 OK` (Requisição bem-sucedida).
- **4xx – Erro do cliente:** O cliente fez uma requisição inválida ou incorreta.
  - Exemplo: `404 Not Found` (Página não encontrada).
- **5xx – Erro do servidor:** O servidor falhou ao processar a requisição.
  - Exemplo: `500 Internal Server Error` (Erro interno do servidor).

---

## 8. Verbos de Requisição HTTP
Os principais verbos de requisição HTTP são usados para realizar operações no servidor:

- **GET:** Solicita dados do servidor.
- **POST:** Envia dados para o servidor.
- **PUT:** Atualiza dados no servidor.
- **DELETE:** Remove dados do servidor.
- **PATCH:** Atualiza parcialmente os dados no servidor.
- **HEAD:** Retorna apenas os cabeçalhos da resposta.
- **OPTIONS:** Solicita os métodos permitidos pelo servidor.

---

## 9. Principais Tags do HTML
Aqui estão algumas das tags HTML mais usadas no desenvolvimento de páginas web:

- `<html>`: Define o documento HTML.
- `<head>`: Contém metadados, como título e links para estilos.
- `<body>`: Contém o conteúdo visível da página.
- `<h1>` a `<h6>`: Representam os títulos da página, com `<h1>` sendo o mais importante.
- `<p>`: Representa um parágrafo.
- `<a>`: Define um link.
- `<img>`: Representa uma imagem.
- `<ul>`, `<ol>`, `<li>`: Listas não ordenadas e ordenadas.
- `<table>`, `<tr>`, `<td>`: Tabelas.

---

## 10. Seletores de CSS
O **CSS** (Cascading Style Sheets) permite estilizar elementos HTML de várias formas. Aqui estão alguns exemplos de seletores:

- **Seletor de elemento:** `p { color: red; }` (Seleciona todos os `<p>`).
- **Seletor de classe:** `.classe { font-size: 16px; }` (Seleciona todos os elementos com a classe "classe").
- **Seletor de ID:** `#id { background: blue; }` (Seleciona o elemento com o ID "id").
- **Seletor de atributo:** `input[type="text"] { border: 1px solid; }` (Seleciona todos os inputs do tipo texto).

---

## 11. O que é uma WebView
Uma **WebView** é um componente que permite integrar conteúdo web diretamente em aplicativos móveis ou desktop. Ela age como um mini navegador embutido no aplicativo.

- **Exemplo de uso:** Aplicações híbridas desenvolvidas com **Flutter** ou **React Native** utilizam WebViews para mostrar conteúdo web dentro do app.

---

## 12. Referências
Aqui estão algumas referências que podem ser úteis para entender mais sobre os tópicos discutidos:

- [Pro Git Book – Git SCM](https://git-scm.com/book/en/v2)
- [GitHub Docs](https://docs.github.com/)
- [MDN Web Docs – HTTP](https://developer.mozilla.org/pt-BR/docs/Web/HTTP)
- [W3C HTML Reference](https://www.w3schools.com/tags/)
- [W3C CSS Reference](https://www.w3schools.com/cssref/)
- [Cloudflare DNS Guide](https://www.cloudflare.com/learning/dns/what-is-dns/)
- [RFC 6455 – WebSockets](https://datatracker.ietf.org/doc/html/rfc6455)
