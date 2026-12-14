# Biblioteca Jurídica 2.0 — Roteiros Comerciais

**Versão de desenvolvimento: 2.0.0 · ainda não homologada**

Linha independente derivada da Biblioteca Jurídica original (10.0.1). O histórico e a documentação anterior permanecem disponíveis no Git. A proposta é produzir materiais comerciais específicos por tese jurídica, prontos para uso cotidiano por equipes de escritórios, inclusive sem CRM, chatbot ou automação.

## Princípios de produção

- Personalização jurídica aprofundada: serviço, persona, critérios, linguagem, construção de valor, objeções e bifurcações reais.
- Personalização por escritório pontual: modelo de honorários, modalidade e particularidades pertinentes já disponíveis.
- Ausência de política interna não impede a produção. Práticas operacionais recomendadas devem ser apresentadas como sugestões adaptáveis, não políticas vigentes.
- Não inventar condições comerciais, gratuidade, honorários, prazos, disponibilidade, provas, fatos individuais ou compromissos institucionais.
- Raciocínio estratégico permanece no processamento. A entrega prioriza perguntas, falas, mensagens prontas, critérios de decisão, cuidados indispensáveis e continuidade.
- A simplificação não elimina especificidade jurídica, prudência, ética ou profundidade substantiva. Não há limite artificial de páginas.
- O playbook é material de treinamento e aprofundamento; o roteiro de consulta é instrumento de condução ao vivo.

## Escopo de produção dos protocolos

| Protocolo | Skill(s) | Entregável |
|---|---|---|
| Qualificação Estratégica | `pre-qualificacao` | Roteiro único, fluxo mínimo, complementos, direcionamento e registro breve |
| Agendamento e Comparecimento | `agendamento`, `confirmacao-agendamento`, `recuperacao-no-show` | Convite, confirmações e recuperação, com mensagens e próximos passos |
| Consulta e Fechamento | `roteiro-consulta`, `playbook-atendimento-fechamento` | Roteiro falado e playbook |
| Negociação e Objeções | `playbook-atendimento-fechamento` | Banco de objeções e orientações de negociação no próprio playbook |
| Follow-up e Recuperação | `funil-nutricao`, `follow-up` | Nutrição de leads sem interação e cadências de recuperação de ação pendente |

O Mapeamento de Persona (`mapear-persona`) é insumo estratégico transversal. A estrutura e a skill de mapeamento foram preservadas.

O plugin contém também `roteiro-whatsapp` e `roteiros-criativos-juridicos`, preservadas fora do escopo dos protocolos da Aceleração. A biblioteca contém 11 skills; oito foram revisadas especificamente para a linha 2.0.

## Produção reutilizável

Forneça a tese jurídica, o Mapeamento de Persona e, quando disponíveis, as particularidades que alterem o material. Não é necessário fornecer dados de lead individual, histórico de atendimento, CRM ou políticas operacionais inexistentes para gerar um roteiro-base. Para adaptar a um atendimento real, use exclusivamente os fatos e condições efetivamente conhecidos.

Fluxo de produção sugerido:

1. Consultar o acervo de materiais da tese e o Mapeamento de Persona.
2. Produzir ou adaptar os roteiros de pré-qualificação, agendamento, confirmação, recuperação de no-show, consulta, playbook, nutrição e follow-up.
3. Validar coerência entre etapas, especificidade jurídica, linguagem e condições comerciais.
4. Organizar a entrega pelos protocolos. O guia rápido de utilização será consolidado após a validação dos materiais.

No pacote de follow-up por tese, produzir quatro cadências: triagem interrompida, qualificado sem agendamento, proposta sem decisão e contrato não assinado. A nutrição é anterior à primeira interação; o no-show pressupõe ausência confirmada. Não sobrepor cadências.

## Estrutura e referências

```text
.claude-plugin/marketplace.json
plugins/biblioteca-juridica/
  .claude-plugin/plugin.json
  references/
    core-cognitivo.md
    core-escrita-oralidade.md
    mapeamento-persona-v3.md
  skills/
    <skill>/SKILL.md
    <skill>/references/
README.md
```

Identificadores do marketplace e plugin: `biblioteca-juridica-2-marketplace` e `biblioteca-juridica-2`. A pasta física do plugin mantém o nome herdado, compatível com o caminho do manifesto.

As referências centrais são os arquivos-mestres. As cópias locais são intencionais para compatibilidade com ambientes nos quais o Claude não consegue ler as referências centrais. Não removê-las; sincronizar em conjunto. A pré-qualificação preserva a cópia legada sem extensão e contém também a versão `.md`.

## Situação da validação

- Identidade do marketplace e plugin separada.
- Cores revisados e cópias locais sincronizadas.
- Oito skills comerciais revisadas; Mapeamento de Persona e duas skills fora do escopo preservados.
- Estrutura e arquivos verificados no GitHub.

Ainda é necessário testar instalação e leitura das referências no Claude, gerar os materiais de Auxílio-Acidente e comparar com os modelos originais, testar outra tese jurídica, revisar o guia de utilização e homologar antes de disponibilizar ao Operacional. A revisão de instruções não equivale a homologação dos materiais gerados.

## Critérios de teste dos entregáveis

- O material pode ser utilizado por equipe iniciante, com WhatsApp, agenda e atendimento humano?
- O roteiro contém falas e mensagens concretas, em vez de orientações genéricas?
- O conteúdo é específico da tese, sem presumir fatos individuais?
- Preserva critérios de decisão, limites jurídicos, bifurcações necessárias e valor comercial?
- A ausência de uma política operacional não cria bloqueio de produção?
- Honorários e condições comerciais correspondem a dados reais ou campos pontuais?
- Regras de interrupção e transição são claras, sem documentação técnica de automação?
- O playbook preserva a função educacional e não duplica integralmente o roteiro de consulta?

Não publicar como versão homologada até concluir esses testes.
