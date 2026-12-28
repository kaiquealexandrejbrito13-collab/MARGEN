# MARGEN - Gestao Inteligente

App em um unico arquivo (index.html), com login por link no e-mail de compra e dados no Supabase.

## Publicar
1. Importe este repositorio na Vercel (Framework: Other, sem build).
2. No Supabase, em Authentication > URL Configuration, informe o endereco publicado.
3. Configure um SMTP proprio antes de vender.
4. Na Kiwify, crie o webhook para a funcao kiwify-webhook e grave o token na tabela config (chave kiwify_token).
