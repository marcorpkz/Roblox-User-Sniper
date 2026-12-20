<p align="center">
  <img src="assets/logo.png" width="120" alt="Roblox Sniper 45s logo">
</p>

<h1 align="center">Roblox Sniper 45s</h1>

<p align="center">
  Find available Roblox usernames — random, by pattern, from real words or from your own list.<br>
  <b>by 45s</b> · Roblox: <a href="https://www.roblox.com/users/10941553896/profile">@desnorte</a>
</p>

<p align="center">
  <a href="https://github.com/marcorpkz/Roblox-User-Sniper/releases/latest"><b>⬇ Download for Windows</b></a>
  &nbsp;·&nbsp;
  <a href="TUTORIAL.md">📖 Tutorial (PT-BR)</a>
  &nbsp;·&nbsp;
  <a href="#português">🇧🇷 Português</a>
</p>

![Roblox Sniper 45s dashboard](docs/screenshot-dashboard.png)
<sub>Example session — the names shown are sample data.</sub>

## Features

- **Random Mode:** Lowercase usernames from 3 to 20 characters, using letters, numbers, or either with an underscore. Optional **pronounceable** names (`kavo`, `ribu`). Never checks the same name twice.
- **Pattern Mode:** Build names from a pattern — `?` any letter, `#` any number, `*` letter or number, `C` consonant, `V` vowel; anything else stays as typed (`CVCV`, `x?x?`, `CVCV##`).
- **Words Mode:** Real words in English, Portuguese or both, with a length range and variations: just the word, word + numbers, `word_1`, or two words together.
- **TXT Mode:** Check your own list (one name per line). Duplicates and names that break Roblox's rules are skipped automatically.
- **Notifications:** Windows notification and sound when a name is found, plus optional **Discord webhook** messages.
- **Live dashboard:** Live feed of every check (available, taken, censored, blocked with Roblox's reason, rate limits), stats and progress.
- **Installer & auto-update:** optional installer with a Desktop + Start Menu shortcut and an uninstaller; the app updates itself in one click when a new version is released.
- **Settings:** English or Portuguese, delay between checks, sound, notifications and update check — all saved in `config.json`.
- **Results** are saved automatically to `validos.txt`.

![Words mode](docs/screenshot-palavras.png)

## Download

Grab either file from the **[latest release](https://github.com/marcorpkz/Roblox-User-Sniper/releases/latest)**:

- **`Roblox Sniper 45s Setup.exe`** (recommended) — installer that creates the program folder, a Desktop and Start Menu shortcut, and an uninstaller (it shows up in *Add/remove programs*). Installs per-user, no admin needed.
- **`Roblox Sniper 45s.exe`** — portable version, runs directly without installing.

Either way the app **updates itself**: when a new version is out, an **Update** button appears in the header and installs it in one click, then restarts.

Step-by-step guide (in Portuguese): **[TUTORIAL.md](TUTORIAL.md)**.

> Windows Defender or SmartScreen may warn about the `.exe` because it is not code-signed — this is common for apps built with PyInstaller. The full source code is in this repository, so you can also run it with Python (below).

## Run from source

```bash
git clone https://github.com/marcorpkz/Roblox-User-Sniper.git
cd Roblox-User-Sniper
pip install -r requirements.txt
python sniper_dashboard.py
```

To build the `.exe` yourself: `pip install pyinstaller`, then run `build.bat`. The file is created in `dist/`.

## How it works

The app asks Roblox's public username validation endpoint whether a name can be used. It only **checks** availability — it does not create accounts. Checks are spaced out (2 seconds by default) and the app waits automatically when Roblox's rate limit is hit. Please use it responsibly and respect Roblox's Terms of Use.

![Settings](docs/screenshot-settings.png)

## Word Lists

- `words/en.txt`: filtered from [dwyl/english-words](https://github.com/dwyl/english-words) (public domain / Unlicense).
- `words/pt.txt`: Portuguese word list written for this project.

## Built With

Python · [CustomTkinter](https://github.com/TomSchimansky/CustomTkinter) · Requests · Pillow

## License

[MIT](LICENSE) © 45s

---

## Português

**Roblox Sniper 45s** procura usernames disponíveis no Roblox — aleatórios, por padrão, a partir de palavras reais ou da sua própria lista.

### Recursos

- **Aleatório:** nomes em minúsculas de 3 a 20 caracteres, com letras, números ou um deles com `_`. Opção de **nomes pronunciáveis** (`kavo`, `ribu`). Nunca repete um nome na mesma busca.
- **Padrão:** monte o nome com símbolos — `?` qualquer letra, `#` qualquer número, `*` letra ou número, `C` consoante, `V` vogal; o resto fica como você digitou (`CVCV`, `x?x?`, `CVCV##`).
- **Palavras:** palavras reais em inglês, português ou as duas, com tamanho mínimo e máximo e variações: só a palavra, palavra + números, `palavra_1` ou duas palavras juntas.
- **Lista TXT:** checa a sua própria lista (um nome por linha). Duplicados e nomes fora das regras do Roblox são pulados.
- **Avisos:** notificação do Windows e som quando acha um nome, e mensagem no **Discord** via webhook (opcional).
- **Instalador e auto-update:** instalador opcional com atalho na área de trabalho e menu Iniciar, e desinstalador; o app se atualiza sozinho com um clique quando sai versão nova.
- **Painel ao vivo:** feed de cada checagem, estatísticas e progresso.
- **Configurações:** português ou inglês, intervalo entre checagens, som, notificações e aviso de nova versão — tudo salvo em `config.json`.
- Os nomes disponíveis são salvos automaticamente em `validos.txt`.

### Como baixar

Baixe um dos dois na **[última release](https://github.com/marcorpkz/Roblox-User-Sniper/releases/latest)**:

- **`Roblox Sniper 45s Setup.exe`** (recomendado) — instalador que cria a pasta do programa, atalho na área de trabalho e no menu Iniciar, e um desinstalador (aparece em *Adicionar/remover programas*). Instala só pra você, sem admin.
- **`Roblox Sniper 45s.exe`** — versão portátil, abre direto sem instalar.

Nos dois casos o app **se atualiza sozinho**: quando sai versão nova, aparece um botão **Atualizar** no topo que baixa e instala com um clique, e reinicia.

📖 **Passo a passo completo de cada modo: [TUTORIAL.md](TUTORIAL.md)**

> O Windows Defender ou o SmartScreen podem avisar sobre o `.exe` porque ele não tem assinatura digital — isso é comum em apps feitos com PyInstaller. O código completo está neste repositório, e você também pode rodar com Python (veja "Run from source" acima).

### Aviso

O app só **consulta** se um nome está livre usando o endpoint público de validação do Roblox — ele não cria contas. As checagens têm intervalo (2 segundos por padrão) e o app espera sozinho quando o Roblox limita as requisições. Use com responsabilidade e respeite os Termos de Uso do Roblox.

---

<p align="center"><i>Roblox Sniper 45s — find your next Roblox username.</i></p>
