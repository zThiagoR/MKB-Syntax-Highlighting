# MKB Syntax Highlighting

Extensão para Visual Studio Code com suporte completo para scripts do **Macro Keybind Mod (MKB)** do Minecraft.

<p align="center">
  <img width="80%" alt="Demonstração da extensão GetSetForge gerando getters e setters" src="https://i.imgur.com/3nMN5nQ.png">
</p>

## Funcionalidades

- **Syntax Highlighting** — Realce de sintaxe para todas as estruturas do MKB
- **Snippets** — Autocompletar para estruturas de controle e ações comuns
- **Tema MKB Dark** — Tema de cores otimizado com paleta inspirada no Minecraft
- **Bracket Matching** — Auto-fechamento de parênteses, colchetes e delimitadores

## Instalação

### Via VSIX

1. Baixe o arquivo `.vsix`
2. No VSCode, pressione `Ctrl+Shift+P`
3. Execute **"Extensions: Install from VSIX"**
4. Selecione o arquivo baixado

### Via Marketplace

1. Abra o VSCode
2. Acesse Extensions (`Ctrl+Shift+X`)
3. Pesquise **"MKB Syntax Highlighting"**
4. Clique em **Install**

## Como Usar

### Ativando a Linguagem

Arquivos `.txt` não são reconhecidos automaticamente. Para ativar:

1. Abra seu arquivo de macro
2. Clique no seletor de linguagem (canto inferior direito)
3. Selecione **"MKB"**

### Ativando o Tema

1. Pressione `Ctrl+K Ctrl+T`
2. Selecione **"MKB Dark"**

### Associação Automática de Arquivos

Para reconhecer arquivos automaticamente, adicione ao `settings.json`:

```json
"files.associations": {
  "macros/*.txt": "mkb"
}
```

## Snippets

| Prefixo    | Estrutura                   |
| ---------- | --------------------------- |
| `if`       | `IF...ENDIF`                |
| `for`      | `FOR...NEXT`                |
| `foreach`  | `FOREACH...NEXT`            |
| `do`       | `DO...LOOP`                 |
| `function` | `FUNCTION...ENDFUNCTION`    |
| `switch`   | `SWITCH...CASE...ENDSWITCH` |
| `script`   | `$${...}$$`                 |
| `echo`     | `ECHO("...");`              |
| `log`      | `LOG("...");`               |
| `wait`     | `WAIT(...);`                |

## Compatibilidade

- Minecraft 1.5.2
- Minecraft 1.8.x
- Minecraft 1.12.x

## Links

- [Documentação MKB](https://mkb.ddoerr.com/docs/actions)
- [Macro Keybind Mod - Minecraft Forum](https://www.minecraftforum.net/forums/mapping-and-modding-java-edition/minecraft-mods/1275039-macro-keybind-mod)
- [Versão Sublime Text](https://github.com/KeeMeng/MKB-Syntax-Highlighting)

## Contribuições

Issues e pull requests são bem-vindos.

## Licença

MIT