# Documentação do Projeto de Automação de Login Remoto

## Visão Geral do Projeto

Este projeto consiste em um robô de automação (RPA) desenvolvido em Python para simplificar e automatizar o processo de login em máquinas virtuais (ambientes de Produção e Homologação) através da Conexão de Área de Trabalho Remota (Remote Desktop). A aplicação oferece uma interface de linha de comando simples que guia o usuário na seleção do ambiente e do robô desejado, e então executa automaticamente todos os passos para a conexão, incluindo a inserção de credenciais, agilizando o acesso a diferentes sistemas.

## Estrutura do Projeto

O projeto é composto por três arquivos Python principais, cada um com uma responsabilidade clara:

### `APP.py`

Este é o arquivo principal da aplicação, responsável pela interface com o usuário. Ele apresenta um menu de linha de comando que permite ao usuário:
1.  Selecionar o ambiente de destino (Produção ou Homologação).
2.  Escolher um robô específico para a conexão.
Após a seleção, este script invoca a classe `robo` do módulo `Robo.py`, passando os parâmetros escolhidos pelo usuário.

### `Robo.py`

Este módulo contém a lógica central da automação. A classe `robo` utiliza as bibliotecas `pyautogui` e `pydirectinput` para simular interações humanas com a interface gráfica do sistema operacional. Suas principais ações são:
1.  Abrir a Conexão de Área de Trabalho Remota do Windows.
2.  Digitar o endereço do servidor AWS correspondente ao ambiente selecionado.
3.  Digitar as credenciais (usuário e senha) do robô selecionado.
4.  Iniciar a conexão.

### `Acessos.py`

Este arquivo funciona como um módulo de configuração e armazenamento de dados. Ele contém as listas de dados que alimentam a aplicação, incluindo:
-   `lst_ambientes`: Lista os ambientes disponíveis (Produção, Homologação).
-   `lst_aws`: Mapeia os ambientes aos nomes/endereços dos servidores AWS.
-   `lst_robos_producao`: Armazena as credenciais (usuário e senha) dos robôs do ambiente de Produção.
-   `lst_robos_homologa`: Armazena as credenciais dos robôs do ambiente de Homologação.
Manter esses dados centralizados em um único arquivo facilita a manutenção e atualização das informações de acesso.

## Bibliotecas Utilizadas

O projeto depende de duas bibliotecas externas principais para a automação da interface gráfica.

-   **`pyautogui`**: Uma biblioteca de automação de GUI (Graphical User Interface) para Python. Ela permite que o programa controle o mouse e o teclado para automatizar interações com outras aplicações. Neste projeto, é usada para pressionar atalhos de teclado (como `Win + R`) e escrever nos campos de texto.

-   **`pydirectinput`**: Uma alternativa ao `pyautogui` para simulação de entrada de teclado e mouse, que utiliza `DirectInput` do Windows. Frequentemente é usada em conjunto ou como substituta para o `pyautogui` para garantir compatibilidade com certas aplicações, como a Conexão de Área de Trabalho Remota. Neste projeto, é usada para pressionar teclas específicas como `Enter`, `Tab` e as setas direcionais.

## Consumo de Serviços de Terceiros

O projeto interage indiretamente com serviços de nuvem de terceiros, especificamente **Amazon Web Services (AWS)**.

A automação estabelece uma Conexão de Área de Trabalho Remota com máquinas virtuais que estão hospedadas na AWS. Os endereços/nomes dessas máquinas estão armazenados na lista `lst_aws` no arquivo `Acessos.py`. A aplicação não utiliza nenhuma API da AWS diretamente; a interação se dá puramente no nível da interface gráfica do sistema operacional, automatizando o cliente de RDP (Remote Desktop Protocol) para acessar esses servidores.

## Instruções de Execução

Para executar este projeto, siga os passos abaixo.

### Pré-requisitos

-   Python 3 instalado.
-   O sistema operacional deve ser Windows, pois a automação depende da Conexão de Área de Trabalho Remota.

### 1. Instalação das Dependências

Abra um terminal ou prompt de comando e instale as bibliotecas necessárias utilizando o `pip`:

```bash
pip install pyautogui pydirectinput
```

### 2. Executando a Aplicação

Para iniciar a aplicação, navegue até o diretório raiz do projeto pelo terminal e execute o seguinte comando:

```bash
python APP.py
```

A aplicação será iniciada no terminal, e você poderá seguir as instruções no menu para selecionar o ambiente e o robô desejado.
