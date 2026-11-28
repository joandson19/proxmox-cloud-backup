# Changelog

## v1.4.0 — 2026-11-28

Primeira versão pública consolidada.

- Backup externo automatizado de arquivos vzdump LXC e QEMU via Rclone e MEGA.
- Fila persistente, processamento sequencial e timer systemd.
- Retenção remota por nó, tipo e VMID, com simulação por padrão.
- Controle de capacidade remota e filtros opcionais.
- Proteção local por hard links e arquivos SHA-256 para verificação posterior.
- Reutilização de checksums e intervalo entre operações remotas.
- Testes realizados: upload LXC e QEMU, retenção LXC, recuperação após falha de capacidade e restauração LXC sem inicialização.

Limitações e procedimentos de instalação e recuperação: [README.md](README.md).
