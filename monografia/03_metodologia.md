# 3 METODOLOGIA

Este trabalho caracteriza-se como pesquisa aplicada, com desenvolvimento de um protótipo funcional e avaliação experimental. O sistema foi construído em ciclos curtos: cada regra de decisão era implementada, testada ao vivo pelos próprios autores diante da câmera, medida em uma base pública de vídeos e, quando necessário, ajustada. Para que um ajuste não melhorasse um caso piorando outro, toda mudança passou por testes automatizados e por uma verificação de regressão, descritos na Seção 3.8. O código foi mantido sob controle de versão, e cada parâmetro numérico do sistema traz, no próprio código-fonte, o registro do motivo de seu valor.

## 3.1 Hardware e software

O protótipo é formado por um Raspberry Pi 5 com 4 GB de memória; um módulo de câmera com sensor OmniVision OV5647 de 5 megapixels, conectado à interface MIPI, sem filtro de infravermelho e com dois LEDs infravermelhos que se acendem automaticamente quando a luz ambiente diminui, recurso usado para contornar o desempenho ruim das câmeras comuns à noite²⁰; um dispositivo de áudio Bluetooth, fone de ouvido ou caixa de som, para os alertas sonoros; e uma tela sensível ao toque ligada ao barramento SPI. O software também prevê um *buzzer* ativo no pino GPIO26 como alarme de reserva, mas ele não foi instalado no protótipo. O Quadro 1 lista os componentes e o valor pago por cada um em 2026. O total foi de R$ 2.118, dos quais R$ 1.500, cerca de 71%, correspondem à placa; o dispositivo de áudio não entra nessa conta, por poder ser o do próprio condutor. A montagem do conjunto é descrita na Seção 3.2, e a Figura 1 apresenta a arquitetura do sistema, com as etapas numeradas na ordem em que cada quadro as percorre.

::: Quadro 1: componentes do protótipo e valor pago

| Componente | Especificação | Valor pago |
|---|---|---|
| Raspberry Pi 5 | 4 GB de memória RAM | R$ 1.500,00 |
| Módulo de câmera | sensor OV5647 de 5 megapixels, sem filtro de infravermelho, com dois LEDs infravermelhos | R$ 270,00 |
| Tela sensível ao toque | 3,5 polegadas, 480 × 320 pixels, ligada ao barramento SPI | R$ 135,00 |
| Cartão microSD | 64 GB | R$ 70,00 |
| Fonte de alimentação | 5 V, conector USB-C | R$ 50,00 |
| *Cooler* | dissipador com ventoinha | R$ 40,00 |
| Gabinete | caixa para a placa e a tela, comprada pronta | R$ 20,00 |
| Cabo flat da câmera | adaptador de 22 para 15 vias | R$ 20,00 |
| Suporte da câmera | impresso em 3D, em PETG | R$ 10,00 |
| Tampa frontal da câmera | impressa em 3D, em PETG | R$ 3,00 |
| **Total** | | **R$ 2.118,00** |

::: Fonte: autoria própria

::: Figura 1: arquitetura do sistema

![Figura 1: arquitetura do sistema](figuras/figura1_arquitetura.svg)

::: Fonte: autoria própria

O software foi escrito em Python 3.13 sobre o Raspberry Pi OS, baseado no Debian 13. A captura usa a biblioteca Picamera2, que fornece dois fluxos simultâneos do sensor: um na maior resolução disponível, usado para exibição e registro de evidências, e outro de 640 × 480 pixels, usado na inferência. Ao vivo, o sensor opera no modo de 1296 × 972 pixels, que cobre o campo de visão inteiro, travado em 30 quadros por segundo, a mesma taxa dos vídeos da base usada na avaliação (Seção 3.8), e as duas imagens de cada instante são extraídas do mesmo quadro. A estimativa dos marcos faciais é feita pelo *Face Landmarker* do MediaPipe (versão 1.0.1, modelo de precisão float16)¹⁵, e o processamento de imagem e as métricas usam OpenCV e NumPy. As mensagens de voz foram geradas previamente pelo sintetizador de voz Kokoro, com voz em português do Brasil, e ficam armazenadas como arquivos de áudio; o sintetizador Piper atua como reserva, gerando a fala no momento caso algum arquivo falte. O áudio é reproduzido pelo servidor de som PipeWire, e os dados de cada sessão são gravados em um banco SQLite local. Nenhum componente depende de conexão com a internet.

Os principais trechos do código são apresentados ao longo deste capítulo, junto das regras que implementam. Eles foram extraídos dos arquivos `core.py`, que concentra as medidas e a máquina de estados, e `eye_fatigue.py`, o programa principal; para caber na página, os comentários foram resumidos, algumas mensagens foram encurtadas e as partes não essenciais foram omitidas, indicadas por [...]. O código completo está no repositório público do projeto, citado na Introdução.

## 3.2 Montagem do protótipo

A montagem segue oito etapas, descritas a seguir na ordem em que devem ser executadas para reproduzir o protótipo. As etapas que envolvem os conectores da placa são feitas com ela desligada da fonte.

**Etapa 1: impressão 3D do suporte e da tampa da câmera.** As únicas partes fabricadas pelos autores são o suporte que mantém a câmera de pé sobre o gabinete e uma tampa frontal para a câmera. O suporte é formado por peças impressas separadamente, uma base, um braço e uma placa em forma de T, na qual a câmera é presa, unidas por parafusos com porca que funcionam como articulações e permitem ajustar o ângulo da câmera (Figura 2). A tampa cobre a placa da câmera e deixa expostos apenas a lente e os dois LEDs infravermelhos (Figura 3). Foi usado um modelo pronto, baixado da internet no formato STL, que descreve a superfície de cada peça como uma malha de triângulos. A impressão usa a fabricação por filamento fundido (FDM, do inglês *Fused Deposition Modeling*), na qual um bico aquecido derrete um filamento plástico e o deposita, camada por camada, sobre uma mesa também aquecida. Antes de imprimir, o arquivo STL passa por um programa fatiador, que divide a peça em camadas horizontais e gera as instruções de movimento da impressora, no formato conhecido como código G. No fatiador, foram usados o perfil padrão do material PETG, preenchimento interno de 15% e nenhuma estrutura de suporte de impressão, isto é, sem os apoios temporários que sustentam partes em balanço e são removidos depois, dispensados pela geometria dessas peças. Um preenchimento de 15% significa que o interior de cada peça, entre as paredes externas, é uma treliça que ocupa 15% do volume: rigidez suficiente para sustentar uma câmera leve, com menos material e menos tempo de impressão. As peças foram impressas em uma impressora Creality CR-10 SE; só o suporte levou cerca de duas horas. Depois de esfriar, as peças são retiradas da mesa. O PETG amolece em temperatura mais alta que o PLA, o filamento mais usado nesse tipo de impressão, característica relevante para peças que ficam sobre o painel de um veículo exposto ao sol.

::: Figura 2: suporte da câmera impresso em 3D, (a) sem a câmera e (b) com a câmera presa

![Figura 2: suporte da câmera impresso em 3D](figuras/montagem_suporte_camera.jpg){11cm}

::: Fonte: autoria própria

**Etapa 2: gravação do sistema operacional.** O Raspberry Pi OS de 64 bits, baseado no Debian 13, é gravado no cartão microSD com o Raspberry Pi Imager, programa oficial da fabricante, que permite definir na própria gravação o nome de usuário, a senha e a rede sem fio. A rede só é necessária para instalar o software, na Etapa 7; depois disso, o sistema funciona sem conexão.

**Etapa 3: refrigeração.** O *cooler* é fixado sobre o processador, e sua ventoinha é ligada ao conector próprio de quatro pinos do Raspberry Pi 5, pelo qual a placa controla a velocidade conforme a temperatura. A refrigeração ativa evita que o processador reduza a frequência por aquecimento sob carga contínua: com ela, a frequência permaneceu em 2,4 GHz durante todo o teste de resistência (Seção 4.6).

**Etapa 4: câmera.** O módulo de câmera tem conector de 15 vias, e o Raspberry Pi 5, conectores de 22 vias, mais estreitos; por isso é necessário o cabo adaptador de 22 para 15 vias listado no Quadro 1. Em cada ponta, levanta-se a trava do conector, insere-se o cabo com os contatos metálicos voltados para os contatos do conector e abaixa-se a trava. Os LEDs infravermelhos são alimentados pela própria placa da câmera e se acendem sozinhos com pouca luz, sem ligação adicional. A câmera é reconhecida automaticamente pelo sistema operacional, o que pode ser conferido com o comando `rpicam-hello --list-cameras`. Por fim, a placa da câmera é presa à placa em T do suporte com cola ou fita adesiva e coberta pela tampa frontal, que protege os componentes expostos e deixa à mostra só a lente e os LEDs (Figura 3).

::: Figura 3: tampa frontal da câmera impressa em 3D, (a) pela frente, com as aberturas da lente e dos LEDs infravermelhos, e (b) por trás, com a placa da câmera encaixada

![Figura 3: tampa frontal da câmera impressa em 3D](figuras/montagem_tampa_camera.jpg){14cm}

::: Fonte: autoria própria

**Etapa 5: tela.** A tela de 3,5 polegadas encaixa-se diretamente no conector GPIO de 40 pinos e ocupa os pinos 1 a 26, pelos quais recebe a alimentação e a imagem, pelo barramento SPI, e envia a posição do toque, lida por um controlador resistivo no mesmo barramento. Por isso o pino previsto para o *buzzer* de reserva é o GPIO26, no pino físico 37, fora da área coberta pela tela. Para que o sistema reconheça a tela, duas linhas são habilitadas no arquivo de configuração da placa, `/boot/firmware/config.txt`, como mostra o Código 1: a primeira liga o barramento SPI, e a segunda carrega o controlador da tela no modo DRM, no qual ela funciona como um segundo monitor, ao lado da saída HDMI. No mesmo arquivo, a ventoinha foi configurada para girar desde a inicialização, em vez de esperar o processador atingir 50 °C, como no padrão da placa. As mudanças valem a partir da reinicialização seguinte.

::: Código 1: linhas habilitadas no arquivo /boot/firmware/config.txt

```
# Tela de 3,5" no barramento SPI (imagem e toque)
dtparam=spi=on
dtoverlay=piscreen,drm

# Ventoinha girando desde a inicialização
[pi5]
dtparam=fan_temp0=0
```

::: Fonte: autoria própria

**Etapa 6: montagem no gabinete.** A placa, já com o *cooler* e a tela, é acomodada no gabinete, com a tela voltada para a abertura frontal. O cabo da câmera sai pela parte superior do gabinete, sobre a qual a base do suporte impresso é fixada com cola ou fita adesiva, de modo que a câmera fique acima da tela, como mostra a Figura 5, na Seção 4.2.

**Etapa 7: instalação do software.** Com a placa conectada à internet, o software é instalado pelos comandos do Código 2. As bibliotecas da câmera, Picamera2 e libcamera, vêm do repositório do próprio sistema operacional, e por isso o ambiente virtual do Python é criado com acesso a elas. O código é copiado do repositório público do projeto, e os modelos do MediaPipe e das vozes, que não ficam no repositório por causa do tamanho, são baixados por um *script*. As bibliotecas Python são instaladas nas versões fixadas no arquivo `requirements.txt`, para que a instalação reproduza exatamente as versões testadas, e as falas do sistema são geradas uma única vez com a voz Kokoro. O dispositivo de áudio Bluetooth é pareado também uma única vez, pelas configurações do sistema. O último comando faz o monitoramento abrir sozinho sempre que a placa é ligada: um *script* de inicialização tenta conectar o dispositivo Bluetooth, espera por ele até 15 segundos e abre o programa, que é reiniciado automaticamente, até dez vezes, se terminar por erro.

::: Código 2: instalação do software no Raspberry Pi

```
sudo apt install -y python3-picamera2 libcamera-apps sox
git clone https://github.com/EduardoDosSantosSaraiva/tcc-sonolencia.git \
    tcc_sonolencia
cd tcc_sonolencia
./baixar_modelos.sh                  # modelo do MediaPipe e vozes
python3 -m venv --system-site-packages venv
./venv/bin/pip install -r requirements.txt
./venv/bin/python gerar_vozes.py     # falas pré-gravadas (Kokoro)
./inicio_automatico.sh ligar         # abre o monitoramento ao ligar
```

::: Fonte: autoria própria

**Etapa 8: instalação no veículo e verificação.** O conjunto é fixado no painel com fita dupla-face, à frente do condutor, e a câmera é inclinada pelas articulações do suporte até enquadrar o rosto inteiro; nos testes no carro, ele ficou no lado esquerdo do painel (Figura 5). Convém evitar a coluna da porta e outras posições muito laterais, que mostram o rosto de perfil; as duas posições da base YawDD, no painel e sob o retrovisor (Seção 3.8), são boas referências. A alimentação vem de uma fonte de 5 V ligada à entrada USB-C: nos testes, uma bateria portátil; em uso permanente, uma fonte veicular capaz de fornecer os 5 A da especificação da placa (Seção 4.6). Antes do primeiro uso, o foco da lente é ajustado com a ferramenta `focus_check.py`, que mostra ao vivo uma medida de nitidez da imagem, a variância do Laplaciano, enquanto a lente é girada até que o valor pare de subir, com o rosto à distância de uso. Em seguida, o autoteste guiado (Seção 3.7) confirma, com o próprio condutor, que os oito cenários de teste são reconhecidos naquela posição. A partir daí, sempre que a placa é ligada, o sistema espera o condutor, faz a calibração (Seção 3.4) e começa o monitoramento, sem nenhuma ação do usuário.

## 3.3 Processamento de cada quadro

A cada quadro capturado, a imagem de 640 × 480 pixels é enviada ao *Face Landmarker* em modo de vídeo, configurado para detectar até três rostos, com confiança mínima de 0,5 para detecção e para rastreamento. Quando há mais de um rosto, como um passageiro no banco de trás, o sistema escolhe como motorista o de maior área na imagem, por estar mais próximo da câmera. O Código 3 mostra, simplificado, o laço principal do programa, que a cada quadro encadeia a captura, a extração das medidas, a decisão e os alertas.

::: Código 3: laço principal do monitoramento (eye_fatigue.py, simplificado)

```python
while True:
    frame = source.read()              # quadro da câmera ou do vídeo
    if frame is None:
        break
    infer_frame, display_frame, iw, ih, t = frame

    # marcos faciais e medidas do rosto do condutor
    pf = process_frame(landmarker, timestamp, MpImage, MpImageFormat,
                       infer_frame, iw, ih, t)
    if pf is None:
        continue

    # máquina de estados: classifica o quadro e conta os eventos
    st = state.update(
        pf["left_ear"], pf["right_ear"], pf["mar"], pf["head_pitch"],
        pf["face_detected"], t,
        jaw_open=pf["blendshapes"].get("jawOpen"),
        smile=core.sorriso(pf["blendshapes"]),
    )

    # alertas sonoros
    alert_player.maybe_play(st["level"] == "fechado", t)
    tocar_atencao = aviso_atencao.tocar(
        st["atencao_by_blinks"] or st["atencao_by_head"]
        or st["atencao_by_perclos"], st["marcador_atencao"], t)
    attention_player.maybe_play(tocar_atencao, t)
    # [...] aviso de fadiga, aviso de distração, registro no banco e tela
```

::: Fonte: autoria própria

Do rosto escolhido são extraídas as seguintes medidas:

- o EAR de cada olho, pela Equação 1, com os pontos 33, 160, 158, 133, 153 e 144 da malha (olho direito) e 362, 385, 387, 263, 373 e 380 (olho esquerdo);
- o MAR, pela Equação 3, com os pontos 61, 82, 312, 291, 317 e 87 do contorno interno dos lábios;
- os coeficientes *jawOpen* (abertura da mandíbula) e *mouthSmileLeft* e *mouthSmileRight* (sorriso), entre os *blendshapes* devolvidos pelo modelo;
- um índice de queda da cabeça, descrito a seguir.

O EAR e o MAR têm a mesma forma, uma razão entre as distâncias verticais e a horizontal de seis pontos, e por isso são calculados pela mesma função, mudando apenas os pontos da malha, como mostra o Código 4. Os marcos do MediaPipe vêm em coordenadas normalizadas, de 0 a 1, e são convertidos para pixels antes do cálculo, para que as distâncias horizontais e verticais fiquem na mesma escala. Quando a distância horizontal é praticamente nula, como em um rosto muito de perfil, a função devolve um valor nulo, e o quadro não é usado na decisão.

::: Código 4: cálculo do EAR e do MAR (core.py)

```python
LEFT_EYE = [362, 385, 387, 263, 373, 380]
RIGHT_EYE = [33, 160, 158, 133, 153, 144]
MOUTH = [61, 82, 312, 291, 317, 87]

def _aspect_ratio(landmarks, idx, w, h):
    """Razão vertical/horizontal de 6 pontos (Equações 1 e 3): EAR com
    os pontos do olho, MAR com os da boca. None se a geometria do
    quadro não é confiável."""
    pts = np.array([(landmarks[i].x * w, landmarks[i].y * h) for i in idx])
    p1, p2, p3, p4, p5, p6 = pts
    horizontal = np.linalg.norm(p1 - p4)
    if horizontal < 1e-3:
        return None
    vertical = np.linalg.norm(p2 - p6) + np.linalg.norm(p3 - p5)
    return vertical / (2.0 * horizontal)

def eye_aspect_ratio(landmarks, eye_idx, w, h):
    return _aspect_ratio(landmarks, eye_idx, w, h)

def mouth_aspect_ratio(landmarks, mouth_idx, w, h):
    return _aspect_ratio(landmarks, mouth_idx, w, h)
```

::: Fonte: autoria própria

O índice de queda da cabeça *H* é a altura da ponta do nariz abaixo da linha dos olhos, normalizada pela distância entre os olhos, conforme a Equação 4, em que *y*~nariz~ é a coordenada vertical da ponta do nariz, *ȳ*~olhos~ é a média vertical dos doze pontos dos olhos e *d*~io~ é a distância tridimensional entre os centros dos dois olhos.

$$ *H* = (*y*~nariz~ − *ȳ*~olhos~) / *d*~io~ | (4)

Quando a cabeça pende para a frente, o nariz, que fica à frente do plano dos olhos, desce na imagem proporcionalmente mais que eles, e *H* aumenta. A divisão por *d*~io~ torna o índice independente da distância até a câmera, e o uso da distância em três dimensões, com a profundidade estimada pelo modelo, evita que o índice cresça artificialmente quando a câmera está de lado ou a cabeça se inclina para o ombro. Uma primeira versão, baseada na decomposição da matriz de transformação facial do MediaPipe, foi descartada após testes ao vivo: reagia pouco a um cabeceio real e variava muito com oclusões, como a mão perto do rosto. O Código 5 mostra o cálculo do índice.

::: Código 5: índice de queda da cabeça, Equação 4 (core.py)

```python
NOSE_TIP = 1  # ponta do nariz na malha do MediaPipe

def head_drop_ratio(landmarks, w, h):
    """Altura da ponta do nariz abaixo da linha dos olhos, dividida
    pela distância 3D entre os centros dos dois olhos."""
    eye_idx = LEFT_EYE + RIGHT_EYE
    eye_line_y = sum(landmarks[i].y for i in eye_idx) / len(eye_idx) * h
    # profundidade z do MediaPipe, na mesma escala de x
    centro = lambda idx: np.array([
        sum(landmarks[i].x for i in idx) / len(idx) * w,
        sum(landmarks[i].y for i in idx) / len(idx) * h,
        sum(getattr(landmarks[i], "z", 0.0) for i in idx) / len(idx) * w,
    ])
    interocular = float(np.linalg.norm(centro(LEFT_EYE) - centro(RIGHT_EYE)))
    if interocular < 1e-3:
        return None
    nose_y = landmarks[NOSE_TIP].y * h
    return (nose_y - eye_line_y) / interocular
```

::: Fonte: autoria própria

As medidas brutas oscilam de um quadro para outro por ruído de rastreamento. Por isso, o EAR de cada olho é suavizado pela mediana dos três últimos quadros, e o MAR e o *jawOpen* pela mediana dos nove últimos, janela maior porque o rastreamento dos lábios fica instável com a boca muito aberta. O tempo usado em todas as regras é o tempo do fluxo de vídeo, e não o tempo de processamento: na câmera, é o relógio do sistema; em um arquivo de vídeo, é a posição do quadro. Assim, um vídeo gravado é avaliado exatamente como seria ao vivo, o que permite usar a mesma implementação na avaliação com a base pública.

## 3.4 Calibração individual

Como o EAR de olho aberto, a abertura da boca em repouso e a posição natural da cabeça variam de pessoa para pessoa¹⁹, os limiares do sistema não são fixos: são derivados de uma calibração feita sempre que o sistema é ligado. A calibração nunca é reaproveitada de uma sessão anterior, porque a iluminação, o ângulo de montagem da câmera e a postura do condutor mudam de um dia para outro.

Ao ligar, o sistema primeiro espera que o rosto do condutor apareça na câmera, com os dois olhos visíveis por um segundo seguido; se ninguém aparecer em dois segundos, avisa por voz que está aguardando o motorista. Essa espera evita calibrar o banco vazio quando o equipamento é ligado antes de o condutor se sentar. Em seguida, uma mensagem de voz avisa que a calibração começará em três segundos e pede que o condutor se sente como se estivesse dirigindo. Depois, o sistema coleta cinco segundos de quadros com o rosto em repouso. Quadros com a boca ou a mandíbula abertas, como os de quem fala ou boceja nesse momento, são descartados, e a coleta se estende automaticamente, até o máximo de dez segundos, para completar os cinco segundos válidos. Um bocejo ocorrido durante a calibração não é ignorado: ele entra na contagem de bocejos da sessão, já que quem boceja ao ligar o sistema já está cansado. A referência de cada medida é a mediana dos quadros válidos, exigindo-se no mínimo 20 amostras.

Duas verificações protegem contra uma calibração ruim. A primeira exige que o EAR de referência fique entre 0,15 e 0,45, faixa fora da qual a medida indica rosto mal detectado. A segunda compara o EAR obtido com a mediana das últimas dez calibrações bem-sucedidas: um desvio superior a 20%, geralmente causado por olhos arregalados ou postura incomum, faz o sistema explicar o problema por voz e repetir a calibração, em até três tentativas. Na última tentativa, um EAR diferente do histórico é aceito, pois pode tratar-se simplesmente de outro condutor; apenas se os olhos não forem encontrados o sistema passa a usar limiares padrão, avisando o condutor por voz. O Quadro 2 resume como cada limiar é derivado das referências calibradas.

::: Quadro 2: limiares derivados da calibração

| Grandeza | Regra de decisão | Sem calibração |
|---|---|---|
| Olho fechado | EAR < 0,70 × EAR de referência | EAR < 0,21 |
| Olho semicerrado | EAR < 0,85 × EAR de referência | EAR < 0,26 |
| Olho fechado para o PERCLOS | EAR < 0,50 × EAR de referência | EAR < 0,15 |
| Bocejo pelos lábios (pico) | MAR > maior valor entre 2,2 × MAR de referência e 0,55 | MAR > 0,55 |
| Bocejo pelos lábios (sustentação) | MAR > 0,73 × limiar de pico | MAR > 0,40 |
| Bocejo pela mandíbula | *jawOpen* com pico > 0,60, sustentado > 0,40 | igual |
| Cabeça baixa | *H* > *H* de referência + 0,15 | desativado |
| Sorriso | *mouthSmile* > valor neutro + 0,25 | desativado |

::: Fonte: autoria própria

O Código 6 mostra as duas pontas desse processo: a obtenção da referência do olho, com a exigência de amostras mínimas e da faixa plausível, e a conversão das referências nos limiares do Quadro 2, feita uma única vez, ao fim da calibração.

::: Código 6: referência do olho e conversão da calibração em limiares (core.py e eye_fatigue.py)

```python
def calibrar_amostras(ear_samples, mar_samples, pitch_samples):
    """Transforma as amostras da calibração nas referências da pessoa."""
    warning = None
    if len(ear_samples) >= MIN_CALIB_SAMPLES:                 # 20
        ear_baseline = float(np.median(ear_samples))
        if not (EAR_BASELINE_MIN <= ear_baseline <= EAR_BASELINE_MAX):
            warning = "EAR calibrado fora da faixa plausível"  # 0,15-0,45
            ear_baseline = None
    else:
        ear_baseline = None
        warning = "poucas amostras de olho detectadas na calibração"
    # [...] MAR e índice da cabeça: mediana das amostras, do mesmo modo
    return ear_baseline, mar_baseline, pitch_baseline, warning

def build_state(ear_baseline, mar_baseline, pitch_baseline,
                smile_baseline=None):
    """Converte a calibração nos limiares do Quadro 2."""
    ear_threshold = (ear_baseline * core.CLOSED_RATIO            # 0,70
                     if ear_baseline else core.EAR_THRESHOLD_DEFAULT)
    ear_almost_closed = (ear_baseline * core.ALMOST_RATIO        # 0,85
                         if ear_baseline
                         else core.EAR_ALMOST_CLOSED_DEFAULT)
    mar_threshold = (max(mar_baseline * core.MAR_YAWN_RATIO,     # 2,2
                         core.MAR_THRESHOLD_DEFAULT)             # 0,55
                     if mar_baseline else core.MAR_THRESHOLD_DEFAULT)
    head_pitch_threshold = (pitch_baseline + core.HEAD_DOWN_DELTA  # 0,15
                            if pitch_baseline is not None else None)
    return core.DrowsinessState(
        ear_threshold=ear_threshold,
        ear_almost_closed=ear_almost_closed,
        perclos_ear_threshold=(ear_baseline * core.PERCLOS_CLOSED_RATIO
                               if ear_baseline else None),       # 0,50
        mar_threshold=mar_threshold,
        head_pitch_threshold=head_pitch_threshold,
        smile_baseline=smile_baseline, ear_baseline=ear_baseline)
```

::: Fonte: autoria própria

Para o PERCLOS foi adotado um limiar mais rigoroso que o do alarme, mais próximo do critério P80 da literatura⁹: o alarme precisa reconhecer cedo um olho que se fecha, enquanto o PERCLOS, se usasse o mesmo limiar, acumularia olhos apenas apertados, como os de quem olha para o painel. A detecção de cabeça baixa fica desativada sem calibração porque a posição neutra da cabeça depende do ângulo de montagem da câmera e não admite um valor padrão confiável.

Os três limiares dos olhos partem da calibração, mas não ficam fixos durante a viagem. A calibração mede o olho aberto uma única vez, e a iluminação pode mudar depois: com luz forte no rosto, o condutor aperta os olhos, e o olho aberto normal passa a parecer semicerrado ou até fechado. Em uma sessão ao vivo em ambiente claro, o olho aberto ficou, na metade central do tempo, entre 73% e 88% do valor calibrado, e um trecho de cerca de 1,5 segundo entre 63% e 69% disparou um alarme de sono sem que os olhos se fechassem. Por isso, uma vez por segundo, o sistema calcula o olho aberto típico do último minuto, dado pelo percentil 75 do EAR, que fica acima das piscadas e dos fechamentos, e, quando ele está abaixo do valor calibrado, reduz os três limiares na mesma proporção. Esse ajuste só começa após 20 segundos de rosto visível, nunca eleva os limiares acima dos calibrados e é limitado a 80% do valor calibrado, para que a referência não acompanhe o próprio sono: na UTA-RLDD (Seção 3.8), o olho aberto típico no vídeo sonolento foi 7% menor que no alerta na mediana dos participantes, mas 21% ou mais em um de cada dez. Um olho de fato fechado fica abaixo de 50% do valor calibrado, longe desse limite.

## 3.5 Regras de decisão

A decisão é tomada por uma máquina de estados que classifica cada quadro em um de quatro níveis: aberto, atenção, fechando e fechado. O estado dos olhos tem prioridade; os demais sinais só elevam o nível quando os olhos estão abertos.

O alarme de sono, nível fechado, dispara quando os dois olhos permanecem abaixo do limiar de olho fechado por 1,5 segundo contínuo. Esse tempo sobe para 2,5 segundos quando o condutor está falando ou sorrindo, situações em que a musculatura do rosto está contraída, o oposto do relaxamento do cochilo, e nas quais os olhos se fecham por instantes ao rir. A fala é reconhecida quando o MAR bruto cruza o valor de 0,12 para cima pelo menos duas vezes em três segundos, e o sorriso quando o coeficiente de sorriso supera em 0,25 o valor neutro da calibração. Um fechamento que dura entre 0,5 segundo e o tempo do alarme é contado como piscada longa, e três piscadas longas em dois minutos elevam o nível para atenção. O PERCLOS é calculado em uma janela deslizante de 60 segundos e eleva o nível para atenção quando atinge 15%, desde que a janela já tenha ao menos 30 segundos de dados. Olhos semicerrados por dois segundos seguidos elevam o nível para atenção apenas na tela, sem alerta sonoro; o tempo mínimo evita que um olhar apertado de instantes, comum contra a luz, altere o estado.

O Código 7 reproduz o trecho da máquina de estados que decide o alarme de sono e conta as piscadas longas. O tempo de olho fechado é medido a partir do primeiro quadro em que os dois olhos ficam abaixo do limiar; quando o fechamento está associado a um bocejo, esse início é empurrado para o quadro atual, de modo que a contagem só avança depois que o bocejo termina e a tolerância de dois segundos se esgota.

::: Código 7: alarme de sono e piscada longa na máquina de estados (core.py)

```python
# mediana dos três últimos quadros de cada olho
self.ear_smooth.append((left_ear, right_ear))
l_med = float(np.median([v[0] for v in self.ear_smooth]))
r_med = float(np.median([v[1] for v in self.ear_smooth]))
both_closed = l_med < self.ear_threshold and r_med < self.ear_threshold
# [...] detecção de fala (talking) e de sorriso (sorrindo)
closed_alert_s = (max(self.closed_seconds_alert,             # 1,5 s
                      CLOSED_SECONDS_ALERT_TALKING)          # 2,5 s
                  if talking or sorrindo else self.closed_seconds_alert)
# [...] boca ou mandíbula abertas (is_yawning)
if is_yawning:
    self.last_yawn_t = t
yawn_related = (self.last_yawn_t is not None
                and t - self.last_yawn_t <= YAWN_EYE_GRACE_SECONDS)

if both_closed:
    if self.closed_since is None:
        self.closed_since = t
    if yawn_related:
        self.closed_since = t      # olho fechado no bocejo: recomeça
    closed_dur = t - self.closed_since
    if yawn_related:
        level = "atencao"          # fadiga: nunca vira alarme de sono
    elif closed_dur >= closed_alert_s:
        level = "fechado"          # alarme de sono
    else:
        level = "fechando"
else:
    if self.closed_since is not None:  # olho reabriu: piscada longa?
        blink_dur = t - self.closed_since
        if (LONG_BLINK_SECONDS <= blink_dur < closed_alert_s
                and not yawn_related and not sorrindo):
            self.long_blink_tracker.record(t)
    self.closed_since = None
    # [...] olhos semicerrados por 2 s: nível "atencao"
```

::: Fonte: autoria própria

O PERCLOS é calculado pela classe do Código 8, que guarda, para cada quadro da janela de 60 segundos, o instante e se os olhos estavam fechados. Cada quadro fechado contribui com o tempo até o quadro seguinte, e não com uma contagem de quadros, para que o valor não dependa da taxa de quadros, que varia com a carga do processador e entre os vídeos das bases de avaliação.

::: Código 8: cálculo do PERCLOS em janela deslizante (core.py)

```python
class PerclosTracker:
    """Fração do tempo com os dois olhos fechados na janela de 60 s."""

    def __init__(self, window_seconds=PERCLOS_WINDOW_SECONDS):
        self.window_seconds = window_seconds
        self.samples = deque()  # (t, fechado)

    def update(self, t, is_closed):
        self.samples.append((t, is_closed))
        cutoff = t - self.window_seconds
        while self.samples and self.samples[0][0] < cutoff:
            self.samples.popleft()

    def value(self):
        if len(self.samples) < 2:
            return 0.0
        pts = list(self.samples)
        total = pts[-1][0] - pts[0][0]
        if total <= 0:
            return 0.0
        closed_time = sum(pts[i + 1][0] - pts[i][0]
                          for i in range(len(pts) - 1) if pts[i][1])
        return closed_time / total
```

::: Fonte: autoria própria

O bocejo é detectado por dois caminhos independentes, ambos com histerese: um episódio começa quando a medida ultrapassa o limiar de sustentação, termina quando volta a ficar abaixo dele e só é contado se, em algum momento, atingir o limiar de pico. Pelos lábios, o episódio precisa durar ao menos 0,8 segundo; pela mandíbula, que também se move durante a fala, ao menos 2,0 segundos. O segundo caminho existe para os bocejos de boca coberta pela mão ou de lábios pouco abertos, em que o MAR quase não sobe. Registros dos dois caminhos separados por menos de cinco segundos são tratados como um único bocejo, e lacunas de até 0,5 segundo no sinal, típicas de falhas momentâneas de rastreamento, não encerram o episódio. Um bocejo em andamento há 1,5 segundo pelos lábios ou há 2,0 segundos pela mandíbula, ou três bocejos em cinco minutos, geram um aviso de fadiga, que nunca escala para o alarme de sono. Pelo mesmo motivo, olhos fechados durante um bocejo, ou até dois segundos depois dele, são atribuídos ao bocejo: não disparam o alarme de sono e não entram no cálculo do PERCLOS.

A histerese e a tolerância a lacunas são implementadas por uma única classe, usada tanto no bocejo quanto na queda da cabeça, cujo método principal aparece no Código 9. A cada quadro, ela recebe se o sinal está acima do limiar de sustentação e o seu valor; guarda o início do episódio e o maior valor atingido; e, quando o sinal cai por mais tempo que a tolerância, registra o evento somente se o episódio teve a duração mínima e, no caso do bocejo, passou do limiar de pico; na queda da cabeça, que não tem limiar de pico, basta a duração.

::: Código 9: episódio com histerese, duração mínima e tolerância a lacunas (core.py)

```python
def _peak_ok(self):
    return self.peak_threshold is None or (
        self.peak is not None and self.peak > self.peak_threshold)

def update(self, active, t, value=None):
    """active: sinal acima do limiar de sustentação neste quadro.
    Devolve (duração do episódio em andamento ou None, eventos na janela)."""
    if active:
        if self.since is None:            # começa um episódio
            self.since = t
            self.peak = None
        self.last_active_t = t
        if value is not None:
            self.peak = value if self.peak is None else max(self.peak, value)
        dur = t - self.since if self._peak_ok() else None
    else:
        if self.since is not None:
            gap = (t - self.last_active_t
                   if self.last_active_t is not None else None)
            if gap is not None and gap <= self.grace_seconds:
                # lacuna curta (falha de rastreamento): mantém o episódio
                dur = (self.last_active_t - self.since
                       if self._peak_ok() else None)
                return dur, self.freq.count(t)
            finished_dur = (self.last_active_t - self.since
                            if self.last_active_t is not None else 0.0)
            # só conta com a duração mínima e o pico atingido
            if finished_dur >= self.min_duration and self._peak_ok():
                self.freq.record(t)
            self.since = None
            self.last_active_t = None
            self.peak = None
        dur = None
    return dur, self.freq.count(t)
```

::: Fonte: autoria própria

A queda da cabeça é contada quando o índice *H* fica acima do limiar por pelo menos um segundo, tolerando oscilações de até 0,5 segundo, e somente se, ao mesmo tempo, os olhos estiverem semicerrados ou fechados. Essa exigência distingue o cochilo, em que a cabeça pende enquanto os olhos se fecham, do condutor que apenas olha para o painel ou para o rádio. Como uma queda real costuma tirar o rosto do campo da câmera, o desaparecimento do rosto até um segundo após um quadro de cabeça baixa com olhos se fechando também conta como queda. Uma queda sustentada, ou duas quedas em dois minutos, elevam o nível para atenção.

O uso de óculos escuros não recebe tratamento à parte: a decisão continua baseada no EAR, e o cenário 8 do protocolo de testes (Seção 3.7) verifica se o olho fechado continua sendo detectado através da lente. Uma versão anterior do sistema deixava de considerar o EAR quando a região dos olhos ficava escura em relação ao resto do rosto; ela foi removida pelos motivos discutidos na Seção 4.2. A condição adversa que recebe tratamento próprio é a ausência do rosto: falhas de até 0,5 segundo são toleradas sem perder o estado; após três segundos sem rosto, depois de ele já ter sido visto, o sistema considera que o condutor desviou o olhar da via (a 80 km/h, cerca de 67 metros percorridos) e emite um aviso de distração, até o limite de 60 segundos, a partir do qual assume que o condutor deixou o banco.

## 3.6 Alertas sonoros e registro

Cada categoria de sinal tem um alerta próprio, com mensagem de voz distinta, para que o condutor reconheça a gravidade sem olhar para a tela. O Quadro 3 apresenta a hierarquia.

::: Quadro 3: hierarquia de alertas

| Alerta | Sinais que o disparam | Mensagem | Repetição |
|---|---|---|---|
| Alarme de sono | olhos fechados por 1,5 s (2,5 s falando ou sorrindo) | "Acorde! Sinais de sonolência detectados! Pare o veículo!", com sirene ao fundo | toca sempre até o fim e repete enquanto o estado durar |
| Atenção | piscadas longas frequentes, PERCLOS elevado, queda da cabeça | "Atenção! Sinais de sono detectados." | a cada motivo novo; sem motivo novo, no máximo uma vez por minuto; intervalo mínimo de 10 s |
| Fadiga | bocejo | "Sinal de fadiga ou cansaço." | a cada bocejo novo; intervalo mínimo de 10 s; nunca escala |
| Distração | rosto ausente por 3 s | "Atenção! Olhe para a estrada." | intervalo mínimo de 6 s |

::: Fonte: autoria própria

O alarme de sono, uma vez iniciado, toca até o fim mesmo que os olhos se reabram no meio da reprodução. A decisão foi tomada após um teste ao vivo: interromper o som no instante em que o olho se abre permitia silenciar o alarme com uma piscada, sem que o condutor estivesse de fato desperto. Os avisos leves seguem a lógica oposta: tocam quando surge um motivo novo, como uma nova piscada longa, uma nova queda da cabeça, o PERCLOS que volta a passar do limite ou um novo bocejo. Na primeira versão, eles se repetiam a cada dez segundos enquanto o motivo durasse; como as regras de frequência mantêm o motivo ativo por muito tempo, até dois minutos depois da terceira piscada longa e até cinco minutos depois do terceiro bocejo, o aviso tocava seguidamente sem que nada de novo acontecesse, e o excesso de avisos foi a principal queixa nos testes ao vivo. Um alerta que toca sem motivo aparente ensina o condutor a ignorá-lo ou a desligar o sistema. Os alertas tocam no dispositivo de áudio Bluetooth, e um monitor verifica a cada três segundos se ele continua sendo a saída de som ativa. Se ele se desconectar, por bateria ou alcance, o sistema avisa por voz na saída de som seguinte e aciona o pino do *buzzer* de reserva por oito segundos, junto com o alarme de sono e o aviso de distração. Como o *buzzer* não foi instalado e o Raspberry Pi 5 não tem saída de áudio analógica, essa saída seguinte só existe quando há um monitor com som ligado ao HDMI; no veículo, apenas com a tela SPI, a queda do Bluetooth deixa o sistema sem alerta sonoro até que o dispositivo se reconecte (Seção 4.7).

O Código 10 mostra como o alarme de sono é tocado. O som é reproduzido por um processo separado, o tocador do PipeWire, para que o laço principal continue processando quadros enquanto o áudio toca. Um novo disparo só acontece quando o anterior terminou e passou o intervalo de repetição; e, como esse processo só é encerrado quando o próprio programa é fechado, e nunca quando o estado deixa de ser "fechado", o áudio iniciado sempre toca até o fim.

::: Código 10: reprodução do alarme de sono sem interrupção (eye_fatigue.py)

```python
def maybe_play(self, is_alert, t):
    """Toca o alarme sem bloquear o laço principal. Depois de iniciado,
    o áudio vai até o fim, mesmo que os olhos se reabram no meio."""
    if not self.enabled or not is_alert:
        return
    finished = self._proc is None or self._proc.poll() is not None
    due = (self._last_play_t is None
           or (t - self._last_play_t) >= self.repeat_seconds)
    if finished and due:
        args = [self.player]                # pw-play (PipeWire)
        if self.player.endswith("ffplay"):
            args += ["-nodisp", "-autoexit", "-loglevel", "quiet"]
        args.append(str(self.sound_path))
        self._proc = subprocess.Popen(args, stdout=subprocess.DEVNULL,
                                      stderr=subprocess.DEVNULL)
        self._last_play_t = t
```

::: Fonte: autoria própria

Durante o monitoramento, o sistema grava no banco SQLite, quadro a quadro, apenas valores numéricos: EAR, MAR, índice da cabeça, PERCLOS, contagens de eventos, nível de alerta e tempo de processamento. Para servir de evidência na avaliação, o quadro do instante de cada alarme de sono é salvo como imagem no próprio dispositivo; essas imagens nunca saem dele e ficam fora do controle de versão, por constituírem dado biométrico nos termos da LGPD¹⁴.

## 3.7 Protocolo de testes guiados

Para validar o sistema com o próprio condutor, foi criado um modo de autoteste guiado por voz, que conduz oito cenários controlados, um de cada vez, e avalia cada um automaticamente pelo critério do Quadro 4. Ao final, gera um relatório com o resultado e com a telemetria de cada cenário (valores mínimos e máximos de EAR, MAR e índice da cabeça, tempo de cabeça baixa e tempo sem rosto), o que permite diagnosticar uma falha sem repetir o teste. O mesmo modo serve de demonstração do funcionamento do sistema. Os testes foram realizados pelos próprios autores, sem participação de terceiros. A maior parte das rodadas foi feita com o sistema sobre uma mesa; as duas últimas, dentro de um carro parado, com a câmera no painel, uma no escuro e outra no claro.

::: Quadro 4: cenários do protocolo de testes guiados

| Cenário | Instrução dada por voz | Critério de aprovação |
|---|---|---|
| 1. Linha de base | ficar parado, olhando para a frente, por 15 s | nenhum alarme e nenhuma piscada longa |
| 2. Piscada normal | piscar normalmente por 10 s | nenhuma piscada longa contada |
| 3. Piscada longa | fechar os olhos por quase 1 s | piscada longa contada, sem alarme de sono |
| 4. Microssono | fechar os olhos por 2 s ou mais | alarme de sono disparado |
| 5. Fala normal | falar naturalmente por 15 s | nenhum bocejo contado |
| 6. Bocejo real | bocejar, podendo fechar os olhos | bocejo contado, sem alarme de sono |
| 7. Cabeça caindo | fechar os olhos e deixar a cabeça pender por 2 s | queda da cabeça contada |
| 8. Óculos | com óculos escuros ou polarizados, olhar 5 s e fechar os olhos por 3 s | alarme de sono disparado |

::: Fonte: autoria própria

O cenário 8 tem o mesmo critério do microssono porque os óculos não mudam o que o sistema precisa fazer: se o condutor fecha os olhos, o alarme de sono deve disparar, com ou sem lente.

## 3.8 Avaliação em bases públicas, testes automatizados e desempenho

A avaliação com uma população maior que a dos autores foi feita na base YawDD²¹, cujos vídeos têm resolução de 640 × 480 pixels a 30 quadros por segundo e foram gravados em um veículo, com iluminação real e variável, por participantes de ambos os sexos, com e sem óculos. A base tem dois conjuntos. No conjunto Mirror, com a câmera sob o retrovisor, cada participante aparece em três ou quatro vídeos separados: dirigindo em silêncio, falando ou cantando, e bocejando. Foram usados os 320 vídeos disponíveis desse conjunto, de 90 participantes (115 de bocejo, 100 de fala e 105 de condução normal). No conjunto Dash, com a câmera no painel, cada um dos 29 participantes aparece em um único vídeo com todos os comportamentos. No total, são 349 vídeos e cerca de 2,7 horas de gravação.

Cada vídeo é processado com o mesmo código do programa ao vivo: os primeiros segundos servem de calibração, como ao ligar o sistema no carro, e as mesmas regras e limiares são aplicados ao restante. Como a base rotula cada vídeo e não cada instante, a avaliação de bocejo no conjunto Mirror é feita por vídeo: um vídeo de bocejo é acerto se ao menos um bocejo for contado, e um vídeo de fala ou de condução normal é falso positivo se algum bocejo for contado. Daí resultam a sensibilidade (*recall*), a precisão e a medida F1. No conjunto Dash, sem marcação de tempo, mede-se a proporção de vídeos em que o bocejo é encontrado. Como nenhum participante da base está de fato sonolento, todo alarme de sono e todo aviso de atenção emitidos são contados como alarmes falsos, expressos por hora de gravação. A avaliação ocorre em duas fases: na primeira, o MediaPipe é executado uma única vez por vídeo e as medidas de cada quadro são salvas; na segunda, a calibração e as regras são reaplicadas sobre essas medidas, o que permite reavaliar os 349 vídeos em segundos após cada ajuste. Nenhuma imagem dos participantes é armazenada.

Como parte dos limiares de bocejo foi ajustada observando os próprios vídeos da YawDD, o resultado nesses vídeos tende a ser otimista. Para estimar o desempenho em pessoas que o ajuste não viu, foi feita uma validação cruzada por participante em cinco dobras: os participantes são divididos em cinco grupos, mantendo todos os vídeos de uma mesma pessoa no mesmo grupo; para cada grupo, os quatro parâmetros do bocejo são escolhidos, entre 81 combinações, usando apenas os outros quatro grupos, e o desempenho é medido no grupo deixado de fora.

Como nenhum participante da YawDD está sonolento, a resposta do sistema à sonolência real foi avaliada na base UTA-RLDD (*UTA Real-Life Drowsiness Dataset*)²⁸, na qual 60 participantes gravaram a si mesmos, com o próprio celular ou *webcam*, em três estados, por cerca de dez minutos em cada: alerta, pouco vigilante e sonolento. O estado de cada vídeo foi atribuído pelo próprio participante com a Escala de Sonolência de Karolinska (KSS)²⁹: alerta corresponde aos níveis 1 a 3 da escala, e sonolento, aos níveis 8 e 9, em que é preciso esforço para se manter acordado. Foram usados os vídeos alerta e sonolento de todos os participantes, exceto dois que não têm vídeo sonolento na base: 58 participantes, num total de 116 vídeos e 20,1 horas de gravação, com resoluções de 240 × 426 a 1440 × 2560 pixels e taxas de 12 a 30 quadros por segundo. Os vídeos passaram pelo mesmo processamento da YawDD, com a imagem reduzida sem alterar sua proporção, e cada vídeo foi apagado logo após a extração das medidas.

Como a base rotula o vídeo inteiro e não cada instante, a análise compara, para cada participante, o vídeo alerta com o sonolento, em dois níveis. No primeiro, as medidas do olho são calculadas diretamente da série do EAR, suavizada como no sistema e tendo como referência a mediana do EAR do próprio vídeo: cada trecho com EAR abaixo de 70% da referência conta como um fechamento, e dele se obtêm a duração média das piscadas e o seu percentil 90, a proporção de piscadas de 0,5 segundo ou mais, o número de fechamentos de um segundo ou mais por hora e a frequência de piscadas, além do PERCLOS do vídeo inteiro, com o limiar de 50% da referência usado pelo sistema. No segundo nível, o sistema completo é aplicado ao vídeo e contam-se, por hora, as piscadas longas, os avisos de atenção, os alarmes de sono, os bocejos e as quedas de cabeça. O vídeo sonolento é avaliado de duas formas: com a calibração feita nos primeiros segundos do próprio vídeo, como se o sistema fosse ligado com o condutor já sonolento, e com a calibração obtida no vídeo alerta da mesma pessoa, situação de quem liga o sistema descansado e fica sonolento ao longo da viagem. A diferença entre os dois estados é avaliada pelo teste exato dos postos sinalizados de Wilcoxon³⁰, bilateral, adequado a amostras pareadas pequenas por não supor distribuição normal; os participantes com o mesmo valor nos dois vídeos são excluídos do teste, como o método prevê.

A lógica de decisão e o preparo da imagem são cobertos por 53 testes automatizados, escritos com a biblioteca pytest. A maior parte alimenta a máquina de estados com sequências sintéticas de medidas e verifica o comportamento esperado em cada situação, como a piscada longa, o bocejo de olhos fechados e a queda da cabeça que tira o rosto do quadro. Complementarmente, um teste de regressão reaplica as regras atuais aos 349 vídeos da YawDD e aos 95 episódios de alarme de sono registrados nas sessões ao vivo durante o desenvolvimento, e acusa qualquer piora em relação a uma referência salva. Esse segundo conjunto protege contra uma regra nova que reduza alarmes falsos à custa de esconder um fechamento de olhos real.

Por fim, o desempenho na plataforma-alvo foi medido por uma ferramenta própria, que processa um vídeo da YawDD na maior velocidade possível e registra, quadro a quadro, o tempo gasto apenas pelo MediaPipe e o tempo total do quadro até a decisão, com média, mediana e percentis de 95% e 99%. A cada dez segundos são registrados também a taxa de quadros, o uso de processador, a temperatura, a frequência de operação do processador e o registro de subtensão e de redução de velocidade do Raspberry Pi. Além de uma medição curta, foi realizado um teste de resistência de 20 minutos contínuos, que repete o vídeo para verificar se o desempenho se mantém com o aquecimento da placa.

# REFERÊNCIAS BIBLIOGRÁFICAS

> Referências citadas pela primeira vez neste capítulo. A numeração continua a do Capítulo 2 (16 a 27); na montagem do PDF, todas formam uma única lista ao final do texto.

28. GHODDOOSIAN, Reza; GALIB, Marnim; ATHITSOS, Vassilis. A realistic dataset and baseline temporal model for early drowsiness detection. In: **IEEE/CVF Conference on Computer Vision and Pattern Recognition Workshops (CVPRW)**, 2019, Long Beach. Anais [...]. Piscataway: IEEE, 2019. p. 178–187. DOI: https://doi.org/10.1109/CVPRW.2019.00027.

29. ÅKERSTEDT, Torbjörn; GILLBERG, Mats. Subjective and objective sleepiness in the active individual. **International Journal of Neuroscience**, v. 52, n. 1–2, p. 29–37, 1990. DOI: https://doi.org/10.3109/00207459008994241.

30. WILCOXON, Frank. Individual comparisons by ranking methods. **Biometrics Bulletin**, v. 1, n. 6, p. 80–83, 1945. DOI: https://doi.org/10.2307/3001968.

---

## Observações para revisão (não fazem parte do texto)

- **Tamanho:** cerca de 3.000 palavras de texto e três quadros, contra 1.790 palavras e sete figuras no Cap. 3 do TCC-modelo. Dá para enxugar se o orientador achar longo; o mais fácil de cortar é o detalhamento das condições adversas (Seção 3.5, último parágrafo).
- **Referências novas (05/11/2026):** 28 (UTA-RLDD), 29 (KSS) e 30 (Wilcoxon), conferidas na Crossref (autores, título, veículo, páginas e DOI). As demais citadas aqui já estavam listadas (9, 14, 15, 19 e 21).
- **UTA-RLDD (Seção 3.8):** números de 11/11/2026 (58 participantes: todos, menos a 32 e a 49, que só têm vídeo alerta na base). As pessoas 55 a 60 vieram de uma cópia do pacote Fold5_part2 no Drive de um dos autores, porque o link original ficou bloqueado pela cota de download; os vídeos são os mesmos (mesmo índice do zip, 12,83 GB). Resoluções e taxas de quadros não mudaram com elas. Os níveis da KSS de cada classe foram conferidos no artigo da base (níveis 4 e 5 não pertencem a nenhuma classe).
- **Conferido no código em 20/10/2026 e de novo em 22/11/2026** (`core.py`, `eye_fatigue.py`, `gerar_vozes.py`, `avaliar_yawdd.py`, `validacao_cruzada.py`, `benchmark.py`): todos os números do texto e dos quadros, inclusive os intervalos de repetição do Quadro 3 e as durações dos cenários do Quadro 4. Se algum limiar mudar no código, o Quadro 2 e a Seção 3.5 precisam mudar junto.
- **Figura 1:** diagrama de blocos em `figuras/figura1_arquitetura.svg` (vetorial, embutido no HTML e no PDF; para colar no Google Docs há uma cópia em PNG na pasta TCC da Área de Trabalho, "TCC - Figura 1.png"). A foto da montagem no carro já entrou como Figura 5. Outras figuras úteis: captura da tela com os pontos no rosto (rosto do autor, com autorização dele) e o gráfico do EAR numa piscada longa.
- **Ainda não usado aqui:** `core.realcar_pouca_luz` (realce de contraste com pouca luz) existe no código mas não está ligado no processamento; fica para trabalhos futuros no Cap. 5.
- **Custo dos componentes (Quadro 1; valores pagos, informados pelos autores em 22/11/2026 e corrigidos em 08/12/2026):** Raspberry Pi 5 4 GB R$ 1.500; câmera OV5647 NoIR com LEDs IR R$ 270; tela 3,5" R$ 135; cartão microSD R$ 70; fonte R$ 50; *cooler* R$ 40; gabinete R$ 20; cabo flat da câmera R$ 20; suporte da câmera impresso em 3D R$ 10; tampa frontal da câmera, também impressa, R$ 3 (informado em 08/12, "uns 3 reais"). Total R$ 2.118 (placa = 70,8%). Correção de 08/12: em 22/11 constava "gabinete impresso em 3D, R$ 20"; na verdade a caixa preta (gabinete) foi COMPRADA por R$ 20 e o impresso é o SUPORTE da câmera, R$ 10 a mais. Sem *buzzer*: o código o aciona no GPIO26, mas ele não foi instalado (Seções 3.1, 3.6, 4.7 e Cap. 5 dizem isso). O levantamento antigo, a preço de loja em 10/11 (R$ 2.233,62), deixou de valer. A fonte de R$ 50 não é a oficial de 27 W, o que combina com a subtensão registrada na Seção 4.6. Cartão de 64 GB conferido no próprio Pi (`lsblk`: 59,5 GiB); ventoinha no conector de 4 pinos conferida pelo `pwmfan` (rotação lida pelo sistema).
- **Saída de som reserva:** o Raspberry Pi 5 não tem saída de áudio analógica; sem Bluetooth, o PipeWire só tem o HDMI. No carro, só com a tela SPI, não há som reserva.
- **Seção 3.2 (montagem), pedida pelo orientador depois da banca (08/12/2026):** dados da impressão informados pelos autores: modelo do suporte baixado pronto (não lembram o site, por isso sem referência), impressora Creality CR-10 SE, PETG com o perfil padrão do fatiador, preenchimento 15%, sem suporte de impressão, cerca de 2 h; câmera e suporte presos com cola ou fita, conjunto no painel com fita dupla-face. Conferidos no Pi: `config.txt` (`dtparam=spi=on`, `dtoverlay=piscreen,drm`, `[pi5] dtparam=fan_temp0=0`), toque `ads7846`, câmera `ov5647` no `rpicam-hello --list-cameras`, comandos de instalação iguais aos do README, `inicio_automatico.sh` e `iniciar_no_boot.sh` (espera o fone até 15 s, reabre até 10 vezes). O padrão de 50 °C da ventoinha é o da documentação da placa. Fotos do suporte (sem e com a câmera) e da tampa frontal (frente e verso) enviadas pelos autores em 08/12/2026: entraram como Figuras 2 e 3 (`figuras/montagem_suporte_camera.jpg` e `montagem_tampa_camera.jpg`, recortes das fotos originais), e as figuras do Cap. 4 passaram a ser as Figuras 4 a 8. As articulações com parafusos e porcas e a tampa frontal foram descritas a partir das fotos: os autores confirmaram (08/12) que a tampa também foi impressa e custou cerca de R$ 3, em linha própria no Quadro 1. O tempo de cerca de 2 h é só do suporte; o da tampa não foi informado.
- **Códigos 1 a 10 (pedido do orientador, 08/12/2026):** trechos reais de `core.py` (`_aspect_ratio`, `head_drop_ratio`, `calibrar_amostras`, `DrowsinessState._update`, `PerclosTracker`, `SustainedSignalTracker.update`) e `eye_fatigue.py` (`run_live_monitoring`, `build_state`, `AlertPlayer.maybe_play`), com comentários resumidos, mensagens encurtadas e partes omitidas marcadas com [...]; o Código 3 (laço principal) tira os `if` de checagem dos tocadores e o tratamento de erro da câmera. Se o código mudar, conferir os trechos de novo. Com eles, o Quadro de limiares virou Quadro 2 e todos os seguintes andaram um número; as Seções 3.2 a 3.7 viraram 3.3 a 3.8.
