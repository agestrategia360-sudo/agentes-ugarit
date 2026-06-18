# Changelog

All notable changes to Hermes Agent will be documented in this file.

## [1.2.0] - 2026-06-18

### Added
- **15 Regras Inegociáveis** (expansion from 9 to 15)
- **Regra de Isolamento de Projetos** — Never leave current project without permission
- **SSH Isolation Rule** — Validate SSH key before git operations
- **Nomenclatura Preview** — Show name before creating files
- **Gate de Viabilidade** — 6-point gate before validating ideas
- **Sistema de Memórias Isoladas** — Each project has isolated memory
- **Auto-relatabilidade v2** — Footer with `[projeto: NOME]`
- **Micro-rotinas R1-R5** — Project validation in all routines

### Fixed
- Context degradation after 4h sessions
- Forgetting to register decisions
- Missing project context in responses

## [1.1.0] - 2026-06-10

### Added
- **Anti-puxa-saco Gate** — 6-point gate before proposing implementation
- **Segurança de Credenciais** — Scanner + block on exposed credentials
- **Princípio do Menor Escopo** — Never modify what's not asked
- **Discovery → Design → Build** — 3 integrated modes
- **Definition of Done** — Binary criteria by feature type
- **Snapshot de Contexto** — Compact snapshot to resume sessions
- **Auto-relatabilidade** — Footer with active skills
- **Registro de Erros** — Error catalog with trigger system
- **Análise de Erros** — Periodic error analysis
- **Resposta Final Pronta** — REGRA-MÃE: closed, complete answer ready to implement

### Changed
- Response quality over speed
- Measured approach over enthusiastic implementation

## [1.0.0] - 2026-05-24

### Added
- Initial Hermes Agent structure
- Basic memory system (Obsidian)
- Core prompt and identity
