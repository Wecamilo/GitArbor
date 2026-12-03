# Git Arbor

**Central do GitHub para macOS, pensada para quem está começando: tudo em português, muito visual e com explicações em cada tela.**

[![Testes](../../actions/workflows/ci.yml/badge.svg)](../../actions/workflows/ci.yml)
[![Licença MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-green.svg)](LICENSE)
![macOS 15+](https://img.shields.io/badge/macOS-15%2B-blue.svg)
![Swift 6.2](https://img.shields.io/badge/Swift-6.2-orange.svg)

> *English:* Git Arbor is a native macOS GitHub client for beginners, fully in Brazilian Portuguese, with visual explanations on every screen. MIT licensed.

## Baixar para macOS

### [⬇ Baixar a versão mais recente](https://github.com/Wecamilo/GitArbor/releases/latest)

Na página da versão, baixe o arquivo `GitArbor-x.y.z.zip`, abra o zip e arraste o **Git Arbor** para **Aplicativos**. Requer **macOS 15 (Sequoia) ou mais novo**. Veja as [instruções para a primeira abertura](#instalar).

> **Primeira abertura:** o download ainda não tem assinatura Developer ID nem autenticação pela Apple (notarização). O macOS pode bloquear a abertura; siga o [passo a passo para liberar este aplicativo](#primeira-abertura). Quem baixa o zip não precisa criar um certificado nem assinar o app manualmente.
>
> **Compatibilidade do download:** o zip da versão 1.0.0 contém um executável para **Apple Silicon (M1 ou posterior)**. Ele não funciona em Macs Intel; esses Macs precisam de uma compilação compatível.

## Conheça a interface

Recortes de telas reais do aplicativo mostrando o próprio repositório público Git Arbor, sem identificação da conta ou dados de outros projetos.

**Alcance em gráficos** — acompanhe visitas, clones e downloads do projeto ao longo do tempo.

![Visão geral do Git Arbor com cartões de resumo e gráfico de visitas e clones do próprio projeto](docs/images/alcance.png)

**Arquivos do projeto** — explore as pastas e os arquivos pela interface em português.

![Tela de arquivos do repositório público Git Arbor, com navegação por pastas e recursos em português](docs/images/arquivos.png)

**Leitura de código** — abra um arquivo para explorar seu conteúdo sem sair do aplicativo.

![Arquivo Package.swift do projeto público Git Arbor aberto no aplicativo, com numeração de linhas](docs/images/codigo.png)

## O que tem

- **Entrada com Touch ID** (ou senha do Mac), com visual próprio: anel de “commits” em volta da digital.
- **Início**: números da conta, quadradinhos de atividade do último ano, projetos que pedem atenção e linha do tempo.
- **Repositórios**: cartões coloridos, busca, filtros e criação. Em cada um: visão geral (README e linguagens), arquivos, histórico com o que mudou em cada commit, ramos (à frente/atrás), tarefas (issues), pedidos de mudança (pull requests, com juntar/fechar), automações (Actions, com rodar de novo), versões (releases) e ajustes (nome, visibilidade, arquivar, apagar).
- **Alcance** de cada projeto seu: visitas, clones, downloads das versões, de onde as pessoas vieram e páginas mais vistas, com histórico guardado no Mac além dos 14 dias que o GitHub mostra.
- **Projetos no Mac**: situação de cada pasta com Git (não salvo, falta enviar, novidades para baixar), salvar versão com prévia das mudanças, enviar, baixar, publicar no GitHub e começar a usar Git numa pasta.
- **Proteção de senhas e chaves**: avisa quando arquivos que parecem senhas ou chaves estão prestes a ir para o GitHub e procura vazamentos no histórico.
- **Notificações**, **Aprender** (lições ilustradas) e **Conta e ajustes**.

## Instalar

**Requisitos:** macOS 15 (Sequoia) ou mais novo. O [GitHub CLI](https://cli.github.com) (`gh`) é opcional.

1. Baixe o `GitArbor-x.y.z.zip` da [versão mais recente](https://github.com/Wecamilo/GitArbor/releases/latest).
2. Abra o zip e arraste o **Git Arbor** para a pasta **Aplicativos**.
3. Tente abrir o **Git Arbor**. Se o macOS bloquear a abertura, siga as instruções abaixo.

### Primeira abertura

O pacote para download já recebe uma assinatura **ad hoc**, mas ainda não possui assinatura **Developer ID** nem autenticação pela Apple (notarização). Essa assinatura não identifica um desenvolvedor reconhecido pela Apple e não evita o bloqueio do Gatekeeper na primeira abertura.

Se você baixou o aplicativo da [página oficial de versões deste repositório](https://github.com/Wecamilo/GitArbor/releases) e confia nessa origem:

1. Tente abrir o **Git Arbor** uma vez, para que o aviso seja registrado pelo macOS.
2. Abra **Ajustes do Sistema → Privacidade e Segurança**.
3. Na seção **Segurança**, localize o aviso sobre o Git Arbor e clique em **Abrir Mesmo Assim**.
4. Confirme com a senha do Mac ou Touch ID, se solicitado, e clique em **Abrir**.

Esse é o [procedimento recomendado pela Apple para apps de desenvolvedores não identificados](https://support.apple.com/pt-br/102445). O botão pode ficar disponível por cerca de uma hora após a tentativa de abertura. Depois da autorização, normalmente basta abrir o app como os demais aplicativos.

**Alternativa pelo Terminal:** se o bloqueio for a quarentena do download, os comandos abaixo removem esse atributo **apenas do Git Arbor** e tentam abri-lo. Eles não assinam o app nem corrigem um pacote corrompido ou incompatível. Use-os somente para o download oficial em que você confia:

```bash
xattr -dr com.apple.quarantine "/Applications/Git Arbor.app"
open "/Applications/Git Arbor.app"
```

Os comandos pressupõem que você colocou o app em **Aplicativos** (`/Applications`). Se ele estiver em outra pasta, ajuste o caminho.

**Se ainda não abrir:** confirme o macOS 15 ou posterior e a compatibilidade do processador. O zip da versão 1.0.0 é somente para Apple Silicon. Se o aviso indicar dano ou malware, não presuma que é apenas falta de assinatura: baixe novamente da página oficial e [relate o erro](https://github.com/Wecamilo/GitArbor/issues/new/choose), informando a mensagem exata, a versão do macOS e o modelo do Mac, sem incluir dados pessoais.

Prefere não confiar num binário? Compile você mesmo (veja abaixo): é um comando só.

## Conexão com o GitHub

O Git Arbor usa a conta do GitHub CLI (`gh`) já conectada no Mac **ou** uma chave de acesso (*personal access token*) guardada no app **Chaves** do macOS. A chave fica só no seu Mac e é usada apenas para falar com o GitHub. Não há servidor intermediário, conta própria nem coleta de dados.

## Compilar a partir do código

Precisa das Command Line Tools ou do Xcode com **Swift 6.2** ou mais novo.

```bash
git clone https://github.com/Wecamilo/GitArbor.git
cd GitArbor
./build_app.sh        # testa, empacota, assina com um certificado local e instala em ~/Applications
```

Outros comandos úteis:

```bash
swift test                              # testes do núcleo
Scripts/package_release.sh 1.0.0        # gera dist/GitArbor-1.0.0.zip (assinatura ad hoc)
swift Scripts/make_icon.swift /tmp/AppIcon.iconset && iconutil -c icns /tmp/AppIcon.iconset -o Resources/AppIcon.icns
```

O `build_app.sh` cria, só no seu Mac, um certificado de assinatura próprio (em `~/Library/Application Support/Git Arbor/Signing`). Assim o app Chaves continua liberando a chave do GitHub depois de cada atualização, sem perguntar de novo.

Essa assinatura local é criada automaticamente para quem **compila a partir do código**. Ela não substitui a assinatura Developer ID e a notarização para distribuição, nem exige que quem instala o zip gere um certificado.

## Estrutura

| Pasta | O que tem |
| --- | --- |
| `Sources/GitArborCore` | Núcleo sem interface: API do GitHub, Git local, glossário, detecção de senhas e chaves. |
| `Sources/GitArbor` | App SwiftUI/AppKit. |
| `Tests/GitArborCoreTests` | Testes do núcleo (Swift Testing). |
| `Scripts` | Montagem do app, versão para baixar e ícone. |

## Contribuir

Ideias, erros e melhorias são bem-vindos: veja [CONTRIBUTING.md](CONTRIBUTING.md). Problemas de segurança: [SECURITY.md](SECURITY.md).

## Licença

[MIT](LICENSE). O Git Arbor é um projeto independente, sem ligação com o GitHub, Inc.
