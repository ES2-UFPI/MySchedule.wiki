# Windows
## Iniciando com react
O React Native é um projeto desenvolvido pelos engenheiros do Facebook, que consiste em uma série de ferramentas que permitem a criação de aplicações móveis nativas para a plataforma iOS e Android.

## Configurando o ambiente
Para configurar o ambiente no windowns instalaremos 4 dependências:
Node, Pytnhon2, JDK e a SDK do android.

## Chocolatey
Para instalar as libs no windowns utilizaremos o gerenciador de pacotes do windowns, o chocolatey. Que possibilita instalar ferramentas dependências e ferramentas no sistema através de linha de comando. 

Abra o prompt de comando ou powershell como adminstrador utilizando windowns + x. 
### Caso tenha escolhido prompt de comando: 
$ @"%SystemRoot%\System32\WindowsPowerShell\v1.0\powershell.exe" -NoProfile -InputFormat None -ExecutionPolicy Bypass -Command "iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))" && SET "PATH=%PATH%;%ALLUSERSPROFILE%\chocolatey\bin"
***


### Caso tenha escolhido powershell
$ Get-ExecutionPolicy
***

Se aparecer como retorno a palavra "restricted", execute o próximo passo em seu terminal, caso não apareça, pule para o passo seguinte.  

 $ Set-ExecutionPolicy AllSigned
***

Use este comando para instalar o Chocolatey: 

 $ Set-ExecutionPolicy Bypass -Scope Process -Force; iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))
***

Agora, verifique se o Chocolatey foi instalado com sucesso digitando no terminal:

 $ choco
***

Instalando o Node, Python2 e a JDK8 (Java Development Kit 8).

$ choco install -y nodejs.install python2 jdk8
***

>Caso possua o NodeJS já instalado em sua máquina, certifique-se que sua versão é superior à 7 e se possuir esteja o JDK instalado em sua máquina, certifique-se que sua versão seja a 8.

## Instalando o CLI
Agora com as dependências instaladas, vamos instalar o CLI (Command Line Interface) do React Native que nos ajudará na criação e teste de novos projetos. Será necessário reiniciar o prompt para que o comando funcione. 

$ npm install -g react-native-cli

// ou yarn global add react-native-cli
***
Bom, se tudo deu certo, será possivel executar o comando: 

react-native -h
***

Ele exibie uma lista de comandos possíveis para serem executados com o React Native CLI.

## Configurando o SDK do Android no Windows 

Crie uma pasta em um local desejado para instalação da SDK. Ex: `C:\Users\Android\Sdk`.
Guarde bem o caminho que você criou, precisaremos dele daqui a pouco!

acesse esse link, [https://developer.android.com/studio/#downloads](https://developer.android.com/studio/#downloads) e baixe a versão compativel com seu sistema operacional.





 

***
``````