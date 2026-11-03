# IA local no Android — seu próprio laboratório de IA no bolso

<p align="center">
  <strong>Do Termux ao primeiro token: compile o llama.cpp, carregue um modelo GGUF e converse com uma IA executada no próprio smartphone.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Android-ARM64%20%7C%20Termux-3DDC84?logo=android&logoColor=white" alt="Android ARM64 e Termux">
  <img src="https://img.shields.io/badge/Engine-llama.cpp-222222" alt="llama.cpp">
  <img src="https://img.shields.io/badge/Model-SmolLM2%201.7B-blue" alt="SmolLM2 1.7B">
  <img src="https://img.shields.io/badge/Format-GGUF-orange" alt="GGUF">
  <img src="https://img.shields.io/badge/Guide-Community%20tutorial-informational" alt="Tutorial comunitário">
  <img src="https://img.shields.io/badge/License-MIT-green" alt="MIT">
</p>

> **A ideia:** usar o processador do celular para executar um modelo de linguagem localmente. Sem enviar cada mensagem para uma API de IA externa e sem precisar de root.

Este repositório é um tutorial prático para montar esse ambiente com **Termux + llama.cpp + GGUF**. O modelo usado como exemplo é o **SmolLM2 1.7B Instruct**, na quantização **Q4_K_M**.

Não é necessário começar com um celular topo de linha. Mas existe uma diferença importante entre *conseguir iniciar o modelo* e *ter uma experiência rápida e confortável*: memória disponível, processador e temperatura fazem bastante diferença.

---

## O que você vai construir

Ao final, o celular terá um servidor local de inferência com uma interface web que pode ser aberta pelo navegador do próprio Android.

```mermaid
flowchart TD
    A[Android] --> B[Termux]
    B --> C[llama.cpp compilado]
    C --> D[Modelo GGUF]
    D --> E[llama-server]
    E --> F[Interface web local]
    F --> G[Conversa no navegador]
```

**A jornada em uma linha:**

1. Preparar o Termux e conferir o hardware.
2. Compilar o `llama.cpp` para a arquitetura do aparelho.
3. Baixar o modelo GGUF.
4. Testar a inferência pelo terminal.
5. Iniciar o servidor e abrir a interface web.
6. Ajustar o prompt, o contexto e o desempenho.

## Índice

- [1. Requisitos e expectativas](#1-requisitos-e-expectativas)
- [2. Instalar e preparar o Termux](#2-instalar-e-preparar-o-termux)
- [3. Baixar o llama.cpp](#3-baixar-o-llamacpp)
- [4. Compilar para o celular](#4-compilar-para-o-celular)
- [5. Baixar o modelo GGUF](#5-baixar-o-modelo-gguf)
- [6. Fazer o primeiro teste no terminal](#6-fazer-o-primeiro-teste-no-terminal)
- [7. Criar um prompt personalizado](#7-criar-um-prompt-personalizado)
- [8. Iniciar a interface web local](#8-iniciar-a-interface-web-local)
- [9. Criar um comando de inicialização](#9-criar-um-comando-de-inicialização)
- [10. Ajustar o desempenho](#10-ajustar-o-desempenho)
- [11. Acessar por outro dispositivo](#11-acessar-por-outro-dispositivo-na-mesma-rede)
- [12. Solução de problemas](#12-solução-de-problemas)
- [13. Entender as limitações](#13-entender-as-limitações)
- [Referências e créditos](#referências-e-créditos)

---

## 1. Requisitos e expectativas

### Requisitos do ambiente

| Componente | Referência |
|---|---|
| Sistema | Android 7 ou superior para as versões atuais do Termux |
| Arquitetura recomendada | ARM64 / `aarch64` |
| Terminal | Termux |
| Memória RAM | 6 GB ou mais é uma referência mais confortável |
| RAM de 4 GB | Pode funcionar, mas há maior risco de encerramento por falta de memória |
| Armazenamento livre | Reserve pelo menos 4 GB para modelo, fontes e compilação |
| Internet | Necessária para baixar os pacotes, o código e o modelo |

Esses valores são referências práticas, não uma garantia de compatibilidade. O modelo Q4_K_M ocupa aproximadamente **1,06 GB em disco**, mas a execução também precisa de memória para contexto, buffers e estruturas internas.

### Confira seu aparelho antes de começar

No Termux, rode:

```bash
uname -m
nproc
free -h
```

O resultado de `uname -m` deve ser `aarch64` para seguir exatamente o caminho ARM64 deste guia.

- `nproc` mostra quantos processadores lógicos o sistema disponibiliza.
- `free -h` ajuda a observar a memória disponível.
- Nenhum desses números, sozinho, prevê a velocidade da inferência.

> [!IMPORTANT]
> Compilar e executar um LLM exige bastante do aparelho. O Android pode encerrar processos que consomem muitos recursos, e o processador pode reduzir sua frequência quando aquece. Faça os testes com o Termux em primeiro plano, evite bloquear a ventilação do aparelho e não tente desativar proteções térmicas.

## 2. Instalar e preparar o Termux

Instale o Termux por uma das fontes oficiais:

- [Termux no F-Droid](https://f-droid.org/packages/com.termux/)
- [Repositório oficial e versões do Termux no GitHub](https://github.com/termux/termux-app)

**Importante:** os APKs de fontes diferentes podem ter assinaturas diferentes. Instale o Termux e seus complementos a partir da mesma fonte; não misture instalações do F-Droid com instalações do GitHub.

Abra o Termux e atualize os pacotes:

```bash
pkg update && pkg upgrade -y
```

Instale as ferramentas necessárias:

```bash
pkg install git cmake clang make libandroid-spawn wget nano procps -y
```

Confira novamente a arquitetura:

```bash
uname -m
```

Resultado esperado:

```text
aarch64
```

## 3. Baixar o llama.cpp

O [llama.cpp](https://github.com/ggml-org/llama.cpp) é o mecanismo que fará a inferência do modelo.

Clone o repositório oficial:

```bash
git clone https://github.com/ggml-org/llama.cpp.git
cd llama.cpp
```

Você estará dentro da pasta do código-fonte. Os próximos comandos de compilação devem ser executados a partir dela.

## 4. Compilar para o celular

Configure o CMake em modo Release:

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
```

Agora compile:

```bash
cmake --build build --parallel 2
```

**Por que usar dois processos?** Compilar com todos os núcleos de uma vez pode consumir memória demais em um smartphone e fazer o Android encerrar o processo. Comece com dois. Se a compilação falhar por falta de memória, tente `--parallel 1`.

A compilação pode demorar. O tempo varia conforme o processador, a temperatura e a memória disponível.

Quando terminar, confira se os executáveis foram gerados:

```bash
ls -lh build/bin/llama-cli build/bin/llama-server
```

E consulte a ajuda de cada um:

```bash
./build/bin/llama-cli --help
./build/bin/llama-server --help
```

Se os comandos mostrarem as opções disponíveis, a compilação básica terminou.

## 5. Baixar o modelo GGUF

Este tutorial utiliza o **SmolLM2 1.7B Instruct — Q4_K_M**.

- Modelo: [HuggingFaceTB/SmolLM2-1.7B-Instruct-GGUF](https://huggingface.co/HuggingFaceTB/SmolLM2-1.7B-Instruct-GGUF)
- Arquivo: `smollm2-1.7b-instruct-q4_k_m.gguf`
- Tamanho aproximado: 1,06 GB
- Formato: GGUF
- Quantização: Q4_K_M

Crie a pasta dos modelos:

```bash
mkdir -p ~/models
```

Baixe o arquivo:

```bash
wget -c -O ~/models/smollm2-1.7b-instruct-q4_k_m.gguf \
  https://huggingface.co/HuggingFaceTB/SmolLM2-1.7B-Instruct-GGUF/resolve/main/smollm2-1.7b-instruct-q4_k_m.gguf
```

Confira o arquivo:

```bash
ls -lh ~/models/
```

O nome precisa corresponder ao caminho usado nos próximos comandos. Se o download for interrompido, `wget -c` tenta continuar de onde parou.

> [!TIP]
> Mantenha o modelo dentro do diretório privado do Termux (`~`). Assim, os comandos deste tutorial não dependem de permissões extras para acessar o armazenamento compartilhado do Android.

## 6. Fazer o primeiro teste no terminal

Antes de configurar servidor ou interface, teste o modelo diretamente.

Volte à pasta do `llama.cpp`, caso necessário:

```bash
cd ~/llama.cpp
```

Execute:

```bash
./build/bin/llama-cli \
  -m ~/models/smollm2-1.7b-instruct-q4_k_m.gguf \
  -c 2048 \
  -n 160 \
  -t 4 \
  -b 128 \
  -p "Explique, em português, o que é um modelo de linguagem local."
```

O que esses parâmetros significam?

| Parâmetro | Função |
|---|---|
| `-m` | Caminho do arquivo GGUF |
| `-c` | Tamanho do contexto |
| `-n` | Limite de tokens gerados nessa execução |
| `-t` | Número de threads de CPU |
| `-b` | Tamanho do batch de processamento |
| `-p` | Texto enviado ao modelo |

Se o modelo responder, a inferência local está funcionando. Se o Android encerrar o Termux ou o processo ficar sem memória, reduza o contexto para `1024`, o batch para `64` e as threads para `2`.

## 7. Criar um prompt personalizado

O modelo já possui metadados que podem fornecer um template de conversa padrão. O template personalizado é uma etapa opcional: ele permite definir uma mensagem de sistema para orientar o comportamento do assistente.

Crie o arquivo:

```bash
nano ~/smollm-template.jinja
```

Cole o conteúdo abaixo:

```jinja
{% if messages and messages[0]['role'] != 'system' %}
{{- '<|im_start|>system\nYou are a local AI programming mentor.\n\nRespond in Portuguese unless the user asks for another language.\n\nHelp with Linux, Git, GitHub, Godot, game development, programming, and technology.\n\nBe precise and practical. Explain mistakes instead of blindly agreeing. Prefer lightweight solutions suitable for limited hardware. When providing code, keep changes focused and avoid rewriting unrelated parts of a project.\n<|im_end|>\n' -}}
{% endif %}
{% for message in messages %}
{{- '<|im_start|>' + message['role'] + '\n' + message['content'] + '<|im_end|>\n' -}}
{% endfor %}
{% if add_generation_prompt %}
{{- '<|im_start|>assistant\n' -}}
{% endif %}
```

Salve no Nano com **Ctrl + O**, confirme com **Enter** e saia com **Ctrl + X**.

Esse exemplo orienta o modelo a atuar como um assistente de programação com foco em Linux, Git, Godot e desenvolvimento de jogos. Você pode editar o texto para outros objetivos.

> [!NOTE]
> O template usa os marcadores de conversa do SmolLM2. Ao trocar de modelo, não reutilize esse arquivo automaticamente: confira o template e os tokens recomendados pelo modelo escolhido.

## 8. Iniciar a interface web local

Agora vamos iniciar o servidor.

```bash
~/llama.cpp/build/bin/llama-server \
  -m ~/models/smollm2-1.7b-instruct-q4_k_m.gguf \
  -c 2048 \
  -t 4 \
  -b 128 \
  --host 127.0.0.1 \
  --port 8080 \
  --temp 0.6 \
  --top-p 0.9 \
  --repeat-penalty 1.1 \
  --jinja \
  --chat-template-file ~/smollm-template.jinja
```

A opção `--jinja` deve vir antes de `--chat-template-file` para habilitar o processamento do template personalizado nas versões atuais do servidor.

Quando o servidor iniciar, abra o navegador **do próprio Android** e acesse:

```text
http://127.0.0.1:8080
```

A página será servida pelo processo local do Termux. Enquanto o servidor estiver rodando, mantenha a sessão aberta. Para encerrá-lo, volte ao Termux e pressione **Ctrl + C**.

### O que significam os parâmetros extras?

| Parâmetro | Exemplo | Efeito |
|---|---:|---|
| `--temp` | `0.6` | Controla a aleatoriedade das respostas |
| `--top-p` | `0.9` | Limita a seleção por probabilidade acumulada |
| `--repeat-penalty` | `1.1` | Ajuda a reduzir repetições |
| `--host` | `127.0.0.1` | Define em qual endereço o servidor escuta |
| `--port` | `8080` | Define a porta HTTP |

## 9. Criar um comando de inicialização

Para não digitar todos os parâmetros toda vez, crie um script:

```bash
nano ~/start-ai.sh
```

Cole:

```bash
#!/data/data/com.termux/files/usr/bin/bash
set -euo pipefail

SERVER="$HOME/llama.cpp/build/bin/llama-server"
MODEL="$HOME/models/smollm2-1.7b-instruct-q4_k_m.gguf"
TEMPLATE="$HOME/smollm-template.jinja"

if [[ ! -x "$SERVER" ]]; then
    echo "Erro: llama-server não encontrado. Compile o llama.cpp primeiro."
    exit 1
fi

if [[ ! -f "$MODEL" ]]; then
    echo "Erro: modelo GGUF não encontrado em: $MODEL"
    exit 1
fi

if [[ ! -f "$TEMPLATE" ]]; then
    echo "Erro: template Jinja não encontrado em: $TEMPLATE"
    exit 1
fi

exec "$SERVER" \
    -m "$MODEL" \
    -c 2048 \
    -t 4 \
    -b 128 \
    --host 127.0.0.1 \
    --port 8080 \
    --temp 0.6 \
    --top-p 0.9 \
    --repeat-penalty 1.1 \
    --jinja \
    --chat-template-file "$TEMPLATE"
```

Salve e saia. Depois dê permissão de execução:

```bash
chmod +x ~/start-ai.sh
```

A partir de agora, inicie o assistente com:

```bash
~/start-ai.sh
```

Abra novamente `http://127.0.0.1:8080` no navegador do Android.

## 10. Ajustar o desempenho

Não existe uma configuração universal para todos os aparelhos. Os valores abaixo são apenas um ponto de partida.

| Configuração | Valor inicial |
|---|---:|
| Contexto | `2048` |
| Threads | `4` |
| Batch | `128` |
| Temperatura | `0.6` |
| Top-P | `0.9` |
| Repeat penalty | `1.1` |

### Threads

Veja quantos processadores lógicos o Android disponibiliza:

```bash
nproc
```

Experimente `-t 2`, `-t 4` e `-t 6`, observando a velocidade e a temperatura. Mais threads não significam necessariamente mais tokens por segundo: o limite pode estar na memória, na frequência do processador ou no aquecimento.

### Contexto

O contexto define quantos tokens de entrada a sessão consegue considerar. Um contexto maior pode ajudar em conversas longas, mas aumenta o consumo de memória.

Comece com:

```text
-c 1024
```

Se o aparelho se mantiver estável, teste:

```text
-c 2048
```

Não aumente o contexto apenas por aumentar. Escolha um tamanho que o celular consiga sustentar.

### Batch

O batch influencia como os tokens de entrada são processados. Em aparelhos com pouca memória, um valor menor pode ser mais estável:

```text
-b 64
```

Depois, teste `-b 128`. O valor ideal depende do aparelho e do contexto.

### Como medir

Observe o indicador de geração em **tokens por segundo (t/s)** apresentado pelo `llama.cpp`.

Por exemplo, `4.0 t/s` significa aproximadamente quatro tokens gerados por segundo. Compare os testes com o mesmo modelo, contexto e prompt; mudar várias opções ao mesmo tempo dificulta saber o que realmente melhorou.

### Temperatura e estabilidade

Inferência contínua pode aquecer o aparelho. O Android também pode encerrar processos em segundo plano ou sob pressão de recursos.

- Faça pausas durante testes longos.
- Evite usar o aparelho abafado ou sob luz solar direta.
- Feche aplicativos que não são necessários.
- Mantenha o Termux em primeiro plano durante a inferência.
- Não desative mecanismos de proteção térmica.

## 11. Acessar por outro dispositivo na mesma rede

Por padrão, o exemplo acima usa `127.0.0.1`. Isso permite abrir o servidor pelo navegador do próprio celular, mas não o expõe para outros dispositivos.

Para acessar pelo computador ou por outro aparelho conectado à mesma rede Wi-Fi:

1. Pare o servidor com **Ctrl + C**.
2. Inicie-o usando `--host 0.0.0.0` no lugar de `--host 127.0.0.1`.
3. Consulte o endereço IP local do celular nas configurações da rede Wi-Fi do Android.
4. No outro dispositivo, abra `http://IP-DO-CELULAR:8080`, substituindo o exemplo pelo endereço real.

**Atenção:** `0.0.0.0` faz o servidor escutar nas interfaces de rede disponíveis. Use essa opção somente em uma rede privada e confiável. O exemplo não configura autenticação; não encaminhe a porta do roteador, não exponha o servidor diretamente à internet e volte para `127.0.0.1` quando terminar o acesso remoto.

## 12. Solução de problemas

### O resultado de `uname -m` não é `aarch64`

Este passo a passo foi escrito para ARM64. A arquitetura do aparelho e a arquitetura do ambiente Termux precisam ser compatíveis com os binários compilados.

### O comando `cmake` não existe

Instale as dependências novamente:

```bash
pkg update
pkg install cmake clang make git libandroid-spawn -y
```

### A compilação foi encerrada ou o Termux fechou

O aparelho pode ter ficado sem memória ou o Android pode ter encerrado o processo. Tente compilar com um processo:

```bash
cd ~/llama.cpp
cmake --build build --parallel 1
```

Feche outros aplicativos e deixe o aparelho esfriar antes de tentar novamente.

### O arquivo do modelo não foi encontrado

Confira:

```bash
ls -lh ~/models/
```

O caminho informado com `-m` deve apontar para o arquivo GGUF, não apenas para a pasta `models`.

### O executável `llama-server` não existe

Verifique a pasta de saída:

```bash
ls -lh ~/llama.cpp/build/bin/
```

Se a compilação não terminou, volte à etapa 4 e observe as mensagens de erro do CMake.

### A interface não abre no navegador

Confira se o servidor continua ativo no Termux e se o endereço usado é exatamente:

```text
http://127.0.0.1:8080
```

Se a porta foi alterada no comando, use a mesma porta no navegador.

### O modelo está muito lento ou o Android encerra a sessão

Reduza primeiro o contexto e o batch, por exemplo:

```bash
-c 1024 -b 64 -t 2
```

Depois teste as opções separadamente. Um modelo menor ou uma quantização diferente também pode ser mais adequada ao hardware disponível.

### O template personalizado gera erro

Primeiro, confirme se o arquivo existe:

```bash
ls -l ~/smollm-template.jinja
```

Confira também se `--jinja` aparece antes de `--chat-template-file`. Para comparar com o template embutido no GGUF, inicie temporariamente o servidor sem essas duas opções.

### Uma opção da linha de comando não é reconhecida

As opções do `llama.cpp` podem mudar conforme a versão compilada. Consulte a ajuda do binário instalado:

```bash
~/llama.cpp/build/bin/llama-server --help
```

Use essa saída como referência para a versão que está no seu aparelho.

## 13. Entender as limitações

Executar um modelo local no celular é interessante, mas não transforma o smartphone em uma estação de trabalho.

- **Velocidade:** a CPU móvel tem limites de desempenho e pode reduzir a frequência quando aquece.
- **Memória:** o arquivo GGUF não representa todo o uso de RAM; contexto e buffers também consomem memória.
- **Qualidade:** o SmolLM2 1.7B é um modelo compacto. Ele pode ajudar em tarefas simples, mas não oferece a mesma capacidade de modelos maiores.
- **Conhecimento:** o modelo não acessa a internet por conta própria. Seu conhecimento depende do treinamento e do contexto que você fornece.
- **Compatibilidade:** outros modelos GGUF podem exigir um template de conversa diferente.
- **Sessões longas:** o Android pode encerrar processos pesados, especialmente quando o aplicativo fica em segundo plano.

A proposta deste projeto é experimentar inferência local com ferramentas abertas e entender os limites reais do hardware móvel.

## Referências e créditos

| Projeto | Função |
|---|---|
| [Termux](https://termux.dev/) | Ambiente de terminal e pacotes no Android |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | Execução local de modelos GGUF |
| [Documentação Android do llama.cpp](https://github.com/ggml-org/llama.cpp/blob/master/docs/android.md) | Orientações oficiais para Android e Termux |
| [Documentação do servidor](https://github.com/ggml-org/llama.cpp/tree/master/tools/server) | Opções do `llama-server` |
| [Hugging Face](https://huggingface.co/) | Hospedagem do modelo |
| [SmolLM2 1.7B Instruct GGUF](https://huggingface.co/HuggingFaceTB/SmolLM2-1.7B-Instruct-GGUF) | Modelo de demonstração |

O repositório do modelo informa licença **Apache 2.0**. A licença MIT deste projeto se aplica ao conteúdo coberto pelo arquivo [LICENSE](LICENSE); ela não substitui as licenças do modelo, do Termux, do llama.cpp ou de outros componentes de terceiros.

## Sobre o projeto

Este tutorial nasceu de experimentos com inferência local em Android. A ideia é registrar o processo de forma que outra pessoa consiga reproduzir, entender cada etapa e adaptar as configurações ao próprio dispositivo.

O desenvolvimento contou com auxílio de ferramentas de IA para pesquisa, análise e revisão. As decisões de projeto, os testes e a manutenção do tutorial continuam sob responsabilidade do mantenedor.

**Mantenedor:** [DarlysonGabriel](https://github.com/DarlysonGabriel)

---

<p align="center">
  <sub>Compile. Teste. Meça. Ajuste. Seu laboratório de IA começa no bolso.</sub>
</p>
