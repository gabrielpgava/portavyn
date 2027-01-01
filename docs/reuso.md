# O que aproveitar

Análise estática de código e scripts em 1º de janeiro de 2027. As referências apontam para revisões dos projetos consultados. A seleção para execução depende de um artefato reproduzível e dos testes locais.

## Decisão inicial

Experimentar primeiro o runtime independente do [Mach9](https://github.com/athei/mach9/releases). Ele reúne os componentes que seriam mais caros de integrar. Manter a interface e os perfis do Portavyn separados do runtime para poder trocá-lo sem migrar a biblioteca de aplicativos. Não incorporar o launcher de jogos.

### [Wine](https://github.com/wine-mirror/wine/blob/4b6832c74120862389b8a273a68a00efd1fbc288/dlls/ddraw/ddraw.c)

A implementação DirectDraw usa WineD3D. Começar com a DLL interna e medir os problemas de paleta, cooperação com GDI e troca de modo. A seleção de DXMT para D3D11 não converte DirectDraw automaticamente.

### [DXMT](https://github.com/3Shain/dxmt/blob/f9bff574266e135291e00099de2268738b1f72ce/build-arm64ec.txt)

O arquivo de compilação cruzada seleciona ferramentas ARM64EC. Para D3D11, testar o conjunto DXGI, d3d11 e winemetal da mesma build. Uma DLL de Windows ARM64EC ainda precisa da contraparte Unix ARM64.

### [Whisky](https://github.com/Whisky-App/Whisky/blob/fd5480a76b3ebfe3419a1ab86ca3695f5cc328f8/WhiskyKit/Sources/WhiskyKit/Wine/Wine.swift)

Wine.runProgram encaminha o caminho por start /unix, com ambiente por bottle. Reimplementar o padrão com argumentos estruturados. A saída de start não implica o encerramento do aplicativo filho. O repositório foi arquivado.

### [Kegworks e Wineskin](https://github.com/The-Wineskin-Project/wineskin-source/blob/a0633ebfe590b14d1bf23879a40a990818fa7e8c/WineskinLauncher/Classes/Controller/WineskinLauncherAppDelegate.m)

O launcher da linhagem Wineskin mantém um prefixo por wrapper e trata wineboot e wineserver. Adaptar o ciclo de vida, criando atalhos leves com um identificador. Guardar o prefixo fora do pacote assinado e evitar comandos de shell interpolados.

### [CrossOver, partes públicas](https://github.com/PhoenicisOrg/winecx/blob/aa5ddd8eae4d785a95a6199f17e9deed6625f07f/dlls/winemac.drv/macdrv_main.c)

O espelho WineCX baseado no Wine 10 mostra ajustes de menu e leitura de RetinaMode. Isso orienta os testes de escala e foco. O ddraw desse espelho também cria um objeto WineD3D. Não há aqui comprovação de que os patches da Preview ARM64 estejam no pacote público.

**Limites da comparação.** A [cópia consultada do Kegworks](https://github.com/gxgl/Kegworks) aponta para uma branch histórica que não foi possível recuperar. O código do Wineskin é uma referência da mesma família. O espelho WineCX é anterior ao [pacote FOSS 26.3.0](https://www.codeweavers.com/crossover/source), que não foi compilado nem auditado integralmente. A [Preview ARM64 da CodeWeavers](https://www.codeweavers.com/blog/mjohnson/2026/07/31/crossover-preview-the-right-to-bear-arm64-on-mac) descreve um FEX adaptado. Não assumir que o FEX padrão para Linux funciona no macOS.

## Integração de referência

- [build-wine.sh](https://github.com/athei/mach9/blob/b4ab17df92b3cc97d8ffc180c309444f8e72c35f/bin/build-wine.sh) — configura as arquiteturas Wine e verifica o compilador ARM64EC.
- [build-fex.sh](https://github.com/athei/mach9/blob/b4ab17df92b3cc97d8ffc180c309444f8e72c35f/bin/build-fex.sh) — produz libwow64fex para i386 e libarm64ecfex para x64, com as respectivas bibliotecas Unix.
- [build-dxmt.sh](https://github.com/athei/mach9/blob/b4ab17df92b3cc97d8ffc180c309444f8e72c35f/bin/build-dxmt.sh) — separa DLLs i386 e ARM64X e constrói a ponte winemetal ARM64.
- [build-vkd3d-proton.sh](https://github.com/athei/mach9/blob/b4ab17df92b3cc97d8ffc180c309444f8e72c35f/bin/build-vkd3d-proton.sh) — produz d3d12 e d3d12core em ARM64X para o caminho de 64 bits.

O [perfil de build](https://github.com/athei/mach9/blob/b4ab17df92b3cc97d8ffc180c309444f8e72c35f/bin/lib/profile.sh) fixa macOS 27.0 como mínimo nessa revisão. A série 0.4.0 aparece nas notas de versão para macOS 26. Avaliar essa versão separadamente, sem presumir os mesmos backends. Os [detalhes internos](https://github.com/athei/mach9/blob/b4ab17df92b3cc97d8ffc180c309444f8e72c35f/docs/internals.md) descrevem Zink, KosmicKrisp e Mullion. Registrar a versão realmente usada e seus próprios pins antes de atribuir compatibilidade a qualquer componente.

## Onde investir

O valor do Portavyn está em reconhecer instaladores e auxiliares de diferentes arquiteturas, preservar o ambiente por aplicação, oferecer uma escolha gráfica reversível e diagnosticar falhas em programas de trabalho. Só manter patches próprios de Wine ou Metal quando um caso mínimo reproduzível justificar essa manutenção.
