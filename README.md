# Game Batalha Multiplayer - Unity

Protótipo de jogo multiplayer criado com Unity para a disputa em uma arena entre jogadores controlados por esferas. O projeto utiliza a API de rede legada do Unity e controles virtuais para teclado/dispositivos móveis.

> **Estado do projeto:** protótipo em desenvolvimento. Parte das mecânicas descritas inicialmente ainda não está implementada, e a configuração de rede usa endereços e portas fixos no código.

![Captura de tela do protótipo](image.png)

## Sobre o jogo

Cada participante controla uma esfera dentro da arena. A ideia da mecânica é usar movimento e colisões para enfrentar os demais jogadores, sendo que o último sobrevivente seria o vencedor.

Neste estado da implementação, o projeto disponibiliza:

- Inicialização automática como servidor ou cliente;
- Conexão pela rede local;
- Instanciação de jogadores pelo cliente;
- Movimento por joystick virtual ou controles virtuais;
- Câmera diferenciada para o servidor;
- Interface preparada com controles CNControls.

## Tecnologias

- Unity;
- C# para a lógica do jogo;
- API legada `UnityEngine.Network`;
- CNControls para entradas virtuais;
- Unity `CharacterController` e física 3D.

## Requisitos

- Uma versão do Unity compatível com projetos Unity legados e com a API antiga de rede;
- Windows, macOS ou Linux para executar o editor;
- Dispositivos conectados à mesma rede local;
- Um endereço IPv4 configurado no código;
- Visual Studio ou outro editor compatível com C# e Unity.

As versões antigas da API de rede foram removidas ou alteradas em releases modernas do Unity. Portanto, abrir o projeto com uma versão atual pode exigir atualização de scripts e da configuração de rede.

## Como executar

1. Abra a pasta do repositório como projeto no Unity.
2. Abra a cena `Assets/Scenes/GAME.unity`.
3. Altere o endereço IPv4 e a porta usados pelo servidor antes de distribuir o projeto.

As configurações atuais estão em:

- `Assets/Scripts/Server/ServerMode.cs` — porta do servidor;
- `Assets/Scripts/Client/ClientMode.cs` — endereço e porta do servidor;
- `Assets/Scripts/Connection/Controller.cs` — endereço usado para identificar o servidor local.

Por exemplo, para a porta `1421` e o servidor no endereço `192.168.15.2`, mantenha o seguinte formato no código:

```csharp
private int portServer = 1421;
private string ipServer = "192.168.15.2";
```

### Servidor

Execute uma instância do jogo no computador configurado com o endereço IPv4 informado em `Controller.cs`. O código atual registra esse endereço como servidor e:

- Inicializa a rede na porta configurada;
- Permite até 10 conexões;
- Ativa a câmera `CameraServer`.

### Clientes

Execute o jogo em outros computadores ou dispositivos e faça com que o endereço em `ClientMode.cs` aponte para o servidor.

O fluxo atual é:

1. O cliente conecta ao servidor;
2. O servidor recebe a conexão;
3. O cliente cria uma instância da esfera em rede;
4. O movimento pode ser realizado pelos controles virtuais da cena.

## Controles

O projeto usa `CnInputManager` para os eixos virtuais `Horizontal` e `Vertical`. Os controles podem ser fornecidos por joystick/touch ou pelas configurações criadas na cena.

## Estrutura do projeto

```text
Assets/
├── Objects/       Prefabs de jogadores e objetos da cena
├── Scenes/        Cenas do Unity
├── Scripts/
│   ├── Client/    Inicialização e instanciação pelo cliente
│   ├── Connection/Controle da identificação servidor/cliente
│   ├── Model/     Componentes auxiliares da câmera
│   ├── Player/    Movimento e rotação
│   └── Server/    Inicialização do servidor
├── Materials/     Materiais do cenário e dos jogadores
└── Textures/      Texturas utilizadas no protótipo
```

## Limitações conhecidas

- IP e porta estão fixados no código;
- Cada máquina precisa ser configurada manualmente;
- Não há seleção de servidor pela interface;
- Não há tela inicial, lobby ou reconexão;
- Não há sistema completo de dano, eliminação ou pontuação;
- A lógica de vitória ainda não está implementada;
- Não há testes automatizados;
- A sincronização de rede depende da API legada do Unity;
- A detecção de servidor atual compara o IP local com um endereço específico.

## Contribuindo

Contribuições são bem-vindas. Para alterações:

1. Crie um branch a partir da versão principal;
2. Abra ou identifique uma issue descrevendo a mudança;
3. Faça commits pequenos e objetivos;
4. Teste o servidor e pelo menos um cliente na rede local;
5. Envie um pull request explicando o cenário testado.

Ao evoluir a rede, considere substituir os valores fixos por campos editáveis no inspetor ou por uma tela de configuração, além de migrar a implementação para uma biblioteca de rede mantida pelo Unity.
