# F00 · Prova local de compatibilidade

**Pergunta** — um Mac M3 abre um programa legado de 32 bits e um moderno de 64 bits sem Windows instalado e sem executar componentes macOS sob Rosetta?

## Preparação

1. Usar um Mac de teste Apple silicon, preferencialmente sem Rosetta instalada. Registrar sw_vers, uname -m, modelo, versão do runtime, origem, hash e assinatura. Não remover Rosetta de um Mac em uso.
2. Selecionar o runtime ARM64 separado do launcher nos [releases do Mach9](https://github.com/athei/mach9/releases). Conferir assinatura, procedência e compatibilidade do macOS. Preservar a árvore extraída. Se não houver artefato compatível, seguir a [compilação do projeto](https://github.com/athei/mach9/blob/main/docs/building.md) e registrar o commit.
3. Preparar programas mínimos próprios, compilados para PE i386 e AMD64. Cada um deve mostrar uma janela, registrar a arquitetura de compilação e retornar um código verificável. Guardar os binários localmente. Incluir caminhos com espaço e acento.

## Primeira execução manual

Exemplo para zsh dentro do diretório de testes. Ajustar o caminho do bundle. Usar somente programas próprios ou de origem verificada.

```sh
export RUNTIME="$PWD/wine"
export WINEPREFIX="$(mktemp -d "$HOME/Portavyn-F00.XXXXXX")"
file -L "$RUNTIME/bin/wine"
codesign --verify --deep --strict --verbose=2 "$RUNTIME/wine.app"
```

Parar se a verificação falhar. Em um terminal ARM64, após conferir o bundle, executar um caso por vez e fechar sua janela antes do próximo.

```sh
"$RUNTIME/bin/wine" wineboot -u
"$RUNTIME/bin/wine" "$PWD/probes/janela-i386.exe"
"$RUNTIME/bin/wine" "$PWD/probes/janela-amd64.exe"
```

Os probes ainda serão desenvolvidos. O comando wineboot sozinho não comprova tradução x86. Inspecionar processos e auxiliares no Monitor de Atividade, coluna Tipo, conferir imagens carregadas com vmmap e verificar nos logs o módulo FEX esperado. Um binário universal em disco pode executar sob tradução. Não aceitar apenas file, uname ou a arquitetura do launcher como evidência. Repetir em Mac sem Rosetta antes de declarar independência. Qualquer instalação solicitada, processo Intel ou evidência incompleta bloqueia a conclusão.

## Matriz de aceitação

| Caso | Exercício e evidência mínima | Estado |
| --- | --- | --- |
| PE i386 e AMD64 | Abrir duas vezes, persistir preferência e fechar sem processo de teste preso | Pendente |
| DirectDraw x86 | Paleta 8 bits, RGB565, Blt com chave de cor, Lock/Unlock, GDI, minimizar e restaurar. Comparar pixels e cores de referência | Pendente |
| D3D11 x64 e x86 | Criar dispositivo, desenhar padrão colorido, Present, ResizeBuffers e novo Present. Registrar adaptador e feature level | Pendente |
| D3D12 x64 | Criar dispositivo, fila, lista, fence, swap chain e apresentar 100 quadros. Verificar pixels e ausência de device removed | Pendente |
| Aplicativo real | Abrir projeto de exemplo, editar, salvar, reabrir e mover a janela entre monitores com escalas distintas | Pendente |

Verificar o backend efetivo e uma captura do Metal System Trace quando houver alegação de aceleração. Registrar WARP ou outra renderização por CPU separadamente. Uma janela visível não garante aceleração. O resultado Direct3D 12 é independente do aceite de DirectDraw e D3D11.

## Diagnóstico

Se nem o PE simples abrir, revisar as arquiteturas e o carregamento do FEX. Se apenas o instalador falhar, descobrir se usa um auxiliar x86 ou driver. Se o desenho falhar, repetir com prefixo novo, capturar o primeiro HRESULT e comparar uma mudança por vez. Anexar o resultado conforme [guia de contribuição](../CONTRIBUTING.md).
