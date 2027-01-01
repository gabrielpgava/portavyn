# Arquitetura proposta

## Uma abertura pelo Finder

Ao escolher um EXE local confiável, o usuário vê nome, origem e arquitetura. O Portavyn solicita confirmação na primeira execução. Se for um instalador, acompanha o processo e permite escolher o executável instalado. O atalho posterior aponta para o identificador desse perfil. Ao abrir um MSI, invocar msiexec no prefixo selecionado. Não tratar MSI como arquivo PE.

| Módulo | Responsabilidade |
| --- | --- |
| AppKit e SwiftUI ARM64 | Receber URLs do Finder, mostrar progresso e publicar atalhos por aplicativo |
| Inspector | Ler cabeçalhos PE com validação dos limites, máquina e imports, sem executar arquivos |
| Profiles | Gravar UUID, versão do esquema, executável relativo, diretório, argumentos, runtime e opção gráfica |
| RuntimeProvider | Verificar plataforma, versão, assinatura, componentes e capacidades reais da distribuição |
| Runner | Usar Foundation.Process com argumentos separados, ambiente controlado, WINEPREFIX e logs locais |
| Diagnostics | Relacionar helper, DLLs efetivas, adaptador, falha e ação sugerida |

Manter a biblioteca em `~/Library/Application Support/Portavyn/`. Guardar perfis e prefixos por UUID, com logs rotativos separados. Um prefixo agrupa configurações e arquivos. Ele não protege o Mac contra um EXE malicioso. Não alterar associações globais sem escolha do usuário.

## Contrato do runtime

Executar o ponto de entrada `bin/wine` do bundle preservado com links simbólicos, licenças e assinaturas. Não modificar wine.app. Criar o prefixo com wineboot uma vez. Serializar preparação e migração por perfil. Não matar um wineserver global. Para instaladores, aguardar os filhos no prefixo e confirmar o programa escolhido ao final.

O processo macOS é ARM64. Para um PE i386 usar WoW64 e o módulo FEX de 32 bits. Para PE AMD64 usar o ambiente ARM64EC com FEX para as instruções x64. Um executável ARM64 pode chamar bibliotecas ARM64 diretamente se suportado. Reavaliar os auxiliares individualmente. Recusar dependências Mach-O exclusivamente Intel em vez de acionar Rosetta.

## Escolha gráfica

1. Preferir a regra verificada da versão daquele executável. Tratar imports como indício, pois plugins e LoadLibrary podem mudar a API em execução.
2. DirectDraw usa inicialmente ddraw do Wine e WineD3D. No Mach9, conferir o caminho OpenGL por Zink, Vulkan e KosmicKrisp até Metal. Comparar com a opção CGL quando disponível. Para aplicações 2D, aceitar software se o resultado for correto e responsivo, identificando-o no relatório.
3. Direct3D 11 usa DXMT e Metal. Conferir nível de recursos, criação de swap chain, redimensionamento e apresentação. Testar separadamente as DLLs i386 e ARM64X.
4. Direct3D 12 x64 usa vkd3d-proton, Vulkan e KosmicKrisp. Em cópia do perfil, comparar Mullion direto sobre Metal se disponível. Na revisão analisada, a regra por executável é `dxgi=dxmt-mullion`. Não misturar DLLs de builds diferentes.
5. Em caso de falha, mostrar o módulo e permitir nova tentativa explícita com outro perfil. Nunca repetir automaticamente um instalador ou uma operação com efeitos externos.

Preservar o último perfil funcional. Para testar outro runtime, fechar o aplicativo e clonar o prefixo antes da migração. Restaurar o conjunto anterior se a reabertura falhar.
