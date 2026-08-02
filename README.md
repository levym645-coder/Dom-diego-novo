# Dom Diego Barbearia — Agendamento

App de agendamento com painel do barbeiro, hospedado fora do Claude (sem nenhuma marca do Claude visível).

## O que muda em relação à versão anterior

- Antes: os agendamentos ficavam salvos num armazenamento exclusivo do Claude (só funcionava dentro do link publicado pelo Claude).
- Agora: os agendamentos ficam salvos no **Firebase Firestore** (banco de dados gratuito do Google), e o painel do barbeiro atualiza **sozinho, em tempo real**, assim que um cliente agenda — sem precisar de botão de atualizar nem esperar.

Você vai precisar fazer 2 coisas, uma única vez: **criar um projeto Firebase gratuito** e **publicar na Vercel** (do jeito que já fizemos com o SELO).

---

## Passo 1 — Criar o projeto Firebase (gratuito)

1. Acesse **https://console.firebase.google.com** e entre com uma conta Google
2. Clique em **"Criar projeto"** (ou "Add project")
   - Dê um nome, ex: `dom-diego-barbearia`
   - Pode desativar o Google Analytics (não é necessário)
3. Dentro do projeto, no menu lateral, clique em **"Firestore Database"**
4. Clique em **"Criar banco de dados"**
   - Escolha o modo **"Produção"** (production mode)
   - Escolha uma localização (ex: `southamerica-east1` — São Paulo)
5. Depois de criado, vá na aba **"Regras"** (Rules) do Firestore e substitua tudo pelo conteúdo abaixo, depois clique em **"Publicar"**:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /domdiego/{document} {
      allow read, write: if true;
    }
  }
}
```

   ⚠️ Isso deixa os dados de agendamento abertos para leitura/escrita por qualquer pessoa que tenha o link do app — é o mesmo nível de proteção "informal" que já tínhamos com a senha do painel do barbeiro. Não é um sistema com login de verdade, mas é adequado para o uso de uma barbearia pequena com um único profissional.

6. Volte para a página inicial do projeto (ícone de casa) e clique no ícone **`</>`** ("Web") para registrar um app da Web
   - Dê um apelido, ex: `dom-diego-web`
   - **Não** marque "Firebase Hosting" (vamos usar a Vercel)
   - Clique em "Registrar app"
7. Você vai ver um bloco de código parecido com este — **copie esses valores**:

```js
const firebaseConfig = {
  apiKey: "AIzaSy...",
  authDomain: "dom-diego-barbearia.firebaseapp.com",
  projectId: "dom-diego-barbearia",
  storageBucket: "dom-diego-barbearia.appspot.com",
  messagingSenderId: "123456789",
  appId: "1:123456789:web:abcdef"
};
```

## Passo 2 — Colar a configuração no código

1. Abra o arquivo `src/main.js` neste projeto
2. Encontre este bloco perto do topo do arquivo:

```js
const firebaseConfig = {
  apiKey: "COLE_AQUI",
  authDomain: "COLE_AQUI.firebaseapp.com",
  projectId: "COLE_AQUI",
  storageBucket: "COLE_AQUI.appspot.com",
  messagingSenderId: "COLE_AQUI",
  appId: "COLE_AQUI"
};
```

3. Substitua cada `"COLE_AQUI..."` pelos valores reais que você copiou no Passo 1

## Passo 3 — Testar localmente (opcional, mas recomendado)

```bash
npm install
npm run dev
```

Abra o link que aparecer no terminal (algo como `http://localhost:5173`). Teste um agendamento e confira se aparece no painel do barbeiro (`/#barbeiro`, senha `diego2026`).

## Passo 4 — Publicar na Vercel

```bash
npm install -g vercel      # só se ainda não tiver instalado
vercel login
vercel --prod
```

Siga as perguntas no terminal (aceite os padrões). Ao final, a Vercel te dá um link público — esse é o link definitivo para mandar aos clientes, **sem nenhuma marca do Claude**.

Sempre que eu (Claude) fizer alguma alteração no código depois disso, basta rodar `vercel --prod` de novo dentro da pasta do projeto para atualizar o mesmo link.

## Onde muda a senha do barbeiro

Arquivo `src/main.js`, procure por `password: "diego2026"` dentro do objeto `SHOP`, no topo do arquivo.

## Reaproveitando este projeto para um cliente novo (barbearia, manicure, etc.)

O projeto foi organizado para isso. Passos para um cliente novo:

1. **Duplique a pasta inteira** do projeto (ex: copie `dom-diego-app` para `salao-maria-app`)
2. Abra `src/main.js` e edite só o bloco `CONFIGURAÇÃO DO NEGÓCIO` no topo:
   - `name`, `sub`, `barber` (nome de quem atende), `professionalLabel` (ex: troque "Barbeiro" por "Manicure")
   - `openTime`/`closeTime`/`closedWeekday` (horário de funcionamento)
   - `password` (senha do painel)
   - `coverPhoto` (opcional — cole aqui uma foto do salão em base64, veja abaixo como gerar)
3. Edite o array `SERVICES` logo abaixo com os serviços, preços e durações do novo cliente
4. Para adicionar fotos reais dos serviços (em vez do ícone padrão): peça as fotos ao cliente e cole o valor em base64 no campo `photo` de cada serviço (veja "Como transformar uma foto em base64" abaixo)
5. Troque a logo: substitua o valor de `LOGO_DATA_URI` no topo do arquivo pela logo do novo cliente (mesmo processo de base64)
6. Crie um **novo projeto Firebase** (Passo 1 deste README) exclusivo para esse cliente — não reaproveite o mesmo banco de dados de outro cliente
7. Publique num **novo projeto Vercel** (Passo 4) — assim cada cliente tem seu próprio link, isolado dos demais

### Como transformar uma foto em base64

No terminal, dentro da pasta do projeto:

```bash
python3 -c "
import base64
with open('caminho/para/foto.jpg','rb') as f:
    print('data:image/jpeg;base64,' + base64.b64encode(f.read()).decode())
" > foto_base64.txt
```

Copie o conteúdo de `foto_base64.txt` e cole no lugar de `photo: null` (ex: `photo: "data:image/jpeg;base64,/9j/4AAQ..."`) ou em `coverPhoto`.

⚠️ Fotos grandes deixam o site mais pesado para carregar. Recomendo redimensionar para no máximo ~800px de largura antes de converter (dá pra pedir ajuda pra fazer isso).

## Estrutura do projeto

- `index.html` — página de entrada
- `src/main.js` — toda a lógica do app (cliente + painel do barbeiro)
- `src/style.css` — visual do app
- `vite.config.js` — configuração de build
