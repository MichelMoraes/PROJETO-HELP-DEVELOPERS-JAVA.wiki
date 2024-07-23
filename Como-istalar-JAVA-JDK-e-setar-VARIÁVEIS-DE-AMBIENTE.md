Como configurar a JAVA_HOME nas Variáveis de Ambiente do Windows?

Solução/Procedimento

Primeiro vamos verificar as Variáveis de Ambiente que já existem para sabermos se é necessário configurar uma nova. Para isso, siga os passos:

1 - Vá em Painel de Controle\Sistema e Segurança\Sistema ou use o atalho Windows + Pause/Break:

No Windows XP o atalho acima abrirá direto as Propriedades do Sistema (passo 3).

2 - Clique em Configurações avançadas do sistema:

![image](https://github.com/user-attachments/assets/0f5c74e5-a34f-4a62-a88c-6b816fe8531b)

3 - Na aba "Avançado" clique em "Variáveis de Ambiente...":

![image](https://github.com/user-attachments/assets/8e85ad76-222d-45b6-907b-93aa6ff68bfc)


4 - Serão exibidas todas as Variáveis de Ambiente. Procure a Variável JAVA_HOME, caso não exista, clique "Novo..." nas Variáveis do sistema:

![image](https://github.com/user-attachments/assets/30b4af3c-7ea5-42ac-bae3-1bab3ea2d287)

5 - Em "Nova Variável de Sistema" preencha o Nome da variável e o Valor da variável (esse valor será preenchido com o caminho do Java) e clique em "OK":
A Variável será criada:

![image](https://github.com/user-attachments/assets/d38d46d5-b456-4eb9-8f71-5fa9bc190a0d)


6 - Agora devemos adicionar a Variável criada a Path (Variável do Sistema Operacional).

A Path é está entre as Variáveis do sistema. Localize-a, selecione e clique em "Editar...".
![image](https://github.com/user-attachments/assets/c4c1c249-4ef5-4eac-8a68-bc84c8f8e31c)

7 - Vá ao inicio da Valor da variável e adicione o valor "%JAVA_HOME%\bin;" (sem aspas) e clique em "OK":
![image](https://github.com/user-attachments/assets/5418d53c-6970-4f50-89ca-5d03271692db)


8 - Pronto! Variável configurada.

![image](https://github.com/user-attachments/assets/7643067a-ad86-4370-9176-314a65b9c59b)


