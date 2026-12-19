# profilelol — starter

Starter de interface para uma plataforma de páginas pessoais e conexões, feita com Next.js App Router.

## Requisitos
- Node.js 20.9 ou superior
- npm

## Executar localmente
```bash
npm install
npm run dev
```
Abra http://localhost:3000.

## Rotas incluídas
- `/` — landing page
- `/dashboard` — painel demonstrativo
- `/u/demo` — perfil público demonstrativo

## Publicar na Vercel
1. Crie um repositório no GitHub e envie os arquivos deste projeto.
2. Entre em https://vercel.com/new e importe o repositório.
3. Mantenha as configurações padrão do Next.js e clique em Deploy.

## Próximas etapas para tornar o produto funcional
1. Criar um projeto Supabase e configurar autenticação e banco de dados.
2. Implementar cadastro/login e proteção das rotas privadas.
3. Criar tabelas para perfis, links, integrações e estatísticas.
4. Implementar OAuth oficial para Discord e Spotify, usando URLs de callback HTTPS e variáveis de ambiente.
5. Validar URLs de links, permissões e dados retornados por cada provedor.

## Variáveis futuras
Não coloque segredos no código nem em variáveis `NEXT_PUBLIC_`.
```env
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=
DISCORD_CLIENT_ID=
DISCORD_CLIENT_SECRET=
SPOTIFY_CLIENT_ID=
SPOTIFY_CLIENT_SECRET=
```

As variáveis acima são apenas uma lista de configuração futura; o starter ainda não implementa autenticação OAuth nem persistência de dados.

## Nota sobre Discord Rich Presence
Rich Presence via Discord RPC é uma integração de aplicativo desktop local. Um site hospedado na Vercel não consegue iniciar RPC diretamente no computador do visitante. Para o site, podemos oferecer login Discord e exibir informações permitidas pela API/escopos autorizados, ou integrar um bot/serviço separado onde aplicável.
