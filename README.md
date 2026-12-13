# Fazenda Água Boa | Nelore FAAB

Site institucional da Fazenda Água Boa — a casa do Nelore FAAB, em Santa Luzia/MA.
Criação de gado Nelore PO, venda de reprodutores, matrizes e embriões.

- Site: https://nelorefaab.com.br
- WhatsApp: (96) 98115-9182
- Instagram, Facebook e TikTok: @nelorefaab

## Publicação (GitHub Pages)

1. Repositório público na conta `nelorefaab`, com os arquivos desta pasta na raiz.
2. Em **Settings > Pages**, publicar a partir da branch principal, pasta raiz.
3. Domínio personalizado: `nelorefaab.com.br` — adicionar o arquivo `CNAME` somente depois do apontamento de DNS.
4. No provedor de DNS do domínio, apontar:
   - Registros **A** no host `@`: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - Registro **CNAME** no host `www`: `nelorefaab.github.io`
5. Depois da propagação (até 24h), ativar **Enforce HTTPS** em Settings > Pages.

> Nota técnica: as mídias em `assets/` estão codificadas em base64 (`.b64`) e são decodificadas no navegador, por limitação da ferramenta de publicação. Os originais ficam na pasta local do site.
