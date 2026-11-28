# Proxmox Cloud Backup 1.4.0 — MEGA.nz

Manual de instalação limpa, independente de hostname, VMID, storage e empresa. Código consolidado extraído da versão testada, sem patches intermediários. Não requer Docker, PBS, banco de dados ou montagem FUSE.

## 1. Arquitetura e escopo

O hook `backup-end` do vzdump registra cada arquivo concluído em uma fila JSON persistente. Opcionalmente cria um hard link no mesmo filesystem. O timer Systemd executa um worker sequencial a cada cinco minutos após a execução anterior. O worker consulta a capacidade, calcula SHA-256 local, envia o arquivo e seu checksum, confirma o tamanho remoto e aplica retenção independente por nó, tipo e VMID. O hard link e o registro são removidos após sucesso. O Proxmox mantém seus agendamentos e sua retenção local.

Ambiente efetivamente testado: PVE 9.3.1, Debian 13.8 amd64, Rclone oficial 1.76.0, storage Directory sobre XFS. Outras versões e filesystems precisam de validação. Somente arquivos convencionais vzdump LXC/QEMU; datastores PBS não são suportados. Instale em cada nó que gera backups, com identificadores únicos. Não compartilhe o mesmo prefixo de nó entre instalações.

## 2. Instalação do Rclone e pré-requisitos

Execute como root no host PVE. Verifique se há espaço local e remoto suficiente, DNS e acesso à internet. Se existir Rclone instalado para outras aplicações, avalie o impacto antes de substituí-lo. O pacote Debian testado não continha o backend MEGA; use a distribuição oficial.

```bash
pveversion
pvesm status
apt update
apt install -y curl unzip python3 zstd
# Se o pacote Debian estiver instalado e puder ser substituído:
# apt remove rclone
curl -fsSL https://rclone.org/install.sh -o /tmp/rclone-install.sh
# Inspecione o instalador antes de executar.
bash /tmp/rclone-install.sh
rclone version
rclone help backend mega
install -d -m 700 /etc/proxmox-cloud-backup /var/lib/proxmox-cloud-backup /var/lib/proxmox-cloud-backup/queue /var/lib/proxmox-cloud-backup/failed
```

Não prossiga se o backend MEGA não estiver disponível. Mantenha o Rclone atualizado de forma controlada e repita os testes após atualizações.

## 3. Configurar e testar MEGA

```bash
rclone --config /etc/proxmox-cloud-backup/rclone.conf config
```

Escolha `n`, nome `mega`, tipo `mega`, informe as credenciais e, se solicitado, o código 2FA. Confirme e saia com `q`. Não desative 2FA para contornar incompatibilidades. Não compartilhe o arquivo de configuração: a senha ofuscada não é proteção contra acesso root. Guarde credenciais e chave de recuperação em local seguro fora do host.

```bash
chmod 600 /etc/proxmox-cloud-backup/rclone.conf
rclone --config /etc/proxmox-cloud-backup/rclone.conf lsd mega:
sleep 3
rclone --config /etc/proxmox-cloud-backup/rclone.conf about mega:
sleep 3
rclone --config /etc/proxmox-cloud-backup/rclone.conf mkdir mega:Proxmox/Backups
sleep 3
rclone --config /etc/proxmox-cloud-backup/rclone.conf lsd mega:Proxmox/
```

Use um diretório dedicado e inicialmente vazio; não reutilize pastas com dados pessoais. Valide escrita, leitura e exclusão individual:

```bash
T=$(mktemp)
F="cloud-test-$(basename "$T").txt"
echo "Teste $(date -Iseconds)" > "$T"
rclone --config /etc/proxmox-cloud-backup/rclone.conf copyto "$T" "mega:Proxmox/Backups/$F" --mega-use-https --progress
sleep 3
rclone --config /etc/proxmox-cloud-backup/rclone.conf cat "mega:Proxmox/Backups/$F" --mega-use-https
sleep 3
rclone --config /etc/proxmox-cloud-backup/rclone.conf deletefile "mega:Proxmox/Backups/$F"
rm -- "$T"
```

## 4. Instalar os arquivos consolidados

Execute a partir do diretório extraído do pacote. Para instalação nova apenas; em atualização, pare o timer, confirme que o serviço está inativo, salve os arquivos atuais e preserve a configuração e a fila.

```bash
install -m 750 proxmox-cloud-backup /usr/local/sbin/proxmox-cloud-backup
install -m 600 settings.json /etc/proxmox-cloud-backup/settings.json
install -m 644 proxmox-cloud-backup.service /etc/systemd/system/proxmox-cloud-backup.service
install -m 644 proxmox-cloud-backup.timer /etc/systemd/system/proxmox-cloud-backup.timer
python3 -m py_compile /usr/local/sbin/proxmox-cloud-backup
python3 -m json.tool /etc/proxmox-cloud-backup/settings.json
```

A configuração distribuída inicia com retenção em simulação (`remote_prune_dry_run: true`), diferente do ambiente final testado, para evitar exclusões em uma instalação nova. Após validar a seleção de arquivos, altere para `false`.

| Campo | Finalidade |
|---|---|
| remote | Prefixo dedicado, padrão `mega:Proxmox/Backups` |
| node | Vazio usa hostname curto; único e estável por nó |
| bwlimit | `off` ou limite Rclone, por exemplo `5M` |
| verify_download | `false` evita download integral; `true` ativa check --download |
| storage_ids | Lista de storages aceitos pelo hook; vazia aceita todos os convencionais |
| include_vmids / exclude_vmids | Listas de IDs inteiros; exclusão tem prioridade; inclusão vazia aceita todos |
| remote_keep_last | 1 por padrão; 0 desabilita limpeza; N mantém N arquivos |
| remote_hard_delete | true exclui definitivamente; false envia à lixeira |
| remote_prune_dry_run | true simula limpeza; false executa |
| operation_timeout | 7200 segundos por operação longa; ajuste para arquivos grandes |
| minimum_free_mib | Margem remota de 256 MiB |
| remote_command_interval | Intervalo de 3 segundos após cada operação remota |
| protect_pending | true cria hard link; false apenas referencia original |

A retenção é irreversível quando hard delete está ativo. Não use diretórios compartilhados com outros sistemas, não altere destino/nó com fila pendente e nunca use sync ou purge para limpar os backups. A conta precisa ter espaço temporário para o backup novo e antigo simultaneamente. O checksum separado não prova integridade remota sem download. A franquia MEGA pode limitar verificações e restaurações; por isso download integral não é padrão.

## 5. Validar hard links no storage

Defina `DUMP` como o diretório real dos arquivos de backup. Execute o teste apenas com arquivo temporário.

```bash
DUMP=/caminho/do/storage/dump
findmnt -T "$DUMP"
(
set -e
T=$(mktemp -d "$DUMP/.cloud-test.XXXXXX")
trap 'rm -f "$T/original" "$T/link"; rmdir "$T"' EXIT
printf 'teste\n' > "$T/original"
ln "$T/original" "$T/link"
ls -li "$T/"
rm "$T/original"
cat "$T/link"
)
```

Se não funcionar, escolha storage compatível ou desabilite `protect_pending` e assegure retenção local suficiente. Hard links preservam dados quando o nome original é excluído, mas não protegem contra corrupção, alteração do inode ou falha do disco. Arquivos pendentes podem ocupar espaço por tempo indeterminado.

## 6. Integrar ao Proxmox e ativar

Não execute durante um job de backup. Confira hooks existentes; se houver algum, integre manualmente suas funções em vez de sobrescrever.

```bash
grep -nE '^[[:space:]]*script:' /etc/vzdump.conf /etc/pve/jobs.cfg
```

Somente se não existir hook ativo:

```bash
cp -a /etc/vzdump.conf /etc/vzdump.conf.bak-cloud-backup
echo 'script: /usr/local/sbin/proxmox-cloud-backup' >> /etc/vzdump.conf
systemctl daemon-reload
/usr/local/sbin/proxmox-cloud-backup run
systemctl enable --now proxmox-cloud-backup.timer
systemctl start proxmox-cloud-backup.service
systemctl list-timers --all | grep proxmox-cloud-backup
```

O serviço oneshot normalmente fica inactive após sucesso; o timer deve ficar active. Faça um backup pequeno pela interface nativa e acompanhe `journalctl -fu proxmox-cloud-backup.service`. O log do vzdump deve mostrar `Enfileirado`. O worker pode enviar enquanto outros backups locais são gerados. Não há varredura automática de arquivos preexistentes.

## 7. Testes funcionais e retenção

Escolha arquivos reais concluídos e defina `FILE` com o caminho absoluto. Para enfileirar manualmente:

```bash
/usr/local/sbin/proxmox-cloud-backup enqueue "$FILE"
ls -lah /var/lib/proxmox-cloud-backup/queue/
systemctl start --no-block proxmox-cloud-backup.service
journalctl -fu proxmox-cloud-backup.service
```

Faça dois backups do mesmo guest. Verifique no log `SIMULACAO: excluiria` apenas o antigo e confirme a lista remota. Depois, com worker inativo e timer parado, altere `remote_prune_dry_run` para false se desejar retenção definitiva. Reenfileire o último arquivo e reative o timer. Confirme que somente o último backup e seu SHA-256 permanecem. Teste outros VMIDs e QEMU separadamente. A retenção local não é modificada.

```bash
rclone --config /etc/proxmox-cloud-backup/rclone.conf lsl "mega:Proxmox/Backups/$(hostname -s)/"
ls -lah /var/lib/proxmox-cloud-backup/{queue,failed}/
systemctl --failed
```

Se `node` estiver definido, use o valor configurado em vez do hostname.

## 8. Testar recuperação após falta de espaço

Pare o timer e confirme que o worker está inativo e que não há jobs locais em execução. Use um backup pequeno já enviado, sem outros registros pendentes. Defina `FILE` antes do bloco. A reserva temporária deve superar a capacidade total da conta.

```bash
systemctl stop proxmox-cloud-backup.timer
systemctl is-active proxmox-cloud-backup.service
```

```bash
(
set -e
CONF=/etc/proxmox-cloud-backup/settings.json
B=$(mktemp)
cp -p "$CONF" "$B"
trap 'cp -p "$B" "$CONF"; rm -f "$B"' EXIT
python3 - "$CONF" <<'PY'
import json,sys
from pathlib import Path
p=Path(sys.argv[1]); s=json.loads(p.read_text()); s['minimum_free_mib']=1048576
p.write_text(json.dumps(s,indent=2)+'\n')
PY
/usr/local/sbin/proxmox-cloud-backup enqueue "$FILE"
/usr/local/sbin/proxmox-cloud-backup run || echo 'Falha esperada: confira a causa no log'
ls -lah /var/lib/proxmox-cloud-backup/queue/
ls -lah "$(dirname "$FILE")/.proxmox-cloud-backup/pending/"
)
```

Confirme `Espaco insuficiente no MEGA`, fila e hard link preservados e configuração restaurada. Reative o timer e acione o worker. O teste realizado comprovou recuperação sem novo upload; não simula perda de rede durante envio.

## 9. Recuperação e restauração

Escolha o nome exato de um backup remoto e um diretório temporário em storage com espaço. Os comandos abaixo são exemplos parametrizados; substitua valores antes de executar.

```bash
FILE=vzdump-lxc-ID-DATA.tar.zst
REMOTE="mega:Proxmox/Backups/$(hostname -s)"
DEST=$(mktemp -d /caminho/com/espaco/restore-test.XXXXXX)
rclone --config /etc/proxmox-cloud-backup/rclone.conf copyto "$REMOTE/$FILE" "$DEST/$FILE" --mega-use-https --progress --timeout 2m
sleep 3
rclone --config /etc/proxmox-cloud-backup/rclone.conf copyto "$REMOTE/$FILE.sha256" "$DEST/$FILE.sha256" --mega-use-https --timeout 2m
(cd "$DEST" && sha256sum -c "$FILE.sha256" && zstd -t "$FILE")
pvesh get /cluster/nextid
pvesm status --content rootdir
```

Somente prossiga se as verificações retornarem sucesso. Escolha VMID livre e storage apropriado; não use --force. Para LXC:

```bash
pct restore "$NEWID" "$DEST/$FILE" --storage "$STORAGE" --unique 1 --onboot 0
pct status "$NEWID"
pct config "$NEWID"
```

O teste efetivo foi realizado com LXC restaurado em novo VMID, desligado. Não inicie antes de isolar/reconfigurar rede, pois IPs originais podem permanecer. Para QEMU consulte `qmrestore --help` e a documentação oficial; restauração QEMU não foi testada neste ciclo. Após confirmar que é exclusivamente o guest de teste, remova-o pela interface PVE e exclua individualmente os arquivos baixados e o diretório temporário. Não remova backups de produção.

## 10. Diagnóstico e manutenção

```bash
systemctl status proxmox-cloud-backup.timer proxmox-cloud-backup.service --no-pager
journalctl -u proxmox-cloud-backup.service -n 100 --no-pager
ls -lah /var/lib/proxmox-cloud-backup/{queue,failed}/
```

- Falta de espaço: ampliar capacidade ou liberar espaço de forma segura; nunca apagar o último backup válido antecipadamente.
- Erro de autenticação: revisar credenciais e franquia, evitar tentativas manuais repetidas.
- Checksum divergente ou tamanho divergente: não apagar o backup anterior nem sobrescrever o checksum; investigar manualmente.
- Registro em failed: verificar origem, destino e hard link antes de recuperar; não mover registros cegamente.
- Hard links órfãos: com timer parado e worker inativo, compare os arquivos em `.proxmox-cloud-backup/pending/` com os JSON de queue e failed. Não delete uma referência que possa ser a única cópia local. Se necessário, preserve em outro caminho, confirme o backup remoto por download e SHA-256 antes de limpar. Não há reconciliação automática.
- Interrupção entre remoção do hard link e remoção do JSON pode deixar um registro órfão; examine o remoto antes de limpar. Interrupção entre criação do link e gravação da fila pode deixar um link órfão.
- Exclusão parcial de backup/checksum pode deixar checksum órfão; confira manualmente. Backups fora de ordem não passam pela limpeza nesta versão.
- O controle de espaço local apenas alerta abaixo de 1 GiB. Não é quota nem proteção contra disco cheio. Monitore o storage.
- O worker usa timeout por comando remoto, não um limite global para toda a fila. O timer não interrompe execução em andamento.
- Um erro de hard link no hook pode afetar o resultado reportado do vzdump; valide o filesystem previamente.
- Filtros por VMID, limpeza de checksum antigo, falha de rede no meio de upload, reinicialização abrupta e restauração QEMU não foram testados ponta a ponta. O código foi preservado tal como instalado, sem alegar cobertura desses casos.

## 11. Desinstalação

Pare e desabilite o timer, confirme que não há job de backup/worker ativo. Remova somente a linha do hook desta aplicação em `/etc/vzdump.conf`, preservando mudanças posteriores. Retire as unidades e o executável após fazer cópia. Execute `systemctl daemon-reload`. Preserve fila, credenciais e hard links até confirmar o destino dos backups. Não é necessário excluir arquivos remotos ou desinstalar Rclone se outras aplicações o utilizam.

## 12. Registro de validação

Em 28/11/2026: instalação oficial e autenticação MEGA, criação de pasta, upload/leitura/exclusão de teste, hook real, timer, upload LXC, verificação integral manual, retenção LXC em simulação e exclusão definitiva, geração e leitura SHA-256, capacidade, três uploads sequenciais incluindo QEMU, hard links XFS (criação, preservação de arquivo temporário após unlink, uso e liberação), reutilização do checksum, recuperação de falta de capacidade, download, SHA-256, ZSTD e restauração real LXC desligado foram comprovados. Inicialização e teste funcional dos serviços dentro do guest restaurado não foram realizados.

Referências oficiais: [Rclone Install](https://rclone.org/install/), [MEGA backend](https://rclone.org/mega/), [copyto](https://rclone.org/commands/rclone_copyto/), [check](https://rclone.org/commands/rclone_check/), [deletefile](https://rclone.org/commands/rclone_deletefile/), [vzdump](https://pve.proxmox.com/pve-docs/vzdump.1.html), [pct](https://pve.proxmox.com/pve-docs/pct.1.html), [qmrestore](https://pve.proxmox.com/pve-docs/qmrestore.1.html).

## Apêndice — arquivos completos para instalação manual

Caso não utilize o ZIP, crie os quatro arquivos abaixo em um diretório de trabalho e siga a seção 4.

### `proxmox-cloud-backup`

```python
#!/usr/bin/python3
import fcntl
import shutil
import hashlib
import json
import os
import re
import socket
import subprocess
import sys
import tempfile
import time
from pathlib import Path

BASE = Path('/var/lib/proxmox-cloud-backup')
QUEUE = BASE / 'queue'
FAILED = BASE / 'failed'
CONF = Path('/etc/proxmox-cloud-backup/settings.json')
RCLONE = ['rclone', '--config', '/etc/proxmox-cloud-backup/rclone.conf', '--mega-use-https']
PATTERN = re.compile(r'vzdump-(?:qemu-\d+-.+\.vma|lxc-\d+-.+\.tar)(?:\.(?:zst|gz|lzo))?')

def settings():
    s = json.loads(CONF.read_text())

    for key in (
        'verify_download',
        'remote_hard_delete',
        'remote_prune_dry_run',
        'protect_pending'
    ):
        if type(s.get(key)) is not bool:
            raise ValueError(f'Configuracao invalida: {key}')

    for key in (
        'remote_keep_last',
        'minimum_free_mib'
    ):
        if type(s.get(key)) is not int or s[key] < 0:
            raise ValueError(f'Configuracao invalida: {key}')

    if (
        type(s.get('operation_timeout')) is not int
        or s['operation_timeout'] <= 0
    ):
        raise ValueError('operation_timeout invalido')

    for key in ('include_vmids', 'exclude_vmids'):
        values = s.get(key, [])
        if not isinstance(values, list) or any(
            type(v) is not int or v <= 0 for v in values
        ):
            raise ValueError(f'Configuracao invalida: {key}')

    remote = s.get('remote', '')
    if not isinstance(remote, str) or ':' not in remote:
        raise ValueError('Destino remoto invalido')

    remote_name, remote_path = remote.split(':', 1)

    if not remote_name or not remote_path.strip('/'):
        raise ValueError('Destino remoto nao pode ser a raiz')

    if any(
        part in ('.', '..')
        for part in remote_path.split('/')
    ):
        raise ValueError('Caminho remoto invalido')

    interval = s.get('remote_command_interval', 3)

    if type(interval) not in (int, float) or not 3 <= interval <= 300:
        raise ValueError('remote_command_interval invalido')

    return s

def guest_allowed(filename, s):
    match = re.match(r'^vzdump-(?:lxc|qemu)-(\d+)-', filename)

    if not match:
        return False

    vmid = int(match.group(1))
    include = s.get('include_vmids', [])
    exclude = s.get('exclude_vmids', [])

    return vmid not in exclude and (
        not include or vmid in include
    )


def protect_source(source, s):
    if not s.get('protect_pending', False):
        return source

    directory = source.parent / '.proxmox-cloud-backup' / 'pending'
    directory.mkdir(mode=0o700, parents=True, exist_ok=True)

    target = directory / source.name

    try:
        os.link(source, target)
    except FileExistsError:
        if not os.path.samefile(source, target):
            raise RuntimeError('Hard link existente aponta para outro arquivo')

    print(f'Backup protegido: {target}', flush=True)
    return target


def release_source(entry):
    protected = entry.get('protected_path')

    if not protected:
        return

    p = Path(protected)

    if p.parent.name != 'pending':
        raise RuntimeError('Diretorio de protecao invalido')

    if p.parent.parent.name != '.proxmox-cloud-backup':
        raise RuntimeError('Caminho de protecao invalido')

    p.unlink(missing_ok=True)

    print(f'Protecao local liberada: {p}', flush=True)


def enqueue(source):
    p = Path(source).resolve(strict=True)
    if not p.is_file() or not PATTERN.fullmatch(p.name):
        raise ValueError(f'Arquivo de backup não reconhecido: {p}')
    s = settings()
    if not guest_allowed(p.name, s):
        print(f'Backup ignorado pelo filtro: {p.name}', flush=True)
        return

    node = s['node'] or socket.gethostname().split('.')[0]
    if not re.fullmatch(r'[A-Za-z0-9_.-]+', node) or node in ('.', '..'):
        raise ValueError('Identificador de nó inválido')
    stat = p.stat()
    entry = {'path': str(p), 'size': stat.st_size, 'mtime_ns': stat.st_mtime_ns,
             'dest': f"{s['remote'].rstrip('/')}/{node}/{p.name}"}
    key = hashlib.sha256(str(p).encode()).hexdigest()

    if (QUEUE / (key + '.json')).exists():
        print(f'Backup ja enfileirado: {p}', flush=True)
        return

    protected = protect_source(p, s)

    if protected != p:
        entry['original_path'] = str(p)
        entry['protected_path'] = str(protected)
        entry['path'] = str(protected)
    with tempfile.NamedTemporaryFile(mode='w', dir=QUEUE, prefix='.tmp-', delete=False) as f:
        json.dump(entry, f)
        f.flush()
        os.fsync(f.fileno())
        name = f.name
    os.replace(name, QUEUE / (key + '.json'))
    print(f'Enfileirado: {p}', flush=True)

def digest(stream):
    h = hashlib.sha256()
    for block in iter(lambda: stream.read(1024 * 1024), b''):
        h.update(block)
    return h.hexdigest()



def remote_command(args, s, capture=False, timeout=None):
    interval = max(0, float(s.get('remote_command_interval', 3)))
    last = getattr(remote_command, 'last_call', 0)
    remaining = interval - (time.monotonic() - last)

    if remaining > 0:
        time.sleep(remaining)

    remote_command.last_call = time.monotonic()

    cmd = RCLONE + [
        '--contimeout', '30s',
        '--timeout', '2m',
        '--retries', '2',
        '--retries-sleep', '30s'
    ] + args

    try:
        return subprocess.run(
            cmd,
            check=True,
            stdout=subprocess.PIPE if capture else None,
            timeout=timeout or s.get('operation_timeout', 7200)
        ).stdout
    finally:
        remote_command.last_call = time.monotonic()


def remote_list(parent, s):
    items = json.loads(remote_command(
        ['lsjson', parent, '--files-only'],
        s, capture=True, timeout=300
    ))

    names = [item['Name'] for item in items]

    if len(names) != len(set(names)):
        raise RuntimeError('Arquivos remotos duplicados')

    return {item['Name']: item for item in items}


def prune_remote(entry, s):
    keep = s.get('remote_keep_last', 0)

    if type(keep) is not int or keep < 0:
        raise ValueError('remote_keep_last invalido')

    if keep == 0:
        return

    pattern = re.compile(
        r'vzdump-(lxc|qemu)-(\d+)-'
        r'(\d{4}_\d{2}_\d{2}-\d{2}_\d{2}_\d{2})'
        r'\.(tar|vma)(?:\.(zst|gz|lzo))?'
    )

    parent, current = entry['dest'].rsplit('/', 1)
    match = pattern.fullmatch(current)

    if not match:
        raise RuntimeError('Nome de backup invalido')

    guest_type, vmid = match.group(1, 2)
    items = remote_list(parent, s)
    candidates = []

    for name in items:
        m = pattern.fullmatch(name)

        if not m:
            continue

        if m.group(1, 2) != (guest_type, vmid):
            continue

        if m.group(4) != (
            'tar' if guest_type == 'lxc' else 'vma'
        ):
            continue

        candidates.append((m.group(3), name))

    candidates.sort(reverse=True)

    if not candidates or candidates[0][1] != current:
        print('Retencao ignorada: backup fora de ordem',
              flush=True)
        return

    if current + '.sha256' not in items:
        raise RuntimeError('Checksum remoto ausente')

    if items[current]['Size'] != entry['size']:
        raise RuntimeError('Tamanho remoto divergente')

    print(
        f'Retencao: {guest_type} {vmid}, '
        f'encontrados={len(candidates)}, manter={keep}',
        flush=True
    )

    for _, name in candidates[keep:]:
        if name == current:
            raise RuntimeError('Protecao do backup atual')

        for filename in (name, name + '.sha256'):
            if filename not in items:
                continue

            dest = f'{parent}/{filename}'

            if s.get('remote_prune_dry_run', True):
                print(f'SIMULACAO: excluiria {dest}',
                      flush=True)
                continue

            args = ['deletefile', dest, '--log-level', 'INFO']

            if s.get('remote_hard_delete', False):
                args.append('--mega-hard-delete')

            remote_command(args, s, timeout=300)

            print(f'Backup antigo excluido: {dest}',
                  flush=True)


def check_capacity(entry, s):
    parent, filename = entry['dest'].rsplit('/', 1)

    remote_command(['mkdir', parent], s, timeout=300)

    items = remote_list(parent, s)

    if filename in items:
        if items[filename]['Size'] != entry['size']:
            raise RuntimeError(
                'Arquivo remoto existente com tamanho divergente'
            )

        required = 4096
        print(
            'Backup ja existente; sem novo upload integral',
            flush=True
        )
    else:
        required = entry['size'] + 4096

    remote = s['remote'].split(':', 1)[0] + ':'

    quota = json.loads(remote_command(
        ['about', remote, '--json'],
        s, capture=True, timeout=300
    ))

    free = quota.get('free')

    if type(free) is not int or free < 0:
        raise RuntimeError(
            'Nao foi possivel consultar espaco remoto'
        )

    reserve = max(
        0, int(s.get('minimum_free_mib', 256))
    ) * 1024 * 1024

    print(
        f'Capacidade MEGA: livre={free / 1073741824:.2f} GiB, '
        f'necessario={required / 1073741824:.2f} GiB',
        flush=True
    )

    if free < required + reserve:
        raise RuntimeError('Espaco insuficiente no MEGA')


def upload(entry, s):
    p = Path(entry['path'])
    dest = entry['dest']
    parent, filename = dest.rsplit('/', 1)

    def validate_local():
        st = p.stat()
        if (
            st.st_size != entry['size']
            or st.st_mtime_ns != entry['mtime_ns']
        ):
            raise RuntimeError('Arquivo local alterado')

    validate_local()

    node = s['node'] or socket.gethostname().split('.')[0]

    if not re.fullmatch(r'[A-Za-z0-9_.-]+', node) or node in ('.', '..'):
        raise RuntimeError('Identificador de no invalido')

    expected = f"{s['remote'].rstrip('/')}/{node}/{p.name}"

    if dest != expected or not PATTERN.fullmatch(p.name):
        raise RuntimeError('Destino da fila divergente da configuracao')

    local_free = shutil.disk_usage(p.parent).free

    if local_free < 1024 ** 3:
        print('ALERTA: menos de 1 GiB livre no storage local',
              file=sys.stderr, flush=True)

    check_capacity(entry, s)

    print(f'Calculando SHA-256 local: {filename}',
          flush=True)

    with p.open('rb') as f:
        checksum = digest(f)

    validate_local()

    print(f'SHA-256: {checksum}', flush=True)
    print(f'Iniciando envio: {filename}', flush=True)

    remote_command([
        'copyto', str(p), dest,
        '--size-only', '--immutable',
        '--transfers', '1',
        '--checkers', '2',
        '--bwlimit', s['bwlimit'],
        '--stats', '30s',
        '--stats-log-level', 'NOTICE',
        '--log-level', 'INFO'
    ], s)

    validate_local()

    items = remote_list(parent, s)

    if filename not in items:
        raise RuntimeError('Backup remoto ausente')

    if items[filename]['Size'] != entry['size']:
        raise RuntimeError('Tamanho remoto divergente')

    print('Tamanho remoto confirmado', flush=True)

    checksum_data = f'{checksum}  {filename}\n'
    checksum_name = filename + '.sha256'

    if checksum_name in items:
        remote_checksum = remote_command(
            ['cat', dest + '.sha256'],
            s, capture=True, timeout=300
        )

        if remote_checksum != checksum_data.encode():
            raise RuntimeError(
                'SHA-256 remoto divergente: '
                'backup preservado e retencao bloqueada'
            )

        print('SHA-256 existente confirmado; reenvio dispensado',
              flush=True)

    else:
        with tempfile.TemporaryDirectory(dir=BASE) as tmp:
            checksum_file = Path(tmp) / checksum_name
            checksum_file.write_text(checksum_data)

            remote_command([
                'copyto', str(checksum_file),
                dest + '.sha256',
                '--immutable',
                '--log-level', 'INFO'
            ], s, timeout=300)

        remote_checksum = remote_command(
            ['cat', dest + '.sha256'],
            s, capture=True, timeout=300
        )

        if remote_checksum != checksum_data.encode():
            raise RuntimeError('Checksum remoto divergente')

    print('Arquivo SHA-256 remoto confirmado', flush=True)

    if s.get('verify_download', False):
        print('Iniciando verificacao integral', flush=True)

        remote_command([
            'check', str(p.parent), parent,
            '--include', '/' + filename,
            '--download', '--one-way',
            '--checkers', '1',
            '--bwlimit', s['bwlimit'],
            '--stats', '30s',
            '--stats-log-level', 'NOTICE',
            '--log-level', 'INFO'
        ], s)

        print('Verificacao integral concluida', flush=True)
    else:
        print('Verificacao por tamanho concluida; '
              'download integral desabilitado', flush=True)

    validate_local()

    prune_remote(entry, s)

    print(f'Upload concluído: {dest}', flush=True)


def work():
    with (BASE / 'worker.lock').open('w') as lock:
        fcntl.flock(lock, fcntl.LOCK_EX | fcntl.LOCK_NB)
        failed = False
        s = settings()
        for job in sorted(QUEUE.glob('*.json'), key=lambda p: p.stat().st_mtime):
            try:
                entry = json.loads(job.read_text())
                source = Path(entry['path'])

                if not guest_allowed(source.name, s):
                    print(
                        f'Fila: backup ignorado pelo filtro: {source.name}',
                        flush=True
                    )
                    os.replace(job, FAILED / job.name)
                    continue

                try:
                    source.stat()
                except FileNotFoundError:
                    print(
                        f'ERRO: backup local ausente: {source}',
                        file=sys.stderr, flush=True
                    )
                    os.replace(job, FAILED / job.name)
                    failed = True
                    continue

                upload(entry, s)
                release_source(entry)
                job.unlink()
            except Exception as e:
                failed = True
                print(f'ERRO {job.name}: {e}', file=sys.stderr, flush=True)
        return int(failed)

if __name__ == '__main__':
    if len(sys.argv) == 2 and sys.argv[1] == 'run':
        sys.exit(work())
    if len(sys.argv) == 3 and sys.argv[1] == 'enqueue':
        enqueue(sys.argv[2])
    elif len(sys.argv) > 1 and sys.argv[1] == 'backup-end':
        s = settings()
        target = os.environ.get('TARGET') or os.environ.get('TARFILE')
        if target and PATTERN.fullmatch(Path(target).name):
            if not s['storage_ids'] or os.environ.get('STOREID') in s['storage_ids']:
                enqueue(target)
    # Demais fases do vzdump: nenhuma ação.
```

### `settings.json`

```json
{
  "remote": "mega:Proxmox/Backups",
  "node": "",
  "bwlimit": "off",
  "verify_download": false,
  "storage_ids": [],
  "remote_keep_last": 1,
  "remote_hard_delete": true,
  "remote_prune_dry_run": true,
  "operation_timeout": 7200,
  "include_vmids": [],
  "exclude_vmids": [],
  "minimum_free_mib": 256,
  "remote_command_interval": 3,
  "protect_pending": true
}
```

### `proxmox-cloud-backup.service`

```ini
[Unit]
Description=Proxmox Cloud Backup Worker
Wants=network-online.target
After=network-online.target

[Service]
Type=oneshot
User=root
ExecStart=/usr/local/sbin/proxmox-cloud-backup run
TimeoutStartSec=infinity
Nice=10
IOSchedulingClass=best-effort
IOSchedulingPriority=7
```

### `proxmox-cloud-backup.timer`

```ini
[Unit]
Description=Processar fila de backups externos do Proxmox

[Timer]
OnBootSec=2min
OnUnitInactiveSec=5min
AccuracySec=10s

[Install]
WantedBy=timers.target
```
