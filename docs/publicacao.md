# Publicação no GitHub

O README funciona como a página inicial do projeto. Ele reúne a proposta do episódio, o link para ouvir e os atalhos para os materiais. O roteiro e o registro de prompts ficam em arquivos próprios para facilitar a avaliação.

1. Confira a capa e o banner em `assets/` e o MP3 final em `audio/`.
2. Abra o README e confira o banner e o link para ouvir o episódio.
3. Abra [Novo repositório no GitHub](https://github.com/new?name=a-sociedade-do-codigo) e confirme o nome `a-sociedade-do-codigo`. Deixe as opções de adicionar README, .gitignore e licença desativadas para começar com um repositório vazio. Escolha visibilidade pública para que a DIO consiga abrir o link sem entrar na sua conta.
4. No terminal, dentro da pasta do projeto, configure sua identidade de commit para este repositório. Use o nome e o endereço de e-mail que deseja exibir nos commits, ou o endereço privado fornecido pelo GitHub.
5. Execute os comandos abaixo, substituindo os valores em maiúsculas.
6. Abra a página publicada em uma janela anônima. Confira o banner, os links para os prompts e o roteiro, e o acesso ao MP3. Envie à DIO o endereço da página principal do repositório.

```powershell
git config user.name "SEU NOME"
git config user.email "SEU EMAIL DE COMMITS"
git status --short
git add README.md docs assets audio
git diff --cached --stat
git commit -m "Adiciona episódio 01 de A Sociedade do Código"
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/a-sociedade-do-codigo.git
git push -u origin main
```

`git add` seleciona os arquivos para o próximo registro. `git commit` salva esse registro localmente. `git push` envia os commits ao GitHub.

## Onde colocar cada arquivo

As pastas abaixo já foram criadas no projeto local. O ponto de partida é a pasta que contém o README principal.

```text
Entrega PodCast - DIO/
├── README.md
├── docs/
│   ├── roteiro.md
│   ├── prompts.md
│   └── publicacao.md
├── assets/
│   ├── README.md
│   ├── capa-episodio-01.png
│   └── banner-github.png
└── audio/
    ├── README.md
    ├── trilha-instrumental.mp3
    └── episodio-01.mp3
```

Para criar uma pasta do zero no Windows, abra a pasta do projeto no Explorador de Arquivos, clique com o botão direito em uma área vazia e escolha **Novo → Pasta**. Nomeie a pasta com letras minúsculas. Nos arquivos, use hífens entre palavras e mantenha as extensões, como em `episodio-01.mp3`. No GitHub, o caminho de um link precisa ter a mesma grafia do arquivo.
