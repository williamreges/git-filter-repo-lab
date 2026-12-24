# 🔐 Removendo credenciais do histórico com `git filter-repo`

Este laboratório demonstra como uma senha adicionada ao Git pode permanecer
acessível em commits antigos, mesmo quando o arquivo atual já usa uma variável
de ambiente.

> O valor `1234@password` é uma senha fictícia criada exclusivamente para este
> laboratório. Nunca use uma credencial real em exemplos, commits ou arquivos
> versionados.

## ⚠️ O risco de manter credenciais no histórico

O Git registra snapshots do conteúdo de cada commit. Quando um arquivo contendo
uma senha é commitado, a senha passa a fazer parte do histórico do repositório.

Alterar o arquivo em um commit posterior não apaga o valor anterior:

- o commit antigo continua contendo a senha;
- `git log`, `git show` e `git grep` podem acessar o conteúdo antigo;
- uma pessoa com acesso ao repositório pode recuperar o arquivo em qualquer
  commit anterior;
- clones, forks, backups, caches e refs antigas podem conservar o conteúdo;
- uma credencial publicada deve ser considerada comprometida, mesmo que o
  arquivo atual não contenha mais o valor.

Esse risco aparece em diferentes frameworks e formatos de configuração:

- **Spring Boot:** arquivos como `application.properties` ou
  `application.yml` podem conter senhas de banco, clientes OAuth ou chaves
  de API;
- **Django:** `settings.py` pode armazenar `SECRET_KEY`, credenciais de banco
  ou tokens de serviços externos;
- **Node.js:** arquivos `.env` ou arquivos JSON podem conter tokens, senhas
  e credenciais de provedores;
- **ASP.NET Core:** `appsettings.json` pode armazenar strings de conexão,
  chaves de API e segredos de autenticação.

Mesmo que o framework suporte variáveis de ambiente, o valor somente fica
protegido quando a configuração usa uma referência externa e o segredo real
não é commitado.

### 🤖 Ataques assistidos por IA nos dias atuais

Nos dias atuais, ferramentas de IA podem aumentar a velocidade e a escala de
ataques contra repositórios. A IA não cria o vazamento por si só: o risco
continua sendo uma credencial exposta no Git. Porém, um atacante pode usar IA
para:

- analisar grandes volumes de arquivos e históricos em menos tempo;
- reconhecer padrões de senhas, tokens e strings de conexão;
- correlacionar valores encontrados com serviços, usuários e ambientes;
- gerar scripts para procurar credenciais em vários repositórios;
- resumir resultados e sugerir próximos passos de exploração.

Esse uso automatizado torna mais importante impedir que qualquer segredo seja
commitado. O mesmo tipo de tecnologia também pode ser usado pela defesa, por
exemplo, para detectar padrões de credenciais não estruturadas e gerar
expressões regulares de segurança.

Referências:

- [GitHub Secret Scanning — detecção de credenciais no histórico](https://docs.github.com/en/code-security/concepts/secret-security/secret-scanning)
- [CISA e agências Five Eyes — declaração sobre IA e transformação do risco cibernético](https://www.cisa.gov/news-events/news/five-eyes-cyber-security-agencies-statement)

O risco aumenta porque o histórico é frequentemente compartilhado. Uma pessoa
indesejada que obtenha acesso ao repositório, a um clone ou a um backup pode
localizar a senha em commits antigos. A reescrita do histórico reduz a exposição
no repositório atual, mas não revoga a credencial. Credenciais reais devem ser
rotacionadas imediatamente.

## 🧪 Cenário do laboratório

O arquivo `application.properties` passou por três commits:

1. O primeiro commit criou o arquivo com a senha fixa.
2. O segundo commit adicionou outras propriedades, mas manteve a senha fixa.
3. O terceiro commit substituiu a senha fixa por `${CLIENT_SECRET}`.

O conteúdo atual do arquivo é:

```properties
client_secret=${CLIENT_SECRET}
client_id=filter-repo-lab-client
redirect_uri=http://localhost:8080/callback
scope=read write
```

Apesar dessa mudança, o valor `1234@password` continuava presente nos dois
primeiros commits. O `git filter-repo` foi usado para substituir esse literal
em todo o histórico.

## 📸 Evidências do histórico

Digamos que tenhamos um projeto com 3 commits. Esta imagem apresenta, de forma
enxuta, o gráfico do histórico desses commits e permite visualizar a evolução
do arquivo `application.properties` ao longo do tempo.

![Visão geral do histórico](images/image-000.png)

### 1️⃣ Commit 1: criação do arquivo com a senha

O primeiro commit criou `application.properties` com a senha fixa.

![Gráfico do primeiro commit](images/image-001-commit.png)

![Arquivo do primeiro commit com a senha](images/image-001-properties.png)

### 2️⃣ Commit 2: novas propriedades, senha mantida

O segundo commit acrescentou `client_id`, `redirect_uri` e `scope`, mas manteve
a senha fixa.

![Gráfico do segundo commit](images/image-002-commit.png)

![Arquivo do segundo commit com a senha](images/image-002-properties.png)

### 3️⃣ Commit 3: uso de variável de ambiente

O terceiro commit substituiu a senha fixa por uma variável de ambiente.

![Gráfico do terceiro commit](images/image-003-commit.png)

![Arquivo do terceiro commit com variável de ambiente](images/image-003-properties.png)

O `git filter-repo` não precisou alterar o conteúdo desse arquivo, pois ele já
não continha a senha. O commit recebeu outro hash porque seu pai também foi
reescrito.

## 🛠️ Processo aplicado

### 1️⃣ Confirmar o estado do repositório

Antes da reescrita, o diretório de trabalho deve estar limpo ou os arquivos não
versionados devem ser conhecidos:

```bash
git status --short --branch
git log --all --oneline --decorate
```

### 2️⃣ Criar um backup

O backup foi criado antes da alteração:

```bash
git clone --mirror . ../git-filter-repo-lab-backup.git
```

Esse backup contém o histórico antigo. Por isso, ele também contém o segredo
e deve ser protegido ou removido depois que o laboratório terminar.

### 3️⃣ Criar o arquivo de substituição

O arquivo `expressions.txt` contém uma regra literal:

```text
literal:1234@password==>***REMOVED***
```

No `git filter-repo`, o formato é:

```text
literal:<texto-original>==><texto-substituto>
```

O uso de `literal:` evita que caracteres especiais sejam interpretados como uma
expressão regular.

### 4️⃣ Reescrever o histórico

O comando aplicado foi:

```bash
git filter-repo --replace-text expressions.txt --force
```

`--replace-text` informa ao `git filter-repo` quais valores substituir.

`--force` foi usado porque este laboratório não é um clone fresco. Em um fluxo
normal, prefira trabalhar em um clone limpo e não use `--force` sem entender o
impacto.

### 5️⃣ Conferir o resultado

O histórico anterior tinha os seguintes hashes:

```text
376f4e2 Initial commit
4d07689 Add client configuration properties
1c9dd75 Use environment variable for client secret
```

Depois da reescrita, os commits passaram a ser:

```text
d7a0e72 Initial commit
c0e77c0 Add client configuration properties
16b272a Use environment variable for client secret
```

Todos os hashes mudaram porque o conteúdo e/ou os pais dos commits foram
alterados. O terceiro commit não continha mais o segredo, mas seu pai mudou,
então seu próprio hash também precisou mudar.

Para verificar se o valor antigo continua em algum commit:

```bash
git rev-list --all |
while read commit; do
    git grep -n '1234@password' "$commit" -- application.properties
done
```

Também é possível revisar o arquivo em cada commit:

```bash
git log --all --oneline -- application.properties
git show HEAD:application.properties
```

No laboratório, a busca pelo valor antigo não encontrou nenhuma ocorrência.

Cada imagem abaixo representa um commit do histórico após a reescrita. O valor
`1234@password` foi substituído nos dois primeiros commits, enquanto o terceiro
commit permaneceu com `${CLIENT_SECRET}`.

**Commit 1 — criação do arquivo:** o segredo foi substituído por
`***REMOVED***`.

![Arquivo do primeiro commit após o filter-repo](images/image-001-removed.png)

**Commit 2 — novas propriedades:** o segredo também foi substituído por
`***REMOVED***`, mantendo as demais propriedades.

![Arquivo do segundo commit após o filter-repo](images/image-002-removed.png)

**Commit 3 — variável de ambiente:** o arquivo já estava correto e manteve
`client_secret=${CLIENT_SECRET}`.

![Arquivo do terceiro commit após o filter-repo](images/image-003-removed.png)

## ❓ Por que não foi necessário criar um quarto commit

O `git filter-repo` não cria um novo commit para representar a correção. Ele
reescreve os commits existentes:

- os commits antigos são substituídos por novos commits;
- os hashes são recalculados;
- o conteúdo sensível é removido dos commits afetados;
- o branch atual passa a apontar para o novo histórico.

O terceiro commit já estava correto porque utilizava
`client_secret=${CLIENT_SECRET}`. Portanto, não houve necessidade de criar um
quarto commit. A reescrita apenas alterou os hashes do histórico.

## 🛡️ Limitações e cuidados

### 🔄 Rotacionar a credencial

Remover o segredo do Git não invalida a senha. Se uma credencial real foi
publicada, ela deve ser revogada ou substituída imediatamente.

### 🌐 Repositórios remotos

Em um repositório compartilhado, o histórico reescrito precisa ser enviado ao
remoto com um push forçado:

```bash
git push --force --all
git push --force --tags
```

Esse procedimento é destrutivo para clones antigos e deve ser combinado com a
equipe. O `git filter-repo` também pode remover o remote `origin` por padrão,
como proteção contra pushes acidentais.

### 📦 Clones, forks e backups

O filter-repo altera apenas o repositório onde é executado. Outros clones,
forks, backups e mirrors podem continuar contendo o segredo.

Os participantes devem criar novos clones após a reescrita. O backup antigo
deve ser protegido ou excluído depois de confirmar que não será mais necessário.

### 📄 Arquivo de substituição

O `expressions.txt` contém o segredo literal e não deve ser commitado. Depois
do uso, ele deve ser removido:

```bash
rm expressions.txt
```

## ✅ Resultado esperado

Após a reescrita:

- o valor `1234@password` não aparece em nenhum commit;
- os commits antigos deixam de existir no branch reescrito;
- o terceiro commit continua usando `${CLIENT_SECRET}`;
- os hashes dos commits são diferentes;
- o backup antigo continua sendo uma cópia do histórico anterior e precisa ser
  tratado como sensível.

Este laboratório demonstra a diferença entre corrigir o arquivo atual e
reescrever o histórico. A correção do arquivo evita novos vazamentos, mas o
`git filter-repo` é necessário quando o segredo já foi gravado em commits
anteriores.

## 📥 Referências de instalação por sistema

O projeto oficial disponibiliza instruções gerais de instalação, incluindo o
download do script único `git-filter-repo` e opções para gerenciadores de
pacotes:

- [Documentação oficial de instalação](https://github.com/newren/git-filter-repo/blob/main/INSTALL.md)
- [Repositório oficial do `git-filter-repo`](https://github.com/newren/git-filter-repo)
- [Download direto do script `git-filter-repo`](https://raw.githubusercontent.com/newren/git-filter-repo/main/git-filter-repo)

### 🍎 macOS

Com [Homebrew](https://brew.sh/):

```bash
brew install git-filter-repo
```

Referência: [fórmula `git-filter-repo` no Homebrew](https://formulae.brew.sh/formula/git-filter-repo).

### 🐧 Linux

Em distribuições baseadas em Debian ou Ubuntu:

```bash
sudo apt install git-filter-repo
```

Outras distribuições podem disponibilizar o pacote por outro gerenciador.
Consulte a [lista de pacotes monitorada pelo Repology](https://repology.org/project/git-filter-repo/versions)
e a [documentação oficial de instalação](https://github.com/newren/git-filter-repo/blob/main/INSTALL.md).

### 🪟 Windows

Com [pipx](https://pypa.github.io/pipx/):

```powershell
pipx install git-filter-repo
```

Referência: [pacote `git-filter-repo` no PyPI](https://pypi.org/project/git-filter-repo/).

Também é possível instalar pelo [Scoop](https://scoop.sh/) com:

```powershell
scoop install git-filter-repo
```

As opções específicas para Windows, incluindo casos em que o executável
Python tem outro nome, estão documentadas na [seção de notas para Windows](https://github.com/newren/git-filter-repo/blob/main/INSTALL.md#notes-for-windows-users).
