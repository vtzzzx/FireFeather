# 🔥 FIRE FEATHER

**Gaming Performance Monitor & PC Optimizer** para Windows

- **Versão:** 1.3.9v
- **Desenvolvedor:** @64_q (também conhecido como x64)
- **Tecnologias:** C#, .NET 8, WPF, XAML

Monitora hardware em tempo real, exibe um overlay opcional durante os jogos e faz limpezas seguras do sistema, sempre pedindo a sua confirmação antes de remover qualquer coisa.

> ⚠️ **Versão beta.** O programa ainda está em fase de testes. Se encontrar algum problema, abra uma *issue* aqui no GitHub.

---

## ✨ Recursos

| Página | O que faz |
|---|---|
| **Dashboard** | CPU, GPU, RAM, disco, rede, temperaturas e informações do sistema em tempo real, com gráficos e intervalo de atualização configurável |
| **Network** | Adaptador, velocidade do link, latência, DNS e ferramentas de diagnóstico (ping, teste de DNS, teste HTTP) |
| **System** | Informações do sistema, apps de inicialização, processos e Game Mode (alteração só com confirmação) |
| **Memory** | RAM usada e disponível, memória comprometida e processos que mais consomem |
| **Info** | Overlay de jogo configurável: FPS, uso de CPU/GPU/RAM/VRAM, temperaturas, frequências, rede, frametime e 1% Low |
| **Power** | Análise do seu hardware com sugestão **estimada** de perfil gráfico (Low, Medium, High, Ultra) |
| **Optimizer** | `SCAN SYSTEM` e `OPTIMIZE NOW`: limpeza de temporários e caches com lista exata e confirmação |
| **About** | Versão, créditos, bibliotecas e licenças |

Todos os valores vêm do próprio computador. Se um sensor não existir, o programa mostra "Indisponível" em vez de inventar um número.

---

## 📋 Requisitos

- Windows 10 ou 11, **64 bits**
- Permissão de **administrador**
- **.NET 8 Desktop Runtime (x64)**, caso o instalador avise que está faltando: [baixar aqui](https://dotnet.microsoft.com/download/dotnet/8.0)

---

## 💾 Como instalar

1. Baixe o arquivo `FireFeather-Setup-1.3.9v.exe` na aba **[Releases](../../releases)** deste repositório.
2. Dê duplo clique no arquivo.
3. Se aparecer **"O Windows protegeu seu computador"**, clique em **Mais informações** e depois em **Executar assim mesmo**.
   Isso acontece porque o instalador ainda não tem assinatura digital paga. Só instale se você baixou daqui, do link oficial.
4. Siga o assistente. O atalho na área de trabalho é opcional.
5. Abra o FIRE FEATHER pelo Menu Iniciar e aceite o pedido de administrador.

**Para desinstalar:** Configurações › Aplicativos › FIRE FEATHER › Desinstalar.

---

## 🛡️ Antivírus

O programa lê temperaturas e sensores usando o [LibreHardwareMonitor](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor), que usa um driver de acesso de baixo nível ao hardware. Alguns antivírus podem marcar esse tipo de ferramenta como suspeita. Se isso acontecer, confira que o arquivo veio deste repositório antes de criar uma exceção.

---

## 🎮 Overlay e FPS

- O overlay funciona em jogos em modo **janela** ou **janela sem bordas (borderless)**.
- Em **tela cheia exclusiva** o overlay normalmente **não aparece**.
- Jogos com **anticheat** (EAC, BattlEye, Vanguard, VAC etc.) podem bloquear ou sinalizar overlays e leitura de eventos do sistema. O FIRE FEATHER não injeta código no jogo, mas em jogos competitivos deixe o overlay desligado por precaução.
- Com vários monitores, o overlay aparece no monitor principal.

### Ativando FPS, Frametime e 1% Low

Essas métricas dependem do **PresentMon**, que é um programa separado (licença MIT):

1. Baixe a versão 2.x de console em https://github.com/GameTechDev/PresentMon/releases
2. Copie o `.exe` (o nome deve começar com `PresentMon`) para a pasta `Tools`, dentro da pasta onde o FIRE FEATHER foi instalado.
3. Reabra o FIRE FEATHER e ative o overlay com a opção **FPS** marcada.

Sem o PresentMon, essas três métricas aparecem como indisponíveis. O restante do programa funciona normalmente.

---

## 🧹 Sobre o Optimizer

- Antes de remover qualquer coisa, o programa mostra a lista exata e pede a sua confirmação.
- Só mexe em: arquivos temporários do usuário, Lixeira, cache de miniaturas, cache de shaders, cache de navegadores (Edge e Chrome, só o cache de disco) e cache de Discord e Steam.
- **Nunca** toca em Documentos, Downloads, Desktop, Imagens, Vídeos ou Músicas.
- Não desativa serviços do Windows e não promete aumento de FPS.
- A lista completa da última varredura fica em `%AppData%\FireFeather\last-scan.txt`.

## 📊 Sobre a página Power

As recomendações são **estimadas**: usam o modelo da sua GPU, VRAM, RAM, número de threads e resolução. Elas **não prometem FPS** e não usam uma base de benchmarks embutida. Para validar de verdade, use a **Medição real** da própria página, que registra FPS médio e 1% Low de uma sessão de jogo (requer PresentMon).

---

## 🧰 Problemas comuns

| Problema | O que fazer |
|---|---|
| O programa não abre | Instale o [.NET 8 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/8.0) |
| Temperaturas aparecem como "Indisponível" | Confirme que abriu como administrador. Alguns hardwares não expõem esses sensores |
| FPS aparece como "PresentMon ausente" | Veja a seção sobre o PresentMon acima |
| O overlay não aparece no jogo | Mude o jogo para modo janela ou borderless |
| Erro inesperado | Veja os logs em `%AppData%\FireFeather\logs` (cole o caminho na barra de endereço do Explorer) e envie ao abrir uma *issue* |

---

## 🛠️ Compilando a partir do código-fonte

Requisitos: **.NET 8 SDK** (x64) e, opcionalmente, o [Inno Setup 6.3+](https://jrsoftware.org/isdl.php) para gerar o instalador.

```bat
Scripts\setup.bat      :: verifica o .NET 8 SDK e restaura os pacotes
Scripts\build.bat      :: compila em Release
Scripts\publish.bat    :: gera dist\FireFeather (use "publish.bat selfcontained" para embutir o .NET)
```

Para gerar o instalador, depois do `publish.bat`:

```bat
"C:\Program Files (x86)\Inno Setup 6\ISCC.exe" Installer\install.iss
```

O instalador fica em `dist\installer`. Mais detalhes em `README.txt`.

---

## 📄 Licenças de terceiros

| Biblioteca | Licença |
|---|---|
| LibreHardwareMonitorLib | MPL-2.0 |
| System.Management | MIT |
| System.Diagnostics.PerformanceCounter | MIT |
| .NET 8 / WPF | MIT |
| PresentMon (opcional, executável externo) | MIT |

Os textos completos e os avisos estão em `THIRD-PARTY-NOTICES.txt`.

---

## 👤 Créditos

Desenvolvido inteiramente por **@64_q (x64)**.