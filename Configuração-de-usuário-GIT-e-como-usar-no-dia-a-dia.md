O que é GIT ?
De longe, o sistema de controle de versão moderno mais usado no mundo hoje é o Git. O Git é um projeto de código aberto maduro e com manutenção ativa desenvolvido em 2005 por Linus Torvalds, o famoso criador do kernel do sistema operacional Linux. Um número impressionante de projetos de software depende do Git para controle de versão, incluindo projetos comerciais e de código-fonte aberto. Os desenvolvedores que trabalharam com o Git estão bem representados no pool de talentos de desenvolvimento de software disponíveis e funcionam bem em uma ampla variedade de sistemas operacionais e IDEs (Ambientes de Desenvolvimento Integrado).
Fonte: https://www.atlassian.com/br/git/tutorials/what-is-git


Primeiramente para usar o git você presica baixar e instalar em seu sistema operacional
![image](https://user-images.githubusercontent.com/13774108/184969188-294cbe4e-3845-4340-a2a9-80d93954a601.png)
https://git-scm.com/downloads

Depois de instalado você precisa configurar um usuário no GIT para ser identificado nos caso de envio de códigos para os reposítórios.
https://git-scm.com/book/pt-br/v2/Come%C3%A7ando-Configura%C3%A7%C3%A3o-Inicial-do-Git

<html>
<body>
<!--StartFragment--><h1 style="font-size: 36px; margin: 0px 0px 0.4em; font-weight: normal; color: rgb(78, 68, 60); text-rendering: optimizelegibility; line-height: 44px; box-sizing: border-box; font-family: &quot;Roboto Slab&quot;, &quot;DejaVu Serif&quot;, Georgia, &quot;Times New Roman&quot;, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Começando - Configuração Inicial do Git</h1><div style="box-sizing: border-box; color: rgb(78, 68, 60); font-family: &quot;Roboto Slab&quot;, &quot;DejaVu Serif&quot;, Georgia, &quot;Times New Roman&quot;, sans-serif; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><h2 id="r_first_time" style="margin: 20px 0px 0px; font-weight: bold; color: rgb(241, 78, 50); text-rendering: optimizelegibility; font-size: 18px; line-height: 44px; box-sizing: border-box;">Configuração Inicial do Git</h2><div class="paragraph" style="box-sizing: border-box;"><p style="margin: 0px 0px 11px; font-size: 14px; line-height: 22px; box-sizing: border-box; font-family: sans-serif; text-indent: 0px;">Agora que você tem o Git em seu sistema, você deve fazer algumas coisas para personalizar o ambiente Git. Você fará isso apenas uma vez por computador e o efeito se manterá após atualizações. Você também pode mudá-las em qualquer momento rodando esses comandos novamente.</p></div><div class="paragraph" style="box-sizing: border-box;"><p style="margin: 0px 0px 11px; font-size: 14px; line-height: 22px; box-sizing: border-box; font-family: sans-serif; text-indent: 0px;">O Git vem com uma ferramenta chamada<span> </span><code style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 1px solid rgb(245, 245, 245); word-break: break-all; box-sizing: border-box;">git config</code><span> </span>que permite ver e atribuir variáveis de configuração que controlam todos os aspectos de como o Git aparece e opera. Estas variáveis podem ser armazenadas em três lugares diferentes:</p></div><div class="olist arabic" style="box-sizing: border-box;"><ol class="arabic" style="padding: 0px; margin: 15px 0px 15px 40px; list-style: decimal; box-sizing: border-box;"><li style="line-height: 16.8px; box-sizing: border-box; margin-top: 5px; font-family: sans-serif; font-size: 1em; text-indent: 0px;"><p style="margin: 5px 0px 11px; font-size: 1em; line-height: 16.8px; box-sizing: border-box; font-family: sans-serif; text-indent: 0px;"><code style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 1px solid rgb(245, 245, 245); word-break: break-all; box-sizing: border-box;">/etc/gitconfig</code>: válido para todos os usuários no sistema e todos os seus repositórios. Se você passar a opção<span> </span><code style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 1px solid rgb(245, 245, 245); word-break: break-all; box-sizing: border-box;">--system</code><span> </span>para<span> </span><code style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 1px solid rgb(245, 245, 245); word-break: break-all; box-sizing: border-box;">git config</code>, ele lê e escreve neste arquivo.</p></li><li style="line-height: 16.8px; box-sizing: border-box; margin-top: 5px; font-family: sans-serif; font-size: 1em; text-indent: 0px;"><p style="margin: 5px 0px 11px; font-size: 1em; line-height: 16.8px; box-sizing: border-box; font-family: sans-serif; text-indent: 0px;"><code style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 1px solid rgb(245, 245, 245); word-break: break-all; box-sizing: border-box;">~/.gitconfig</code><span> </span>ou<span> </span><code style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 1px solid rgb(245, 245, 245); word-break: break-all; box-sizing: border-box;">~/.config/git/config</code>: Somente para o seu usuário. Você pode fazer o Git ler e escrever neste arquivo passando a opção<span> </span><code style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 1px solid rgb(245, 245, 245); word-break: break-all; box-sizing: border-box;">--global</code>.</p></li><li style="line-height: 16.8px; box-sizing: border-box; margin-top: 5px; font-family: sans-serif; font-size: 1em; text-indent: 0px;"><p style="margin: 5px 0px 11px; font-size: 1em; line-height: 16.8px; box-sizing: border-box; font-family: sans-serif; text-indent: 0px;"><code style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 1px solid rgb(245, 245, 245); word-break: break-all; box-sizing: border-box;">config</code><span> </span>no diretório Git (ou seja,<span> </span><code style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 1px solid rgb(245, 245, 245); word-break: break-all; box-sizing: border-box;">.git/config</code>) de qualquer repositório que você esteja usando: específico para este repositório.</p></li></ol></div><div class="paragraph" style="box-sizing: border-box;"><p style="margin: 0px 0px 11px; font-size: 14px; line-height: 22px; box-sizing: border-box; font-family: sans-serif; text-indent: 0px;">Cada nível sobrescreve os valores no nível anterior, ou seja, valores em<span> </span><code style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 1px solid rgb(245, 245, 245); word-break: break-all; box-sizing: border-box;">.git/config</code><span> </span>prevalecem sobre<span> </span><code style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 1px solid rgb(245, 245, 245); word-break: break-all; box-sizing: border-box;">/etc/gitconfig</code>.</p></div><div class="paragraph" style="box-sizing: border-box;"><p style="margin: 0px 0px 11px; font-size: 14px; line-height: 22px; box-sizing: border-box; font-family: sans-serif; text-indent: 0px;">No Windows, Git procura pelo arquivo<span> </span><code style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 1px solid rgb(245, 245, 245); word-break: break-all; box-sizing: border-box;">.gitconfig</code><span> </span>no diretório<span> </span><code style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 1px solid rgb(245, 245, 245); word-break: break-all; box-sizing: border-box;">$HOME</code><span> </span>(<code style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 1px solid rgb(245, 245, 245); word-break: break-all; box-sizing: border-box;">C:\Users\$USER</code><span> </span>para a maioria). Ele também procura por<span> </span><code style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 1px solid rgb(245, 245, 245); word-break: break-all; box-sizing: border-box;">/etc/gitconfig</code>, mesmo sendo relativo à raiz do sistema, que é onde quer que você tenha instalado Git no seu sistema.</p></div><div class="sect3" style="box-sizing: border-box;"><h3 id="_sua_identidade" style="margin: 0px; font-weight: bold; color: rgb(78, 68, 60); text-rendering: optimizelegibility; line-height: 33px; font-size: 16px; box-sizing: border-box;">Sua Identidade</h3><div class="paragraph" style="box-sizing: border-box;"><p style="margin: 0px 0px 11px; font-size: 14px; line-height: 22px; box-sizing: border-box; font-family: sans-serif; text-indent: 0px;">A primeira coisa que você deve fazer ao instalar Git é configurar seu nome de usuário e endereço de e-mail. Isto é importante porque cada<span> </span><em style="font-style: normal; box-sizing: border-box; font-weight: bold; color: rgb(78, 68, 60); font-family: Courier, monospace !important;">commit</em><span> </span>usa esta informação, e ela é carimbada de forma imutável nos<span> </span><em style="font-style: normal; box-sizing: border-box; font-weight: bold; color: rgb(78, 68, 60); font-family: Courier, monospace !important;">commits</em><span> </span>que você começa a criar:</p></div><div class="listingblock" style="box-sizing: border-box;"><div class="content" style="box-sizing: border-box;"><pre class="highlight" style="overflow: auto; font-family: monospace; font-size: 0.9em; background: rgb(238, 238, 238); border: 1px solid rgb(239, 238, 230); border-radius: 3px; color: rgb(51, 51, 51); display: block; line-height: 15.12px; margin: 10px 0px; padding: 2px; box-sizing: border-box;"><code class="language-console" data-lang="console" style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 0px; word-break: break-all; box-sizing: border-box;">$ git config --global user.name "Fulano de Tal"
$ git config --global user.email fulanodetal@exemplo.br</code></pre></div></div><div class="paragraph" style="box-sizing: border-box;"><p style="margin: 0px 0px 11px; font-size: 14px; line-height: 22px; box-sizing: border-box; font-family: sans-serif; text-indent: 0px;">Reiterando, você precisará fazer isso somente uma vez se tiver usado a opção<span> </span><code style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 1px solid rgb(245, 245, 245); word-break: break-all; box-sizing: border-box;">--global</code>, porque então o Git usará esta informação para qualquer coisa que você fizer naquele sistema. Se você quiser substituir essa informação com nome diferente para um projeto específico, você pode rodar o comando sem a opção<span> </span><code style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 1px solid rgb(245, 245, 245); word-break: break-all; box-sizing: border-box;">--global</code><span> </span>dentro daquele projeto.</p></div><div class="paragraph" style="box-sizing: border-box;"><p style="margin: 0px 0px 11px; font-size: 14px; line-height: 22px; box-sizing: border-box; font-family: sans-serif; text-indent: 0px;">Muitas ferramentas GUI o ajudarão com isso quando forem usadas pela primeira vez.</p></div></div><div class="sect3" style="box-sizing: border-box;"><h3 id="_seu_editor" style="margin: 0px; font-weight: bold; color: rgb(78, 68, 60); text-rendering: optimizelegibility; line-height: 33px; font-size: 16px; box-sizing: border-box;">Seu Editor</h3><div class="paragraph" style="box-sizing: border-box;"><p style="margin: 0px 0px 11px; font-size: 14px; line-height: 22px; box-sizing: border-box; font-family: sans-serif; text-indent: 0px;">Agora que a sua identidade está configurada, você pode escolher o editor de texto padrão que será chamado quando Git precisar que você entre uma mensagem. Se não for configurado, o Git usará o editor padrão, que normalmente é o Vim. Se você quiser usar um editor de texto diferente, como o Emacs, você pode fazer o seguinte:</p></div><div class="listingblock" style="box-sizing: border-box;"><div class="content" style="box-sizing: border-box;"><pre class="highlight" style="overflow: auto; font-family: monospace; font-size: 0.9em; background: rgb(238, 238, 238); border: 1px solid rgb(239, 238, 230); border-radius: 3px; color: rgb(51, 51, 51); display: block; line-height: 15.12px; margin: 10px 0px; padding: 2px; box-sizing: border-box;"><code class="language-console" data-lang="console" style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 0px; word-break: break-all; box-sizing: border-box;">$ git config --global core.editor emacs</code></pre></div></div><div class="admonitionblock warning" style="box-sizing: border-box;">

Warning | Vim e Emacs são editores de texto populares comumente usados por desenvolvedores em sistemas baseados em Unix como Linux e Max. Se você não for acostumado com estes editores ou estiver em um sistema Windows, você precisará procurar por instruções de como configurar o seu editor preferido com Git. Se você não configurar o seu editor preferido e não sabe usar o Vim ou Emacs, é provável que você fique bastante confuso ao entrar neles.
-- | --


</div></div><div class="sect3" style="box-sizing: border-box;"><h3 id="_testando_suas_configurações" style="margin: 0px; font-weight: bold; color: rgb(78, 68, 60); text-rendering: optimizelegibility; line-height: 33px; font-size: 16px; box-sizing: border-box;">Testando Suas Configurações</h3><div class="paragraph" style="box-sizing: border-box;"><p style="margin: 0px 0px 11px; font-size: 14px; line-height: 22px; box-sizing: border-box; font-family: sans-serif; text-indent: 0px;">Se você quiser testar as suas configurações, você pode usar o comando<span> </span><code style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 1px solid rgb(245, 245, 245); word-break: break-all; box-sizing: border-box;">git config --list</code><span> </span>para listar todas as configurações que o Git conseguir encontrar naquele momento:</p></div><div class="listingblock" style="box-sizing: border-box;"><div class="content" style="box-sizing: border-box;"><pre class="highlight" style="overflow: auto; font-family: monospace; font-size: 0.9em; background: rgb(238, 238, 238); border: 1px solid rgb(239, 238, 230); border-radius: 3px; color: rgb(51, 51, 51); display: block; line-height: 15.12px; margin: 10px 0px; padding: 2px; box-sizing: border-box;"><code class="language-console" data-lang="console" style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 0px; word-break: break-all; box-sizing: border-box;">$ git config --list
user.name=Fulano de Tal
user.email=fulanodetal@exemplo.br
color.status=auto
color.branch=auto
color.interactive=auto
color.diff=auto
...</code></pre></div></div><div class="paragraph" style="box-sizing: border-box;"><p style="margin: 0px 0px 11px; font-size: 14px; line-height: 22px; box-sizing: border-box; font-family: sans-serif; text-indent: 0px;">Pode ser que algumas palavras chave apareçam mais de uma vez, porque Git lê as mesmas chaves de arquivos diferentes (<code style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 1px solid rgb(245, 245, 245); word-break: break-all; box-sizing: border-box;">/etc/gitconfig</code><span> </span>e<span> </span><code style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 1px solid rgb(245, 245, 245); word-break: break-all; box-sizing: border-box;">~/.gitconfig</code>, por exemplo). Neste caso, Git usa o último valor para cada chave única que ele vê.</p></div><div class="paragraph" style="box-sizing: border-box;"><p style="margin: 0px 0px 11px; font-size: 14px; line-height: 22px; box-sizing: border-box; font-family: sans-serif; text-indent: 0px;">Você pode também testar o que Git tem em uma chave específica digitando<span> </span><code style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 1px solid rgb(245, 245, 245); word-break: break-all; box-sizing: border-box;">git config &lt;key&gt;</code>:</p></div><div class="listingblock" style="box-sizing: border-box;"><div class="content" style="box-sizing: border-box;"><pre class="highlight" style="overflow: auto; font-family: monospace; font-size: 0.9em; background: rgb(238, 238, 238); border: 1px solid rgb(239, 238, 230); border-radius: 3px; color: rgb(51, 51, 51); display: block; line-height: 15.12px; margin: 10px 0px; padding: 2px; box-sizing: border-box;"><code class="language-console" data-lang="console" style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 0px; word-break: break-all; box-sizing: border-box;">$ git config user.name
Fulano de Tal</code></pre></div></div></div></div><!--EndFragment-->
</body>
</html>



Comandos Git
Aprenda Git do básico ao avançado
(https://comandosgit.github.io/)

git clone

[Clonando um Repositório Existente](https://comandosgit.github.io/#gitclone1)

Você clona um repositório com git clone [url]. Por exemplo, caso você queria clonar a biblioteca Git do Ruby chamada Grit, você pode fazê-lo da seguinte forma:

git clone git://github.com/schacon/grit.git

Se você entrar no novo diretório grit, você verá todos os arquivos do projeto nele, pronto para serem editados ou utilizados. Caso você queira clonar o repositório em um diretório diferente de grit, é possível especificar esse diretório utilizando a opção abaixo:

git clone git://github.com/schacon/grit.git mygrit
Este comando faz exatamente a mesma coisa que o anterior, mas o diretório alvo será chamado mygrit.



### Básico

### git add

[Gravando Alterações](https://comandosgit.github.io/#gitadd1)

Quando um repositório é inicialmente clonado, todos os seus arquivos estarão monitorados e inalterados porque você simplesmente os obteve e ainda não os editou. Conforme você edita esses arquivos, o Git passa a vê-los como modificados, porque você os alterou desde seu último commit. Você seleciona esses arquivos modificados e então faz o commit de todas as alterações selecionadas e o ciclo se repete.

Monitorando Novos Arquivos
Para passar a monitorar um novo arquivo, use o comando git add. Para monitorar o arquivo README, você pode rodar isso:

git add README
Se você rodar o comando git status, você pode ver que o seu arquivo README agora está sendo monitorado. Os arquivos monitorados serão os que faram parte do commit.


### git status

[Verificando o Status](https://comandosgit.github.io/#gitstatus1)

A principal ferramenta utilizada para determinar quais arquivos estão em quais estados é o comando:

git status
O comando lhe mostra em qual branch você se encontra. Vamos dizer que você adicione um novo arquivo em seu projeto, um simples arquivo README. Caso o arquivo não exista e você execute git status, você verá o arquivo não monitorado dessa forma:

# On branch master
# Untracked files:
# (use "git add {file}..." to include in what will be committed)
#
# README
nothing added to commit but untracked files present (use "git add" to track)
Você pode ver que o seu novo arquivo README não está sendo monitorado, pois está listado sob o cabeçalho "Untracked files" na saída do comando status. Não monitorado significa basicamente que o Git está vendo um arquivo que não existia na última captura (commit); o Git não vai incluí-lo nas suas capturas de commit até que você o diga explicitamente que assim o faça. Ele faz isso para que você não inclua acidentalmente arquivos binários gerados, ou outros arquivos que você não têm a intenção de incluir. Digamos, que você queira incluir o arquivo README, portanto vamos começar a monitorar este arquivo.


### git diff

[Verificando Mudanças](https://comandosgit.github.io/#gitdiff1)

Se o comando git status for muito vago — você quer saber exatamente o que você alterou, não apenas quais arquivos foram alterados — você pode utilizar o comando.

git diff
Apesar do comando git status responder essas duas perguntas de maneira geral, o git diff mostra as linhas exatas que foram adicionadas e removidas — o patch, por assim dizer.
Se você quer ver o que selecionou que irá no seu próximo commit, pode utilizar:

### git diff --cached


### git commit

[Commits](https://comandosgit.github.io/#gitcommit1)

Armazena o conteúdo atual do índice em um novo commit, juntamente com uma mensagem de registro do usuário que descreve as mudanças.
Se usa o commit depois de já ter feito o git add, para fazer o commit:

## git commit -m "Mensagem"
Para commitar também os arquivos versionados mesmo não estando no Stage basta adicionar o parâmetro -a

## git commit -a -m "Mensagem"
Refazendo commit quando esquecer de adicionar um arquivo no Stage:

## git commit -m "Mensagem" --amend
O amend é destrutivo e só deve ser utilizado antes do commit ter sido enviado ao servidor remoto.


### git reset

[Desfazendo Coisas](https://comandosgit.github.io/#gitreset1)

Em qualquer fase, você pode querer desfazer alguma coisa. Aqui, veremos algumas ferramentas básicas para desfazer modificações que você fez. Cuidado, porque você não pode desfazer algumas dessas mudanças. Essa é uma das poucas áreas no Git onde você pode perder algum trabalho se fizer errado.
Para voltar ao último commit:

git reset --hard HEAD~1
Para voltar ao último commit e mantém os últimos arquivos no Stage:

git reset --soft HEAD~1
Volta para o commit com a hash XXXXXXXXXXX:

git reset --hard XXXXXXXXXXX
Recuperando commit apagado pelo git reset
Para visualizar os hashs

git reflog
E para aplicar:

git merge {hash}


### git rm

[Removendo Arquivos](https://comandosgit.github.io/#gitrm1)

Para remover um arquivo do Git, você tem que removê-lo dos arquivos que estão sendo monitorados (mais precisamente, removê-lo da sua área de seleção) e então fazer o commit. O comando git rm faz isso e também remove o arquivo do seu diretório para você não ver ele como arquivo não monitorado (untracked file) na próxima vez.

git rm -f {arquivo}
Se você modificou o arquivo e já o adicionou na área de seleção, você deve forçar a remoção com a opção -f. Essa é uma funcionalidade de segurança para prevenir remoções acidentais de dados que ainda não foram gravados em um snapshot e não podem ser recuperados do Git.

### git mv
[Movendo Arquivos](https://comandosgit.github.io/#gitmv1)

Diferente de muitos sistemas VCS, o Git não monitora explicitamente arquivos movidos.
É um pouco confuso que o Git tenha um comando mv. Se você quiser renomear um arquivo no Git, você pode fazer isso com

git mv arquivo_origem arquivo_destino
e funciona. De fato, se você fizer algo desse tipo e consultar o status, você verá que o Git considera que o arquivo foi renomeado.

No entanto, isso é equivalente a rodar algo como:

mv README.txt README
git rm README.txt
git add README
O Git descobre que o arquivo foi renomeado implicitamente, então ele não se importa se você renomeou por este caminho ou com o comando mv. A única diferença real é que o comando mv é mais conveniente, executa três passos de uma vez. O mais importante, você pode usar qualquer ferramenta para renomear um arquivo, e usar add/rm depois, antes de consolidar com o commit.


### Branch e Merge

### git branch

Um branch no Git é simplesmente um leve ponteiro móvel para um dos commits. O nome do branch padrão no Git é master. Como você inicialmente fez commits, você tem um branch principal (master branch) que aponta para o último commit que você fez. Cada vez que você faz um commit ele avança automaticamente.
O que acontece se você criar um novo branch? Bem, isso cria um novo ponteiro para que você possa se mover. Vamos dizer que você crie um novo branch chamado testing. Você faz isso com o comando git branch:

git branch testing
Isso cria um novo ponteiro para o mesmo commit em que você está no momento.
Para mudar para um branch existente, você executa o comando git checkout. Vamos mudar para o novo branch testing:

git checkout testing
Isto move o HEAD para apontar para o branch testing.


### git checkout

[Mudando de Branch](https://comandosgit.github.io/#gitcheckout1)

Com o git checkout você pode mudar de branch, caso a branch ainda não exista você poderá passar o parâmetro -b para criar.

git checkout -b {nome_da_branch}
git merge
[Merge Básico](https://comandosgit.github.io/#gitmerge1)

Suponha que você decidiu que o trabalho na tarefa #53 está completo e pronto para ser feito o merge no branch master. Para fazer isso, você fará o merge do seu branch iss53, bem como o merge do branch hotfix de antes. Tudo que você tem a fazer é executar o checkout do branch para onde deseja fazer o merge e então rodar o comando git merge:

### git checkout master

git merge iss53
git mergetool
[Resolvendo conflitos](https://comandosgit.github.io/#gitmergetool1)

Se você quer usar uma ferramenta gráfica para resolver esses problemas, você pode executar o seguinte comando que abre uma ferramenta visual de merge adequada e percorre os conflitos.

git mergetool
Arquivos Temporários
git mergetool cria * .orig arquivos de backup ao resolver fusões. Estes são seguros para remover uma vez que um arquivo foi fundida e sua git mergetool sessão foi concluída.

git log
[Histórico de Commits](https://comandosgit.github.io/#gitlog1)

Depois que você tiver criado vários commits, ou se clonou um repositório com um histórico de commits existente, você provavelmente vai querer ver o que aconteceu. A ferramente mais básica e poderosa para fazer isso é o comando:

git log
git stash
[Fazendo Stash](https://comandosgit.github.io/#gitstash1)

Muitas vezes, quando você está trabalhando em uma parte do seu projeto, as coisas estão em um estado confuso e você quer mudar de branch por um tempo para trabalhar em outra coisa. O problema é, você não quer fazer o commit de um trabalho incompleto somente para voltar a ele mais tarde. A resposta para esse problema é o comando git stash.
Você quer mudar de branch, mas não quer fazer o commit do que você ainda está trabalhando; você irá fazer o stash das modificações. Para fazer um novo stash na sua pilha, execute:

### git stash

Seu diretório de trabalho estará limpo.
Neste momento, você pode facilmente mudar de branch e trabalhar em outra coisa; suas alterações estão armazenadas na sua pilha. Para ver as stashes que você guardou, você pode usar

### git stash list

Você pode aplicar aquele que acabou de fazer o stash com o comando mostrado na saída de ajuda do comando stash original: git stash apply. Se você quer aplicar um dos stashes mais antigos, você pode especificá-lo, assim: git stash apply stash@{2}. Se você não especificar um stash, Git assume que é o stash mais recente e tenta aplicá-lo.

### git tag

[Tagging](https://comandosgit.github.io/#gitstag1)

Git tem a habilidade de criar tags em pontos específicos na história do código como pontos importantes. Geralmente as pessoas usam esta funcionalidade para marcar pontos de release (v1.0, e por aí vai). Nesta seção, você aprenderá como listar as tags disponíveis, como criar novas tags, e quais são os tipos diferentes de tags.
Para listar as tags execute:

### git tag
Para criar uma tag basta executar o seguinte comando, caso não queira criar a tag anotada, somente retire os parâmetros -a e -m.

git tag -a v1.4 -m 'my version 1.4'

Compartilhar e Atualizar Projetos
git fetch
[Fazendo o Fetch](https://comandosgit.github.io/#gitfetch1)

Para pegar dados dos seus projetos remotos, você pode executar:

### git fetch origin

Esse comando vai até o projeto remoto e pega todos os dados que você ainda não tem. Depois de fazer isso, você deve ter referências para todos os branches desse remoto, onde você pode fazer o merge ou inspecionar a qualquer momento.

### git pull

[Atualizando local](https://comandosgit.github.io/#gitpull1)

Incorpora as alterações de um repositório remoto no branch atual. Em seu modo padrão, git pull é uma abreviação para git fetch seguido de git merge FETCH_HEAD. Por exemplo, se eu estiver em uma branch chamada develop e quiser atualizar caso haja atualizações remotamente:

### git pull origin develop

### git push

[Empurrando seus commits](https://comandosgit.github.io/#gitpush1)

O git push é o comando em que você transfere commits a partir do seu repositório local para um repositório remoto. É a contrapartida do git fetch, que busca importações e comprometem as agências locais, utilizando o git push as exportações comprometem as filiais remotas. Para fazer isso, você executa git push [nome_do_repositório_remoto] [nome_da_sua_branch_local], que vai tentar fazer que o [nome_do_repositório_remoto] receba a sua branch [nome_da_sua_branch_local] contendo todos seus commits com alterações. Por exemplo:

### git push origin develop


========================================

++++++++++++++++++++++++++++++++++++++++


**Normalmente os passos iniciais para começar a trabalhar seguem a seguinte rotina:**



1 -  Você entra em repositorio do git, pega o endereço para clonar
![image](https://user-images.githubusercontent.com/13774108/184974279-d9aa3ebd-67d6-4094-9610-cd65f2eba5c9.png)

2 - Copiado o endereço, você abre o GIT BASH, entra na Pasta onde armazenará a versão do projeto, digite GIT CLONE e o Endereço obtivo no repositório.
![image](https://user-images.githubusercontent.com/13774108/184974835-216d7301-e15c-4e3d-b186-823b536caa4b.png)

3 - Após esse passo o projeto estará clonado em sua máquina, geralmente você estará na branch default(master), para entrar na BRANCH de trabalho 
você terá que digitar GIT CHECKOUT e o nome da branch, assim você navegará na branch algo e trabalhará nela.

4 - Após abrir o código em sua IDE, verifique se vc está na BRANCH que deseja trabalhar. 

5 - Após ter feito a alteração ou criação de código, você então dará um GIT STATUS para ver qual itens foram alterados ou incluídos, caso seja projeto novo, você terá que dar um GIT ADD +nome do arquivo, caso os arquivos já estejam monitorados pelo GIT, você apenas dar um GIT COMMIT e passará a mensagem com -M '', assim as alterações estarão comitadas. Após ter incluído e comitado os arquivs, vc dará um GIT PUSH para enviar os arquivos 'COMIITADOS' para a branch que está no repositório GIT online. 

6 - Antes de fazer um GIT PUSH é interessante e fortemente recomendado que você compile o código, faça testes, rode um MVN CLEAN INSTALL para atestar que suas alterações não quebraram o código.

7 - Após atestar que está tudo ok, o trabalho se finalizaria no pedido de MERGE REQUEST, que é uma solicitação para um aprovador(TECH LEAD) onde você pede uma aprovação de seu código para ser incluído em uma outra BRANCH, geralmente para branch DEVELOP ou outra, conforme a organização.





































































