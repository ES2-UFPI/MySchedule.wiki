Olá!!! Neste tutorial iremos aprender a como ativar a API Google Calendar, que será utilizada para sincronização das atividades que o usuário já possui cadastradas no banco de dados na Google. Vale lembrar que este tutorial serve não apenas para a ativação do Google Calendar, mas também de qualquer outra API fornecida pelo Google em sua biblioteca de APIs.

***

1. Para ativar a API Google Calendar, assim como qualquer outra API da Google, precisamos cadastrar o projeto no [Google Console](console.developers.google.com).

![](https://i.imgur.com/BTRqJAA.png)

2. Após o projeto estar cadastrado, podemos então associá-lo à API que trabalharemos. Podemos encontrá-la através da biblioteca de APIs pesquisando por Google Calendar.

![](https://i.imgur.com/b9P20ox.png)

3. Ao clicar sobre a API escolhida, uma página com informações detalhadas sobre a mesma aparecerá, contendo uma visão geral de seu propósito assim como links de tutoriais oficiais e de suporte. Clicaremos no botão "ATIVAR" para prosseguir com a integração.

![](https://i.imgur.com/hW19F9W.png)

4. A tela seguinte será uma página que será preenchida com informações detalhadas a respeito do uso da API com a nossa aplicação, porém até agora ela não estará em perfeito estado de funcionamento até que criemos as credencias, como mostrado no alerta, seguindo o protocolo da Google para utilização de suas APIs.

![](https://i.imgur.com/UIbcLRF.png)

5. Podemos descobrir o tipo de credencial que será necessária respondendo um questionário simples e autoexplicativo, como é possível notar pela seguinte imagem:

![](https://i.imgur.com/yEjDnRg.png)

6. O site da Google irá nos notificar que precisamos entrar com informações para configurar a tela de consentimento, seguindo o protocolo oAuth 2.0, para garantir a segurança das credenciais do usuário.

![](https://i.imgur.com/0DsaDy8.png)

7. Após a configuração de tela de consentimento do oAuth, podemos por fim criar um ID do cliente oAuth 2.0 e em seguida fazer o download das credenciais.

![](https://i.imgur.com/UYXgYJj.png)