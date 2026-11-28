# 🔥 FIRE FEATHER

**Monitor de desempenho para jogos e otimizador de PC para Windows**

Versão **1.3.9v** · Desenvolvido por **@64_q (x64)**

> ⚠️ Versão beta. Se encontrar algum problema, abra uma *issue* aqui no GitHub.

---

## O que ele faz

- **Dashboard:** veja CPU, placa de vídeo, memória, disco, rede e temperaturas em tempo real.
- **Overlay para jogos:** mostre FPS, uso de CPU e GPU, temperaturas e mais por cima do jogo, com posição, tamanho, cores e transparência ajustáveis.
- **Network:** veja a sua conexão e faça testes de ping e DNS.
- **System e Memory:** veja os aplicativos que iniciam com o Windows e quais programas usam mais memória.
- **Power:** receba uma sugestão **estimada** de qualidade gráfica (Low, Medium, High ou Ultra) de acordo com o seu computador. Ela não promete FPS.
- **Optimizer:** libere espaço removendo arquivos temporários e caches. O programa mostra a lista exata e **só remove depois que você confirmar**. Seus documentos, downloads e fotos nunca são tocados.

Tudo é lido do seu próprio computador. Quando um dado não está disponível, o programa avisa em vez de inventar um valor.

---

## Requisitos

- Windows 10 ou 11 (64 bits)
- Permissão de administrador

---

## Como instalar

1. Vá na aba **[Releases](../../releases)** deste repositório, ou clique no link direto: https://github.com/vtzzzx/FireFeather/blob/2508b3a2b8bdf33f93d4f7a5a7544d73942f3b64/FireFeather-Setup-1.3.9v.exe.
2. Baixe o arquivo `FireFeather-Setup-1.3.9v.exe`.
3. Dê duplo clique no arquivo para abrir o instalador.
4. Se aparecer **"O Windows protegeu seu computador"**, clique em **Mais informações** e depois em **Executar assim mesmo**. Isso acontece porque o instalador ainda não tem assinatura digital. Instale somente se você baixou daqui.
5. Siga as telas do instalador. O atalho na área de trabalho é opcional.
6. Abra o **FIRE FEATHER** pelo Menu Iniciar e aceite o pedido de administrador.

Se o instalador avisar que falta o **.NET 8 Desktop Runtime**, baixe em https://dotnet.microsoft.com/download/dotnet/8.0, instale e abra o instalador de novo.

**Para desinstalar:** Configurações › Aplicativos › FIRE FEATHER › Desinstalar.

---

## Dicas de uso

- **Overlay nos jogos:** funciona em jogos em modo **janela** ou **janela sem bordas (borderless)**. Em **tela cheia exclusiva** ele normalmente não aparece. Se não aparecer, mude o modo de tela do jogo.
- **Jogos competitivos:** alguns jogos com sistema anticheat não aceitam programas com overlay. Nesses jogos, deixe o overlay desligado.
- **Temperaturas "Indisponível":** confirme que abriu o programa como administrador. Alguns computadores não fornecem esses dados.
- **Suas configurações** são salvas automaticamente e continuam ao reabrir o programa.

---

## Problemas comuns

| Problema | O que fazer |
|---|---|
| O programa não abre | Instale o .NET 8 Desktop Runtime (link acima) |
| Pede administrador toda vez | É normal: o programa precisa disso para ler os sensores |
| O overlay não aparece no jogo | Coloque o jogo em modo janela ou borderless |
| Aconteceu um erro | Abra uma *issue* aqui e anexe o arquivo mais recente da pasta `%AppData%\FireFeather\logs` (cole esse caminho na barra de endereço do Explorer) |

---

## Créditos

Desenvolvido inteiramente por **@x64_q (x64)**.
