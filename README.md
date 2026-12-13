# FADDA: Ferramenta Auxiliar de Desenvolvimento Acessível

Ambiente de apoio ao desenvolvimento Java para quem programa com leitor de tela. A FADDA foi feita para ser usada inteiramente pelo teclado e com o NVDA, e reúne num só lugar as tarefas do dia a dia que costumam ser difíceis de acessar nas IDEs.

## O que ela faz

- **Código:** árvore de arquivos do repositório, busca de arquivos e editor acessível, com navegação entre declarações e a estrutura de classes Java.
- **Build e execução:** Maven e Gradle com o resultado anunciado pelo leitor de tela e o log do último build sempre à mão.
- **Depuração Java:** pontos de parada e execução passo a passo, com anúncios a cada parada.
- **Git:** alterações, preparação, commit, envio, histórico, branches e stash, organizados em seções com atalhos próprios.
- **Contexto para o GitHub Copilot:** sincroniza a base de código e as evidências de build para o Copilot.

## Acessibilidade

Toda a interface foi pensada para o teclado e validada com o NVDA: foco previsível, atalhos em cada seção, nomes e descrições acessíveis nos controles e anúncios do resultado de cada operação.

## Instalação

1. Baixe o `FADDA-win-Setup.exe` da [versão mais recente](https://github.com/guiper43/FADDA/releases/latest).
2. Execute o instalador. Ele não pede permissão de administrador e cria o atalho no menu Iniciar.
3. A FADDA se atualiza sozinha: ao abrir, ela baixa a versão nova, avisa pelo leitor de tela e a instala na próxima abertura.

Requisitos: Windows 10 ou 11 de 64 bits e Git no PATH. Para depurar, JDK 11 ou superior. O .NET já vem incluído.

## Sobre

Projeto pessoal de [guiper43](https://github.com/guiper43). O código-fonte é privado; este repositório publica apenas as versões do aplicativo.
