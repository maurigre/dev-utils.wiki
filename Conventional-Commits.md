## Type: Quais são os tipos de commit

O type é responsável por nos dizer qual o tipo de alteração ou iteração está sendo feita, das regras da convenção, temos os seguintes tipos:

**test:** indica qualquer tipo de criação ou alteração de códigos de teste.
<br/> - Exemplo: Criação de testes unitários. 
<br/> - `git commit -m "test: add test for create product automation" `

**feat:** indica o desenvolvimento de uma nova feature ao projeto. 
<br/> - Exemplo: Acréscimo de um serviço, funcionalidade, endpoint, etc. 
<br/> - `git commit -m "feat: implement tracking product service" `

**refactor:** usado quando houver uma refatoração de código que não tenha qualquer tipo de impacto na lógica/regras de negócio do sistema. <br/> - Exemplo: Mudanças de código após um code review. 
<br/> - `git commit -m "refactor: change return log pattern" `

**style:** empregado quando há mudanças de formatação e estilo do código que não alteram o sistema de nenhuma forma.
<br/> - Exemplo: Mudar o style-guide, mudar de convenção lint, arrumar indentações, remover espaços em brancos, remover comentários, etc..
<br/> - `git commit -m "style: change function parm for objects" `

**fix:** utilizado quando há correção de erros que estão gerando bugs no sistema.
<br/> - Exemplo: Aplicar tratativa para uma função que não está tendo o comportamento esperado e retornando erro.

**chore:** indica mudanças no projeto que não afetem o sistema ou arquivos de testes. São mudanças de desenvolvimento.
<br/> - Exemplo: Mudar regras do eslint, adicionar prettier, adicionar mais extensões de arquivos ao .gitignore

**docs:** usado quando há mudanças na documentação do projeto.
<br/> - Exemplo: adicionar informações na documentação da API, mudar o README, etc.

**build:** utilizada para indicar mudanças que afetam o processo de build do projeto ou dependências externas.
<br/> - Exemplo: Gulp, adicionar/remover dependências do npm, etc.

**perf:** indica uma alteração que melhorou a performance do sistema.
<br/> - Exemplo: alterar ForEach por while, melhorar a query ao banco, etc.

**ci:** utilizada para mudanças nos arquivos de configuração de CI.
<br/> - Exemplo: Circle, Travis, BrowserStack, etc.

**revert:** indica a reverão de um commit anterior.


#### Referências: ####
* **Conventional Commits** -> <https://www.conventionalcommits.org/pt-br/v1.0.0/>
* **Link Api** -> <https://www.linkapi.solutions/blog/conventional-commits-pattern>
