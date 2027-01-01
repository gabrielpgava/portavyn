# Dependências e distribuição

O repositório contém documentação própria. Não inclui DLLs, runtimes, código copiado de launchers, instaladores de terceiros nem componentes do Windows. A licença da raiz cobre o material próprio.

| Origem | Uso planejado | Antes de distribuir |
| --- | --- | --- |
| Wine, WineD3D, WineCX | Runtime externo e referências de comportamento | Identificar componentes, alterações, textos LGPL e fontes correspondentes |
| FEX e adaptações para macOS | Tradução de CPU | Registrar fork, revisão, licença e dependências transitivas |
| DXMT, vkd3d-proton, Mesa, Mullion | Alternativas gráficas do runtime | Inventariar cada build, bibliotecas incluídas, avisos e meios de obter o código aplicável |
| Mach9 | Bundle externo candidato | Preservar share/licenses, SOURCES.md e assinatura. Revisar as obrigações da versão escolhida antes de empacotar |
| Whisky, Kegworks e Wineskin | Referência de interface e ciclo de vida | Implementar o launcher de forma independente. Não importar código GPL no launcher sob Shield |
| CrossOver comercial, D3DMetal e dgVoodoo2 | Fora do pacote inicial | Não presumir direitos de redistribuição |

Para cada artefato, manter origem, tag, SHA, hash, licença, patches, arquivo de avisos e instruções de reconstrução. Não estender restrições da licença própria aos componentes externos. Bloquear o empacotamento de componentes sem procedência ou termos verificados.
