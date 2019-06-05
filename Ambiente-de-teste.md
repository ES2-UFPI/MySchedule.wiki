# Jest
É um framework criado pelo facebook e utilizado para bateria de testes em React-Native. Ele é bastante rápido, pois conseguimos executar testes em paralelo, já que seus testes tem um estado global único. Além disso, ele possui vários recursos excelentes para testes unitários.
Jest também oferece uma boa documentação, é bastante seguro graças aos teste de estado global único e pode ser extendido para atender nossas necessidades. 
# Configuração
A partir da versão 0.38 de react native, uma configuração Jest é incluída por padrão durante a execução do comando react-native init ou npm install, para controle de versão, gerenciamento de pacotes e dependências.
A seguinte configuração deve ser adicionada automaticamente ao seu arquivo package.json:

```// package.json  
  "scripts": {  
    "test": "jest"  
  },  
  "jest": {  
    "preset": "react-native"  
  }
```

# Teste instantâneo

Criaremos um teste instantâneo para um pequeno componente de introdução com algumas visualizações, componentes de texto e alguns estilos:

```// Intro.js
import React, {Component} from 'react';
import {StyleSheet, Text, View} from 'react-native';

const styles = StyleSheet.create({
  container: {
    alignItems: 'center',
    backgroundColor: '#F5FCFF',
    flex: 1,
    justifyContent: 'center',
  },
  instructions: {
    color: '#333333',
    marginBottom: 5,
    textAlign: 'center',
  },
  welcome: {
    fontSize: 20,
    margin: 10,
    textAlign: 'center',
  },
});

export default class Intro extends Component {
  render() {
    return (
      <View style={styles.container}>
        <Text style={styles.welcome}>Welcome to React Native!</Text>
        <Text style={styles.instructions}>
          This is a React Native snapshot test.
        </Text>
      </View>
    );
  }
}
```

Agora vamos usar o renderizador de teste do React e o recurso de instantâneo do Jest para interagir com o componente e capturar a saída renderizada e criar um arquivo de captura instantânea:

```// __tests__/Intro-test.js
import React from 'react';
import Intro from '../Intro';

import renderer from 'react-test-renderer';

test('renders correctly', () => {
  const tree = renderer.create(<Intro />).toJSON();
  expect(tree).toMatchSnapshot();
});
```

Quando você executa yarn test, npm test ou jest, isso produzirá um arquivo de saída como este:
```
// __tests__/__snapshots__/Intro-test.js.snap
exports[`Intro renders correctly 1`] = `
<View
  style={
    Object {
      "alignItems": "center",
      "backgroundColor": "#F5FCFF",
      "flex": 1,
      "justifyContent": "center",
    }
  }>
  <Text
    style={
      Object {
        "fontSize": 20,
        "margin": 10,
        "textAlign": "center",
      }
    }>
    Welcome to React Native!
  </Text>
  <Text
    style={
      Object {
        "color": "#333333",
        "marginBottom": 5,
        "textAlign": "center",
      }
    }>
    This is a React Native snapshot test.
  </Text>
</View>
`;
```
Na próxima vez que você executar os testes, a saída renderizada será comparada com a captura instantânea criada anteriormente. O instantâneo deve ser confirmado ao longo das alterações de código. Quando um teste de instantâneo falha, você precisa inspecionar se é uma alteração intencional ou não intencional. Se a mudança é esperada, você pode invocar o Jest com jest -u para sobrescrever o instantâneo existente.

Resultado
Ao final do teste, receberemos a resposta no CMD. Se o tudo funcionar bem, é mostrado uma tag escrita PASS indicando que o nosso código passou no teste, também é mostrado o caminho do arquivo onde o teste se encontra e o tempo de execução do mesmo. Note que apesar do teste para o componente APP.js não ter sido criado por nós durante esse tutorial, o teste desse componente foi criado no momento que executamos o comando npm install.  

![Saída dos testes através do CMD](https://drive.google.com/uc?export=view&id=1c0VVxg0JqHiw7aKFD3taRlGs59K1qQu4)

# Execução dos testes

Utilizando jets podemos utilizar testes de snapshots que garantem que a interface não será modificada de forma inesperada, teste de métodos pertencentes a um componente, teste de props e funções mock. Sabendo disso, utilizaremos o jets principalmente para testes snapshots, teste de métodos que pertencem a um determinado componente e  testes de props que são utilizadas entre os componentes do nosso aplicativo. 