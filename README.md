# Site ESF Lorena
Site estático (HTML/CSS/JS, sem build). Todo o conteúdo está em `content/*.json`, editável via **Pages CMS**.

## Publicar (custo zero)
1. Crie repositório no GitHub e envie estes arquivos.
2. Cloudflare → Workers & Pages → Create → Pages → Connect to Git. Build command: vazio. Output directory: `/`. Você recebe `*.pages.dev` (HTTPS, sem marca d'água).
3. Domínio: peça à administração do ESF Brasil um registro **CNAME** `lorena` → `SEU-PROJETO.pages.dev` (ou delegação do subdomínio), e adicione `lorena.esf.org.br` em Pages → Custom domains. Não altere o domínio nacional sem autorização.

## Painel (Marketing)
Acesse https://app.pagescms.org, entre com GitHub e escolha o repositório. A configuração está em `.pages.yml`. Cada salvamento gera um commit e o Cloudflare republica sozinho em ~1 min. Controle de acesso = permissões do repositório GitHub (Write para editores; Admin só para quem gerencia). Ative 2FA nas contas. Não há senha no código.
- Notícia: status `rascunho` não aparece; data futura = agendada (aparece a partir da data ao ser visitada).
- Fotos: pasta `uploads/` (use imagens ≤ 300 KB, JPG/WebP).

## Logotipo e fotos
Coloque o logo oficial em `assets/logo.svg` (aparece no topo automaticamente), `assets/og.jpg` (1200×630) e `assets/favicon.svg` oficial. Fundo do hero: campo `heroImage`.

## Formulário de contato
Crie conta gratuita no Formspree ou Web3Forms, copie a URL do endpoint para `contact.formAction`. Limite do plano grátis: ~50–250 envios/mês; honeypot anti‑spam já incluso. Sem endpoint, o site avisa que o formulário não está configurado.

## Manutenção / troca de gestão
Troque membros em "Equipe"; remova antigos; revise contatos. Transfira o repositório/Cloudflare adicionando a nova diretoria como Admin e removendo a antiga.

## Analytics
Opcional: Cloudflare Web Analytics (grátis) ou Google Analytics; para Search Console, adicione a verificação via DNS.
