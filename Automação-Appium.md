# Projeto de Automação Mobile

<IMG  src="https://upload.wikimedia.org/wikipedia/pt/8/80/Banco_Master_Logo.png"  alt="Ficheiro:Banco Master Logo.png – Wikipédia, a enciclopédia livre"/>

## Tabela de Conteúdos

- [Sobre o Projeto](#sobre-o-projeto)
- [Dependências](#dependências)
- [Clone o repositório](#clone-o-repositório)
  - [Instalando as Dependências](#instalando-as-dependências)
- [Appium Doctor](#appium-doctor)
- [Appium Inspector](#appium-inspector)
  - [Instalação e Uso](#instalação-e-uso)
  - [Script Android](#script-android)
  - [Script iOS](#script-ios)
  - [Appium Inspector - Android](#appium-inspector---android)
  - [Appium Inspector - iOS](#appium-inspector---ios)
  - [Inspencionando elemento com Appium Inspector](#inspencionando-elemento-com-appium-inspector)
  - [Qual identificador utilizar?](#qual-identificador-utilizar)
- [Iniciando o servidor do Appium](#iniciando-o-servidor-do-appium)
- [Configurações de boas práticas Eslint](#configurações-de-boas-práticas-eslint)
- [Exemplo de configuração estrutural do Appium](#exemplo-de-configuração-estrutural-do-appium)
- [Exemplo de código de teste em Javascript](#exemplo-de-código-de-teste-em-javascript)
- [Conclusão](#conclusão)

## Sobre o Projeto

Este é um projeto de automação de testes mobile utilizando Appium e outras ferramentas. Ele foi desenvolvido para facilitar a automação de testes em aplicativos Android, garantindo a qualidade do software através de testes automatizados.

## Dependências

As principais dependências utilizadas neste projeto são:

- **Appium**: Uma ferramenta de automação para aplicativos móveis. 
- **Babel**: Um compilador JavaScript.
- **Chai**: Uma biblioteca de asserções BDD/TDD para Node.js.
- **Mocha**: Um framework de testes JavaScript para Node.js.
- **wd**: Um cliente WebDriver para Node.js.
- **WebdriverIO**: Um framework de automação para web e aplicativos móveis.
- **ESLint**: Uma ferramenta de linting para JavaScript.
- **Prettier**: Um formatador de código.
- **eslint-config-airbnb-base**: Configuração de estilo de código do Airbnb para JavaScript.
- **eslint-plugin-import**: Suporte a linting para ES6+ (import/export).
- **eslint-plugin-prettier**: Integração do Prettier com o ESLint.
- **globals**: Lista de variáveis globais reconhecidas pelo ESLint.

## Clone o repositório

Para clonar o repositório na sua máquina siga os seguintes passos:

É uma boa prática armazenar o projeto na sua pasta de Documentos, pois ela é de fácil acesso, para isso digite o comando:
`cd Documents` no seu terminal.

Após acessar sua pasta de Documentos, digite o comando:
`git clone caminhoDoSeuRepositorio`

Após seguir os passos acima, o projeto terá sido clonado em sua máquina.

### Instalando as Dependências

Digite o comando `npm install` para instalar todas as dependências do projeto.

### Appium Doctor
O Appium Doctor é uma ferramenta para verificar se seu ambiente está configurado corretamente para usar o Appium. Para instalar, utilize o comando `npm install -g appium-doctor`.

Para verificar seu ambiente, execute o comando `npx appium-doctor`.

> Ele fornecerá um relatório detalhado sobre o status das suas configurações.

Demonstração da execução do Appium Doctor:

<img width="1431" alt="image" src="https://github.com/anselmotadeu/automacaoAppium/assets/30710174/15aab253-13e9-4bbf-b99b-2805c1afab28">

> Se as variáveis de ambiente ****ANDROID**** e ****JAVA_HOME**** não estiverem configuradas, o appium não estará completo para rodar os testes, então precisa configurar. Se houver um "x" nas variáveis, conforme na imagem acima, então significa que as variáveis não estão configuradas.

## Appium Inspector
O Appium Inspector é uma ferramenta para inspecionar elementos em aplicativos móveis e obter seus identificadores únicos.

## Instalação e Uso
Para usar o Appium Inspector, siga estes passos:

1. Baixe e instale o Appium Inspector a partir do [link oficial](https://github.com/appium/appium-inspector/releases)
2. Abra o Appium Inspector.
3. Conecte ao servidor Appium (geralmente em http://127.0.0.1:4723/).
4. Configure o Appium Inspector para receber seu app Android/iOS.
5. Carregue o aplicativo e comece a inspecionar os elementos.

**Passo a Passo para configuração do Appium Inspector**

Após instalação do Appium Inspector, precisamos configurá-lo da seguinte forma:

### Script Android:
```json
{
  "platformName": "Android",
  "platformVersion": "13",
  "deviceName": "Master_Bank",
  "app": "/Users/anselmo.filho/Documents/testeMobile/app/ToDo.apk",
  "automationName": "UiAutomator2"
}
```

### Script iOS:
```json
{
 "platformName": "iOS",
 "platformVersion": "16.4",
 "deviceName": "iPhone 14 Pro Max",
 "app": "/Users/anselmo.filho/Documents/testeMobile/app/ToDo.ipa",
 "automationName": "XCUITest"
}
```

### Explicação do script:

- **platformName** - Nome do dispositivo que está utilizando (android/iOS).
- **platformVersion** - Versão do android/iOS que está utilizando.
- **deviceName** - Nome do dispositivo (no caso de android é o nome que escolheu quando criou o device e no iOS já vem pronto, algo como iPhone 14 Pro Max e semelhante.
- **app** - Aqui, você colocará o caminho do seu aplicativo (arquivo).
- **automationName** - Aqui, você escolherá o tipo de automação que fará, então se for android utilizamos (UiAutomator2) e iOS utilizamos (XCUITest)

### Appium Inspector - Android
<img width="1101" alt="image" src="https://github.com/anselmotadeu/automacaoAppium/assets/30710174/c3e59527-7436-405e-aed9-cd8aee286039">

### Appium Inspector - iOS
<img width="1100" alt="image" src="https://github.com/anselmotadeu/automacaoAppium/assets/30710174/8089c430-10f8-4b7d-abed-7dc2e2c61cf6">

## Inspencionando elemento com Appium Inspector

<img width="1257" alt="image" src="https://github.com/anselmotadeu/automacaoAppium/assets/30710174/f5913289-550e-408a-9d8f-b9e385fa4f71">

### Qual identificador utilizar?

> Primeiro ponto, devemos selecionar o elemento a qual queremos inspecionar. [item 1]

- **id** - É o mais indicado a utilizar, pois absolutamente nenhum outro item será igual ao ID do elemento. [item 2]
- **xpath** - É o menos indicado para utilização, pois além de ser um dado enorme, não é uma boa prática. [item 3]
- **class** - É um bom indicador para uso, caso não tenhamos um ID válido. [item 4]
- **text** - É um bom indicador para isso, caso não tenhamos um ID e uma class válida. [item 5]

**Obs: Só utilize o xpath como indicador de elemento se não houver indicadores válidos**

> Para conseguir utilizar o Appium Inspector, primeiro, o servidor do Appium deve estar iniciado, conforme orientações nos passos a seguir.

## Iniciando o servidor do Appium

Digite o comando `npx appium`

<img width="568" alt="image" src="https://github.com/anselmotadeu/automacaoAppium/assets/30710174/277c3241-964e-4832-9ac6-d4530d4ffa48">

## Configurações de boas práticas Eslint

- No arquivo `package.json` existe um comando `lint` que serve para verificarmos se estamos violando alguma má prática.
- As configurações do `Eslint` estão no arquivo `.eslintrc.json`.
- Utilizamos o `prettier` para indentarmos o código.

## Exemplo de configuração estrutural do Appium

```javascript
const assert = require("assert");
const wd = require("wd");

const androidOptions = {
  platformName: "Android",
  deviceName: "Master_Bank",
  app: "/Users/anselmo.filho/Documents/testeMobile/app/app-credcesta-qa 7.apk",
  automationName: "UiAutomator2",
  dontStopAppOnReset: true,
};

const driver = wd.promiseChainRemote({
  hostname: "127.0.0.1",
  port: 4723,
  path: "/wd/hub",
});
```

## Exemplo de código de teste em Javascript

```javascript

describe("Add Task", function () {
  this.timeout(60000);

  before(async function () {
    await driver.init(androidOptions);
  });

  after(async function () {
    await driver.quit();
  });

  it("Validação dos elementos da página inicial", async () => {

      const allowButton = await driver.waitForElementById('br.com.credcesta.qa:id/button_progress', 10000);
      await allowButton.click();
      console.log('Botão "Permitir" clicado com sucesso.');

      const allowButton2 = await driver.waitForElementById('com.android.permissioncontroller:id/permission_allow_foreground_only_button', 10000);
      await allowButton2.click();
      console.log('Botão "While using the app" clicado com sucesso.');

      await sleep(6000);
  });
});
```

### Conclusão

Esta documentação fornece uma visão geral do projeto de automação mobile, incluindo dependências, instalação, uso do Appium Doctor e Appium Inspector. Sinta-se à vontade para contribuir e melhorar este projeto!