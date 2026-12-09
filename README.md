# GRUPO E — Em construção

Branch independente: **em-construcao**.

Esta versão é estática e contém somente a página de construção, o logotipo, o CSS, o robots.txt e uma página de erro. O diretório publicado é **public**. Não precisa de Node.js, instalação, compilação, variáveis de ambiente ou acesso ao Supabase.

## Publicar como um projeto separado na Vercel

1. Importe **DrySafe/SiteEconomize** em um **novo projeto**, por exemplo **grupoe-em-construcao**.
2. Selecione a branch **em-construcao** na importação ou em **Settings → Git → Production Branch**.
3. Use **Framework Preset: Other** e **Root Directory: raiz do repositório**.
4. O vercel.json já define **Output Directory: public**, sem comandos de instalação ou build. Caso a interface peça os campos, deixe os comandos de instalação/build vazios.
5. Não copie as variáveis de ambiente do site completo: esta página não utiliza nenhuma chave.
6. Publique e associe os domínios a esse novo projeto.

**Não altere a branch de produção do projeto do site completo para main neste projeto temporário.** O novo projeto deve continuar vinculado à branch em-construcao.

## Isolamento

A árvore desta branch foi criada do zero. Não contém páginas administrativas, cursos, banco de dados, arquivos de configuração do site completo, código Next.js, dados do briefing, mapas de código-fonte ou links para a versão em desenvolvimento.

Rotas como /admin e /cursos-e-eventos devem responder 404 nesta publicação. Não há redirecionamento genérico para o site completo. O Git mantém histórico do repositório; isto isola os arquivos publicados e não torna um repositório público confidencial.

Proteja o projeto de desenvolvimento e seus previews na Vercel separadamente. Publicar esta página não retira do ar URLs antigas de outros deployments/projetos nem altera sua proteção. Nenhum domínio ou deployment de produção foi alterado durante a criação da branch.

## Contatos usados

- WhatsApp: Embala Center, +55 (79) 99682-6742.
- E-mail: contato@grupoenordeste.com.br.

Foram mantidos os contatos já utilizados no código atual do site. Confira esses canais antes de associar os domínios. Para alterá-los, edite os dois links em public/index.html.

## Design

Fundo branco com painel areia, bordô e grafite, logotipo oficial, tipografia limpa, animação suave das conexões e redução de movimentos conforme a preferência do visitante. Não há scripts, rastreadores, formulários ou recursos externos; os únicos links de contato são WhatsApp e e-mail.

## Conferência antes dos domínios

- Página inicial, logo e CSS carregam.
- WhatsApp e e-mail apontam para os canais corretos.
- /admin, /cursos-e-eventos, /api e /src retornam 404.
- A publicação pertence ao projeto separado e à branch em-construcao.
