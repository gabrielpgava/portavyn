# Desenvolvimento do Portavyn

- Ler README, arquitetura, matriz e mudança ativa antes de alterar o código. Usar OpenSpec sequencial com exploração, proposta, implementação, verificação e arquivamento.
- Começar pela F00. Validar localmente no Apple silicon. Não marcar cenário como aprovado com base em análise estática ou execução em Linux.
- Manter o launcher ARM64 independente do runtime. Sem instalação de Windows, fallback Rosetta, modificação global do Wine ou execução automática de EXEs desconhecidos.
- Não versionar binários, prefixos, credenciais ou logs pessoais. Documentar procedência e licenças. Preferir testes locais focados e commits pequenos.
- Antes da primeira distribuição pública, implementar e testar a atualização assinada via GitHub Releases Latest conforme [roteiro](docs/roadmap.md).
