# Validar o runtime ARM64

## Why

O risco principal é conseguir executar código Windows Intel, em especial DirectDraw de 32 bits, sem depender do Rosetta. Um launcher antes dessa prova ocultaria a causa de falhas.

## What Changes

Criar probes locais i386 e AMD64, experimentar o runtime Mach9 separado e registrar a [matriz de resultados](../../../docs/validacao.md). Priorizar DirectDraw e D3D11. Medir D3D12 x64 como experimento independente.

## Impact

Sem instalador público ou inclusão de binários de terceiros. Se o runtime exigir Rosetta, manter o caso bloqueado e investigar o componente antes da F01. A atualização automática por GitHub Releases Latest terá mudança própria antes da primeira distribuição.

[Requisitos](specs/runtime/spec.md) · [Tarefas](tasks.md)
