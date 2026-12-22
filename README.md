# ContentFactoryAI — site institucional

Arquivos estáticos, sem backend, rastreadores próprios ou segredos.
Publicar somente estes arquivos (não publique o repositório local dos Engines).
Requer revisão do operador sobre as práticas de privacidade descritas antes da
publicação, especialmente cumprimento de prazos de retenção, exclusão e revogação.
A autorização pública do OAuth e a aprovação do domínio dependem do Google.

## GitHub Pages

1. Crie um repositório público separado chamado `pozenato.github.io`, somente se
   ele não existir. Caso já exista um site de usuário, não sobrescreva arquivos;
   avalie publicar num repositório separado sob o mesmo domínio ou usar outra conta.
2. Envie index.html, privacy.html, terms.html e a pasta assets para a raiz.
   .nojekyll é opcional para este site estático.
3. Settings > Pages > Deploy from a branch > main > /(root) > Save.
4. Confirme em janela anônima que as três páginas funcionam sobre HTTPS.
5. No Google Search Console use propriedade de prefixo de URL do endereço raiz,
   e coloque o arquivo HTML de verificação emitido pelo Google na raiz do site.
   Não invente o arquivo nem remova após a verificação.
6. No Google Auth Platform > Branding, informe as URLs reais confirmadas
   e o domínio autorizado se o Google o aceitar. Não registre github.io inteiro
   como se fosse de sua propriedade. A aceitação do subdomínio não é garantida.
