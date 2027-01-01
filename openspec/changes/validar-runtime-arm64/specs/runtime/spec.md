# Design do runtime

## ADDED Requirements

### Requirement: Execução sem Rosetta
O runtime SHALL executar os probes Windows i386 e AMD64 sem iniciar processos macOS Intel.

#### Scenario: Duas arquiteturas Windows
- **WHEN** os dois probes são abertos em Apple silicon sem Rosetta
- **THEN** ambos exibem suas janelas e o relatório identifica o módulo FEX e os processos ARM64 correspondentes

#### Scenario: Dependência Intel exclusiva
- **WHEN** um auxiliar do macOS só contém código x86_64
- **THEN** o teste registra o componente bloqueador e não instala Rosetta

### Requirement: Evidência por API
O relatório SHALL separar DirectDraw, D3D11 e D3D12 e registrar arquitetura, backend, resultado visual e erro.

#### Scenario: Falha isolada
- **WHEN** DirectDraw funciona e D3D12 não cria o dispositivo
- **THEN** o relatório preserva o resultado DirectDraw e registra a falha de D3D12 sem declarar suporte geral
