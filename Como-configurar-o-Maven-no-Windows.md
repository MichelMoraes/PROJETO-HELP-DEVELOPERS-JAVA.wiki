Como instalar o MAVEN no Windows

O maven é um dos principais gerenciadores de dependências conhecidos para Java. Mas este nome pode assustar um pouco os iniciantes no desenvolvimento Java e a primeira dúvida que surge para começar a usá-lo é como eu instalo o maven.

Como não tem um "instalador" normal pra você executar e ir clicando em "Próximo", a instalação do maven pode gerar um pouco de confusão, mas é bem simples.

# PRIMEIRO PASSO - PRÉ-REQUISITO (JDK 22 ou outro)

O principal requisito para instalar e usar o maven na sua máquina é ter previamente instalado o JDK (Java Development Kit) 1.8 ou superior.

Também é necessário configurar a variável de ambiente JAVA_HOME no seu computador. Mas isso eu vou mostrar como fazer ao longo do tutorial.

Por agora tenha certeza que você tenha instalado o JDK 22 ou superior. Como? Abra o CMD e digite: java -version

# SEGUNDO PASSO - DOWNLOAD DO MAVEN

O próximo passo é baixar o maven compactado em sua versão mais atual. Você precisa baixar o arquivo com os binários do maven, não é necessário baixar o arquivos-fonte. Ou seja, você vai baixar o arquivo que termina com -bin e não o arquivo que termina com -src.

Para baixar o maven, basta [clicar aqui](https://maven.apache.org/download.cgi) e fazer o download.

Você pode escolher qualquer formato de compactação para download, mas eu sugiro o arquivo -bin.zip, por ser o formato de compactação mais comum.

Veja um exemplo da página de download do maven.
![image](https://github.com/user-attachments/assets/ddce285c-7944-4193-ade9-533cfeb7747f)

# TERCEIRO PASSO - DESCOMPACTAÇÃO

Após fazer o download do arquivo compactado, você deve descompactá-lo em uma pasta de sua preferência.

Mas é importante você saber que esta pasta será a pasta onde o maven estará "instalado".

Eu vou descompactar o maven em C:\maven. Ao final da descompactação a pasta do maven estará assim:

![image](https://github.com/user-attachments/assets/cda46542-a375-469e-97ac-aba7bf8e4919)

Pode ser que quando você descompactou o arquivo zip a pasta C:\maven tenha ficado só com uma pasta com os arquivo do maven dentro, algo como C:\maven\apache-maven-3.5.4.

Não tem problema, basta se lembrar disso quando for configurar a variável de ambiente. Ou você pode mover os arquivos de dentro desta pasta e subir um nível, colocando-os em C:\maven.


# QUARTO PASSO - CONFIGURANDO AS VARIÁVEIS DE AMBIENTE

Agora vem a parte que faz o maven funcionar :)

Para fazer o maven funcionar você só precisa adicionar a pasta bin do maven na variável de ambiente PATH.

Se você nunca configurou uma variável de ambiente no Windows basta seguir esses passos.

1. Clique com o botão direito do mouse no ícone do seu computador e clique em Propriedades.

![image](https://github.com/user-attachments/assets/06acc8ee-7085-4dcd-bf9e-0dd7cf2cc26e)

2. Clique em Configurações avançadas do sistema.

![image](https://github.com/user-attachments/assets/101837b2-f504-4e00-917f-441bf6d5eb69)

3. Clique no botão Variáveis de ambiente dentro da aba Avançado.
Essa talinha abaixo tb abre quando vc digita no menu iniciar: Variaveis de ambiente.

![image](https://github.com/user-attachments/assets/70bbb2c1-fad8-4b13-92f3-97bc1517a644)

4. Selecione a variável de ambiente PATH na lista e clique em Editar.

![image](https://github.com/user-attachments/assets/6760ebe8-1cba-4578-a3a2-088cdbc10673)

5. Clique no botão Novo e adicione o caminho da pasta bin do maven: C:\maven\bin.

![image](https://github.com/user-attachments/assets/bac94713-7beb-40e4-b315-5ad86385beee)


6. Verifique se existe a variável de ambiente JAVA_HOME.
Lembra que falei da variável de ambiente JAVA_HOME? Precisamos saber se ela já existe no seu sistema ou se precisamos criar.

Entre as variáveis de ambiente do seu sistema, verifique se já existe uma variável de ambiente chamada JAVA_HOME que contenha o caminho para o JDK instalado no seu computador.

Se não existir, você precisa criar essa nova variável de ambiente, clicando em Novo... e informando o nome JAVA_HOME e o valor com o caminho para a pasta onde o seu JDK está instalado. Por exemplo:

![image](https://github.com/user-attachments/assets/6169b8dd-fff0-4e41-99fa-bdf2a3602456)


TESTANDO A INSTALAÇÃO DO MAVEN
Para testar se a configuração do maven funcionou, abra o prompt de comando do seu computador e digite mvn.

A saída deve ser algo assim:

![image](https://github.com/user-attachments/assets/4d340294-6de0-4236-acf6-f0c3c3b58f6e)

Se o resultado do seu comando foi como a imagem abaixo, significa que você não configurou a variável de ambiente PATH com o caminho válido para a pasta bin do maven.

![image](https://github.com/user-attachments/assets/ae2ba595-8d2e-4684-acd9-638796323790)

Neste caso, volte para o início deste Quarto passo - Configurando as variáveis de ambiente e certifique-se que o caminho da pasta bin do maven esteja na variável de ambiente PATH. Após essa correção, feche e abra novamente o prompt de comando.

Para verificar a versão atual de seu maven configurado:
Abra o CMD e digite: mvn -version 

Vai aparecer uma tela parecida com essa abaixo.

![image](https://github.com/user-attachments/assets/12d7552d-fcf0-43f1-99f0-ba8a4e15deb2)



REFERENCIAS
[Maven: Home](https://maven.apache.org/)
[Maven: Instalação](https://maven.apache.org/install.html)
[Maven: Download](https://maven.apache.org/download.cgi)




