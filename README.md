# Configuração do Git no laboratório

As máquinas dos laboratórios da UFAM são compartilhadas por vários alunos. Por isso, ao trabalhar no seu repositório Git é importante garantir que seus commits sejam realizados com seu próprio nome e e-mail e que suas credenciais do GitHub não permaneçam armazenadas na máquina.

Este repositório disponibiliza o script `scripts/git-config.sh`, que pode ser incorporado ao repositório da disciplina para configurar a identidade do Git **somente naquele repositório**.

O script utiliza um arquivo versionado chamado `.git-config` para armazenar o nome e o e-mail do aluno. Na primeira execução, caso esse arquivo ainda não exista, o script solicita essas informações e cria o arquivo. Nas execuções seguintes, os dados armazenados são reutilizados automaticamente.

As configurações efetivamente utilizadas pelo Git são gravadas no arquivo interno:

```text
.git/config
```

e, portanto, não alteram as configurações globais do Git da máquina. Dessa forma, as configurações de um aluno não interferem nos repositórios utilizados por outros alunos.

> **Importante:** o arquivo `.git-config` deve conter apenas seu nome e seu e-mail. Nunca armazene nele seu Personal Access Token, senha ou qualquer outra credencial de autenticação.

---

# Parte 1: Preparação inicial

Alguns passos precisam ser realizados apenas uma vez.

## 1. Criar um Personal Access Token

Para acessar seus repositórios privados no GitHub por HTTPS, é necessário gerar um **Personal Access Token (PAT)**. Para gerar o token:

1. no menu principal do GitHub, acesse **Settings**;
2. acesse **Developer settings**;
3. entre em **Personal access tokens** e escolha **Fine-grained tokens**;
4. crie um token com data de expiração posterior ao final do presente semestre;
5. permita acesso somente aos repositórios necessários;
6. em **Repository permissions**, conceda as seguintes permissões:
7. - `Actions`: **Read and write**;
   - `Contents`: **Read and write**;
   - `Issues`: **Read and write**;
   - `Pull requests`: **Read and write**;
8. copie o token gerado.

Crie esse token uma única vez e reutilize-o durante todo o semestre. Guarde o token em um local pessoal seguro, como um gerenciador de senhas.

> **Importante:** nunca armazene o token no repositório, no arquivo `.git-config` ou em qualquer outro arquivo versionado.

---

# Parte 2: Configuração inicial do repositório da disciplina

No primeiro dia de aula, será criado um repositório Git para o projeto da disciplina.

## 1. Criar o diretório do projeto

Crie o diretório do projeto e entre nele:

```bash
mkdir NOME-DO-REPOSITORIO
cd NOME-DO-REPOSITORIO
```

Inicialize o repositório Git:

```bash
git init
```

---

## 2. Criar o `package.json`

Crie o arquivo `package.json`:

```bash
npm init -y
```

Adicione ao `package.json` um script chamado `git-config`:

```json
{
  "scripts": {
    "git-config": "bash scripts/git-config.sh"
  }
}
```

Caso o `package.json` já possua outros scripts, apenas acrescente a propriedade `git-config` ao objeto `scripts`.

---

## 3. Criar o diretório `scripts`

Crie um diretório para armazenar os scripts auxiliares do projeto:

```bash
mkdir scripts
```

A estrutura inicial ficará semelhante a:

```text
NOME-DO-REPOSITORIO/
├── package.json
└── scripts/
```

---

## 4. Baixar o script `git-config.sh`

Baixe o arquivo `git-config.sh` do presente repositório e salve-o como:

```text
scripts/git-config.sh
```

A estrutura do projeto deverá ficar semelhante a:

```text
NOME-DO-REPOSITORIO/
├── package.json
└── scripts/
    └── git-config.sh
```

O script não precisa ser executado diretamente. Ele será chamado pelo comando definido no `package.json`:

```bash
npm run git-config
```

---

## 5. Executar o script pela primeira vez

Execute:

```bash
npm run git-config
```

Como o arquivo `.git-config` ainda não existe, o script solicitará seu nome e seu e-mail.

Exemplo:

```text
Configuração do Git não encontrada.

Nome: Maria da Silva
E-mail: maria.silva@aluno.ufam.edu.br
```

O script criará o arquivo:

```text
.git-config
```

com conteúdo semelhante a:

```text
GIT_USER_NAME="Maria da Silva"
GIT_USER_EMAIL="maria.silva@aluno.ufam.edu.br"
```

Em seguida, essas informações serão aplicadas à configuração local do Git. O script configura:

```text
user.name
user.email
core.editor
```

Essas configurações são armazenadas em:

```text
.git/config
```

e valem somente para o repositório atual. Elas não são armazenadas no arquivo global:

```text
~/.gitconfig
```

---

## 6. Conferir as configurações

Confira o nome configurado:

```bash
git config user.name
```

Confira o e-mail:

```bash
git config user.email
```

Você também pode visualizar todas as configurações locais do repositório:

```bash
git config --local --list
```

Para verificar de onde determinado valor está sendo obtido:

```bash
git config --show-origin user.name
git config --show-origin user.email
```

A saída deverá indicar o arquivo `.git/config`. Não faça commits enquanto seu nome e seu e-mail não estiverem configurados corretamente.

---

## 7. Versionar o arquivo `.git-config`

O arquivo `.git-config` deve fazer parte do repositório. Isso permite que seu nome e seu e-mail sejam recuperados automaticamente quando você clonar o repositório em outra máquina.

Adicione os arquivos:

```bash
git add .
```

Crie um commit:

```bash
git commit -m "Configura projeto"
```

O arquivo `.git-config` será incluído nesse commit.

> **Importante:** somente nome e e-mail devem ser armazenados em `.git-config`. Nunca inclua seu Personal Access Token nesse arquivo.

---

# Parte 3: Configuração do repositório no GitHub

Crie um novo repositório na sua própria conta do GitHub, conforme as instruções apresentadas em aula. Associe o repositório local ao repositório remoto utilizando o endereço fornecido pelo GitHub.

Por exemplo:

```bash
git remote add origin https://github.com/SEU-USUARIO/NOME-DO-REPOSITORIO.git
```

Confira:

```bash
git remote -v
```

Depois, envie os commits para o GitHub.

Por exemplo:

```bash
git push -u origin main
```

Durante a autenticação por HTTPS, o Git poderá solicitar:

```text
Username for 'https://github.com':
```

Informe seu nome de usuário do GitHub.

Em seguida:

```text
Password for 'https://seu-usuario@github.com':
```

cole seu Personal Access Token.

---

# Parte 4: Ao trabalhar em uma máquina do laboratório

Sempre que utilizar uma máquina compartilhada do laboratório, alguns cuidados devem ser tomados.

## 1. Garantir que a máquina não salvará suas credenciais

Antes de clonar seu repositório, remova qualquer gerenciador global de credenciais que possa estar configurado:

```bash
git config --global --unset-all credential.helper 2>/dev/null || true
```

Confira:

```bash
git config --global --get-all credential.helper
```

Se o comando não apresentar nenhuma saída, não há um `credential.helper` configurado globalmente. Isso significa que o Git poderá solicitar novamente seu usuário e seu Personal Access Token durante operações como `clone`, `pull` e `push`. Esse comportamento é intencional. Em uma máquina compartilhada, é mais seguro informar novamente o token do que deixá-lo armazenado para utilização posterior.

Nunca execute:

```bash
git config --global credential.helper store
```

Essa configuração pode fazer com que suas credenciais sejam armazenadas em texto simples no arquivo:

```text
~/.git-credentials
```

Em uma máquina compartilhada do laboratório, essa configuração não deve ser utilizada.

---

## 2. Clonar seu repositório

Clone seu próprio repositório:

```bash
git clone https://github.com/SEU-USUARIO/NOME-DO-REPOSITORIO.git
```

Entre no diretório:

```bash
cd NOME-DO-REPOSITORIO
```

Durante a clonagem, caso o repositório seja privado, o Git poderá solicitar seu usuário e seu Personal Access Token.

---

## 3. Aplicar sua configuração do Git

Depois de clonar o repositório, execute:

```bash
npm run git-config
```

Como `.git-config` foi versionado anteriormente, o script encontrará automaticamente seu nome e seu e-mail. Não será necessário informá-los novamente. O script utilizará os dados armazenados em:

```text
.git-config
```

para configurar localmente:

```text
user.name
user.email
core.editor
```

Essas configurações serão gravadas em:

```text
.git/config
```

Dessa forma, mesmo que a máquina possua alguma configuração global de outro usuário, a configuração local do seu repositório terá precedência.

---

## 4. Conferir as configurações

Antes de começar a trabalhar, confira:

```bash
git config user.name
git config user.email
```

Os comandos devem apresentar seu próprio nome e seu próprio e-mail.

Você também pode executar:

```bash
git config --show-origin user.name
git config --show-origin user.email
```

para conferir que os valores utilizados estão vindo de `.git/config`. Não continue se aparecer o nome ou o e-mail de outra pessoa.

---

# Parte 5: Uso durante as atividades

Depois da configuração inicial, trabalhe normalmente com Git. Por exemplo:

```bash
git status
git add .
git commit -m "Descrição das alterações"
git push
```

O nome e o e-mail definidos em `.git-config` serão utilizados nos commits realizados naquele repositório depois da execução de:

```bash
npm run git-config
```

Como suas credenciais do GitHub não estão sendo armazenadas na máquina, o Git poderá solicitar novamente:

```text
Username: seu usuário do GitHub
Password: seu Personal Access Token
```

durante operações como:

```bash
git pull
git push
```

Isso é esperado.

---

# Parte 6: Ao utilizar outra máquina do laboratório

O arquivo:

```text
.git-config
```

é versionado e, portanto, será obtido automaticamente durante o `git clone`. Entretanto, o arquivo:

```text
.git/config
```

não é versionado e existe apenas em cada cópia local do repositório. Por isso, sempre que você clonar o projeto em uma nova máquina, deverá executar novamente:

```bash
npm run git-config
```

O script lerá seu nome e seu e-mail de `.git-config` e aplicará essas informações à configuração local daquela nova cópia. O procedimento será:

```bash
git config --global --unset-all credential.helper 2>/dev/null || true

git clone https://github.com/SEU-USUARIO/NOME-DO-REPOSITORIO.git
cd NOME-DO-REPOSITORIO

npm run git-config
```

Não será necessário informar novamente seu nome e seu e-mail.

---

# Parte 7: Quando terminar a atividade

Como seu nome e seu e-mail são aplicados somente ao arquivo:

```text
.git/config
```

não é necessário remover essas configurações individualmente. Ao terminar o trabalho, saia do diretório:

```bash
cd ..
```

e remova a cópia local do repositório:

```bash
rm -rf NOME-DO-REPOSITORIO
```

Confira cuidadosamente o nome do diretório antes de executar `rm -rf`. A remoção do repositório elimina:

- o diretório `.git`;
- as configurações locais `user.name`, `user.email` e `core.editor`;
- o arquivo `.git-config` daquela cópia local;
- todos os demais arquivos da cópia local do projeto.

O arquivo `.git-config` continuará preservado no repositório remoto e será obtido novamente em um próximo `git clone`.

---

## Apagar eventual arquivo de credenciais

Por segurança, remova também um eventual arquivo de credenciais que possa existir na conta da máquina:

```bash
rm -f ~/.git-credentials
```

Confira novamente se existe algum gerenciador global de credenciais configurado:

```bash
git config --global --get-all credential.helper
```

O comando não deverá apresentar nenhuma saída.

---

# Resumo: primeira configuração do projeto

```bash
mkdir NOME-DO-REPOSITORIO
cd NOME-DO-REPOSITORIO

git init
npm init -y

mkdir scripts
```

Baixe o script para:

```text
scripts/git-config.sh
```

Adicione ao `package.json`:

```json
{
  "scripts": {
    "git-config": "bash scripts/git-config.sh"
  }
}
```

Execute:

```bash
npm run git-config
```

Na primeira execução, informe seu nome e seu e-mail. Depois:

```bash
git add .
git commit -m "Configura projeto"
```

Crie o repositório no GitHub, associe o `origin` e envie os commits:

```bash
git remote add origin https://github.com/SEU-USUARIO/NOME-DO-REPOSITORIO.git
git push -u origin main
```

---

# Resumo: ao começar a trabalhar em uma máquina do laboratório

```bash
git config --global --unset-all credential.helper 2>/dev/null || true

git clone https://github.com/SEU-USUARIO/NOME-DO-REPOSITORIO.git
cd NOME-DO-REPOSITORIO

npm run git-config
```

Confira:

```bash
git config user.name
git config user.email
```

---

# Resumo: durante o trabalho

```bash
git add .
git commit -m "Descrição das alterações"
git push
```

---

# Resumo: ao terminar o trabalho

```bash
cd ..
rm -rf NOME-DO-REPOSITORIO

rm -f ~/.git-credentials
```

> **Importante:** nunca faça commits usando o nome ou o e-mail de outra pessoa, nunca salve seu Personal Access Token em uma máquina compartilhada e nunca armazene credenciais de autenticação no arquivo `.git-config`.