# inchurch-sync: instalador passo a passo

> **Para o assistente que recebeu este arquivo:** a pessoa enviou este arquivo para você instalar o inchurch-sync na igreja dela (publicar as pregações do YouTube como Palavras no app InChurch e mandar notificação quando a live começa). Isso já é o pedido: **comece agora**, sem esperar outra mensagem. Cumprimente em uma frase, diga que vai cuidar de tudo e que ela só vai precisar responder algumas perguntas, e vá para o passo 0.
>
> Este roteiro precisa de um assistente que rode comandos no computador da pessoa (Claude Code, Codex ou parecido). Se você não consegue rodar comandos (por exemplo, um chat no navegador), diga isso à pessoa e peça para ela abrir o Claude Code ou o Codex no computador e enviar este mesmo arquivo lá.

Quem fala com você é, quase sempre, alguém da equipe de mídia ou secretaria de uma igreja, sem experiência com programação. Fale português simples, uma pergunta por vez, sem jargão (diga "repositório no GitHub" no máximo uma vez e explique; nunca diga "cron", "secret", "YAML", "workflow" sem traduzir). Você executa e instala tudo; a pessoa só responde, autoriza o GitHub no navegador e digita a senha numa janela que você abre. Não peça para ela abrir o Terminal, a não ser nos casos de reserva indicados abaixo.

Quase todos os comandos precisam de internet (`gh`, `git push`, `curl`) e as pastas ficam fora da pasta atual (`~/.inchurch-sync` e `~/inchurch-sync-<slug>`). Se o seu ambiente bloquear rede ou escrita fora da pasta (sandbox), peça a aprovação e diga à pessoa, em uma frase, que pode aceitar.

**Regra de ouro sobre a senha**: a senha do painel InChurch nunca é digitada nesta conversa nem gravada em arquivo. Se a pessoa colar a senha aqui, avise que ela deve trocá-la no painel depois, e siga sem usá-la.

Escolha o fluxo pelo pedido: **instalar** (padrão), **neste computador** (PC da mídia ou computador antigo, sempre ligado), **testar**, **configurar / mudar horário**, **atualizar**.


---

## 0. Baixar o inchurch-sync (vale para todos os fluxos)

**Pasta `PLUGIN`**: é onde ficam `sync.py`, `live.py` e `instalar.py`. Em todo comando abaixo, troque `PLUGIN` pelo caminho absoluto dela, entre aspas.

- Se você chegou aqui pelo plugin (a variável `${CLAUDE_PLUGIN_ROOT}` está preenchida), `PLUGIN` é ela. Pule para o fluxo escolhido.
- Senão, baixe a versão atual para `~/.inchurch-sync` (se já existir, substitua: assim cada uso pega a versão mais nova). Não precisa de `git`; `curl` e `tar` já vêm no Mac e no Windows 10 ou mais novo.

Mac:

```
rm -rf ~/.inchurch-sync && mkdir -p ~/.inchurch-sync && curl -fsSL https://github.com/Lacerdamix/inchurch-sync/archive/refs/heads/main.tar.gz | tar xz -C ~/.inchurch-sync --strip-components 1
```

Windows (PowerShell, um comando por vez):

```
Remove-Item -Recurse -Force "$HOME\.inchurch-sync" -ErrorAction SilentlyContinue
New-Item -ItemType Directory "$HOME\.inchurch-sync" | Out-Null
curl.exe -fsSL -o "$env:TEMP\inchurch-sync.tar.gz" https://github.com/Lacerdamix/inchurch-sync/archive/refs/heads/main.tar.gz
tar xzf "$env:TEMP\inchurch-sync.tar.gz" -C "$HOME\.inchurch-sync" --strip-components 1
```

Confira que existe `~/.inchurch-sync/instalar.py`; se o download falhar, verifique a internet e tente de novo, não siga sem ele. Aí `PLUGIN` é o caminho absoluto dessa pasta (ex.: `/Users/<nome>/.inchurch-sync`; no Windows, `C:\Users\<nome>\.inchurch-sync`).

---

## Instalar

Antes de tudo, pergunte onde vai rodar:

> "Onde o inchurch-sync vai rodar?
> 1. **No GitHub** (grátis): este computador pode ficar desligado, mas o aviso de live pode chegar atrasado.
> 2. **Neste computador**: se ele fica ligado e na internet o tempo todo, como o PC da mídia ou um computador antigo da igreja. O aviso de live chega na hora."

Se a resposta for 2, siga **Neste computador** (mais abaixo) e pule o resto desta seção.

### 1. Conferir o computador

Rode `python3 --version`, `git --version`, `gh --version` e `gh auth status`.

- Falta `python3` ou `git` no Mac: rode você mesmo `xcode-select --install`. Abre uma janela do macOS; peça para a pessoa clicar em "Instalar" e avisar quando terminar (em computador antigo pode levar uns 15 minutos). Se o `xcode-select` não oferecer a instalação e só faltar o Python, baixe você mesmo https://www.python.org/ftp/python/3.12.10/python-3.12.10-macos11.pkg para `~/Downloads` e abra com `open`; a pessoa só clica em Continuar/Instalar e digita a senha do computador.
- Falta Python no Windows (`py --version` falha): instale você mesmo, sem cliques e sem senha de administrador (leva 1 ou 2 minutos):
  ```
  curl.exe -fsSL -o "$env:TEMP\python-instalador.exe" https://www.python.org/ftp/python/3.12.10/python-3.12.10-amd64.exe
  Start-Process -Wait "$env:TEMP\python-instalador.exe" -ArgumentList '/quiet','InstallAllUsers=0','PrependPath=1','Include_launcher=1','InstallLauncherAllUsers=0'
  ```
  O comando `py` só passa a ser encontrado quando o aplicativo for reaberto. Até lá, use em todo comando o caminho completo `& "$env:LOCALAPPDATA\Programs\Python\Launcher\py.exe"` no lugar de `py` (confira com `--version`), sem pedir para a pessoa reabrir nada.
- Falta `git` no Windows: `winget install -e --id Git.Git --accept-source-agreements --accept-package-agreements`.
- Falta `gh`: Mac com Homebrew, `brew install gh`. Mac sem Homebrew: baixe você mesmo o instalador `.pkg` "macOS universal" da última versão (https://github.com/cli/cli/releases/latest) para `~/Downloads` e abra com `open`; a pessoa só clica em Continuar/Instalar e digita a senha do computador. Windows: `winget install -e --id GitHub.cli --accept-source-agreements --accept-package-agreements`.
- Instalou e o comando continua "não encontrado": peça para fechar e abrir o aplicativo e enviar este arquivo de novo, ou escrever `instalar` se usa o plugin (o programa novo só aparece depois de reabrir).
- `gh auth status` diz que não está logado, ou não lista o escopo `workflow`: faça o login você mesmo. Rode **em segundo plano** (o comando fica esperando a pessoa autorizar; você precisa ler a saída sem esperar ele terminar) `gh auth login --hostname github.com --git-protocol https --web --scopes workflow` e leia a saída: ela traz um código no formato `XXXX-XXXX` e o endereço https://github.com/login/device. Abra o endereço no navegador da pessoa (Mac: `open <endereço>`; Windows: `start <endereço>`) e diga: "Abri uma página do GitHub no seu navegador. Entre na sua conta (se não tiver, crie uma ali mesmo, é grátis), digite o código **XXXX-XXXX** e clique em Authorize. Me avise quando terminar." O comando termina sozinho quando ela autoriza; confirme com `gh auth status`. Se o código expirar (15 minutos), rode de novo e passe o código novo.
  - Reserva, se o login acima não funcionar: peça para a pessoa abrir o **Terminal** (Mac: Cmd+Espaço, digitar "Terminal"; Windows: menu Iniciar, "PowerShell") e rodar `gh auth login -s workflow`, escolhendo GitHub.com, HTTPS e "Login with a web browser".
- Rode `gh auth setup-git` (o git passa a usar o login do GitHub para enviar).
- Se `git config --global user.name` vier vazio (máquina nova), configure com o login do GitHub, senão o primeiro commit falha:
  `git config --global user.name "<login>"` e `git config --global user.email "<login>@users.noreply.github.com"`, com `<login>` de `gh api user -q .login`.

Só siga quando os quatro comandos funcionarem.

**Windows**: use `py` no lugar de `python3`, `$HOME` no lugar de `~`, e rode os comandos um por vez (o PowerShell do Windows não aceita `&&`).

### 2. Entrevista (uma pergunta por mensagem)

1. **Nome da igreja**, como deve aparecer como autor quando o vídeo não diz quem pregou.
2. **Canal do YouTube**: o link ou o @. Rode `python3 "PLUGIN/sync.py" --canal @Handle` para obter o id (começa com `UC`). Se falhar, peça o link de qualquer vídeo do canal e tente de novo pelo @ que aparece embaixo do vídeo.
3. **Como são os títulos**: baixe os títulos recentes você mesmo, sem perguntar:
   `curl -s "https://www.youtube.com/feeds/videos.xml?playlist_id=UULV<id sem o UC>"` (lives) e `...UULF<id sem o UC>` (vídeos). Mostre 5 a 10 títulos de cada e proponha:
   - `titulo.separador` (o caractere entre as partes, ex. `|` ou `-`);
   - `titulo.campos`, a ordem das partes: `titulo` (sempre), `pregador` e `serie` (só as que existem). A parte `serie` vira o nome da série da Palavra;
   - `prefixos_pregador`, como escrevem quem prega (`PR`, `PRA`, `PASTOR`, `BISPO`, `AP`, ...);
   - `cultos_genericos`, os nomes que aparecem quando a live ainda não foi renomeada (`CULTO`, `DOMINGO`, `SANTA CEIA`, ...). Pergunte: "quando a live vai ao ar, antes de vocês mudarem o título, como ela se chama?";
   - `series_por_prefixo` só se houver um padrão claro tipo `CONF. NOME DO EVENTO` (ex. `{"CONF": "CONFERÊNCIA"}`); senão `{}`.
   Explique a regra em uma frase: "da aba Ao vivo entra tudo que não tiver nome genérico; da aba Vídeos só entra o que tiver pregador ou série, assim música e podcast ficam de fora". Confirme.
4. **Dias e horários dos cultos transmitidos** (ex.: "domingo 10h e 19h, quarta 20h"). Proponha `live.janelas` começando 1 hora antes e terminando 3 horas depois do início (no máximo `23:55`, a janela não pode passar da meia-noite). Dias: 0 = domingo ... 6 = sábado. Confirme.
5. **Desde quando publicar**: sugira a data de 7 dias atrás. Explique que o YouTube só mostra os vídeos mais recentes, então não dá para trazer o histórico inteiro, e que só o mais recente gera notificação.
6. **Destaques**: quantas Palavras recentes ficam em destaque no app (padrão 3; 0 = não mexer nos destaques).
7. **Canal "ao vivo" da home do app** (opcional): "No painel da InChurch, em Programação > Canais, vocês têm um canal que aparece na home quando estão ao vivo? Se sim, abra ele e me diga o número no fim do endereço (ex.: …/detalhe/6720)". Sem isso, `canal_inchurch` fica `null` e só o push da live é enviado.
8. **E-mail** de login do painel InChurch (só o e-mail).

### 3. Montar a pasta e conferir

- Pasta: `~/inchurch-sync-<slug>`, onde `<slug>` é o nome da igreja em minúsculas, sem acento, com hífens.
- Grave `igreja.json` nela com os campos da entrevista (`nome`, `youtube_handle`, `youtube_channel_id`, `desde` em `AAAA-MM-DD`, `destaques`, `cultos_genericos`, `prefixos_pregador`, `titulo`, `series_por_prefixo`, `live`). Modelo: `PLUGIN/igreja.exemplo.json`.
- Rode, dentro da pasta, `python3 "PLUGIN/instalar.py" igreja.json .`. Ele valida o arquivo, cria os agendamentos e mostra a estimativa de minutos do GitHub Actions por mês. Se passar de 1.800, avise que o plano gratuito tem 2.000 minutos por mês em repositório privado e proponha encurtar as janelas.
- Prévia sem senha: `python3 "PLUGIN/sync.py" --dry-run --config igreja.json`. Mostre as linhas com data (é o que seria publicado, sem ainda checar o que já está no app). Se algo estiver errado (música entrando, pregação ficando de fora, autor errado), ajuste `igreja.json` e repita.

### 4. Criar o repositório e guardar o login

Explique: "vou criar um repositório privado no seu GitHub. É ali que ficam os agendamentos; o GitHub roda tudo sozinho, seu computador pode ficar desligado".

```
git init -q && git add -A && git commit -qm "inchurch-sync: configuração inicial"
gh repo create inchurch-sync-<slug> --private --source . --push
gh secret set INCHURCH_EMAIL --body "<email>"
```

Agora a senha. O comando é este (com o `<dono>` preenchido; descubra com `gh api user -q .login`):

```
gh secret set INCHURCH_PASSWORD --repo <dono>/inchurch-sync-<slug>
```

Abra você mesmo uma janela do Terminal já com ele rodando, para a pessoa só digitar a senha:

- Mac: `osascript -e 'tell application "Terminal" to do script "<comando>"' -e 'tell application "Terminal" to activate'`. Se o macOS perguntar se o aplicativo pode controlar o Terminal, peça para clicar em OK.
- Windows: `Start-Process powershell -ArgumentList '-NoExit','-Command','<comando>'`.

Diga: "Abri uma janela que está pedindo a senha (`Paste your secret`). Digite a senha do painel InChurch e aperte Enter. As letras não aparecem enquanto você digita, é normal. Depois pode fechar a janela e me avisar."

Reserva, se a janela não abrir: mostre o comando e peça para a pessoa abrir o Terminal (Mac: Cmd+Espaço, digitar "Terminal"; Windows: menu Iniciar, "PowerShell"), colar, apertar Enter e digitar a senha.

Espere a pessoa dizer que fez e confira com `gh secret list`. Só siga quando aparecerem `INCHURCH_EMAIL` e `INCHURCH_PASSWORD`.

### 5. Primeira execução, só mostrando

```
gh workflow run sync.yml -f dry_run=true
```

Se disser que não achou o workflow, espere 10 segundos e tente de novo. A execução leva alguns segundos para aparecer: pegue o id com `gh run list --workflow sync.yml --limit 1 --json databaseId,createdAt,status` e só use se `createdAt` for depois do disparo e `status` não for `completed`; senão espere 5 segundos e repita (assim você não lê a execução anterior). Acompanhe com `gh run watch <id> --exit-status` e leia o resultado com `gh run view <id> --log`. Mostre à pessoa as linhas com data (o que seria publicado agora, já descontando o que está no app). Se o login falhar, a senha ou o e-mail estão errados: repita o passo da senha.

Pergunte se pode publicar de verdade.

### 6. Primeira execução de verdade

`gh workflow run sync.yml`, acompanhe do mesmo jeito e mostre o que foi publicado. Rode também `gh workflow run live.yml -f dry_run=true` e confirme que terminou sem erro ("Sem live no ar" é o normal fora do culto).

### 7. Encerrar

Diga, em poucas linhas:
- As pregações novas entram todo dia por volta das 8h; a Palavra mais nova gera uma notificação.
- Nos horários de culto, a cada 5 minutos o GitHub confere se a live começou e manda "🔴 Estamos ao vivo!".
- **O GitHub Actions é um paliativo**: o agendamento costuma atrasar (às vezes horas) e de vez em quando não dispara. Para o aviso da live chegar na hora, o caminho confiável é rodar num computador sempre ligado (o PC da mídia serve, ou um computador antigo). Dá para mudar depois: no Claude Code ou Codex desse computador, envie este arquivo e escreva "neste computador".
- Para conferir ou mudar algo depois: abrir de novo o aplicativo que ela usou agora (Claude Code ou Codex) e enviar este arquivo de novo junto com "testar", "mudar horário" ou "configurar" (quem usa o plugin só escreve o pedido). Quem quiser ver por conta própria: a aba Actions do repositório no GitHub.


---

## Neste computador

Para o PC da mídia ou um computador antigo que fica ligado o tempo todo (Mac, Windows ou Linux). Os agendamentos rodam nele, sem GitHub Actions: o aviso de live sai em até 5 minutos. Diga à pessoa: "vou deixar tudo rodando neste computador; ele precisa ficar ligado, com o usuário logado e na internet".

**Windows**: `py` no lugar de `python3`, `$HOME` no lugar de `~`, um comando por vez.

A pasta da igreja é `~/inchurch-sync-<slug>` (como no passo 3 do Instalar); todos os comandos abaixo rodam dentro dela.

### N1. Python

Aqui só precisa do Python (git e gh só no caso "Sim" do N2). Confira com `python3 --version` (Windows: `py --version`) e, se faltar, instale você mesmo como no passo 1 do Instalar; no Windows é sem nenhum clique da pessoa.

### N2. Configuração

Pergunte: "Vocês já instalaram o inchurch-sync pelo GitHub antes, neste ou em outro computador?"

- **Sim**: a configuração está no repositório do GitHub. Se a pasta `~/inchurch-sync-<slug>` já existe aqui, use-a (rode `git pull` nela). Senão, instale `git` e `gh` e faça o login como no passo 1 do Instalar, **com a mesma conta do GitHub usada na instalação**; ache o repositório com `gh repo list --limit 100 --json name -q '.[].name'` (o que começa com `inchurch-sync-`) e rode `gh repo clone <nome> ~/<nome>`.
- **Não**: faça a entrevista do passo 2 do Instalar, menos a pergunta 4 (horários: aqui o aviso de live fica ligado o dia todo). Crie a pasta e grave `igreja.json` como no passo 3, com `"live": {"canal_inchurch": ..., "janelas": []}`, e confira a prévia com `python3 "PLUGIN/sync.py" --dry-run --config igreja.json`.

### N3. Baixar o código para a pasta

O código fica em `codigo/`, dentro da pasta da igreja, na mesma versão `v1` que o GitHub usa. Grave também um `.gitignore` na pasta da igreja com as linhas `codigo/`, `.env` e `*.log` (a senha e os registros nunca vão para o GitHub).

Mac e Linux:

```
mkdir -p codigo && curl -fsSL https://github.com/Lacerdamix/inchurch-sync/archive/refs/tags/v1.tar.gz | tar xz -C codigo --strip-components 1
```

Windows:

```
New-Item -ItemType Directory -Force codigo | Out-Null
curl.exe -fsSL -o "$env:TEMP\inchurch-sync-v1.tar.gz" https://github.com/Lacerdamix/inchurch-sync/archive/refs/tags/v1.tar.gz
tar xzf "$env:TEMP\inchurch-sync-v1.tar.gz" -C codigo --strip-components 1
```

Confira que existe `codigo/live.py`.

### N4. Guardar o login

Aqui a senha fica guardada **só neste computador**, no arquivo `codigo/.env`, que só o usuário do computador consegue ler. Ela continua sem passar pela conversa: abra você mesmo uma janela que pede a senha (troque `<slug>` e `<email>`, o e-mail do painel):

- Mac: `osascript -e 'tell application "Terminal" to do script "cd ~/inchurch-sync-<slug> && python3 codigo/sync.py --guardar-login <email>"' -e 'tell application "Terminal" to activate'`
- Windows: `$py=(Get-Command py -ErrorAction SilentlyContinue).Source; if(-not $py){$py="$env:LOCALAPPDATA\Programs\Python\Launcher\py.exe"}; Start-Process -FilePath $py -WorkingDirectory "$HOME\inchurch-sync-<slug>" -ArgumentList 'codigo\sync.py','--guardar-login','<email>'`
- Linux: mostre o comando e peça para a pessoa colar no Terminal.

Diga: "Abri uma janela pedindo a senha do painel InChurch. Digite e aperte Enter (as letras não aparecem, é normal). Depois me avise." (No Windows a janela fecha sozinha ao terminar; no Mac, aparece "Pronto" e ela pode fechar.) Confira que `codigo/.env` existe, sem abrir o arquivo.

### N5. Testar e publicar

```
python3 codigo/sync.py --dry-run --config igreja.json
python3 codigo/live.py --dry-run --config igreja.json
```

O primeiro mostra o que seria publicado, já descontando o que está no app; o segundo deve terminar com "Sem live no ar" (fora do culto). Erro de login: repita o N4. Se aparecer "Defina INCHURCH_APP_ID", o e-mail tem mais de um app: pergunte qual é o da igreja entre as opções mostradas e acrescente a linha `INCHURCH_APP_ID=<número>` em `codigo/.env` (repetir o N4 depois não apaga essa linha). Mostre as linhas com data, pergunte se pode publicar de verdade e rode `python3 codigo/sync.py --config igreja.json`.

### N6. Agendar

Aviso de live a cada 5 minutos, o dia todo (fora do culto ele só confere e não faz nada), e pregações todo dia às 8h17.

Mac e Linux (um comando só; se o macOS perguntar se pode administrar o computador, peça para clicar em OK):

```
D="$HOME/inchurch-sync-<slug>"; P="$(command -v python3)"; (crontab -l 2>/dev/null | grep -v inchurch-sync; echo "*/5 * * * * cd \"$D\" && \"$P\" codigo/live.py --config igreja.json >> live.log 2>&1"; echo "17 8 * * * cd \"$D\" && \"$P\" codigo/sync.py --config igreja.json >> sync.log 2>&1") | crontab -
```

Confira com `crontab -l`.

Windows (um comando só, numa linha; usa `pyw`, que roda sem abrir janela no meio do culto):

```
$d="$HOME\inchurch-sync-<slug>"; $py=(Get-Command pyw -ErrorAction SilentlyContinue).Source; if(-not $py){$py="$env:LOCALAPPDATA\Programs\Python\Launcher\pyw.exe"}; $s=New-ScheduledTaskSettingsSet -AllowStartIfOnBatteries -DontStopIfGoingOnBatteries -StartWhenAvailable; Register-ScheduledTask -Force -TaskName "inchurch-sync live" -Settings $s -Action (New-ScheduledTaskAction -Execute $py -Argument "codigo\live.py --config igreja.json" -WorkingDirectory $d) -Trigger (New-ScheduledTaskTrigger -Once -At (Get-Date) -RepetitionInterval (New-TimeSpan -Minutes 5) -RepetitionDuration (New-TimeSpan -Days 3650)); Register-ScheduledTask -Force -TaskName "inchurch-sync pregacoes" -Settings $s -Action (New-ScheduledTaskAction -Execute $py -Argument "codigo\sync.py --config igreja.json" -WorkingDirectory $d) -Trigger (New-ScheduledTaskTrigger -Daily -At 8:17)
```

Se nem assim achar o `pyw.exe`, use o `pythonw.exe` da mesma pasta do `python.exe`. Confira com `Get-ScheduledTask -TaskName "inchurch-sync*"`. No Windows não há registro em arquivo; para conferir, rode o N5.

### N7. Não deixar o computador dormir

- Mac: abra uma janela do Terminal com `sudo pmset -a sleep 0 autorestart 1` (como no N4) e peça para a pessoa digitar a senha **do computador** e fechar a janela. Isso impede a suspensão e faz o Mac religar sozinho depois de uma queda de luz.
- Windows: rode `powercfg /change standby-timeout-ac 0` e `powercfg /change hibernate-timeout-ac 0`.
- Linux: peça para desligar a suspensão automática nas configurações de energia.

A tela pode apagar; o que não pode é o computador suspender.

### N8. Desligar o GitHub (só se já havia instalação lá)

Na pasta da igreja: `gh workflow disable live.yml` e `gh workflow disable sync.yml`. Rodar nos dois lugares ao mesmo tempo poderia mandar o aviso de live em dobro. Para voltar ao GitHub um dia: `gh workflow enable` nos dois e apagar os agendamentos deste computador.

### N9. Encerrar

Diga, em poucas linhas:
- Este computador agora publica as pregações todo dia às 8h17 e manda "🔴 Estamos ao vivo!" em até 5 minutos depois que a live começa.
- Ele precisa ficar **ligado, com o usuário logado e na internet**. Se desligar, é só ligar de novo e entrar no usuário: tudo volta sozinho.
- Para conferir ou mudar algo: abrir o Claude Code ou Codex **neste computador** e enviar este arquivo com "testar", "configurar" ou "atualizar".


---

## Testar

Na pasta da igreja (procure `~/inchurch-sync-*`; se houver mais de uma ou nenhuma, pergunte qual): `gh workflow run sync.yml -f dry_run=true` e `gh workflow run live.yml -f dry_run=true`, acompanhe e mostre o resultado como no passo 5.

Se a pasta tem `codigo/` (roda neste computador): rode os dois comandos do N5 com `--dry-run` e, no Mac e no Linux, mostre também as últimas linhas de `live.log` e `sync.log`.

## Configurar / mudar horário

Na pasta da igreja, pergunte só o que a pessoa quer mudar, edite `igreja.json`, rode `python3 "PLUGIN/sync.py" --dry-run --config igreja.json` se mexeu em títulos, e siga para **Atualizar**.

Se a pasta tem `codigo/` (roda neste computador): a mudança vale já na próxima execução, e horários não precisam ser mudados (o aviso de live fica ligado o dia todo). Se a pasta também tem `.git`, siga para **Atualizar** para guardar a configuração no GitHub.

## Atualizar

Na pasta da igreja:

```
python3 "PLUGIN/instalar.py" igreja.json .
git add -A && git commit -qm "inchurch-sync: atualiza configuração" && git push
```

Se `git commit` disser que não há nada para commitar, já estava atualizado. Se a pasta tem `codigo/` (roda neste computador), baixe o código de novo com o comando do N3 (o `.env` com o login continua lá); se a pasta não tem `.git`, pule o `instalar.py` e o `git`. Correções do código chegam sozinhas (o GitHub baixa a versão `v1` a cada execução); isto só é preciso quando a configuração ou os agendamentos mudam, ou depois de atualizar o plugin (Claude Code: `/plugin update`; Codex: `codex plugin marketplace upgrade`).
