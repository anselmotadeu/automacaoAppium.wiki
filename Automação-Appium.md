# Projeto de Automação Mobile

<IMG  src="https://upload.wikimedia.org/wikipedia/pt/8/80/Banco_Master_Logo.png"  alt="Ficheiro:Banco Master Logo.png – Wikipédia, a enciclopédia livre"/>

## Tabela de Conteúdos

- [Sobre o Projeto](#sobre-o-projeto)
- [Dependências](#dependências)
- [Instalação](#instalação)
- [Appium Doctor](#appium-doctor)
- [Appium Inspector](#appium-inspector)
- [Passo a Passo com Imagens](#passo-a-passo-com-imagens)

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

## Instalação

### Instalando as Dependências

**Appium** - `npm install appium@^1.22.3`

**Babel** - `npm install babel@^6.23.0`

**Chai** - `npm install chai@^4.3.7`

**Mocha** - `npm install mocha@^10.2.0`

**wd** - `npm install wd@^1.14.0`

**WebdriverIO** - `npm install webdriverio@^7.9.0`

### ESLint e Plugins

`npm install eslint@^8.57.0 eslint-config-airbnb-base@^15.0.0 eslint-plugin-import@^2.25.2 eslint-plugin-prettier@^5.1.3 eslint-config-prettier@^9.1.0 globals@^15.4.0`

**Prettier** - `npm install prettier@^3.3.1`

### Instalando todas as Dependências de uma vez

`npm install appium@^1.22.3 babel@^6.23.0 chai@^4.3.7 mocha@^10.2.0 wd@^1.14.0 webdriverio@^7.9.0 eslint@^8.57.0 eslint-config-airbnb-base@^15.0.0 eslint-plugin-import@^2.25.2 eslint-plugin-prettier@^5.1.3 eslint-config-prettier@^9.1.0 globals@^15.4.0 prettier@^3.3.1 --save-dev`

### Appium Doctor
O Appium Doctor é uma ferramenta para verificar se seu ambiente está configurado corretamente para usar o Appium.

**Instalação**

`npm install -g appium-doctor`

Para verificar seu ambiente, execute:

`npx appium-doctor`
Ele fornecerá um relatório detalhado sobre o status das suas configurações.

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

>  Primeiro ponto, devemos selecionar o elemento a qual queremos inspecionar. [item 1]

- **id** - É o mais indicado a utilizar, pois absolutamente nenhum outro item será igual ao ID do elemento. [item 2]
- **xpath** - É o menos indicado para utilização, pois além de ser um dado enorme, não é uma boa prática. [item 3]
- **class** - É um bom indicador para uso, caso não tenhamos um ID válido. [item 4]
- **text** - É um bom indicador para isso, caso não tenhamos um ID e uma class válida. [item 5]

**Obs: Só utilize o xpath como indicador de elemento se não houver indicadores válidos**

## Iniciando o servidor do Appium

<img width="568" alt="image" src="https://github.com/anselmotadeu/automacaoAppium/assets/30710174/277c3241-964e-4832-9ac6-d4530d4ffa48">

### Conclusão

Esta documentação fornece uma visão geral do projeto de automação mobile, incluindo dependências, instalação, uso do Appium Doctor e Appium Inspector. Sinta-se à vontade para contribuir e melhorar este projeto!