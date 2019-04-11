## Objetivo

Organizar de maneira automática e inteligente as atividades ou compromissos do usuário que utiliza o aplicativo.

## Tecnologias
Utilizaremos o React-Native, um framework que o Facebook desenvevolveu. Ele é baseado no React e torna possivel a criação de aplicativos Android e iOS utilizando apenas javascript. O React-Native difere-se de outros frameworks JavaScript, pois seu código é transformado para a linguagem nativa do sistema operacional. 

Construiremos o servidor da aplicação com Node.js, uma plataforma criada sobre o motor JavaScript V8 do Google Chrome, que possibilita construir aplicações de redes rápidas e escaláveis facilmente. Ele utiliza um modelo I/O (In/Out - Entrada e Saída), direcionado a evento que o torna leve e eficiente. É perfeito para aplicações em tempo real com troca intensa de dados através de dispositivos distribuídos. 

O Visual Studio Code foi escolhido como IDE padrão do projeto, ele é um editor de código que oferece várias funcionalidades importantes e indispensáveis para o nosso projeto. Desde a parte de codificação até mesmo a parte de versionamento de código, ele apresenta funcionalidades como: suporte a depuração, controle Git incorporado, complementação inteligente de código, realce de sintaxe, snnipets, refatoração de código e etc. Além disso, ele é gratuito e é desenvolvido pela Microsoft para Windowns, macOS, e LINUX.  

## Arquitetura do Sistema
### Arquitetura em Camadas

**Planejamos utilizar três camadas:**
* Camada de Apresentação (View)
onde ficaram as telas do usuário.

* Camada de Negócio (Business)
Onde vai ser tratadas as atividades e organizá-las.

* Camada de Dados (Data)
Que vai guardar algumas informações das atividades e usuários.


# Diagrama de Classes

![](https://i.imgur.com/eIq8Osj.png)