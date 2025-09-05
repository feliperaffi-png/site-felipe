# Site do Artista — Felipe Ramírez

Projeto Next.js + Tailwind pronto para publicar na **Vercel**.

## Passo a passo (sem terminal)

1. Baixe este projeto como ZIP.
2. Vá ao GitHub → **New Repository** → crie um repositório vazio.
3. Clique em **Upload files** e envie TODO o conteúdo da pasta (ou o ZIP descompactado).
4. Acesse **vercel.com** (logado) → **New Project** → **Import Git Repository** → selecione seu repositório.
5. Vercel detecta Next.js automaticamente → **Deploy**.
6. Abra o link gerado `https://seuprojeto.vercel.app`.

## Editando seus links
Abra `app/page.tsx` e preencha o objeto `LINKS` com seus links reais (Spotify, YouTube, Instagram, WhatsApp, etc.).
Salve no GitHub → a Vercel atualiza o site automaticamente.

## Rodar local (opcional)
- Requer Node.js 18+
```bash
npm install
npm run dev
```

## Estrutura
- `app/layout.tsx` — layout base
- `app/page.tsx` — página principal (seções + formulários)
- `app/globals.css` — estilos (Tailwind)
- `tailwind.config.js`, `postcss.config.js` — configs do Tailwind
- `package.json` — scripts e dependências
