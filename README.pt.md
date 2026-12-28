# Extended Label

Tudo sobre um voo numa caixa preta.

[English](README.md) · **Português** · [Descarregar](https://github.com/pmlgdfp/Extended-Label/releases/latest) · [Manual em PDF](manual/Extended-Label-Manual-PT.pdf)

![Downloads](https://img.shields.io/github/downloads/pmlgdfp/Extended-Label/total?label=downloads)

![Extended Label](images/extended-label.png)

## Instalar e usar, em resumo

1. Descarrega [`Extended-Label-Quick.exe`](https://github.com/pmlgdfp/Extended-Label/releases/latest/download/Extended-Label-Quick.exe), fecha o EuroScope e dá-lhe dois cliques. Ele instala tudo sozinho.
2. Abre o EuroScope: já está ligado.
3. A janela aparece no radar. Escreve `.LFREXT` e carrega em <kbd>Enter</kbd> para a fechar ou voltar a abrir.

Também há o instalador normal, o `.zip` e os ficheiros soltos: está tudo em [Instalar](#instalar).

## Introdução

### O que é

A **Extended Label** abre quando clicas num avião e mostra o plano, os níveis, quem o tem e a rota.

### Para que serve

- Ver o voo todo sem abrir o plano de voo.
- Escrever um texto que aparece nas listas.

### O que é preciso

- O EuroScope 3.2 (Windows) com o pacote da tua vACC a funcionar.

## Instalar

### O que há para descarregar

Está tudo na página do projeto, nos [Releases](https://github.com/pmlgdfp/Extended-Label/releases/latest). Escolhe **um** destes ficheiros:

| Ficheiro | Para que serve |
|---|---|
| [`Extended-Label-Quick.exe`](https://github.com/pmlgdfp/Extended-Label/releases/latest/download/Extended-Label-Quick.exe) | Rápido. Dois cliques e fica pronto: encontra o EuroScope, instala e liga. Com mais dois cliques, tira. |
| [`Extended-Label-Setup.exe`](https://github.com/pmlgdfp/Extended-Label/releases/latest/download/Extended-Label-Setup.exe) | Normal. Instalador em que escolhes a pasta. |
| [`Extended-Label.zip`](https://github.com/pmlgdfp/Extended-Label/releases/latest/download/Extended-Label.zip) | O plugin, este manual e as licenças, para copiar à mão. |
| [`Extended-Label.dll`](https://github.com/pmlgdfp/Extended-Label/releases/latest/download/Extended-Label.dll) | Só o plugin. |

### Rápido

1. Fecha o EuroScope.
2. Dá dois cliques em **Extended-Label-Quick.exe** e aceita o pedido de permissão do Windows. Se o Windows disser «O Windows protegeu o PC», clica em **Mais informações** e depois em **Executar mesmo assim**: o programa não tem uma assinatura paga.
3. Quando disser **Feito**, abre o EuroScope: o **Extended Label** já está ligado em todos os perfis do pacote da tua vACC.

> [!TIP]
> Para tirar, abre outra vez o **Extended-Label-Quick.exe** e responde **Sim**. Se a vACC mandar um pacote novo e a ferramenta deixar de aparecer, abre-o também: volta a ligá-la.

### Normal, com o instalador

1. Fecha o EuroScope.
2. Abre **Extended-Label-Setup.exe**.
3. Escolhe a pasta **Plugins** do pacote da tua vACC, dentro da pasta do EuroScope (por exemplo, `EuroScope\LPPC\Plugins`).
4. Carrega em **Install** e espera pelo fim. Depois liga o plugin no EuroScope, como está mais abaixo.

### À mão

1. Fecha o EuroScope.
2. Copia **Extended-Label.dll** para a pasta **Plugins** do pacote da tua vACC. Não mudes o nome do ficheiro: é o nome que diz ao plugin que parte tem de ligar.

### Ligar o plugin no EuroScope

Só no modo normal e à mão. O rápido já faz isto.

1. Abre o EuroScope e carrega em **OTHER SET** e depois em **Plug-ins...**
2. Carrega em **Load** e escolhe **Extended-Label.dll**.
3. Clica em **Extended Label** na lista de cima. Em baixo, passa os ecrãs onde o queres ver (por exemplo, **Standard ES radar screen**) da lista **Forbidden to draw on types** para a lista **Allowed to draw on types**, com o botão **<<**.
4. Carrega em **Close**. Ao fechar o EuroScope, aceita guardar o perfil.

> [!TIP]
> Podes ter várias partes ligadas ao mesmo tempo: juntam-se sozinhas e não se atrapalham. Se quiseres todas de uma vez, usa o projeto **Radar-Tools**, que traz tudo num só ficheiro.

### Atualizar e tirar

**Atualizar:** abre o **Extended-Label-Quick.exe** da versão nova, ou fecha o EuroScope e instala por cima. As posições das janelas ficam guardadas.

**Tirar:** abre o **Extended-Label-Quick.exe** outra vez e responde **Sim**. À mão: em **OTHER SET** > **Plug-ins...**, escolhe **Extended Label**, carrega em **Unload** e apaga o ficheiro. O EuroScope volta a ficar como estava.

## A janela

### As linhas da caixa

![As linhas da caixa](images/extended-label-numbered.png)

| N.º | O que é |
|---|---|
| **1** | Indicativo, tipo e esteira, squawk atribuído, squawk recebido e modo. |
| **2** | Nível, seta, nível autorizado, nível de saída, velocidade, ponto de saída, destino e nível pedido. |
| **3** | Nível de saída, proa e velocidade dadas, e o estado: **ASSU** e quem o tem, COOR, NOTI, TRAN, REDU ou FREE. |
| **4** | Nível no visor, proa que leva agora, velocidade a dezenas, subida ou descida, Mach e QNH. |
| **5** | Nome de rádio da companhia. |
| **6** | Partida e hora, destino e duração, rota e RMK. |
| **7** | **OP_TEXT2**: clica para escrever. |

## Passo a passo

### Abrir a caixa

1. Clica no avião no mapa, ou no indicativo numa lista.
2. Para a teres sempre aberta ou fechada, escreve `.LFREXT`.

### Escrever um texto

1. Clica em **OP_TEXT2**.
2. Escreve, por exemplo `Q29`, e carrega em <kbd>Enter</kbd>.
3. O texto fica nessa linha, por cima do indicativo e na coluna **TEXT2** das listas. Para o tirar, apaga-o e carrega em <kbd>Enter</kbd>.

> [!NOTE]
> Um campo sem valor mostra o nome do campo. **DBPS** quer dizer que não se sabe a pressão que o piloto pôs.

## Comandos

| Comando | O que faz |
|---|---|
| `.LFREXT` | Abre ou fecha a caixa. |

## Se algo correr mal

| Problema | O que fazer |
|---|---|
| Não aparece nada no radar. | Em **OTHER SET** > **Plug-ins...** confirma que o ecrã que estás a usar está na lista **Allowed to draw on types**. |
| O EuroScope diz que não consegue carregar o plugin. | Botão direito no ficheiro `.dll` > **Propriedades** > visto em **Desbloquear** > **OK**. O Windows bloqueia ficheiros que vêm da internet. |

Se nada disto resolver, abre um **Issue** na página do projeto (https://github.com/pmlgdfp/Extended-Label/issues) e diz a versão do EuroScope, o que fizeste e o que apareceu. Uma imagem do ecrã ajuda muito.

## Código

O código está em [`src`](src). Todas as ferramentas saem do mesmo código: o nome da DLL diz que parte se liga (a tabela está em `core/parts.h`).

Para compilar: Python 3 com `pip install ziglang`, o ficheiro `EuroScopePlugIn.h` (ficheiros de desenvolvimento de plugins do EuroScope) na pasta `src/inc`, e depois

```
bash src/build.sh Extended-Label
```

Os instaladores estão em [`installer`](installer) (NSIS). O [`plugon.cpp`](installer/plugon.cpp) é o que liga os plugins nos perfis do EuroScope.

## Licença

GPL-3.0: [LICENSE](LICENSE). O trabalho de outras pessoas está em [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). Só para simulação de voo.
