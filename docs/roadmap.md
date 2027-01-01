# Roteiro de entregas

| Etapa | Resultado observável | Critério de saída |
| --- | --- | --- |
| F00 | Relatório no M3 com Wine ARM64 e FEX | Executáveis i386 e AMD64 abrem sem Rosetta, evidências anexadas e resultado de cada API separado |
| F01 | Abrir pelo Finder | Dois aplicativos com prefixos independentes conservam configurações após reinício |
| F02 | DirectDraw | Paletas, cópias, foco e escala aprovados em um aplicativo de trabalho |
| F03 | D3D11 | DXMT apresenta quadros corretos e restaura a janela sem perda do dispositivo |
| F04 | D3D12 x64 experimental | Comparação dos backends disponíveis e registro explícito de limitações |
| F05 | Biblioteca comunitária | Perfis versionados, revisados e reversíveis, sem scripts arbitrários |
| F06 | Atualização e primeira distribuição | Instalação limpa e atualização assinada testadas com preservação dos prefixos |

## Antes da primeira versão pública

Abrir uma mudança OpenSpec dedicada ao atualizador. Consultar [GitHub Releases Latest](https://github.com/gabrielpgava/portavyn/releases/latest) por HTTPS na inicialização em segundo plano e manualmente pelo menu. Usar SemVer, ignorar prévias e versões antigas, verificar arquitetura, versão mínima do macOS e assinatura antes de instalar. Não incluir tokens.

Mostrar progresso, permitir adiamento e pedir autorização para reiniciar após encerrar as sessões. Preservar perfis e prefixos. Testar a passagem de uma versão local anterior para a nova, ausência de rede, limite de consultas, assinatura incorreta, download interrompido e retorno à versão funcional. Exigir assinatura e notarização antes da distribuição. Uma falha de atualização não deve bloquear a abertura dos aplicativos.
