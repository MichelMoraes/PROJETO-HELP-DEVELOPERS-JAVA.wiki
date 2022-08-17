Primeiro você precisa efetuar o download do Intelij IDE, em seguida fazer a instalação.
https://www.jetbrains.com/pt-br/idea/download/#section=windows
![image](https://user-images.githubusercontent.com/13774108/185136121-76df81c8-fc1e-4c20-bb70-be3322613b48.png)


Ao abrir o INTELIJ, vá em FILE > OPEN e escolha o PROJETO(baixado do GIT) para ABRIR. 
![image](https://user-images.githubusercontent.com/13774108/185137094-1b537569-8c82-4ffa-bbd7-dcf0eeeda64f.png)


Para startar um microsserviço vá na main.class e clique no Botão de RUN
![image](https://user-images.githubusercontent.com/13774108/185138995-730c5960-cc6b-4f77-b1ab-1a9009e9426b.png)

Caso o botão verde de RUN não esteja aparecendo pode ser que o JDK não está setado, caso ocorra isso, faça como a imagem abaixo para indicar qual JDK você quer usar.
![image](https://user-images.githubusercontent.com/13774108/185140312-06504162-41da-4998-92f3-306c8962ee82.png)
Vá em project e escolha o JDK, caso não apareça nenhum, é porque não tm JDK instalado em seu máquina.
![image](https://user-images.githubusercontent.com/13774108/185140525-2f1362fd-9142-473b-8c82-299f04a27e8f.png)

Após dar o Start pelo Botão Verde, será criada uma CONFIGURATION para sempre startar os MS. 
![image](https://user-images.githubusercontent.com/13774108/185140902-65bd04bb-3be0-4e9e-ab47-5a76f3898329.png)

Clicando para dar um EDIT nas configurations, iremos cair na tela abaixo:
![image](https://user-images.githubusercontent.com/13774108/185141491-7178b818-5e62-44cc-9ada-6afaa7ce7392.png)

Note que além do JDK e da main.class, existe uma config do maven, para fazer essa config faça os passos abaixo:
Clique em modify options > add before launch task
![image](https://user-images.githubusercontent.com/13774108/185141786-8524f404-7d36-4e5a-b7ca-525935665636.png)

Após clicar em **add before launch task** e escolha maven

![image](https://user-images.githubusercontent.com/13774108/185142109-d6a21792-5eb0-4253-8e3a-15fce56f7a85.png)


Digite a opção generate-resources
![image](https://user-images.githubusercontent.com/13774108/185142299-0ae225f6-8bed-491b-943d-e960956404e4.png)


Geralmente são usadas variáveis de CONSUL E VAUL e DATASOURCE( banco de dados) 
Essas informações são colocadas como na imagem abaixo:
![image](https://user-images.githubusercontent.com/13774108/185144052-befdea1f-9d75-481e-aac8-c26c7d6795aa.png)




