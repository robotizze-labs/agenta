# Robotizze AI: fork do Agenta

Este repositório é um fork **público** de [Agenta-AI/agenta](https://github.com/Agenta-AI/agenta), mantido em `robotizze-labs/agenta`. A Robotizze usa o Agenta como camada de LLMOps dos agentes: gestão de prompts, avaliações (evals) e observabilidade.

Por ser fork de repositório público, **tudo o que for enviado aqui é visível**. Não versionar dados de clientes, segredos, prompts proprietários nem material confidencial (incluindo o DNA Protocol). Isso vai nos repositórios privados da organização.

## Licença: o que podemos mudar

O `LICENSE` da raiz define três regimes. Ele continua sem alteração.

| Caminho | Licença | Regra neste fork |
|---|---|---|
| Tudo fora de `ee/` e `web/website/` | MIT (Agentatech UG) | Pode customizar. Manter o aviso de copyright. |
| Qualquer diretório `ee/` | `ee/LICENSE` (comercial) | **Não alterar nem usar em produção** sem licença comercial da Agenta. |
| `web/website/` | `web/website/LICENSE` | Não alterar. É o site da Agenta. |

"Agenta" é marca da Agentatech. Por isso a interface do fork troca a marca visível, mas não afirma que o produto é da Agenta nem remove créditos de licença.

## Customizações

Cada customização entra por branch `robotizze/<assunto>` e PR para `main` deste fork.

### 1. Marca (branch `robotizze/marca-e-idioma`)
- `web/packages/agenta-auth-ui/src/AgentaBrand.tsx` e `web/packages/agenta-navigation-ui/src/SidebarLogo.tsx`: símbolo e logotipo da Robotizze AI no lugar das marcas do Agenta. Cores `#14B8A6` e `#38BDF8`; o texto do logotipo segue `currentColor`.
- Os nomes exportados (`AgentaMark`, `AgentaWordmark`) **foram mantidos** de propósito, para que as chamadas do upstream continuem compilando e os merges não conflitem.
- Origem das artes: `config/branding/robotizze-ai-symbol.svg` e `robotizze-ai-logo.svg` em `robotizze-labs/plataforma-agentes`.

### Próximos passos (decisões pendentes)
1. **Nome do produto nos textos.** "Agenta" aparece em 89 frases em inglês e 91 em pt-BR, em 7 idiomas. Algumas descrevem o serviço da própria Agenta ("Agenta Cloud está disponível em duas regiões") e não devem virar "Robotizze". Proposta: trocar só onde o texto se refere ao produto que o cliente usa, em uma passagem revisada por catálogo, e ajustar o glossário `glossary.pt-BR.json`.
2. **Título da aba e manifesto PWA** (`PageTitle`, `web/mobile` manifest): hoje "Agenta", com testes que esperam esse valor (`pageTitle.render.test.tsx`, `pwa.test.ts`).
3. **pt-BR como idioma padrão.** Os 366 catálogos pt-BR já estão completos. Trocar `DEFAULT_LANGUAGE` direto em `language.ts` é arriscado, porque ele também é o fallback do inglês embutido. Proposta: tornar o padrão configurável por variável de ambiente, mantendo `en` como padrão do upstream.
4. **Favicons** de `web/mobile/public/assets` (`favicon.ico`, `apple-touch-icon.png`).

## Como sincronizar com o upstream

```sh
git fetch upstream main
git switch main && git merge --ff-only upstream/main   # main do fork espelha o upstream
git switch robotizze/<assunto> && git rebase main       # customizações ficam por cima
```

Conflitos esperados ficam restritos aos arquivos listados em "Customizações". Se o upstream mexer neles, reaplicar a troca de artes mantendo os nomes exportados.
