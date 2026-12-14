# Elglass

O Elglass é um aplicativo para **Linux e Windows** que traduz o texto que está na tela
sem interromper o que você está fazendo. Você aperta um atalho, marca a área desejada e
o programa reconhece o texto, traduz e mostra o resultado em um balão flutuante ou
diretamente sobre a imagem original. A narração por voz é opcional.

O reconhecimento pode ser feito **localmente**, sem enviar a imagem para a internet, ou
por um **serviço online de OCR**. A tradução pode ser feita por serviços online de
tradução em nuvem. O Elglass também consegue converter texto em fala, com vozes de IA em
nuvem em diferentes níveis de qualidade, traduzir o que você fala pelo microfone e
acompanhar uma região da tela continuamente.

Ele é distribuído pronto para usar: **AppImage no Linux** e **instalador com executável
no Windows**. Não é necessário compilar nem instalar ferramentas de desenvolvimento.

## Funções

### Captura e tradução

- Captura de uma área da tela por atalho global.
- Repetição da última área selecionada.
- Região automática com tradução contínua.
- Área da autotradução marcada na tela, com mostrar e editar separados.
- Pausa e retomada da autotradução por atalho.
- Resultado em balão flutuante ou sobre a imagem original.
- Opção de mostrar o texto original junto da tradução.
- Tradução da área de transferência.
- Modo “seguir o mouse” para traduzir o que está sob o cursor.

### OCR

- OCR local com PaddleOCR-VL 1.6.
- OCR local leve com PP-OCRv6.
- OCR online com serviço em nuvem.
- Detecção automática de idioma e suporte a escritas latinas, CJK e japonesa.

### Tradução

- Tradução online com serviço em nuvem.
- Escolha do idioma de origem (ou detecção automática) e do idioma de destino.

### Voz

- Conversão de texto em fala com voz de IA em nuvem de qualidade normal.
- Conversão de texto em fala com voz de IA em nuvem de alta qualidade.
- Escolha de voz, velocidade e volume.
- Tradução por voz com microfone e push-to-talk.
- Escolha entre dois motores de reconhecimento de voz: Google (padrão, não precisa de
  chave) e Gemini 3.5 Transcribe Live (precisa de uma chave do Google AI Studio).
- Indicador de microfone mostrando quando o Elglass está ouvindo e quando sua voz é
  detectada.
- Descarte de ruído com Silero VAD: ruído de fundo não é confundido com fala, e a frase
  termina quando você para de falar.
- Opção de narrar a tradução ou o texto original.

### Interface

- Janela de configuração organizada por seções.
- 2 temas visuais: branco e preto.
- Interface em três idiomas.
- Ícone na bandeja do sistema.
- Início automático junto com o sistema.
- Atalhos configuráveis.
- Chave geral para ligar e desligar as capturas e a narração.
- Comandos para integrar o Elglass aos atalhos do desktop.

## Requisitos

### Windows

- **Windows 10 (1903 ou mais novo) ou Windows 11, 64 bits.** ARM64 não é suportado no
  pacote oficial.
- **Driver de vídeo atualizado.** Com Vulkan (NVIDIA/AMD/Intel), o OCR PaddleOCR-VL roda
  na GPU; sem Vulkan, o Elglass cai no PP-OCRv6 em CPU e continua funcionando.
- **Internet na primeira execução.** Os componentes de que o Elglass precisa para o seu
  hardware são baixados uma única vez.
- **Cerca de 2 GB livres em disco.**
- **Não** é necessário instalar Visual Studio, Visual C++ nem qualquer outra ferramenta de
  desenvolvimento.

## Como executar

### Windows

1. Rode o instalador.
2. Abra o **Elglass**. Na primeira execução ele confere os componentes necessários e
   mostra uma barra de progresso, e então abre a janela.
3. O ícone aparece na bandeja do sistema; os atalhos globais e a janela de configuração
   funcionam como no Linux.

### Linux

Execute o arquivo AppImage do Elglass.

## Limitações conhecidas

### Captura preta (Windows)

Jogos em modo exclusivo de tela cheia e janelas protegidas por DRM não podem ser
capturadas pelo Windows, por isso a captura sai preta. Capture a região ao redor.
