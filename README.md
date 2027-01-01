# Portavyn

**Aplicativos Windows no Mac, direto pelo Finder.**

Portavyn is a community project for running Windows desktop applications on Apple silicon without a Windows installation or Rosetta. **Design stage. No application or supported software list is available yet.**

## Objetivo

Abrir um aplicativo de trabalho pelo ícone, conservar suas preferências e voltar ao mesmo ambiente no dia seguinte. O foco é software profissional e legado com DirectDraw, Direct3D 11 ou Direct3D 12. A prioridade é desenhar corretamente textos, janelas e controles, mesmo em monitores com escalas diferentes.

**Estado atual** — pesquisa e especificação da primeira prova de conceito. Nenhum executável foi validado pelo Portavyn. Não há instalador, Windows incluído nem binários de terceiros neste repositório.

## Como começar

1. Leia a [avaliação do código existente](docs/reuso.md) e a [arquitetura proposta](docs/arquitetura.md).
2. Execute a [F00 em um Mac Apple silicon](docs/validacao.md) seguindo a [proposta OpenSpec](openspec/changes/validar-runtime-arm64/proposal.md).
3. Consulte o [roteiro de entregas](docs/roadmap.md) ou [registre um resultado de compatibilidade](CONTRIBUTING.md).

| Aplicativo | Caminho a validar |
| --- | --- |
| DirectDraw, inclusive x86 de 32 bits | Wine, WineD3D e renderização legada |
| Direct3D 11 | DXMT sobre Metal |
| Direct3D 12 de 64 bits | vkd3d-proton sobre Vulkan/Metal ou Mullion sobre Metal |

A tradução de código Intel continua necessária para programas x86 e x64. O candidato é FEX dentro do Wine ARM64. Aplicativos que exigem drivers de kernel Windows, dongles ou interfaces proprietárias ficam fora da garantia de compatibilidade.

## Comunidade e licença

O material próprio é publicado sob a [PolyForm Shield 1.0.0](LICENSE), que restringe usos concorrentes. Cada dependência conserva seus próprios termos. Veja o [inventário de terceiros](docs/terceiros.md).
