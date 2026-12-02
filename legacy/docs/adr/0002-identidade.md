# ADR-0002 · Identidade, sessão e autorização por módulo

**Estado:** proposta para a migração. **Data:** 02/12/2026. **Aceite:** Bruno e responsável técnico.

## Contexto e opções
A v13 recebe identidade da hospedagem. Em hospedagem própria, cabe ao servidor autenticar cada requisição. Consideramos sessão opaca no servidor e JWT enviado por header. O desenho solicitado usa JWT em cookie e mantém estado de refresh revogável para permitir suspensão e logout.

## Decisão de destino

- Servir SPA e API na mesma origem, com HTTPS. Emitir access JWT de curta duração e refresh rotativo em cookies separados, ambos HttpOnly, Secure, SameSite=Lax e sem Domain. Limitar o path do refresh às rotas de sessão que dele precisam. Remover cookies no logout com os mesmos atributos de escopo.
- Validar assinatura com algoritmo permitido, emissor, audiência e expiração. Mapear subject estável à organização verificada. Persistir hash do refresh, família e expiração. Rotacionar atomicamente, revogar no logout e tratar reutilização. Coordenar refresh entre abas para evitar revogação indevida por concorrência.
- Spring Security verifica sessão ativa, organização e permissão na API, inclusive em anexos e exportações. Suspensão ou redução de permissão produz efeito na próxima operação protegida. O perfil atribui permissões iniciais; manter ajustes none/view/edit e restrição adicional de DP. O proprietário tem vínculo explícito protegido. Primeiro login, função de desenvolvedor e acesso ao Git não conferem propriedade.
- Manter CSRF ativo nos métodos de alteração, incluindo login, refresh e logout. Disponibilizar token CSRF separado ao cliente e exigir cabeçalho correspondente, renovando-o após mudanças de sessão. O token CSRF pode ser lido pela SPA; os tokens de autenticação ficam exclusivamente em cookies HttpOnly. Para clientes em origens distintas, habilitar CORS apenas para origens exatas aprovadas, métodos/cabeçalhos usados e credenciais; processar preflight antes da autenticação. Implantação entre sites exige revisar SameSite e a política de cookies dos navegadores.
- Cliente HTTP usa withCredentials: true. Interceptar 401 apenas em chamadas elegíveis, compartilhar uma única promessa de refresh e repetir cada chamada no máximo uma vez. Excluir login/refresh/logout da interceptação. Uma mutação só pode ser repetida quando o servidor garante rejeição antes do efeito ou oferece chave de idempotência. Em falha definitiva limpar sessão, caches e exibir login. Em 403 manter a sessão e informar falta de acesso.
- React Router aguarda a consulta de sessão, decide rota conforme permissão e preserva um retorno interno válido. As query keys incluem organização e escopo. Esvaziar cache privado ao sair ou trocar identidade.

## Contrato proposto
GET /api/auth/csrf entrega o token CSRF. POST /api/auth/login cria sessão. GET /api/auth/me retorna identidade, organização e permissões efetivas. POST /api/auth/refresh rotaciona sessão. POST /api/auth/logout revoga a família. Respostas de sessão usam Cache-Control: no-store. Swagger UI de uso interno documenta cookieAuth, cabeçalho CSRF e respostas 401/403, sem exemplos contendo tokens reais.

## Consequências e verificação
A migração exige substituir a confiança nos cabeçalhos de identidade do Sites. A rota v13 /api/recruitment-service depende de proteção na borda original; manter desativada externamente até possuir autenticação de serviço e escopo próprios. Validar navegador, expiração, logout, concorrência e titularidade conforme TEST_AGENTS.md.

[Spring Security · CSRF](https://docs.spring.io/spring-security/reference/servlet/exploits/csrf.html)
